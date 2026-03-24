# FASE 2: Engenharia Reversa Completa — AIOX V5 (Synkra aiox-Core)

## CONTEXTO
Voce esta na pasta `BENCHMARKS/`. O AIOX V5 (aiox-Core) esta instalado em `z_instalacoes/aiox5/`. Sua tarefa e fazer engenharia reversa completa, com foco especial no **sistema autonomo (ADE)**, no **mecanismo de injecao de contexto (Synapse Engine)**, e no **sistema de orquestracao multi-agente**.

Se ja existem docs em `reports/aiox5/`, LEIA-OS PRIMEIRO como referencia — valide, corrija imprecisoes, e adicione o que falta. Use docs em `reports/bmad61/` como referencia de profundidade para comparacao.

## REGRAS
- Leia CADA arquivo inteiro. Sem achismo.
- Arquivos .js e .cjs sao CRITICOS — o mecanismo de autonomia esta no JavaScript.
- **ATENCAO CONTAGEM JS**: O core JS tem ~243 arquivos e ~69.958 linhas (SOMENTE em `.aiox-core/core/`). Reports anteriores que mencionam ~7.000 linhas estao INCORRETOS por fator 10x. Documente o numero real.
- Documente o que o CODIGO faz, nao o que o README diz.
- Todos os outputs vao em `reports/aiox5/`
- Use portugues BR.
- IMPORTANTE: para cada componente JS, classifique como CODIGO REAL FUNCIONAL vs STUB/ASPIRACIONAL vs FEATURE-GATED (existe mas nao ativa).
- **Nomenclatura correta**: o produto se chama AIOX V5 (nao AIOS). Use AIOX V5 em todos os documentos.

---

## PASSO 1: Inventario Completo

Leia e catalogue:

```
z_instalacoes/aiox5/.aiox-core/     → TODA a arvore
z_instalacoes/aiox5/.claude/         → hooks, rules, commands, CLAUDE.md, settings
z_instalacoes/aiox5/.synapse/        → cache de sessao (se existir)
z_instalacoes/aiox5/node_modules/    → NAO ler, apenas verificar se ha pacotes aiox
```

Gere: `reports/aiox5/aiox-00-inventario.md`
- Arvore completa com contagem de arquivos por diretorio
- Lista de TODOS os .md, .yaml, .js, .cjs, .json com tamanho
- **CONTAGEM REAL DE JS**: conte TODOS os arquivos .js em `.aiox-core/core/` (resultado esperado: ~243 arquivos, ~69.958 linhas). Separe por subdiretorio (synapse, execution, orchestration, etc.)
- **IMPORTANTE**: liste TUDO que esta em `.claude/` — hooks, rules, commands, settings.json, CLAUDE.md
- Indice de toda a documentacao gerada (links para outros docs)
- Compare com contagens de instalacoes anteriores (docs_old/) se existirem — note discrepancias

---

## PASSO 2: CRITICAL — Synapse Engine (Profundidade de Codigo)

Esta e a inovacao tecnica central do AIOX V5. Leia CADA arquivo na ordem:

### 2.1 — Hook Entry Point
Arquivo: `z_instalacoes/aiox5/.claude/hooks/synapse-engine.cjs`

Leia o arquivo INTEIRO. Documente:
- Qual hook type usa? (UserPromptSubmit)
- O que o script recebe como input? (stdin JSON)
- Pipeline: stdin -> hook-runtime -> engine.process -> stdout
- Safety timeout (quanto?)
- Error handling (o que acontece se falha?)

### 2.2 — Synapse Engine Core
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/synapse/engine.js`

Leia INTEIRO. Documente:
- Classe SynapseEngine — metodos e pipeline
- Pipeline timeout (quanto? por que tao apertado?)
- Como calcula context bracket?
- Como filtra layers ativos por bracket?
- Memory bridge integration
- Metricas (fire-and-forget)

### 2.3 — Context Tracker
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/synapse/context/context-tracker.js`

- Formula exata de calculo de bracket
- Tabela: bracket -> layers ativos -> token budget
- Por que FRESH so ativa 4 layers e MODERATE ativa todos 8?

### 2.4 — OS 8 LAYERS (Ler CADA um)
Diretorio: `z_instalacoes/aiox5/.aiox-core/core/synapse/layers/`

Para CADA arquivo l0-l7:
- `l0-constitution.js` — o que carrega? ALWAYS_ON?
- `l1-global.js` — o que carrega?
- `l2-agent.js` — como detecta agente ativo? De onde le regras?
- `l3-workflow.js` — como detecta workflow ativo?
- `l4-task.js` — o que injeta?
- `l5-squad.js` — como scana squads? Cache TTL? Merge rules?
- `l6-keyword.js` — como faz matching? Deduplicacao?
- `l7-star-command.js` — como detecta *commands? Regex?

Para cada: linhas, status (REAL/STUB), o que retorna

### 2.5 — Domain Loader e Manifest
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/synapse/domain/domain-loader.js`

- Como parseia manifest (KEY=VALUE)?
- Quais suffixes reconhece? (_STATE, _ALWAYS_ON, etc.)
- Como carrega domain files?

### 2.6 — Formatter
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/synapse/output/formatter.js`

- 11 tipos de secao — quais sao e em qual ordem?
- Token budget enforcement — como trunca? Prioridade?
- DEVMODE — o que mostra?

### 2.7 — Session Manager
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/synapse/session/session-manager.js`

- Schema v2.0 — que campos?
- Como persiste sessoes?
- Protecao contra path traversal?
- Cleanup de sessoes stale?

### 2.8 — Memory Bridge
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/synapse/memory/memory-bridge.js`

- Feature-gated (Pro)?
- O que retorna quando Pro nao esta disponivel?
- Mapeamento bracket -> memoria

### 2.9 — Precompact Hook
Arquivo: `z_instalacoes/aiox5/.claude/hooks/precompact-session-digest.cjs`

- O que faz antes de compactar contexto?

Gere: `reports/aiox5/aiox-01-context-injection.md` (DOCUMENTO PRINCIPAL)
E tambem: `reports/aiox5/aiox-07-synapse-engine-deep.md` (ANALISE DE CODIGO)

Conteudo do 01:
- Diagrama COMPLETO do pipeline: humano digita -> hook intercepta -> 8 layers -> formatter -> XML injetado
- Cada camada com tokens estimados
- Reconstrua o prompt completo que o modelo VE quando @dev esta ativo

Conteudo do 07:
- Para CADA arquivo .js lido: linhas, funcoes-chave, status real/stub, integracao
- Comparacao com BMAD: o que o Synapse faz que rules estaticas nao fazem?
- **Nota explicativa**: o produto foi renomeado de AIOS para AIOX V5. Documentar se ha referencias antigas ao nome AIOS no codigo.

---

## PASSO 3: CRITICAL — Autonomous Development Engine (ADE)

### 3.1 — Build Orchestrator
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/execution/build-orchestrator.js`

Leia INTEIRO. Documente:
- 8 fases: INIT, WORKTREE, PLAN, EXECUTE, QA, MERGE, CLEANUP, REPORT
- `executeSubtaskWithClaude()` — como monta prompt e spawna Claude CLI?
- `runClaudeCLI()` — comando exato que executa
- Plan generation — real ou simplista?
- QA phase — quais comandos roda?
- CLI flags disponiveis

### 3.2 — Autonomous Build Loop
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/execution/autonomous-build-loop.js`

- Classe AutonomousBuildLoop — como itera subtasks?
- Retry logic — max iteracoes, timeout
- `executeSubtask()` — ponto de injecao, quando e stub?
- `runVerification()` — real? O que executa?
- `performSelfCritique()` — real ou stub?
- Controles: pause, resume, stop

### 3.3 — Build State Manager
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/execution/build-state-manager.js`

- Schema do state JSON
- Checkpoints (como gera IDs unicos?)
- Resume de ultimo checkpoint
- Deteccao de builds abandonados (timeout?)
- Enum BuildStatus

### 3.4 — Context Injector
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/execution/context-injector.js`

- 6 secoes de contexto — quais?
- Token budget management
- File inference via regex

### 3.5 — Subagent Dispatcher
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/execution/subagent-dispatcher.js`

- Roteamento de agentes por tipo de task
- Roteamento de providers (Claude vs Gemini)
- Modos de execucao paralela (race, consensus, best-of, fallback)
- `executeClaude()` — comando exato

### 3.6 — Recovery System
Diretorio: `z_instalacoes/aiox5/.aiox-core/development/scripts/`

Para scripts de recovery:
- `rollback-handler.js` — como reverte?
- Outros scripts com logica de recovery

### 3.7 — Classificacao Real vs Aspiracional
Para CADA componente ADE listado:
- Existe CODIGO FUNCIONAL implementando isso?
- Ou e apenas uma instrucao no prompt do agente dizendo "faca X"?
- Se e codigo, funciona end-to-end ou tem stubs?
- Porcentagem estimada: REAL vs PROMPT ENGINEERING vs STUB

Gere: `reports/aiox5/aiox-02-autonomous-engine.md`
E tambem: `reports/aiox5/aiox-08-execution-engine-deep.md` (ANALISE DE CODIGO)

---

## PASSO 4: Orchestration System

### 4.1 — Index de Exports
Arquivo: `z_instalacoes/aiox5/.aiox-core/core/orchestration/index.js`

- Quantos componentes exporta?
- Categorize por area (core, V3.1, Epic 0, Projeto Bob)

### 4.2 — MasterOrchestrator
- Maquina de estados: quais estados? Quais transicoes?

### 4.3 — RecoveryHandler
- Estrategias de recovery — quais? Quando cada uma e usada?

### 4.4 — Projeto Bob
Para CADA componente do Projeto Bob:
- BobOrchestrator, TerminalSpawner, WorkflowExecutor, SessionState, LockManager
- O que faz? E codigo real?
- Como spawna agentes em terminais separados?

Gere: `reports/aiox5/aiox-09-orchestration-deep.md`

---

## PASSO 5: Constitution e Governance

Leia: `z_instalacoes/aiox5/.aiox-core/constitution.md`

Para CADA artigo:
- Texto completo
- Como e enforced? (via L0 layer? via rules? via prompt? via hooks?)
- E efetivo na pratica ou decorativo?
- Existe CODIGO que enforce ou apenas TEXTO que instrui?

Leia tambem: `.claude/rules/constitution.md`
- E copia ou versao diferente?

Gere: `reports/aiox5/aiox-03-constitution.md`

---

## PASSO 6: Analise de CADA Agente (Arquivo Individual por Agente)

Para CADA agente em `.aiox-core/development/agents/*/`:

Leia TODOS os arquivos do diretorio do agente:
- `[agent].md` — prompt principal (LEIA INTEIRO)
- `agent-context.md` — contexto adicional (deprecated?)
- `MEMORY.md` — memoria persistente

E tambem a authority rule correspondente:
- `.claude/rules/agent-[id]-authority.md`

Gere UM arquivo SEPARADO por agente: `reports/aiox5/agents/aiox-[name].md`

Template para CADA agente:
1. **Arquivo/Tamanho** — path, linhas, chars, tokens estimados
2. **Estrutura** — YAML block? Markdown sections? Misto?
3. **Persona** — nome, role, archetype, zodiac, identity, communication style, tone
4. **Guardrails** — restricoes no agente + authority rules externo + constitution
5. **Commands** — tabela com TODOS commands: cmd, descricao, modo (full/quick/key)
6. **Tasks referenciados** — lista completa de todos tasks, scripts, templates, checklists
7. **Dependencias** — devLoadAlwaysFiles, config, tools MCP
8. **ADE integration** — autoClaude block completo: execution, recovery, memory, specPipeline
9. **Token cost total** — agente + context + memory + authority rule
10. **Comparacao com BMAD** — se existe equivalente, compare: tokens, commands, guardrails, autonomia, persona

Agentes a documentar (12):
aiox-master, analyst, architect, data-engineer, dev, devops, pm, po, qa, sm, squad-creator, ux-design-expert

---

## PASSO 7: Tasks e Templates

Leia `z_instalacoes/aiox5/.aiox-core/development/tasks/`
- Quantos arquivos? Lista completa
- Categorize por tipo (development, review, testing, database, deployment, MCP, squad, etc.)
- Para pelo menos 5 tasks representativos, leia o conteudo e documente o formato
- Compare com workflows BMAD: ha equivalencia funcional?

Leia `z_instalacoes/aiox5/.aiox-core/development/templates/`
- Quais templates existem?
- service-template (Handlebars), squad-template, etc.

Leia team configs em `z_instalacoes/aiox5/.aiox-core/development/agent-teams/`
- team-all.yaml, team-fullstack.yaml, etc.

Gere: `reports/aiox5/aiox-05-tasks-templates.md`

---

## PASSO 8: Topologia Completa e Fluxos

Gere: `reports/aiox5/aiox-10-topologia-fluxos.md`

Conteudo:
- Diagrama de TOPOLOGIA: todas as 8 camadas do sistema (Hooks -> Synapse -> Rules -> Agents -> Execution -> Orchestration -> Tasks -> Constitution)
- Fluxo 1: Prompt simples (sem agente)
- Fluxo 2: Ativacao de agente (@dev)
- Fluxo 3: Build autonomo completo (*build story-id) — TODAS as fases
- Fluxo 4: Modo Bob (usuario nao-tecnico -> app completo)
- Fluxo 5: Recovery e stuck detection
- Fluxo 6: Context bracket progression (FRESH -> MODERATE -> DEPLETED -> CRITICAL)
- Mapa de delegacao entre agentes (quem delega para quem)
- Token cost total: overhead fixo + variavel por agente + pico
- **Comparacao com GSD2**: o que o AIOX faz dentro do Claude Code vs o que GSD2 faz de fora

---

## PASSO 9: Sintese — Como o AIOX V5 Alcanca Autonomia

Gere: `reports/aiox5/aiox-06-como-funciona-autonomia.md`

Conteudo:
- As 3 camadas: hooks (JS) → rules (MD) → prompt (agent MD)
- O que e ENGENHARIA REAL (codigo executavel) vs PROMPT ENGINEERING (instrucoes) vs ASPIRACIONAL (stubs)
- Quais componentes sao ESSENCIAIS para autonomia (nao removiveis sem perda funcional)
- Quais componentes sao COSMETICOS (removiveis sem perda)
- Token cost total do framework (overhead fixo + variavel por agente)
- **Clarificacao da contagem JS**: documente explicitamente os ~243 arquivos e ~69.958 linhas no core/. Explique o que cada subdiretorio faz (synapse, execution, orchestration, etc.) para justificar esse tamanho.
- O que o BMAD FAZ MELHOR (token efficiency, progressive disclosure, TEA, XML, compilation)
- O que o AIOX V5 FAZ MELHOR (autonomia real, hooks JS, guardrails multi-camada, recovery)
- O que o GSD2 FAZ MELHOR (controle programatico fora do LLM, sessoes frescas, git automation real)
- O que o AIOX precisaria para alcançar a mesma eficiência do BMAD
- O que o AIOX precisaria para alcançar o controle programatico do GSD2
