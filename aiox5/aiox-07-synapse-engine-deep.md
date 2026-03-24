# AIOX V5 — Synapse Engine: Analise de Codigo Profunda

> Analise baseada em leitura integral de cada arquivo JS do modulo Synapse.
> Data: 2026-03-13
> Base path: `z_instalacoes/aiox5/`

---

## Inventario de Arquivos

| Arquivo | Linhas | Status | Funcoes-chave |
|---|---|---|---|
| `.claude/hooks/synapse-engine.cjs` | 114 | REAL | `readStdin`, `main`, `run`, `safeExit` |
| `.claude/hooks/precompact-session-digest.cjs` | 107 | REAL | `readStdin`, `main`, `run` |
| `.claude/hooks/code-intel-pretool.cjs` | 108 | REAL (BUG) | `readStdin`, `main`, `run` |
| `core/synapse/runtime/hook-runtime.js` | 104 | REAL | `resolveHookRuntime`, `buildHookOutput`, `getStaleSessionTTL` |
| `core/synapse/engine.js` | 401 | REAL | `SynapseEngine.process`, `PipelineMetrics`, `loadLayerModule` |
| `core/synapse/context/context-tracker.js` | 198 | REAL | `calculateBracket`, `estimateContextPercent`, `getActiveLayers`, `getTokenBudget`, `needsMemoryHints`, `needsHandoffWarning` |
| `core/synapse/context/context-builder.js` | 34 | REAL | `buildLayerContext` |
| `core/synapse/layers/layer-processor.js` | 82 | REAL (ABC) | `_safeProcess`, `process` (abstrato) |
| `core/synapse/layers/l0-constitution.js` | 80 | REAL ATIVO | `process` |
| `core/synapse/layers/l1-global.js` | 102 | REAL ATIVO | `process`, `_findDomain` |
| `core/synapse/layers/l2-agent.js` | 94 | REAL ATIVO | `process` |
| `core/synapse/layers/l3-workflow.js` | 94 | REAL INATIVO* | `process` |
| `core/synapse/layers/l4-task.js` | 83 | REAL INATIVO* | `process` |
| `core/synapse/layers/l5-squad.js` | 244 | REAL INATIVO* | `process`, `_loadSquadDomains`, `_scanSquads`, `_readCache`, `_writeCache` |
| `core/synapse/layers/l6-keyword.js` | 154 | REAL INATIVO* | `process`, `_extractLoadedSources` |
| `core/synapse/layers/l7-star-command.js` | 169 | REAL INATIVO* | `process`, `_detectCommands`, `_parseCommandBlocks` |
| `core/synapse/domain/domain-loader.js` | 322 | REAL | `parseManifest`, `loadDomainFile`, `isExcluded`, `matchKeywords`, `extractDomainInfo`, `domainNameToFile`, `parseCommaSeparated` |
| `core/synapse/output/formatter.js` | 562 | REAL | `formatSynapseRules`, `enforceTokenBudget`, `formatContextBracket`, `formatConstitution`, `formatAgent`, `formatWorkflow`, `formatTask`, `formatSquad`, `formatKeyword`, `formatStarCommands`, `formatMemoryHints`, `formatDevmode`, `formatSummary` |
| `core/synapse/session/session-manager.js` | 404 | REAL | `createSession`, `loadSession`, `updateSession`, `deleteSession`, `cleanStaleSessions`, `generateTitle`, `ensureGitignore` |
| `core/synapse/memory/memory-bridge.js` | 220 | REAL (DEGRADADO) | `getMemoryHints`, `_getProvider`, `_executeWithTimeout`, `_enforceTokenBudget` |
| `core/synapse/memory/synapse-memory-provider.js` | 201 | REAL (DEGRADADO) | `getMemories`, `_getLoader`, `_transformToHints`, `clearCache` |
| `core/synapse/utils/tokens.js` | 25 | REAL | `estimateTokens` |
| `core/synapse/utils/paths.js` | 57 | REAL | `resolveSynapsePath`, `resolveDomainPath` |
| `core/synapse/utils/atomic-write.js` | 79 | REAL | `atomicWriteSync` |

*INATIVO = excluido de `DEFAULT_ACTIVE_LAYERS` por decisao NOG-18. Codigo presente e funcional, mas nao executado no modo padrao.

---

## Analise Detalhada por Arquivo

---

### `.claude/hooks/synapse-engine.cjs` — HOOK ENTRY POINT

**Linhas:** 114
**Status:** CODIGO REAL FUNCIONAL
**Evento Claude Code:** `UserPromptSubmit`

**O que faz:**
Entry point do sistema Synapse. Registrado como hook do Claude Code para o evento `UserPromptSubmit`. Todo prompt digitado pelo usuario passa por este arquivo antes de chegar ao modelo.

**Funcoes:**

`readStdin()` → `Promise<object>`
- Acumula chunks do stdin em string, parseia como JSON no evento `end`.
- Formato esperado: `{ cwd, session_id, prompt, ... }` (protocolo Claude Code).

`main()` → `async`
- Orquestra: readStdin → resolveHookRuntime → engine.process → updateSession → buildHookOutput → stdout.write.
- Se `resolveHookRuntime()` retornar `null` (sem `.synapse/`), para imediatamente sem output.
- A escrita no stdout usa padrao robusto: verifica `flushed`, fallback para evento `drain`, compativel com mocks do Jest.

`safeExit(code)`
- Chama `process.exit(code)` exceto quando `JEST_WORKER_ID` esta definido (previne crash de workers Jest).

`run()`
- Configura timeout de 5000ms com `timer.unref()` (nao impede o processo de sair normalmente).
- Chama `main()`, resolve sempre com `safeExit(0)` — nunca escreve em stderr (stderr gera "hook error" visivel na UI do Claude Code).

**Pipeline de dados:**
```
stdin JSON → resolveHookRuntime() → engine.process() → buildHookOutput() → stdout JSON
```

**Nota sobre QW-1:** Comentario no codigo indica que `updateSession()` foi adicionado como "wire QW-1" — integracao de persistencia do bracket apos cada prompt.

---

### `.claude/hooks/precompact-session-digest.cjs` — PRECOMPACT HOOK

**Linhas:** 107
**Status:** CODIGO REAL FUNCIONAL
**Evento Claude Code:** `PreCompact`

**O que faz:**
Intercepta o evento `PreCompact` (antes do Claude Code compactar o contexto automaticamente ou manualmente). Delega para um runner externo em `.aiox-core/hooks/unified/runners/precompact-runner.js`.

**Diferenca arquitetural do synapse-engine.cjs:**
- Usa `PROJECT_ROOT = path.resolve(__dirname, '..', '..')` para localizar o runner, em vez de depender de `input.cwd`. Mais robusto.
- Timeout de 9000ms (vs 5000ms do synapse-engine) — processamento mais pesado.
- Nao usa `safeExit()` — usa `process.exitCode = 0` para permitir que o loop de eventos drene naturalmente (stdout flush).
- O context passado para `onPreCompact` inclui: `sessionId`, `projectDir`, `transcriptPath`, `trigger` (auto|manual), `hookEventName`, `permissionMode`.

**Nota:** O arquivo `precompact-runner.js` existe em `.aiox-core/hooks/unified/runners/` (mostrado na lista de arquivos deletados do git status), mas nao foi lido nesta analise pois estava fora do escopo dos 22 arquivos definidos.

---

### `.claude/hooks/code-intel-pretool.cjs` — PRETOOLUSE HOOK

**Linhas:** 108
**Status:** REAL MAS COM BUG DE PATH
**Evento Claude Code:** `PreToolUse` com matcher `Write|Edit`

**O que faz:**
Intercepta operacoes `Write` e `Edit` para injetar contexto de code intelligence (entidades, referencias, dependencias do arquivo sendo modificado).

**Filtros:**
- Apenas age em ferramentas `Write` e `Edit` (`TARGET_TOOLS = new Set(['Write', 'Edit'])`).
- Requer `tool_input.file_path` presente.

**BUG IDENTIFICADO — linha 64:**
```javascript
path.join(__dirname, '..', '..', '.aios-core', 'core', 'code-intel', 'hook-runtime.js')
```
O path usa `.aios-core` (nomenclatura antiga) em vez de `.aiox-core` (nomenclatura atual). Este hook provavelmente falha silenciosamente em toda instalacao AIOX V5 porque o arquivo `hook-runtime.js` nao existe em `.aios-core/` — apenas em `.aiox-core/`. O `catch(() => safeExit(0))` engole o erro.

**Output format:**
Diferente do synapse-engine, nao inclui `hookEventName` no output (apenas `additionalContext`). Formatacao pre-2.1.68.

---

### `core/synapse/runtime/hook-runtime.js` — RUNTIME RESOLVER

**Linhas:** 104
**Status:** CODIGO REAL FUNCIONAL

**O que faz:**
Modulo auxiliar que o synapse-engine.cjs importa. Responsavel por resolver e validar as dependencias necessarias para executar o pipeline.

**Funcoes:**

`getStaleSessionTTL(cwd)` → `number`
- Le `core-config.yaml` com `js-yaml`.
- Extrai `config.synapse.session.staleTTLHours`.
- Fallback: `168` horas (7 dias) se arquivo nao existe ou nao tem a chave.

`resolveHookRuntime(input)` → `object | null`
- Extrai `cwd` e `sessionId` do input.
- Verifica existencia de `.synapse/` no `cwd`. Se nao existir, retorna `null` (silencioso).
- Carrega `session-manager.js` e `engine.js` via `require()` com path absoluto baseado em `cwd`.
- Chama `loadSession()` — usa `{ prompt_count: 0 }` como fallback.
- Instancia `new SynapseEngine(synapsePath)`.
- Se `session.prompt_count === 0`: executa `cleanStaleSessions()` fire-and-forget (AC3).
- Retorna `{ engine, session, sessionId, sessionsDir, cwd }`.
- Em caso de qualquer erro: retorna `null` (se `DEBUG=1`, loga em stderr).

`buildHookOutput(xml)` → `object`
- Formata output para Claude Code 2.1.68+:
```javascript
{
  hookSpecificOutput: {
    hookEventName: 'UserPromptSubmit',
    additionalContext: xml || ''
  }
}
```

---

### `core/synapse/engine.js` — ORCHESTRATOR

**Linhas:** 401
**Status:** CODIGO REAL FUNCIONAL (com feature flag NOG-18)

**O que faz:**
Orquestra o pipeline completo de 8 layers. Instancia as layers no construtor, executa sequencialmente em `process()`, coleta metricas, persiste metricas e formata o output.

**Constantes importantes:**
```javascript
const PIPELINE_TIMEOUT_MS = 100;     // timeout total do pipeline (ms)
const DEFAULT_ACTIVE_LAYERS = [0, 1, 2];  // NOG-18: apenas L0, L1, L2
const LEGACY_MODE = process.env.SYNAPSE_LEGACY_MODE === 'true';
```

**Classe `PipelineMetrics`:**
- `startLayer(name)`: registra `process.hrtime.bigint()` de inicio.
- `endLayer(name, rulesCount)`: calcula duracao em ms, registra status `ok` e numero de regras.
- `skipLayer(name, reason)`: registra status `skipped` com motivo.
- `errorLayer(name, error)`: registra status `error` com mensagem e duracao.
- `getSummary()`: retorna objeto com `total_ms`, contagens e `per_layer` detalhado.

**Classe `SynapseEngine`:**

`constructor(synapsePath, config)`
- Itera `LAYER_MODULES` (8 entradas).
- Para cada modulo, chama `loadLayerModule(path)` — captura `MODULE_NOT_FOUND` silenciosamente, propaga outros erros.
- Instancia cada layer disponivel.
- Cria `new MemoryBridge()`.

`process(prompt, session, processConfig)` → `Promise<{ xml, metrics, bracket }>`
1. Calcula `contextPercent` com `estimateContextPercent(promptCount)`.
2. Calcula `bracket` com `calculateBracket(contextPercent)`.
3. Em modo padrao: `activeLayers = [0, 1, 2]`, independente do bracket.
4. Em LEGACY_MODE: usa `getActiveLayers(bracket).layers`.
5. Para cada layer instanciado:
   - Se layer nao esta em `activeLayers`: `skipLayer()`.
   - Se pipeline excedeu 100ms: `skipLayer('Pipeline timeout')` para todos os restantes e para o loop.
   - Senao: `buildLayerContext()`, `layer._safeProcess(context)`, acumula em `results[]` e `previousLayers[]`.
6. Se `needsMemoryHints(bracket)` (DEPLETED ou CRITICAL): chama `memoryBridge.getMemoryHints()`.
7. `_persistHookMetrics(summary, bracket, config)` — fire-and-forget.
8. `formatSynapseRules(results, bracket, contextPercent, session, devmode, summary, tokenBudget, needsHandoffWarning(bracket))`.

`_persistHookMetrics(summary, bracket, config)`
- Cria `.synapse/metrics/` se nao existir.
- Escreve `hook-metrics.json` com duracao total, bracket, contagens de layers e por-layer.
- Se `config._hookBootTime` (bigint hrtime) foi passado, calcula `hookBootMs`.

---

### `core/synapse/context/context-tracker.js` — BRACKET CALCULATOR

**Linhas:** 198
**Status:** CODIGO REAL FUNCIONAL (modulo puro, zero I/O)

**O que faz:**
Calcula o bracket de contexto e fornece configuracoes de layers/tokens por bracket.

**Constantes criticas:**
```javascript
BRACKETS = {
  FRESH:    { min: 60, max: 100, tokenBudget: 800 },
  MODERATE: { min: 40, max: 60,  tokenBudget: 1500 },
  DEPLETED: { min: 25, max: 40,  tokenBudget: 2000 },
  CRITICAL: { min: 0,  max: 25,  tokenBudget: 2500 },
}

LAYER_CONFIGS = {
  FRESH:    { layers: [0, 1, 2, 7],             memoryHints: false, handoffWarning: false },
  MODERATE: { layers: [0, 1, 2, 3, 4, 5, 6, 7], memoryHints: false, handoffWarning: false },
  DEPLETED: { layers: [0, 1, 2, 3, 4, 5, 6, 7], memoryHints: true,  handoffWarning: false },
  CRITICAL: { layers: [0, 1, 2, 3, 4, 5, 6, 7], memoryHints: true,  handoffWarning: true  },
}

DEFAULTS = { avgTokensPerPrompt: 1500, maxContext: 200000 }
XML_SAFETY_MULTIPLIER = 1.2
```

**Calculo de contexto restante:**
```
usedTokens = promptCount × 1500 × 1.2
contextPercent = clamp(100 - (usedTokens / 200000 × 100), 0, 100)
```

Exemplos:
- 0 prompts → 100% (FRESH)
- 37 prompts → ~66.7% (FRESH, limite ~44 prompts para virar MODERATE)
- 44 prompts → ~60% (limite FRESH/MODERATE)
- 56 prompts → ~40% (limite MODERATE/DEPLETED)
- 69 prompts → ~25% (limite DEPLETED/CRITICAL)

**Funcoes exportadas:**
- `calculateBracket(contextPercent)` → string bracket
- `estimateContextPercent(promptCount, options)` → number
- `getTokenBudget(bracket)` → number | null
- `getActiveLayers(bracket)` → `{ layers, memoryHints, handoffWarning } | null`
- `needsHandoffWarning(bracket)` → boolean (true apenas em CRITICAL)
- `needsMemoryHints(bracket)` → boolean (true em DEPLETED e CRITICAL)

---

### `core/synapse/context/context-builder.js` — PAYLOAD FACTORY

**Linhas:** 34
**Status:** CODIGO REAL, FUNCAO SIMPLES

**O que faz:**
Funcao pura que cria o objeto de contexto passado para cada layer. Centraliza a forma do payload para evitar drift.

```javascript
buildLayerContext(params) → {
  prompt: string,
  session: object,
  config: { ...config, synapsePath, manifest },
  previousLayers: array
}
```

---

### `core/synapse/layers/layer-processor.js` — CLASSE BASE ABSTRATA

**Linhas:** 82
**Status:** CODIGO REAL (classe abstrata, nao instanciada diretamente)

**O que faz:**
Define o contrato para todos os 8 layers. Fornece o wrapper `_safeProcess()` com monitoramento de tempo e captura de erros.

**Construtor:** `{ name, layer, timeout = 15 }`
- Lanca erro se instanciado diretamente (`new.target === LayerProcessor`).

`process(context)` — ABSTRATO
- Lanca `Error` se nao sobrescrito. Subclasses devem retornar `{ rules: string[], metadata: object } | null`.

`_safeProcess(context)` → `{ rules, metadata } | null`
- Chama `this.process(context)`.
- Monitora tempo com `Date.now()`.
- Se tempo > `this.timeout`: loga warning (mas NAO cancela — o resultado e retornado mesmo assim!).
- Se excecao: loga warning, retorna `null`.

**Nota:** O timeout em `_safeProcess` e **apenas informativo** — nao interrompe a execucao. O timeout real que para o pipeline e o `PIPELINE_TIMEOUT_MS = 100ms` no engine.

---

### `core/synapse/layers/l0-constitution.js` — L0 CONSTITUTION

**Linhas:** 80
**Status:** CODIGO REAL ATIVO
**Timeout:** 5ms

**O que faz:**
Carrega regras constitucionais do arquivo `.synapse/constitution` (ou arquivo definido no manifest).

**Logica de `process(context)`:**
1. Busca dominio `CONSTITUTION` no `manifest.domains` (case-insensitive).
2. Determina path: `domain.file` relativo a `synapsePath`, ou default `synapsePath/constitution`.
3. Chama `loadDomainFile(domainFile)` → array de strings.
4. Se vazio, retorna `null`.
5. Verifica `domain.nonNegotiable === true`.
6. Retorna `{ rules, metadata: { layer: 0, source: 'constitution', nonNegotiable } }`.

**Output exemplo:**
```javascript
{
  rules: [
    "Artigo I: CLI First...",
    "Artigo II: Agent Authority...",
    // ...
  ],
  metadata: { layer: 0, source: 'constitution', nonNegotiable: true }
}
```

---

### `core/synapse/layers/l1-global.js` — L1 GLOBAL

**Linhas:** 102
**Status:** CODIGO REAL ATIVO
**Timeout:** 10ms

**O que faz:**
Carrega e combina dois arquivos de dominio: `global` (regras universais) e `context` (regras especificas de contexto).

**Logica de `process(context)`:**
1. Busca dominio `GLOBAL` no manifest → determina path do arquivo global.
2. Busca dominio `CONTEXT` no manifest → determina path do arquivo context.
3. Defaults: `synapsePath/global` e `synapsePath/context`.
4. Carrega ambos com `loadDomainFile()`.
5. Combina: `[...globalRules, ...contextRules]`.
6. Se ambos vazios, retorna `null`.
7. Retorna `{ rules, metadata: { layer: 1, sources: ['global', 'context'] } }`.

**Importante:** No formatter, as regras do L1 sao tratadas de forma especial — aparecem como regras contextuais dentro da secao `[CONTEXT BRACKET]`, nao como secao propria.

**`_findDomain(manifest, name)`:** lookup case-insensitive no `manifest.domains`.

---

### `core/synapse/layers/l2-agent.js` — L2 AGENT

**Linhas:** 94
**Status:** CODIGO REAL ATIVO (mas produz null quando nao ha agente ativo)
**Timeout:** 15ms

**O que faz:**
Injeta regras especificas do agente ativo na sessao.

**Logica de `process(context)`:**
1. Le `session.active_agent?.id`. Se ausente, retorna `null`.
2. Busca dominio no manifest com `agentTrigger === agentId`.
3. Se nao encontrar dominio, retorna `null`.
4. Carrega arquivo: `domain.file` ou default `agent-{agentId}`.
5. Se vazio, retorna `null`.
6. Verifica se alguma regra contem 'AUTH' (authority boundaries).
7. Retorna `{ rules, metadata: { layer: 2, source: 'agent-{agentId}', agentId, hasAuthority } }`.

**Observacao:** Em sessoes onde `active_agent.id` e `null` (sem agente ativo), este layer sempre retorna `null`. Considerando que o engine nao persiste automaticamente o agente ativo na sessao via hooks, na pratica este layer provavelmente tambem produz 0 regras na maioria dos prompts.

---

### `core/synapse/layers/l3-workflow.js` — L3 WORKFLOW

**Linhas:** 94
**Status:** REAL INATIVO (excluido por NOG-18)
**Timeout:** 15ms

**O que faz:**
Injeta regras do workflow ativo. Implementacao identica ao L2 mas para `session.active_workflow.id` e `workflowTrigger`.

Inclui `current_phase` nos metadados para contexto da fase atual do workflow.

---

### `core/synapse/layers/l4-task.js` — L4 TASK

**Linhas:** 83
**Status:** REAL INATIVO (excluido por NOG-18)
**Timeout:** 20ms

**O que faz:**
Injeta contexto da task ativa. Diferente dos outros layers, NAO carrega arquivo de dominio — formata diretamente `session.active_task` como strings.

**Output exemplo (quando ativo):**
```javascript
rules: [
  "Active Task: TASK-1.2.3",
  "Story: 1.2",
  "Executor: dev"
]
```

---

### `core/synapse/layers/l5-squad.js` — L5 SQUAD

**Linhas:** 244
**Status:** REAL INATIVO (excluido por NOG-18)
**Timeout:** 20ms

**O que faz:**
Sistema mais complexo do grupo de layers. Descobre squads instalados e merge seus dominios.

**Mecanismo de cache:**
- TTL: 60 segundos.
- Arquivo: `.synapse/cache/squad-manifests.json`.
- Formato: `{ timestamp: Date.now(), manifests: { squadName: parsedManifest } }`.

**Logica de merge:**
- Chave `{SQUAD_NAME_UPPER}_EXTENDS` no manifest do squad define merge mode: `extend` (padrao), `override`, `none`.
- Namespace de dominios: `{SQUAD_UPPER}_{DOMAIN_KEY}`.
- Active squad (session.active_squad.name) e processado primeiro.

**Metodos privados:**
- `_scanSquads(squadsDir)`: le subdiretorios de `squads/`, busca `.synapse/manifest` em cada um, parseia com `parseManifest()`.
- `_loadSquadDomains(...)`: carrega dominios de um squad especifico, respeita merge mode.
- `_readCache(cachePath)`: le cache, verifica TTL.
- `_writeCache(cachePath, cacheDir, manifests)`: persiste cache.

---

### `core/synapse/layers/l6-keyword.js` — L6 KEYWORD

**Linhas:** 154
**Status:** REAL INATIVO (excluido por NOG-18)
**Timeout:** 15ms

**O que faz:**
Correspondencia semantica por palavras-chave. Itera dominios do manifest com atributo `recall`, verifica exclusoes e keywords contra o prompt, carrega dominios que fazem match.

**Deduplicacao:**
`_extractLoadedSources(previousLayers)`: constroi Set de dominios ja carregados por layers anteriores, tanto pelo `metadata.source` quanto pelos `domainsLoaded` do L5 Squad.

**Matching:**
```javascript
matchKeywords(prompt, recallKeywords)
// Para cada keyword: cria regex escapada, testa contra prompt.toLowerCase()
```

Parity com sistema CARL (Context-Aware Rules Loading — nomenclatura anterior).

---

### `core/synapse/layers/l7-star-command.js` — L7 STAR-COMMAND

**Linhas:** 169
**Status:** REAL INATIVO* (NOG-18 nao inclui L7 em DEFAULT_ACTIVE_LAYERS)
**Timeout:** 5ms

*Nota: LAYER_CONFIGS coloca L7 em FRESH bracket, mas o engine em modo padrao usa DEFAULT_ACTIVE_LAYERS=[0,1,2] ignorando LAYER_CONFIGS.

**O que faz:**
Detecta padroes `*comando` no prompt e injeta instrucoes especificas do comando.

**Regex:** `\*([a-z][\w-]*)/gi`
- Detecta: `*help`, `*create-story`, `*qa-gate`, `*deploy-feature`, etc.
- Case-insensitive, aceita hifens.

**Formato do arquivo `.synapse/commands`:**
```
[*help]
  0. Mostre todos os comandos disponiveis
  1. Liste agentes, workflows e tasks

[*create-story]
  0. Crie uma nova story no formato padrao
  1. Solicite titulo, descricao e criterios de aceite
```

**`_parseCommandBlocks(rules)`:** Itera regras buscando headers `[*comando]`, agrupa linhas subsequentes por comando. Suporta multiplos comandos em um unico prompt.

---

### `core/synapse/domain/domain-loader.js` — DOMAIN LOADER

**Linhas:** 322
**Status:** CODIGO REAL FUNCIONAL (fundacao de todos os layers)

**O que faz:**
Parser do manifest (formato KEY=VALUE) e loader de arquivos de dominio. Base de todos os 8 layers.

**`parseManifest(manifestPath)`:**
- Le arquivo linha por linha.
- Ignora linhas vazias e comentarios (#).
- Separa na primeira `=`.
- Chaves globais: `DEVMODE`, `GLOBAL_EXCLUDE`.
- Chaves de dominio: detecta sufixo conhecido via `extractDomainInfo()`.
- Sufixos suportados (ordem importa — mais longos primeiro):
  - `_WORKFLOW_TRIGGER`, `_AGENT_TRIGGER`, `_NON_NEGOTIABLE`, `_ALWAYS_ON`
  - `_EXCLUDE`, `_RECALL`, `_STATE`
- Para cada dominio, cria entrada com `file: domainNameToFile(domainName)`.

**`loadDomainFile(domainPath)`:**
- Auto-detecta formato do arquivo:
  - **KEY=VALUE**: procura linha com padrao `^[A-Z][A-Z0-9_]*=` → extrai valor apos `=`.
  - **Plain text**: cada linha nao-vazia e uma regra.
- Retorna `[]` se arquivo nao existir (graceful degradation).

**`isExcluded(prompt, globalExcludes, domainExcludes)`:**
- Combina excludes globais e locais.
- Testa cada keyword como regex contra `prompt.toLowerCase()`.

**`matchKeywords(prompt, recallKeywords)`:**
- Mesma logica de regex para keywords de recall.

**`extractDomainInfo(key)`:**
- Tenta cada suffix de `KNOWN_SUFFIXES` (mais longo primeiro).
- Retorna `{ domainName, suffix }` ou `{ null, null }`.

**`domainNameToFile(domainName)`:**
- `AGENT_DEV` → `agent-dev`
- `WORKFLOW_STORY_DEV` → `workflow-story-dev`

---

### `core/synapse/output/formatter.js` — OUTPUT FORMATTER

**Linhas:** 562
**Status:** CODIGO REAL FUNCIONAL

**O que faz:**
Converte resultados de layers em XML `<synapse-rules>`. Funcao principal: `formatSynapseRules()`.

**Mapeamento layer → secao XML:**
```javascript
LAYER_TO_SECTION = {
  constitution: 'CONSTITUTION',
  global: 'CONTEXT_BRACKET',
  agent: 'AGENT',
  workflow: 'WORKFLOW',
  task: 'TASK',
  squad: 'SQUAD',
  keyword: 'KEYWORD',
  memory: 'MEMORY_HINTS',
  'star-command': 'STAR_COMMANDS',
}
```

**Categoriza resultados** por secao. Para resultados sem `metadata.source`, usa `metadata.layer` como fallback (0→CONSTITUTION, 1→CONTEXT_BRACKET, etc.).

**Secoes especiais:**
- `CONTEXT_BRACKET`: sempre primeiro, inclui regras do L1 global como sub-items.
- `DEVMODE STATUS`: apenas se `devmode === true`. Exibe bracket, layers carregados/pulados, metricas de pipeline, dominios carregados.
- `SUMMARY`: sempre ultimo.
- `HANDOFF WARNING`: incluido se bracket for CRITICAL.

**`enforceTokenBudget(sections, sectionIds, tokenBudget)`:**
- Ordem de remocao: `SUMMARY → KEYWORD → MEMORY_HINTS → SQUAD → STAR_COMMANDS → DEVMODE → TASK → WORKFLOW`.
- Protegidos (nunca removidos): `CONTEXT_BRACKET`, `CONSTITUTION`, `AGENT`.
- Recalcula tokens apos cada remocao.

**Estimativa de tokens:** `Math.ceil(text.length / 4)` (heuristica).

**Output final:**
```xml
<synapse-rules>

[secao 1]

[secao 2]

...

</synapse-rules>
```

---

### `core/synapse/session/session-manager.js` — SESSION MANAGER

**Linhas:** 404
**Status:** CODIGO REAL FUNCIONAL

**O que faz:**
CRUD completo para sessoes de contexto. Armazena estado entre prompts.

**Schema v2.0** (constante `SCHEMA_VERSION = '2.0'`):
- `uuid`: ID da sessao do Claude Code.
- `schema_version`: "2.0" — sessoes com schema diferente sao rejeitadas.
- `active_agent`: `{ id, activated_at, activation_quality }`.
- `active_workflow`, `active_squad`, `active_task`: null por padrao.
- `context`: `{ last_bracket, last_tokens_used, last_context_percent }`.
- `history`: arrays de star_commands_used, domains_loaded_last, agents_activated.

**Seguranca:**
`resolveSessionFile(sessionId, sessionsDir)`:
- Bloqueia `..`, `/`, `\` no sessionId (anti path traversal).
- Verifica que o path resolvido esta dentro do `sessionsDir` (anti symlink attack).

**Escrita atomica:** `atomicWriteSync` em todos os writes.

**`cleanStaleSessions(sessionsDir, maxAgeHours)`:**
- Le `last_activity` de cada arquivo.
- Remove arquivos com idade > `maxAgeHours * 3600 * 1000` ms.
- Pula arquivos corrompidos silenciosamente.
- Retorna contagem de removidos.

**`generateTitle(prompt)`:**
- Ignora `*comandos` e prompts de uma palavra.
- Trunca em 50 chars respeitando limites de palavra.

**Gitignore automatico:** `ensureGitignore()` cria `.synapse/.gitignore` com `sessions/` e `cache/` se nao existir.

---

### `core/synapse/memory/memory-bridge.js` — MEMORY BRIDGE

**Linhas:** 220
**Status:** REAL COM GRACEFUL DEGRADATION (depende de modulo `pro/`)

**O que faz:**
Conecta o SynapseEngine ao Memory Intelligence System (MIS). Desenhado para ser consumidor-only — nunca modifica stores de memoria.

**Feature gate removido:** Comentario indica que em `Story INS-4.11` o feature gate foi removido. Mas na pratica ainda degrada gracefully se `pro/memory/memory-loader` nao existir.

**Mapeamento bracket → camada MIS:**
```javascript
BRACKET_LAYER_MAP = {
  FRESH:    { layer: 0, maxTokens: 0 },     // sem memoria
  MODERATE: { layer: 1, maxTokens: 50 },    // metadata (~50 tokens)
  DEPLETED: { layer: 2, maxTokens: 200 },   // chunks (~200 tokens)
  CRITICAL: { layer: 3, maxTokens: 1000 },  // conteudo completo
}
```

**`getMemoryHints(agentId, bracket, tokenBudget)`:**
1. Verifica bracket — FRESH retorna `[]` imediatamente.
2. Calcula `effectiveBudget = min(bracketConfig.maxTokens, tokenBudget)`.
3. Carrega provider via `_getProvider()` (lazy, graceful null se MIS nao instalado).
4. Executa com timeout de 15ms via `_executeWithTimeout()`.
5. Aplica `_enforceTokenBudget()` nos resultados.

**`_executeWithTimeout(fn, timeoutMs)`:**
- `Promise.race` manual: timeout via `setTimeout`, resolve normal via `.then()`.
- Em timeout, loga warning e resolve com `[]`.

**`_enforceTokenBudget(hints, budget)`:**
- Itera hints, acumula tokens (`hint.tokens || estimateTokens(hint.content)`).
- Para quando budget e excedido.

---

### `core/synapse/memory/synapse-memory-provider.js` — MEMORY PROVIDER

**Linhas:** 201
**Status:** REAL COM GRACEFUL DEGRADATION

**O que faz:**
Implementacao do provider consumido pelo MemoryBridge. Faz queries ao MemoryLoader (modulo MIS/pro).

**Preferencias de setor por agente:**
```javascript
AGENT_SECTOR_PREFERENCES = {
  dev:               ['procedural', 'semantic'],
  qa:                ['reflective', 'episodic'],
  architect:         ['semantic', 'reflective'],
  pm:                ['episodic', 'semantic'],
  po:                ['episodic', 'semantic'],
  sm:                ['procedural', 'episodic'],
  devops:            ['procedural', 'episodic'],
  analyst:           ['semantic', 'reflective'],
  'data-engineer':   ['procedural', 'semantic'],
  'ux-design-expert': ['reflective', 'procedural'],
}
```

**Configuracao por bracket:**
```javascript
BRACKET_CONFIG = {
  MODERATE: { layer: 1, limit: 3,  minRelevance: 0.7 },
  DEPLETED: { layer: 2, limit: 5,  minRelevance: 0.5 },
  CRITICAL: { layer: 3, limit: 10, minRelevance: 0.3 },
}
```

**Cache de sessao:** `Map` com chave `${agentId}-${bracket}`. Evita queries repetidas ao MIS na mesma sessao.

**`_getLoader()`:** Lazy-load de `pro/memory/memory-loader.js`. Se nao disponivel, retorna `null` silenciosamente.

**`_transformToHints(memories, tokenBudget)`:** Converte formato MIS para formato de hints do SYNAPSE. Extrai `content || summary || title`, calcula tokens, respeita budget.

---

### `core/synapse/utils/tokens.js` — TOKEN ESTIMATOR

**Linhas:** 25
**Status:** CODIGO REAL FUNCIONAL

**`estimateTokens(text)`:**
```javascript
Math.ceil((text || '').length / 4)
```
Heuristica simples: 4 caracteres por token em media. Comentario em `context-tracker.js` nota que XML subestima por 15-25%, compensado pelo `XML_SAFETY_MULTIPLIER = 1.2`.

---

### `core/synapse/utils/paths.js` — PATH UTILITIES

**Linhas:** 57
**Status:** CODIGO REAL FUNCIONAL

**`resolveSynapsePath(cwd)`:**
- Retorna `{ exists: boolean, synapsePath, manifestPath }`.
- Usa `fs.statSync()` para verificar se e diretorio.

**`resolveDomainPath(synapsePath, fileName)`:**
- Simples `path.join(synapsePath, fileName)`.

---

### `core/synapse/utils/atomic-write.js` — ATOMIC WRITER

**Linhas:** 79
**Status:** CODIGO REAL FUNCIONAL

**`atomicWriteSync(filePath, data, encoding)`:**
Pattern: write-to-tmp + rename.
1. Gera `{filePath}.tmp.{pid}` como nome temporario.
2. Cria diretorio pai se necessario.
3. Escreve dados no arquivo `.tmp.{pid}`.
4. Em Windows: `unlink` o arquivo destino antes do rename (Windows nao sobrescreve em rename).
5. `fs.renameSync(tmpPath, filePath)` — atomico em POSIX, near-atomico em Windows.
6. Em falha: remove arquivo `.tmp`, reloga erro, relanca excecao.

Previne corrupcao em crash entre write e rename — o arquivo original permanece intacto.

---

## Fluxo de Dados Interno

```
stdin JSON (Claude Code)
        │
        ▼
hook-runtime.js: resolveHookRuntime()
        │
        ├── session-manager.js: loadSession()
        │         └── utils/atomic-write.js (leitura)
        │
        └── engine.js: new SynapseEngine()
                │
                ├── domain/domain-loader.js: parseManifest()
                │         └── Le .synapse/manifest (KEY=VALUE)
                │
                └── engine.js: process()
                        │
                        ├── context/context-tracker.js
                        │         estimateContextPercent()
                        │         calculateBracket()
                        │         getTokenBudget()
                        │
                        ├── context/context-builder.js: buildLayerContext()
                        │         → { prompt, session, config, previousLayers }
                        │
                        ├── L0: l0-constitution.js
                        │         domain-loader.js: loadDomainFile(.synapse/constitution)
                        │         → { rules, metadata }
                        │
                        ├── L1: l1-global.js
                        │         domain-loader.js: loadDomainFile(.synapse/global)
                        │         domain-loader.js: loadDomainFile(.synapse/context)
                        │         → { rules, metadata }
                        │
                        ├── L2: l2-agent.js
                        │         domain-loader.js: loadDomainFile(.synapse/agent-{id})
                        │         → { rules, metadata } | null
                        │
                        ├── [L3-L7: apenas LEGACY_MODE ou futura ativacao]
                        │
                        ├── memory/memory-bridge.js: getMemoryHints()
                        │         memory/synapse-memory-provider.js: getMemories()
                        │               └── pro/memory/memory-loader.js (se disponivel)
                        │
                        ├── output/formatter.js: formatSynapseRules()
                        │         utils/tokens.js: estimateTokens() (budget enforcement)
                        │         → string XML
                        │
                        └── _persistHookMetrics()
                                  → .synapse/metrics/hook-metrics.json

engine.process() retorna { xml, metrics, bracket }
        │
        ▼
session-manager.js: updateSession()
        └── utils/atomic-write.js: atomicWriteSync()
                └── .synapse/sessions/{uuid}.json

hook-runtime.js: buildHookOutput()
        └── { hookSpecificOutput: { hookEventName, additionalContext: xml } }

stdout JSON → Claude Code → injetado no prompt como contexto adicional
```

---

## Classificacao Final por Status

### Componentes REAIS e ATIVOS (codigo executado em cada prompt)
- `synapse-engine.cjs` — entry point, sempre executa
- `hook-runtime.js` — runtime resolver, sempre executa
- `engine.js` — orchestrator, sempre executa
- `context-tracker.js` — calculo de bracket, sempre executa
- `context-builder.js` — payload factory, sempre executa
- `layer-processor.js` — classe base, instanciada indiretamente
- `l0-constitution.js` — sempre executado (em `DEFAULT_ACTIVE_LAYERS`)
- `l1-global.js` — sempre executado (em `DEFAULT_ACTIVE_LAYERS`)
- `l2-agent.js` — sempre executado, mas produz `null` sem agente ativo
- `domain-loader.js` — fundacao, sempre executado via L0/L1/L2
- `formatter.js` — sempre executado
- `session-manager.js` — sempre executado (load + update)
- `atomic-write.js` — sempre executado (via session-manager)
- `tokens.js` — sempre executado (via formatter)
- `paths.js` — importado mas metodos raramente chamados diretamente

### Componentes REAIS mas INATIVOS por padrao (NOG-18)
- `l3-workflow.js` — codigo real, desabilitado (requere SYNAPSE_LEGACY_MODE=true)
- `l4-task.js` — codigo real, desabilitado (requere SYNAPSE_LEGACY_MODE=true)
- `l5-squad.js` — codigo real, desabilitado (requere SYNAPSE_LEGACY_MODE=true)
- `l6-keyword.js` — codigo real, desabilitado (requere SYNAPSE_LEGACY_MODE=true)
- `l7-star-command.js` — codigo real, desabilitado (requere SYNAPSE_LEGACY_MODE=true)

### Componentes com GRACEFUL DEGRADATION (executados, mas no-op quando dependencia ausente)
- `memory-bridge.js` — executa, retorna [] se `pro/memory/memory-loader` nao instalado
- `synapse-memory-provider.js` — executa, retorna [] se `pro/memory/memory-loader` nao instalado

### Componentes com BUG IDENTIFICADO
- `code-intel-pretool.cjs` — referencia `.aios-core` (nomenclatura antiga) em vez de `.aiox-core`. Falha silenciosamente em toda instalacao AIOX V5.

### Outros hooks (fora do escopo do Synapse Engine)
- `precompact-session-digest.cjs` — REAL, evento PreCompact, delega para `precompact-runner.js`

---

## Decisoes de Design Notaveis

**1. NOG-18 — Simplificacao para L0/L1/L2 apenas:**
Audit identificou que L3-L7 dependem de `session.active_workflow`, `active_task`, `active_squad`, etc. Esses campos nao sao populados automaticamente — requereriam integracao adicional. Com 0 regras produzidas, foram desabilitados por performance.

**2. Silent failures em todo lugar:**
Todo erro resulta em saida silenciosa (exit 0, sem stderr). Isso e intencional — stderr em hooks Claude Code aparece como "hook error" na UI, perturbando o usuario. O sistema prefere degradar silenciosamente a exibir erros.

**3. Timeout hierarquico:**
- Hook: 5s (safety timeout do processo)
- Pipeline: 100ms (engine.js PIPELINE_TIMEOUT_MS)
- Layer: 15ms por padrao (layer-processor.js, informativo apenas)
- Memory bridge: 15ms (_executeWithTimeout)

**4. Bracket paradoxo:**
O bracket e calculado mas em modo padrao (NOG-18) nao afeta quais layers executam. Afeta apenas o `tokenBudget` passado ao formatter e a ativacao de `needsMemoryHints()`. O bracket crescente com prompts serve como sinal de urgencia para injetar mais contexto — mas com L3-L7 inativos, a unica variacao real e o token budget (800 → 2500).

**5. Escrita atomica:**
Sessoes e cache usam atomic-write. O padrao write-tmp + rename previne corrupcao e e cross-platform (Windows requer unlink antes do rename).

**6. Modulo puro para context-tracker:**
Zero I/O, zero dependencias externas. Facilita testes unitarios e garante que o calculo de bracket nunca falhe por motivos externos.
