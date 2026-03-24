# AIOX V5 — Como o Sistema Alcança Autonomia

> Relatório de síntese final — engenharia reversa completa
> Data: 2026-03-13
> Base: `z_instalacoes/aiox5/`

---

## TL;DR — A Verdade Sobre a Autonomia do AIOX V5

O AIOX V5 é um **executor de prompts com plumbing de DevOps**. A "autonomia" concreta consiste em: cada acceptance criterion de uma story é enviada ao Claude via `echo 'PROMPT' | claude --print --dangerously-skip-permissions`, e o sistema verifica se o stdout não contém as strings "error:" e "failed" simultaneamente. É isso. A infraestrutura que envolve esse subprocess — state machine de 8 fases, retry loop com persistência JSON, QA gate que executa `npm test` real, rate limiting com exponential backoff, isolamento por git worktree — é código Node.js real e bem escrito.

A lacuna está no que era prometido como inteligência autônoma: `generatePlan()` é um stub que aplica regex em acceptance criteria com um comentário inline dizendo "For now, generate a simple plan"; `performSelfCritique()` retorna quatro arrays vazios sem qualquer análise; `validateSubtaskResult()` é uma heurística frágil que busca strings literais no output livre do Claude. Os componentes avançados — `SemanticMergeEngine`, `WaveExecutor`, `ParallelExecutor`, `ContextInjector` — existem como módulos independentes funcionais, mas nenhum deles está conectado ao pipeline principal de build autônomo.

O Synapse Engine, o outro pilar do sistema, é código JavaScript real que intercepta cada prompt via hook `UserPromptSubmit` e injeta contexto XML antes da mensagem chegar ao modelo. Mas por decisão arquitetural documentada (NOG-18), apenas 3 das 8 layers estão ativas por padrão. O bug em `code-intel-pretool.cjs` — que referencia o diretório `.aios-core` (nome antigo) em vez de `.aiox-core` (nome atual) — garante que o hook de code intelligence falhe silenciosamente em toda instalação V5 atual.

A estimativa global: **55% código real funcional**, **25% prompt engineering** (instruções de texto que dependem do modelo seguir), **20% stub ou aspiracional** (existe mas não opera end-to-end).

---

## 1. As 3 Camadas da Autonomia

### Camada 1: Hooks JavaScript (Engenharia Real)

São 3 arquivos `.cjs` registrados como hooks do Claude Code em `.claude/hooks/`:

**`synapse-engine.cjs`** — evento `UserPromptSubmit`. Executa em cada prompt. Pipeline de dados:
```
stdin JSON → hook-runtime.js → SynapseEngine.process() → 8 layers → formatter.js → XML → stdout
```
O XML gerado é injetado no prompt como `additionalContext` antes do modelo processar a mensagem. Este é o mecanismo de context injection. É código Node.js real que executa independente do LLM.

**`precompact-session-digest.cjs`** — evento `PreCompact`. Intercepta antes da compactação de contexto. Delega para `precompact-runner.js`. Timeout de 9000ms (processamento mais pesado que o Synapse).

**`code-intel-pretool.cjs`** — evento `PreToolUse` (Write/Edit). **Bug ativo**: linha 64 referencia `.aios-core` (nomenclatura da versão anterior ao V5). O arquivo `hook-runtime.js` não existe nesse path. O `catch(() => safeExit(0))` engole o erro silenciosamente. Este hook não funciona em nenhuma instalação AIOX V5.

O Synapse Engine por dentro (`core/synapse/`, 35 arquivos, 5.845 linhas):
- `engine.js` (401 linhas): orquestra 8 layers, coleta métricas, persiste `hook-metrics.json`
- `context-tracker.js` (198 linhas): calcula bracket (FRESH/MODERATE/DEPLETED/CRITICAL) por `promptCount × 1500 tokens × 1.2`
- `formatter.js` (562 linhas): converte resultados das layers em XML `<synapse-rules>`
- `session-manager.js` (404 linhas): CRUD de sessões com schema v2.0, escrita atômica
- `domain-loader.js` (322 linhas): parser de manifest KEY=VALUE, loader de arquivos de domínio

### Camada 2: Rules + Agents Markdown (Prompt Engineering)

São instruções de texto que o modelo recebe e é esperado que siga. Não há enforcement programático além do que o LLM decide fazer.

**10 arquivos de rules** em `.claude/rules/`:
- `agent-authority.md` — matriz de quem pode fazer o quê (texto)
- `agent-handoff.md` — protocolo de transferência (texto)
- `story-lifecycle.md` — transições de status (texto)
- `workflow-execution.md` — 4 workflows primários (texto)
- etc.

**12 agentes** (~57.816 tokens totais): cada um é um arquivo `.md` com persona, capabilities, responsabilidades, proibições, padrões de output. São carregados via L2 do Synapse quando `session.active_agent.id` está definido. Sem agente ativo na sessão, L2 retorna `null`.

**Constitution** (6 artigos em `CLAUDE.md`): injetada via L0 em cada prompt. Artigos I-V são texto puro — o modelo os lê e pode ou não seguir. Artigo VI ("Guarda da Qualidade") é o único com enforcement real: menciona ESLint/TypeScript e o `phaseQA()` do ADE realmente executa `npm run lint` e `npm test`.

A diferença fundamental: rules e agents **dependem do modelo seguir as instruções**. Um bug de comportamento aqui não é corrigível por código — requer ajuste de prompt ou troca de modelo.

### Camada 3: Tasks/Workflows (Receitas Aspiracionais)

**204 tasks** em `development/tasks/`: documentos Markdown que descrevem o que um agente deve fazer quando invocado. Não há engine de execução que leia um task file e garanta cumprimento das etapas. O modelo lê o task file (injetado no prompt) e executa o que entende ser correto.

**14 workflows** em `development/workflows/`: arquivos YAML com fases e condições. O `workflow-executor.js` existe (parte do módulo de orquestração, 10.402 linhas, 14 arquivos), mas workflows são acionados pelo modelo — não há daemon que monitore estado e force transições.

Exemplo concreto: o workflow `qa-loop.yaml` define máximo 5 iterações de QA-fix. Se o modelo ignorar a instrução e fazer 10 iterações, nada no código para isso.

---

## 2. Classificação: REAL vs PROMPT ENGINEERING vs STUB

### Codigo Real Funcional (executa independente do LLM)

| Componente | O que faz | Por que é real |
|---|---|---|
| `synapse-engine.cjs` | Intercepta todo prompt via hook | Hook Node.js executado pelo Claude Code runtime |
| `engine.js` + layers L0/L1/L2 | Injeta contexto XML dinamicamente | JavaScript puro rodando no host, sem LLM |
| `build-orchestrator.js` | State machine de 8 fases do ADE | Node.js com EventEmitter, fases sequenciais |
| `BuildStateManager` | Persiste checkpoints em JSON | Leitura/escrita de filesystem, sem LLM |
| `LockManager` | Gestão de locks por PID+TTL | Processo real, verificação de PID vivo |
| `SubagentDispatcher` | Spawna subprocessos Claude/Gemini | `child_process.spawn()` com stdin pipe |
| `RateLimitManager` | Retry com exponential backoff | Código de retry com `setTimeout`, sem LLM |
| `SessionManager` | Persiste sessão entre prompts | JSON + escrita atômica (write-tmp + rename) |
| `phaseQA()` | Executa lint, tests, typecheck | `execSync('npm test')` — processo real |
| `WorktreeManager` | Cria/remove git worktrees | `git worktree add/remove` via subprocess |
| Git hook `devops` | Bloqueia push por agente não autorizado | Shell hook que verifica `$AIOX_ACTIVE_AGENT` |
| `atomic-write.js` | Escrita sem corrupção em crash | write-tmp + rename (padrão POSIX) |
| `SemanticAnalyzer` | Diff semântico de arquivos | Regex + comparação de AST textual |
| `RollbackHandler` | Desfaz modificações de componentes | Lê/escreve backups no filesystem |

### Prompt Engineering (depende do modelo seguir instruções)

| Componente | Por que é prompt engineering |
|---|---|
| Constitution Artigos I-V | Texto injetado via L0 — o modelo lê, não há enforcement |
| Agent personas (12 agentes) | Instrução de comportamento em Markdown |
| Task files (204) | Receitas que o modelo segue — ou não |
| Recovery instructions em tasks | "Se falhar, tente X" como texto, não como código |
| `rules/agent-authority.md` | Lista quem pode fazer o quê — sem verificação programática |
| `rules/story-lifecycle.md` | Define transições de status — sem state machine real |
| MEMORY.md de agentes | Convenção de memória — o modelo a usa se quiser |
| Artigo VI Constitution | Menciona qualidade — o enforcement real está no `phaseQA()`, não no texto |

### Stub/Aspiracional (existe mas não funciona end-to-end)

| Componente | Status real |
|---|---|
| `generatePlan()` | Regex de ACs, comentário inline "For now, generate a simple plan" |
| `performSelfCritique()` | Retorna `{ predictedBugs: [], edgeCases: [], errorHandling: [], patternAdherence: [] }` — zero análise |
| `validateSubtaskResult()` | Busca "error:" + "failed" no stdout livre do Claude — frágil |
| `code-intel-pretool.cjs` | Bug de path (`.aios-core` vs `.aiox-core`) — falha silenciosamente em toda instalação V5 |
| L3-L7 layers | Código real e funcional, mas `DEFAULT_ACTIVE_LAYERS = [0, 1, 2]` (NOG-18) — nunca executam |
| `MemoryBridge` | Feature-gated: degrada para `[]` sem módulo `pro/memory/memory-loader` |
| `SemanticMergeEngine` | Código mais sofisticado do engine — sem chamador no pipeline principal |
| `WaveExecutor` | `parallelMode: false` por padrão — sem `taskExecutor` configurado automaticamente |
| `ParallelExecutor` | Criado mas não conectado ao pipeline de builds |
| `ParallelMonitor` | WebSocket broadcast — sem servidor WebSocket configurado |
| `ContextInjector` | Existe mas `BuildOrchestrator` usa seu próprio `buildSubtaskPrompt()` simples |
| `SubagentDispatcher` | `useSubagentDispatch: false` por padrão |

---

## 3. Componentes Essenciais vs Cosméticos

### Essenciais (remover = perda funcional imediata)

- **`synapse-engine.cjs`**: sem ele, zero contexto dinâmico injetado em nenhum prompt
- **`engine.js` + L0 + L1 layers**: sempre ativos, base do sistema de context injection
- **`build-orchestrator.js`**: coordena todo o ADE — sem ele, não há autonomia
- **`BuildStateManager`**: sem persistência JSON, sem recovery de crash, sem resume
- **`LockManager`**: sem ele, múltiplas sessões do ADE podem conflitar no mesmo worktree
- **`RateLimitManager`**: sem ele, o ADE recebe 429s do Claude API e não trata adequadamente
- **`session-manager.js`**: sem ele, cada prompt começa sem contexto de agente ativo
- **`phaseQA()`**: o único gate de qualidade real que executa código — remove e não há validação

### Cosméticos (removíveis sem perda funcional significativa)

- **L3-L7 layers**: não ativados por padrão (NOG-18) — remover é equivalente ao estado atual
- **`performSelfCritique()`**: retorna arrays vazios — remover é equivalente
- **`generatePlan()`**: stub que usa regex — a maioria dos usuários fornece `implementation.yaml` manualmente
- **Constitution Artigos I-V**: texto injado — o modelo pode seguir sem os artigos se tiver boas instruções
- **Seções de zodíaco/arquétipo em agentes**: flavoring sem impacto funcional
- **MEMORY.md de agentes**: convenção não enforced — remover não quebra nada
- **Agent zodiac/archetype sections**: puro flavoring de persona
- **`ParallelMonitor` WebSocket**: sem servidor configurado, o código nunca transmite para ninguém

---

## 4. Contagem JS Explicada: Por Que 69.958 Linhas?

| Subdiretório | Arquivos | Linhas | Propósito |
|---|---|---|---|
| orchestration | 37 | 18.776 | Bob, Master, Recovery, Workflow, Epic executors |
| execution | 11 | 8.683 | ADE, BuildLoop, Dispatcher, WaveExecutor, Merge |
| health-check | 50 | 8.267 | 30+ checks de diagnóstico em 5 categorias |
| ids | 13 | 4.381 | Incremental Decision System, gates, circuit breaker |
| quality-gates | 9 | 3.517 | Pre-commit, PR automation, human review |
| code-intel | 14 | 3.086 | Code intelligence, providers, enricher |
| graph-dashboard | 12 | 2.832 | Visualização de grafo (DOT, HTML, Mermaid, JSON) |
| synapse | 35 | 5.845 | Context injection engine completo |
| config | 7 | 1.717 | Config loader, resolver, env interpolator |
| elicitation | 5 | 1.704 | Engine de elicitação interativa |
| memory | 2 | 1.405 | GotchasMemory |
| mcp | 5 | 1.344 | Gestão de MCP servers |
| ideation | 1 | 832 | Ideation engine |
| manifest | 2 | 815 | Manifest generator + validator |
| ui | 3 | 773 | Panel renderer, observability |
| doctor | 20 | 1.481 | Diagnósticos internos do framework |
| permissions | 4 | 1.096 | Permission mode, operation guard |
| registry | 3 | 1.122 | Build registry, validate |
| utils | 3 | 1.048 | Output formatter, security, YAML validator |
| session | 2 | 669 | Context detector, context loader |
| events | 3 | 435 | Dashboard emitter, event types |
| **TOTAL core/** | **243** | **69.958** | — |

**JS fora de `core/`** (cli/, infrastructure/, scripts/, elicitation/, etc.): 288 arquivos, ~121.611 linhas

**TOTAL GERAL `.aiox-core`** (sem node_modules): 531 arquivos JS, **~191.569 linhas**

**Por que relatórios anteriores mencionavam ~7.000 linhas?** Contavam arquivos individuais selecionados, não o total cumulativo de todos os subdiretórios. O erro é de fator 10x no sentido oposto — havia subestimação grave.

**Nota histórica sobre nomenclatura**: O produto foi renomeado de AIOS para AIOX V5 em algum momento do desenvolvimento. O bug em `code-intel-pretool.cjs` (linha 64: path referencia `.aios-core`) é um vestígio direto desse renomeamento que nunca foi corrigido. O arquivo `hook-runtime.js` existe apenas em `.aiox-core/core/code-intel/`, nunca em `.aios-core/`.

---

## 5. Token Cost Total do Framework

### Overhead Fixo (sempre ativo, todo prompt)

| Componente | Tokens (aprox.) |
|---|---|
| L0 Constitution (6 artigos + tabela de severidade) | ~200 |
| L1 Global (regras universais + contexto) | ~300 |
| `CLAUDE.md` gerenciado (11 seções, ~5KB) | ~1.250 |
| **Overhead mínimo sem agente ativo** | **~1.750** |

### Por Agente Ativo (@dev como exemplo)

| Componente | Tokens (aprox.) |
|---|---|
| L2 Agent (`dev.md`, 558 linhas) | ~6.121 |
| MEMORY.md do agente | ~622 |
| Seção de authority rule | ~100 |
| **Total overhead @dev** | **~6.843** |

### Custo Total por Agente (mínimo + agente)

| Agente | Tokens do agente | Total com overhead fixo |
|---|---|---|
| @dev (Dex) | ~6.121 | ~7.871 |
| @sm (River) | ~3.164 | ~4.914 |
| @qa (Quinn) | ~4.800 (estimado) | ~6.550 |
| @devops (Gage) | ~4.200 (estimado) | ~5.950 |

### Total dos 12 Agentes

- **Soma de todos os agents.md**: ~57.816 tokens (medido)
- **Média por agente**: ~4.818 tokens
- **Overhead fixo por sessão**: ~1.750 tokens
- **Sessão típica ativa (@dev)**: ~7.871 tokens apenas de framework, antes do contexto de código

### Pico Máximo (todos os layers ativos, bracket CRITICAL)

| Componente | Tokens (aprox.) |
|---|---|
| L0-L7 todos ativos | ~3.500 (estimado para todos os layers) |
| Agente mais pesado (@dev) | ~6.843 |
| Memory hints (CRITICAL: até 1.000 tokens) | ~1.000 |
| `CLAUDE.md` | ~1.250 |
| **Total pico teórico** | **~12.593** |

Nota: este pico teórico requer `SYNAPSE_LEGACY_MODE=true` para ativar L3-L7. No modo padrão (NOG-18), o máximo real é ~7.871 tokens de framework (@dev ativo).

---

## 6. O Que BMAD Faz Melhor

| Aspecto | BMAD | AIOX V5 |
|---|---|---|
| Token efficiency | ~20.000-25.000 tokens total (todos os agentes) | ~57.816 tokens (2-3x mais pesado) |
| Progressive disclosure | Contexto injetado apenas quando necessário | L0+L1 sempre ativos; agente ativo sempre injetado |
| Compilation pipeline | CLAUDE.md gerado sinteticamente por agente | Context injection em runtime via hook JS |
| TEA (Thinking Efficiently with Agents) | Estruturado e documentado | Ad-hoc, dependente do modelo interpretar as tasks |
| XML estruturado no output | Padrão consistente | Via `formatter.js`, mas mais verboso |
| Portabilidade | Funciona em qualquer ferramenta com system prompt | Específico para Claude Code hooks (`UserPromptSubmit`) |
| Tamanho total de agentes | ~20.000-25.000 tokens | ~57.816 tokens — impossível carregar todos simultaneamente |
| Manutenção de prompt | Arquivo Markdown único por agente compacto | 558 linhas por agente (@dev), com seções de zodíaco e arquétipo |

---

## 7. O Que AIOX V5 Faz Melhor

| Aspecto | AIOX V5 | BMAD |
|---|---|---|
| Hooks JS reais | Intercepta pipeline com código que executa no host | Apenas Markdown/prompts, sem código executável |
| Autonomia real (ADE) | `echo \| claude --print` + state machine de 8 fases | Não tem equivalente ao ADE |
| Recovery de crash | `BuildStateManager` com JSON + resume funcional | Não tem persistência de estado de build |
| Rate limiting | `RateLimitManager` com exponential backoff e jitter | Não tem |
| Multi-IDE | Agentes sincronizados em 6 IDEs diferentes | Formato único |
| Guardrails multi-camada | Hooks + Rules + Agents + Constitution + git hooks | Rules + Agents |
| Git hook de autorização | Bloqueia push por agente não autorizado via `$AIOX_ACTIVE_AGENT` | Não tem |
| Isolamento por worktree | Cada build em git worktree separado | Não tem |
| QA gate executável | `npm test` real no CI de cada subtask | Não tem equivalente programático |
| Semântica de merge | `SemanticMergeEngine` (não integrado, mas existe) | Não tem |

---

## 8. O Que GSD2 Faz Melhor

GSD2 é um orquestrador externo ao Claude Code — processo Python/Node que controla o LLM de fora, ao contrário do AIOX V5 que opera de dentro.

| Aspecto | GSD2 | AIOX V5 |
|---|---|---|
| Controle programático | Orquestrador externo — lógica de controle não depende do LLM obedecer | Dentro do Claude Code — controle é instrução de texto |
| Sessões frescas | Uma sessão nova por tarefa — contexto sempre limpo | Contexto acumula no prompt; bracket degrada com o tempo |
| Token overhead | Mínimo — sessão nova começa sem bagagem de contexto | ~7.871 tokens de framework em toda sessão @dev |
| Git automation real | `git commit`, `git push` executados por código externo | Instruído ao modelo via rules/agents — pode ser ignorado |
| Determinismo | Alta — decisões por código Python/Node externo | Baixa — depende do modelo interpretar e seguir instruções |
| Independência de modelo | Funciona com qualquer modelo/ferramenta | Específico para Claude Code (hooks `UserPromptSubmit`) |
| Verificação de resultado | Código externo verifica saídas com testes reais | Heurística de string ("error: failed" no stdout) |
| Paralelismo controlado | Múltiplos processos independentes com coordenação externa | `WaveExecutor` existe mas não está integrado ao pipeline padrão |

---

## 9. O Que AIOX Precisaria Para Alcançar Eficiência do BMAD

O gap principal é token efficiency e progressive disclosure:

1. **Compilation pipeline**: gerar um `CLAUDE.md` sintético por agente no momento da ativação (como BMAD faz), em vez de injetar todos os layers em todo prompt via hook runtime. Reduz de ~7.871 tokens para ~2.000-3.000 por agente.

2. **Progressive disclosure real**: ativar L3-L7 por demanda genuína (workflow ativo, task ativa, squad instalado), não apenas via `SYNAPSE_LEGACY_MODE`. A infraestrutura já existe — falta a integração com o state manager que popularia `session.active_workflow` e `session.active_task`.

3. **Token audit dos agentes**: `@dev` tem 558 linhas e ~6.121 tokens. Seções de arquétipo, zodíaco, histórico de memória e detalhamento excessivo de capabilities podem ser reduzidas para ~2.000 tokens sem perda funcional significativa.

4. **Estimativa de economia**: de ~57.816 tokens totais de agentes para ~20.000 tokens (economia de ~65%), atingindo paridade com BMAD.

---

## 10. O Que AIOX Precisaria Para Controle do GSD2

O gap principal é que toda lógica de controle existe dentro do processo que o LLM também controla:

1. **Orquestrador externo**: mover `BuildOrchestrator` e `AutonomousBuildLoop` para um processo Node.js/Python separado que invoca o Claude Code como CLI, em vez de ser invocado como task dentro do Claude Code. O código atual de `runClaudeCLI()` já usa `spawn('sh', ['-c', "echo '...' | claude --print"])` — a inversão de controle é possível.

2. **`pm.sh` como primeiro cidadão**: o arquivo `pm.sh` é mencionado no código de orquestração mas depende de terminal spawning ad-hoc. Torná-lo o ponto de entrada primário em vez de um detalhe de implementação.

3. **Sessões frescas por subtask**: em vez do contexto acumular (com bracket degradando), cada subtask deveria ser uma sessão Claude nova com contexto mínimo e específico. O `ContextInjector` já existe para montar esse contexto — falta usar sessões separadas.

4. **Git automation external**: `git commit`, `git push`, `git worktree` executados pelo orquestrador externo, não instruídos ao modelo. O git hook de devops existe para bloquear operações não autorizadas — mas o modelo ainda é quem executa a operação.

5. **Verificação semântica real**: substituir a heurística `output.includes('error:') && output.includes('failed')` por execução real de testes (`npm test`) após cada subtask, não apenas na fase QA final.

6. **Estimativa de gap**: implementar controle no nível do GSD2 representaria refatoração de ~30-40% do execution engine e ~80% da camada de orquestração. O `SemanticMergeEngine` e o `WaveExecutor` (os dois módulos mais sofisticados) já teriam uso real nessa arquitetura.

---

## 11. Mapa de Dependências: O Que Conecta ao Que

### Conexões que EXISTEM no código

```
BuildOrchestrator
  ├── AutonomousBuildLoop (via config.executor injection)
  │     └── BuildStateManager (CRUD de estado)
  │           └── atomic-write (filesystem)
  ├── WorktreeManager (feature-gated, try/catch import)
  ├── GotchasMemory (feature-gated, try/catch import)
  └── phaseQA() → execSync('npm test', 'npm run lint')

synapse-engine.cjs
  └── hook-runtime.js → SynapseEngine
        ├── L0 → domain-loader → constitution file
        ├── L1 → domain-loader → global + context files
        ├── L2 → domain-loader → agent-{id} file
        ├── memory-bridge → synapse-memory-provider → [pro/memory: opcional]
        ├── context-tracker (bracket, token budget)
        └── formatter → XML output

WaveExecutor
  └── RateLimitManager (executeWithRetry wrapping)

SubagentDispatcher
  └── AIProviderFactory → claude provider + gemini provider (com fallback chain)
```

### Conexões que NAO EXISTEM (código isolado)

```
SemanticMergeEngine  → nunca chamado por BuildOrchestrator ou AutonomousBuildLoop
ParallelExecutor     → criado, sem chamador no pipeline de builds
WaveExecutor         → parallelMode: false por padrão; taskExecutor não configurado
ParallelMonitor      → nenhum componente chama registerWave() ou registerTaskStart()
ResultAggregator     → nunca chamado após execução de waves
ContextInjector      → BuildOrchestrator usa próprio buildSubtaskPrompt() simples
SubagentDispatcher   → useSubagentDispatch: false por padrão
L3-L7 layers         → DEFAULT_ACTIVE_LAYERS = [0, 1, 2] (NOG-18)
```

---

## 12. Conclusão: Posicionamento do AIOX V5

O AIOX V5 **é** um framework de orquestração de agentes para Claude Code com infraestrutura de DevOps real. O Synapse Engine é código JavaScript funcional que injeta contexto XML em cada prompt. O ADE é um executor de subprocess que pode rodar uma story de ponta a ponta se a `implementation.yaml` estiver bem feita. O `BuildStateManager` com recovery de crash, o `RateLimitManager` com backoff correto, o git hook de autorização por agente, a escrita atômica no filesystem — esses são componentes de engenharia real.

O AIOX V5 **promete** mas não entrega: planejamento autônomo real (`generatePlan()` é stub), autocrítica de qualidade (`performSelfCritique()` retorna arrays vazios), execução paralela integrada (todos os executores paralelos existem mas não estão conectados ao pipeline), e code intelligence (o hook falha silenciosamente por bug de path desde o renomeamento AIOS → AIOX).

O AIOX V5 **poderia ser**: com `generatePlan()` implementado usando análise estática do código (o `SemanticAnalyzer` já existe para isso), com os layers L3-L7 ativados via estado de sessão real, com o `ContextInjector` integrado ao build pipeline, e com o orquestrador movido para fora do processo LLM, o sistema teria capacidade técnica para autonomia real. A base de código é suficientemente grande e suficientemente bem estruturada para suportar essas extensões. O gap entre o que existe e o que funciona end-to-end é de aproximadamente 40% — não de 80%, como frameworks com muito mais marketing do que código. Mas é um gap real que os 57.816 tokens de definição de agente, os 204 task files e os 14 workflows não conseguem preencher sozinhos.

---

*Relatório gerado por engenharia reversa em 2026-03-13. Todos os números são baseados em leitura integral dos arquivos-fonte. Claims sobre comportamento de runtime baseados em análise estática de código.*
