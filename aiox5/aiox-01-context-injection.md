# AIOX V5 — Sistema de Injeção de Contexto (Synapse Engine)

> Análise baseada em leitura integral de todos os arquivos JS do pipeline.
> Data: 2026-03-13

---

## Pipeline Completo

```
Usuário digita prompt
        │
        ▼
[Claude Code: evento UserPromptSubmit]
        │ JSON via stdin:
        │ { cwd, session_id, prompt, ... }
        │
        ▼
.claude/hooks/synapse-engine.cjs        ← ENTRY POINT (timeout 5s)
        │
        ├─ readStdin() → parse JSON
        ├─ resolveHookRuntime(input)     ← hook-runtime.js
        │     ├─ verifica existência de .synapse/
        │     ├─ loadSession(sessionId, sessionsDir) ← session-manager.js
        │     ├─ new SynapseEngine(synapsePath)      ← engine.js
        │     └─ cleanStaleSessions() [fire-and-forget, apenas prompt_count=0]
        │
        ├─ runtime.engine.process(prompt, session)
        │       │
        │       ▼
        │   [engine.js: process()]
        │       │
        │       ├─ 1. estimateContextPercent(promptCount) → % contexto restante
        │       │         Fórmula: 100 - (promptCount × 1500 × 1.2 / 200000 × 100)
        │       │
        │       ├─ 2. calculateBracket(contextPercent)   → FRESH/MODERATE/DEPLETED/CRITICAL
        │       │
        │       ├─ 3. activeLayers = DEFAULT_ACTIVE_LAYERS [0,1,2]  ← NOG-18 (modo padrão)
        │       │         [ou getActiveLayers(bracket) em LEGACY_MODE=true]
        │       │
        │       ├─ 4. buildLayerContext(params) → objeto {prompt, session, config, previousLayers}
        │       │
        │       ├─ 5. LOOP: para cada layer [L0..L7]
        │       │         ├─ verifica se layer está em activeLayers
        │       │         ├─ verifica timeout de pipeline (100ms)
        │       │         ├─ layer._safeProcess(context) → {rules[], metadata}
        │       │         └─ acumula em results[] e previousLayers[]
        │       │
        │       ├─ 6. MemoryBridge.getMemoryHints() [apenas DEPLETED/CRITICAL]
        │       │         → tenta carregar pro/memory/memory-loader (graceful degradation)
        │       │
        │       ├─ 7. _persistHookMetrics() → .synapse/metrics/hook-metrics.json [fire-and-forget]
        │       │
        │       └─ 8. formatSynapseRules(results, ...) → string XML
        │                   │
        │                   └─ retorna { xml, metrics, bracket }
        │
        ├─ updateSession(sessionId, sessionsDir, { context: { last_bracket } })
        │                                                   [fire-and-forget]
        │
        ├─ buildHookOutput(xml) → { hookSpecificOutput: { hookEventName, additionalContext } }
        │
        └─ process.stdout.write(JSON.stringify(output))
                │
                ▼
[Claude Code injeta additionalContext no prompt]
                │
                ▼
        Modelo vê:
        <synapse-rules>
          [CONTEXT BRACKET] ...
          [CONSTITUTION] ...
          [ACTIVE AGENT: @dev] ...   ← apenas se agente ativo na sessão
          [WORKFLOW: ...] ...        ← apenas se workflow ativo
          [TASK CONTEXT] ...         ← apenas se task ativa
          [SQUAD: ...] ...           ← apenas se squad instalada
          [KEYWORD MATCHES] ...      ← apenas se palavras-chave no prompt
          [MEMORY HINTS] ...         ← apenas em DEPLETED/CRITICAL
          [STAR-COMMANDS] ...        ← apenas se *comando detectado
          [DEVMODE STATUS] ...       ← apenas se DEVMODE=true no manifest
          [LOADED DOMAINS SUMMARY]
        </synapse-rules>
```

---

## Pipeline Step-by-Step

### Passo 1: Hook Intercepta (`synapse-engine.cjs`)

O hook `synapse-engine.cjs` (114 linhas) é registrado no evento `UserPromptSubmit` do Claude Code. Quando o usuário envia qualquer prompt:

1. **Lê stdin** como JSON com `readStdin()` — aguarda o fim do stream.
2. **Chama `resolveHookRuntime(input)`** — valida `cwd`, verifica se `.synapse/` existe. Se não existir, retorna `null` e o hook termina silenciosamente.
3. **Chama `runtime.engine.process()`** — executa o pipeline completo.
4. **Persiste o bracket na sessão** via `updateSession()` (fire-and-forget, nunca bloqueia).
5. **Escreve o output** em `process.stdout` no formato esperado pelo Claude Code 2.1.68+.

**Mecanismos de segurança:**
- Timeout de 5 segundos (`HOOK_TIMEOUT_MS = 5000`) via `setTimeout().unref()`.
- Todo `catch()` resulta em saída silenciosa com código 0 — nunca exibe erro ao usuário.
- `safeExit()` é no-op dentro de Jest workers (evita crash de testes).

---

### Passo 2: Context Bracket Detection (`context-tracker.js`)

O arquivo `context-tracker.js` (198 linhas) é um módulo de aritmética pura — zero I/O, zero dependências externas.

**Fórmula de estimativa de tokens usados:**
```
usedTokens = promptCount × 1500 × 1.2
```
- `1500` = média de tokens por prompt (`avgTokensPerPrompt`)
- `1.2` = multiplicador de segurança XML (`XML_SAFETY_MULTIPLIER`), corrige subestimativa de 15-25% em XML
- `maxContext = 200000` tokens (janela do Claude)

**Fórmula de contexto restante:**
```
contextPercent = 100 - (usedTokens / 200000 × 100)
```
Resultado limitado ao intervalo [0, 100].

**Tabela de Brackets:**

| Bracket | Contexto Restante | Token Budget | Layers Ativos (LEGACY_MODE) | Memory Hints | Handoff Warning |
|---|---|---|---|---|---|
| FRESH | >= 60% | 800 tokens | L0, L1, L2, L7 | Nao | Nao |
| MODERATE | 40-60% | 1500 tokens | L0-L7 (todos) | Nao | Nao |
| DEPLETED | 25-40% | 2000 tokens | L0-L7 (todos) | Sim | Nao |
| CRITICAL | < 25% | 2500 tokens | L0-L7 (todos) | Sim | Sim |

**Nota importante sobre NOG-18:**
Em produção (modo padrao), o engine ignora os brackets para selecao de layers e sempre usa apenas `DEFAULT_ACTIVE_LAYERS = [0, 1, 2]` (L0, L1, L2). O bracket ainda e calculado para fins de token budget e memory hints, mas L3-L7 requerem dados de sessao que raramente existem. Para reativar os 8 layers, defina `SYNAPSE_LEGACY_MODE=true`.

---

### Passo 3: Layer Execution

O engine executa as layers em sequencia. Cada layer extende `LayerProcessor` (classe abstrata, 82 linhas). O metodo publico e `_safeProcess(context)` que chama `process(context)` com monitoramento de tempo e captura de erros.

**Payload que cada layer recebe:**
```javascript
{
  prompt: string,           // texto do prompt do usuario
  session: {               // estado da sessao (schema v2.0)
    prompt_count: number,
    active_agent: { id, activated_at, activation_quality },
    active_workflow: { id, current_phase },
    active_squad: { name },
    active_task: { id, story, executor_type },
    context: { last_bracket, last_tokens_used }
  },
  config: {
    synapsePath: string,   // caminho absoluto para .synapse/
    manifest: object,      // manifest parseado
    devmode: boolean
  },
  previousLayers: []       // resultados das layers anteriores
}
```

**L0 — Constitution (`l0-constitution.js`, 80 linhas)**
- **Quando ativo:** Sempre (ALWAYS_ON, incluso em todos os brackets).
- **O que faz:** Localiza o dominio `CONSTITUTION` no manifest, determina o arquivo de dominio (padrao: `.synapse/constitution`), carrega as regras com `loadDomainFile()`.
- **O que injeta:** Todas as regras do arquivo constitution como lista de strings.
- **Status:** REAL e FUNCIONAL. Retorna `null` (graceful skip) se o arquivo nao existir ou estiver vazio.
- **Timeout:** 5ms.

**L1 — Global (`l1-global.js`, 102 linhas)**
- **Quando ativo:** Sempre (ALWAYS_ON).
- **O que faz:** Carrega dois arquivos de dominio: `.synapse/global` (regras universais) e `.synapse/context` (regras especificas do bracket). Combina os dois — global primeiro, context depois.
- **O que injeta:** Regras globais + regras de contexto combinadas. No output, estas regras aparecem dentro da secao `[CONTEXT BRACKET]`.
- **Status:** REAL e FUNCIONAL.
- **Timeout:** 10ms.

**L2 — Agent (`l2-agent.js`, 94 linhas)**
- **Quando ativo:** Sempre no pool, mas retorna `null` se `session.active_agent.id` estiver vazio.
- **O que faz:** Le `session.active_agent.id`, busca no manifest um dominio com `agentTrigger` correspondente, carrega o arquivo de dominio (ex: `agent-dev`). Verifica se alguma regra contém a string 'AUTH' (authority boundaries).
- **O que injeta:** Regras especificas do agente ativo (ex: regras de @dev, @qa, etc.).
- **Status:** REAL e FUNCIONAL. Em sessoes sem agente ativo, este layer sempre retorna `null`.
- **Timeout:** 15ms.

**L3 — Workflow (`l3-workflow.js`, 94 linhas)**
- **Quando ativo:** Apenas em LEGACY_MODE. Em modo padrao (NOG-18), nunca ativado.
- **O que faz:** Le `session.active_workflow.id`, busca dominio com `workflowTrigger`, carrega arquivo, inclui `current_phase` nos metadados.
- **O que injeta:** Regras do workflow ativo e fase atual.
- **Status:** REAL mas INATIVO por padrao (NOG-18 audit: produzia 0 regras pois sessao raramente tinha workflow ativo).
- **Timeout:** 15ms.

**L4 — Task (`l4-task.js`, 83 linhas)**
- **Quando ativo:** Apenas em LEGACY_MODE.
- **O que faz:** Le `session.active_task`, extrai `id`, `story`, `executor_type`. Nao carrega arquivo de dominio — formata diretamente como strings de texto.
- **O que injeta:** Strings como `Active Task: TASK-123`, `Story: 1.2`, `Executor: dev`.
- **Status:** REAL mas INATIVO por padrao (mesma razao do L3).
- **Timeout:** 20ms.

**L5 — Squad (`l5-squad.js`, 244 linhas)**
- **Quando ativo:** Apenas em LEGACY_MODE.
- **O que faz:** Escaneia o diretorio `squads/` (irma de `.synapse/`) em busca de subpastas com `.synapse/manifest`. Cache de 60 segundos em `.synapse/cache/squad-manifests.json`. Namespaces os dominios com prefixo `{SQUAD_NAME_UPPER}_`. Respeita merge mode (`extend`, `override`, `none`) via chave `{SQUAD}_EXTENDS`. Prioriza o squad ativo (`session.active_squad.name`).
- **O que injeta:** Regras de todos os squads instalados, com prioridade para o squad ativo.
- **Status:** REAL mas INATIVO por padrao. Bem implementado para uso futuro.
- **Timeout:** 20ms.

**L6 — Keyword (`l6-keyword.js`, 154 linhas)**
- **Quando ativo:** Apenas em LEGACY_MODE.
- **O que faz:** Itera todos os dominios do manifest que tenham atributo `recall` (lista de palavras-chave). Para cada dominio, verifica: (1) exclusoes globais e locais, (2) match de keyword no prompt (regex case-insensitive), (3) deduplicacao contra layers anteriores. Carrega o arquivo de dominio dos matches.
- **O que injeta:** Regras dos dominios cujas keywords apareceram no prompt.
- **Status:** REAL mas INATIVO por padrao. Implementa parity com sistema CARL anterior.
- **Timeout:** 15ms.

**L7 — Star-Command (`l7-star-command.js`, 169 linhas)**
- **Quando ativo:** Em FRESH (incluido como L7 no LAYER_CONFIGS), mas em modo padrao (NOG-18) nao e incluido em `DEFAULT_ACTIVE_LAYERS`.
- **O que faz:** Aplica regex `\*([a-z][\w-]*)/gi` no prompt para detectar `*comandos`. Carrega o arquivo `.synapse/commands`. Parseia blocos delimitados por `[*comando]` no arquivo. Extrai regras apenas dos blocos correspondentes aos comandos detectados.
- **O que injeta:** Regras especificas do(s) *comando(s) detectados.
- **Status:** REAL mas efetivamente INATIVO no modo padrao (NOG-18 nao inclui L7 em `DEFAULT_ACTIVE_LAYERS`). No modo LEGACY, seria ativo em FRESH bracket.
- **Timeout:** 5ms.

---

### Passo 4: Formatter (`formatter.js`, 562 linhas)

O formatter converte os resultados das layers em um bloco XML `<synapse-rules>`.

**Secoes e mapeamento de layers:**

| Secao XML | Layer | Sempre presente? |
|---|---|---|
| `[CONTEXT BRACKET]` | L1 (global) | Sim |
| `[CONSTITUTION]` | L0 | Se L0 produziu regras |
| `[ACTIVE AGENT: @X]` | L2 | Se agente ativo |
| `[ACTIVE WORKFLOW: X]` | L3 | Se workflow ativo |
| `[TASK CONTEXT]` | L4 | Se task ativa |
| `[SQUAD: X]` | L5 | Se squads instalados |
| `[KEYWORD MATCHES]` | L6 | Se keywords no prompt |
| `[MEMORY HINTS]` | MemoryBridge | Em DEPLETED/CRITICAL |
| `[STAR-COMMANDS]` | L7 | Se *comando detectado |
| `[DEVMODE STATUS]` | — | Se DEVMODE=true no manifest |
| `[LOADED DOMAINS SUMMARY]` | — | Sempre |

**Enforco de token budget:**
O formatter aplica truncamento removendo secoes da seguinte ordem (menor prioridade removida primeiro):
`SUMMARY → KEYWORD → MEMORY_HINTS → SQUAD → STAR_COMMANDS → DEVMODE → TASK → WORKFLOW`

As secoes `CONTEXT_BRACKET`, `CONSTITUTION` e `AGENT` sao protegidas — nunca removidas.

A estimativa de tokens usa a heuristica `Math.ceil(text.length / 4)`.

---

### Passo 5: Sessao (`session-manager.js`, 404 linhas)

O gerenciador de sessao persiste o estado em `.synapse/sessions/{uuid}.json` (schema v2.0).

**Estrutura do arquivo de sessao:**
```json
{
  "uuid": "session-uuid-from-claude-code",
  "schema_version": "2.0",
  "started": "ISO timestamp",
  "last_activity": "ISO timestamp",
  "cwd": "/caminho/do/projeto",
  "label": "nome-do-diretorio",
  "title": null,
  "prompt_count": 0,
  "active_agent": { "id": null, "activated_at": null, "activation_quality": null },
  "active_workflow": null,
  "active_squad": null,
  "active_task": null,
  "context": { "last_bracket": "FRESH", "last_tokens_used": 0, "last_context_percent": 100 },
  "overrides": {},
  "history": { "star_commands_used": [], "domains_loaded_last": [], "agents_activated": [] }
}
```

**Comportamento:**
- Escrita atomica via `atomic-write.js` (write-to-tmp + rename) — evita corrupcao em crash.
- Sessoes antigas (padrao: 7 dias, configuravel em `core-config.yaml` via `synapse.session.staleTTLHours`) sao removidas automaticamente no primeiro prompt de cada sessao.
- A sessao NAO e criada automaticamente pelo synapse-engine — o hook apenas chama `loadSession()` e usa `{ prompt_count: 0 }` como fallback se nao encontrar.
- `updateSession()` e chamado apos cada prompt para persistir `last_bracket`.

---

## Prompt Completo Que o Modelo Ve (Exemplo com @dev ativo)

Supondo: sessao com `active_agent.id = "dev"`, manifest com dominio `AGENT_DEV` configurado, bracket FRESH, `prompt_count = 3`.

```xml
<synapse-rules>

[CONTEXT BRACKET]
CONTEXT BRACKET: [FRESH] (97.3% remaining)
[FRESH] CONTEXT RULES:
  1. (regras do arquivo .synapse/global)
  2. (regras do arquivo .synapse/context)

[CONSTITUTION] (NON-NEGOTIABLE)
  Artigo I: CLI First — Use sempre aiox CLI antes de editar arquivos diretamente
  Artigo II: Agent Authority — Respeite os limites de autoridade de cada agente
  Artigo III: Story-Driven Development — Todo trabalho comeca com uma story
  Artigo IV: No Invention — Nao invente funcionalidades sem requisito explicito
  Artigo V: Quality First — Qualidade nao e negociavel
  Artigo VI: Absolute Imports — Use sempre imports absolutos

[ACTIVE AGENT: @dev]
  DOMAIN: agent-dev
  RULES:
    0. (regra 1 do arquivo .synapse/agent-dev)
    1. (regra 2 do arquivo .synapse/agent-dev)
    ...

[LOADED DOMAINS SUMMARY]
  LOADED DOMAINS:
    [CONSTITUTION] active layer (6 rules)
    [AGENT-DEV] active layer (N rules)

</synapse-rules>
```

---

## Comparacao com Regras Estaticas (BMAD/arquivos rules)

| Aspecto | Rules estaticas (.claude/rules/) | Synapse Engine |
|---|---|---|
| Carregamento | Claude Code carrega todos automaticamente | Hook injeta apenas o relevante para o contexto |
| Agente ativo | Nao sabe qual agente esta ativo | L2 injeta regras especificas do agente da sessao |
| Bracket de contexto | Nao considera uso do contexto | Adapta token budget e layers conforme contexto restante |
| Keywords no prompt | Nao | L6 detecta keywords e injeta dominios relevantes |
| *Comandos | Nao | L7 detecta *comando e injeta instrucoes especificas |
| Squads externos | Nao | L5 merge dominios de squads instalados |
| State persistence | Nao ha estado de sessao | Sessao JSON persistida entre prompts |
| Memory hints | Nao | MemoryBridge injeta contexto do MIS em brackets tardios |
| Token budget | Nao ha controle | Enforco automatico com truncamento por prioridade |
| Debug mode | Nao | DEVMODE adiciona metricas de pipeline no output |

A diferenca fundamental e que rules estaticas sao injetadas igualmente em todo prompt independente do contexto, enquanto o Synapse Engine e **context-aware**: sabe qual agente esta ativo, qual fase do workflow, quanto contexto resta, o que o usuario digitou, e adapta a injecao dinamicamente.

---

## Notas sobre Nomenclatura

**`.aios-core` vs `.aiox-core`:**
O hook `code-intel-pretool.cjs` referencia `.aios-core` (linha 64):
```javascript
path.join(__dirname, '..', '..', '.aios-core', 'core', 'code-intel', 'hook-runtime.js')
```
Este e um residuo de nomenclatura antiga (AIOS = nome anterior ao AIOX). Os demais hooks usam `.aiox-core`. Isto provavelmente causa falha silenciosa do hook `code-intel-pretool.cjs` em projetos com `.aiox-core`.

**NOG-18:** Audit interno que descobriu que L3-L7 produziam 0 regras porque dados de sessao (`active_workflow`, `active_task`, `active_squad`) raramente eram populados. Resultado: layers desabilitados por padrao. O codigo esta la, funcional, mas inativo.

**SYN-X / NOG-X:** Referencias a stories internas do proprio desenvolvimento do AIOX. SYN = stories do Synapse Engine, NOG = stories de otimizacao/nocoes gerais, MIS = Memory Intelligence System, INS = instalar/migrar.
