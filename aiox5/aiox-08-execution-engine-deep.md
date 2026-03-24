# AIOX V5 — Execution Engine: Análise de Código Profunda

> Engenharia reversa integral de cada arquivo do diretório `core/execution/`.
> Data da análise: 2026-03-13

---

## Inventário de Arquivos

| Arquivo | Linhas | Status | Funções-chave |
|---|---|---|---|
| `build-orchestrator.js` | 1055 | REAL (com stubs) | `build()`, `runClaudeCLI()`, `executeSubtaskWithClaude()`, `generatePlan()`, `phaseQA()` |
| `autonomous-build-loop.js` | 1067 | REAL (com stubs) | `run()`, `executeLoop()`, `executeSubtaskWithRetry()`, `performSelfCritique()`, `runVerification()` |
| `build-state-manager.js` | ~700 | REAL | `loadOrCreateState()`, `completeSubtask()`, `resumeBuild()`, `formatStatus()` |
| `context-injector.js` | 536 | REAL | `inject()`, `getProjectContext()`, `getRelevantFiles()`, `trimToTokenBudget()` |
| `subagent-dispatcher.js` | 847 | REAL (c/ features gated) | `dispatch()`, `resolveAgent()`, `executeClaude()`, `executeParallel()`, `selectParallelResult()` |
| `parallel-executor.js` | 292 | REAL | `execute()`, `_selectResult()`, `_consensusMode()`, `_bestOfMode()`, `_mergeOutputs()` |
| `wave-executor.js` | 397 | REAL | `executeWaves()`, `executeWave()`, `executeTaskWithTimeout()`, `chunkArray()` |
| `rate-limit-manager.js` | 315 | REAL | `executeWithRetry()`, `calculateDelay()`, `preemptiveThrottle()`, `isRateLimitError()` |
| `result-aggregator.js` | 485 | REAL | `aggregate()`, `detectFileConflicts()`, `assessConflictSeverity()`, `generateReport()` |
| `semantic-merge-engine.js` | ~1100 | REAL (mais complexo) | `SemanticAnalyzer`, `ConflictDetector`, `AutoMerger`, `AIResolver`, `MergeOrchestrator` |
| `parallel-monitor.js` | 430 | REAL | `registerWave()`, `registerTaskStart()`, `addTaskOutput()`, `broadcast()`, `getStatus()` |
| `rollback-handler.js` | 531 | REAL | `undoLast()`, `selectiveRollback()`, `createBackup()`, `restoreFromBackup()` |

---

## Análise Detalhada por Arquivo

### build-orchestrator.js

**Linhas:** 1055 | **Classe:** `BuildOrchestrator extends EventEmitter`

**Dependências:**
```javascript
const { AutonomousBuildLoop, BuildEvent } = require('./autonomous-build-loop');
const { BuildStateManager } = require('./build-state-manager');
WorktreeManager = require('../../infrastructure/scripts/worktree-manager'); // try/catch
GotchasMemory = require('../memory/gotchas-memory').GotchasMemory;           // try/catch
chalk = require('chalk');                                                      // try/catch
```

**Configuração padrão:**
```javascript
const DEFAULT_CONFIG = {
  useWorktree: true,
  runQA: true,
  autoMerge: true,
  cleanupOnSuccess: true,
  maxIterations: 10,
  globalTimeout: 45 * 60 * 1000,   // 45 minutos
  subtaskTimeout: 10 * 60 * 1000,  // 10 minutos
  parallelMode: false,              // Wave-based desabilitado
  maxParallel: 4,
  useSubagentDispatch: false,       // Roteamento especializado desabilitado
  claudeModel: null,                // Usa modelo default do CLI
  claudeMaxTokens: 16000,
  planDir: 'plan',
  reportDir: 'plan',
  storiesDir: 'docs/stories',
  dryRun: false,
  verbose: false,
  keepWorktree: false,
  noMerge: false,
};
```

**build() — método principal:**
- Verifica build em andamento no Map `activeBuilds`
- Cria contexto `ctx` com todos os campos necessários
- Chama `runPhase()` para cada fase em sequência
- Em caso de erro: gera relatório de falha e emite `BUILD_FAILED`
- Sempre remove do `activeBuilds` no `finally`

**runPhase() — wrapper genérico:**
- Seta `ctx.currentPhase`
- Emite `PHASE_STARTED` e `PHASE_COMPLETED`/`PHASE_FAILED`
- Mede `duration` por fase
- Relança exceção — pipeline para no primeiro erro de fase

**phaseQA() — comandos executados:**
```javascript
execSync('npm run lint', { cwd: workDir, stdio: 'pipe', timeout: 60000 });
// falha é não-bloqueante (warn)

execSync('npm test -- --passWithNoTests', { cwd: workDir, stdio: 'pipe', timeout: 120000 });
// falha BLOQUEIA — lança erro

execSync('npm run typecheck', { cwd: workDir, stdio: 'pipe', timeout: 60000 });
// falha é não-bloqueante (silenciosa)
```

**validateSubtaskResult() — heurística:**
```javascript
// Procura strings no stdout do Claude:
if (output.includes('error:') && output.includes('failed')) return false;
if (output.includes('test failed') || output.includes('tests failed')) return false;
// Se subtask.verification definido, tenta executar comando real
execSync(verifyCmd, { cwd: this.rootPath, timeout: 30000, stdio: 'pipe' });
```

Problema crítico: detecta falha buscando strings no output livre do Claude — altamente frágil.

**extractModifiedFiles() — inferência de arquivos:**
```javascript
const patterns = [
  /(?:wrote|created|modified|updated|edited)\s+[`"]?([^\s`"]+\.[a-z]+)[`"]?/gi,
  /file:\s*([^\s]+\.[a-z]+)/gi,
];
```

Depende do Claude mencionar os arquivos no output. Se Claude não mencionar, lista fica vazia.

**Real vs Stub:**
- `build()`, `runPhase()`, `runClaudeCLI()` — REAL
- `phaseQA()` — REAL
- `generatePlan()` — STUB (regex de ACs, sem IA)
- `validateSubtaskResult()` — ASPIRACIONAL (heurística frágil)
- `buildSubtaskPrompt()` — REAL (mas simples)

---

### autonomous-build-loop.js

**Linhas:** 1067 | **Classe:** `AutonomousBuildLoop extends EventEmitter`

**Dependências:**
```javascript
const { BuildStateManager } = require('./build-state-manager');
RecoveryTracker = require('../../infrastructure/scripts/recovery-tracker'); // try/catch
WorktreeManager = require('../../infrastructure/scripts/worktree-manager'); // try/catch
```

**Estatísticas rastreadas:**
```javascript
this.stats = {
  totalSubtasks: 0,
  completedSubtasks: 0,
  failedSubtasks: 0,
  totalIterations: 0,
  successfulIterations: 0,
  failedIterations: 0,
};
```

**run() — fluxo principal:**
1. Cria `BuildStateManager` com storyId e paths
2. Instancia `RecoveryTracker` (opcional)
3. Cria worktree via `WorktreeManager` se `useWorktree: true` (opcional)
4. `stateManager.loadOrCreateState()` — carrega ou cria estado em disco
5. Emite `BUILD_STARTED`
6. `loadPlan()` — busca `plan/implementation.yaml` ou `plan/implementation.json`
7. `executeLoop(plan, state)` — loop principal
8. Chama `stateManager.completeBuild()` ou `stateManager.failBuild()`
9. Emite `BUILD_SUCCESS` ou `BUILD_FAILED`

**executeLoop() — iteração:**
```javascript
const completedSubtasks = new Set(state.completedSubtasks || []);
for (const phase of plan.phases || []) {
  for (const subtask of phase.subtasks || []) {
    if (this.isTimedOut()) return { success: false, error: 'Global timeout exceeded' };
    if (this.isPaused) return { success: false, error: 'Build paused', paused: true };
    if (completedSubtasks.has(subtask.id)) continue; // skip
    const subtaskResult = await this.executeSubtaskWithRetry(subtask, phase);
    // ...
  }
}
```

**executeSubtaskWithRetry() — retry loop:**
```javascript
for (let iteration = 1; iteration <= this.config.maxIterations; iteration++) {
  // RecoveryTracker.startAttempt(subtaskId, { approach, changes })
  const result = await this.executeSubtask(subtask, iteration);
  if (result.success) {
    // stateManager.completeSubtask()
    // emit SUBTASK_COMPLETED
    return { status: 'success', attempts: iteration };
  }
  // stateManager.recordFailure()
  if (selfCritiqueEnabled && iteration < maxIterations) {
    await this.performSelfCritique(subtask, result, iteration);  // NÃO FAZ NADA
  }
}
return { status: 'failed', attempts: maxIterations };
```

**performSelfCritique() — stub vazio:**
```javascript
async performSelfCritique(subtask, failedResult, iteration) {
  this.emit(BuildEvent.SELF_CRITIQUE, { subtaskId, iteration, failedResult });
  const critique = { predictedBugs: [], edgeCases: [], errorHandling: [], patternAdherence: [] };
  this.log(`Self-critique for ${subtask.id}: analyzing failure...`, 'info');
  return critique;  // arrays vazios, zero análise
}
```

**runVerification() — real quando verification preenchido:**
```javascript
if (verification.type === 'command') {
  execSync(verification.command, { timeout: subtaskTimeout, stdio: 'pipe' });
} else if (verification.type === 'test') {
  execSync(verification.testCommand || 'npm test', { timeout: subtaskTimeout, stdio: 'pipe' });
}
```

Problema: `generatePlan()` sempre cria subtasks com `verification: null`.

**Real vs Stub:**
- Estrutura de loop, retry, timeout, events — REAL
- `performSelfCritique()` — STUB VAZIO
- `executeSubtask()` sem executor injetado — STUB (retorna `{success: true}`)
- `runVerification()` — REAL (mas nunca chamado em prática)

---

### build-state-manager.js

**Linhas:** ~700 | **Classe:** `BuildStateManager`

**Dependências:**
```javascript
const crypto = require('crypto');
StuckDetector = require('../../infrastructure/scripts/stuck-detector'); // try/catch
RecoveryTracker = require('../../infrastructure/scripts/recovery-tracker'); // try/catch
```

**Estado inicial criado por `_createInitialState()`:**
```javascript
{
  storyId,
  status: BuildStatus.PENDING,
  startedAt: ISO string,
  updatedAt: ISO string,
  config: { ...config passado },
  plan: null,
  worktree: null,
  checkpoints: [],
  currentSubtask: null,
  completedSubtasks: [],
  attempts: {},
  metrics: { totalSubtasks, completedSubtasks: 0, failedSubtasks: 0, totalIterations: 0 },
  errors: [],
}
```

**Operações principais:**
- `loadOrCreateState()` — lê JSON do disco ou cria novo
- `saveState()` — escrita síncrona via `fs.writeFileSync`
- `completeSubtask(subtaskId, data)` — adiciona checkpoint, incrementa métricas, salva
- `recordFailure(subtaskId, data)` — registra tentativa falha em `attempts[subtaskId]`
- `startSubtask(subtaskId)` — seta `currentSubtask`, status `running`
- `completeBuild()` — status `completed`, `completedAt`
- `failBuild(error)` — status `failed`, adiciona erro à lista
- `resumeBuild()` — status `running`, retorna contexto para retomada
- `isAbandoned()` — `Date.now() - updatedAt > 1 hora && status === 'running'`

**Formatação de status para CLI:**
Gera tabela ASCII com progresso de subtasks, tempo decorrido, subtask atual, lista de checkpoints com duração.

**Real vs Stub:** COMPLETAMENTE REAL — toda lógica é funcional e persistente.

---

### context-injector.js

**Linhas:** 536 | **Classe:** `ContextInjector`

**Token budget:**
- Default: `tokenBudget: 4000`
- Estimativa: `charsPerToken: 4` → 16000 caracteres máximo
- Trimming por seção (split por `###`): preserva task section
- Hard truncate com `[Context truncated for token budget]` se necessário

**6 seções e suas fontes:**

```
1. Task        → campos diretos do objeto task
2. Project     → .aiox/codebase-map.json + package.json + detectConventions()
3. Files       → task.files (explícito) + regex em backticks/aspas no description
4. Memory      → MemoryQuery.query(description, {limit: 5})
5. Gotchas     → GotchasMemory.getContextForTask(description)
6. Decisions   → SessionMemory.getDecisions({limit: 5})
```

**detectConventions():**
```javascript
// Verifica existência de arquivos:
tsconfig.json → 'TypeScript project'
.eslintrc.* → 'Uses ESLint'
.prettierrc → 'Uses Prettier'
tests/ → 'Tests in /tests directory'
__tests__/ → 'Tests in /__tests__ directory'
```

**inferFilesFromDescription():**
```javascript
/`([^`]+\.[a-zA-Z]+)`/g   // backticks
/['"]([^'"]+\.[a-zA-Z]+)['"]/g  // aspas simples ou duplas
```

**Cache:** TTL de 5 minutos, chave `{task.type}-{task.service}`. Cache por tipo/serviço, não por task ID.

**Métricas rastreadas:**
```javascript
{ injections, cacheHits, avgContextSize, avgInjectionTime }
```

**Real vs Stub:** 60% REAL. Leitura de arquivos e formatação são reais. Memory/Gotchas/Decisions são condicionais à disponibilidade dos módulos.

---

### subagent-dispatcher.js

**Linhas:** 847 | **Classe:** `SubagentDispatcher extends EventEmitter`

**Mapeamento agente → provider padrão:**
```javascript
this.providerMapping = {
  '@architect': 'claude',
  '@analyst': 'claude',
  security: 'claude',
  '@dev': 'auto',
  '@qa': 'gemini',        // QA → Gemini
  '@pm': 'gemini',        // PM → Gemini
  documentation: 'gemini',
  formatting: 'gemini',
};
```

**resolveProvider() — prioridade:**
1. `task.provider` explícito
2. `task.tags` contém `@gemini` ou `@claude`
3. `task.description` contém `@gemini` ou `@claude`
4. `providerMapping[agentId]`
5. `providerMapping[task.type]`
6. `this.defaultProvider` (padrão: `claude`)

**spawnSubagent() — lógica de execução:**
```javascript
const providerName = this.resolveProvider(task, agentId);
if (this.multiProviderEnabled && AIProviderFactory) {
  return this.executeWithProvider(prompt, providerName, task);
}
return this.executeClaude(prompt);  // fallback sempre disponível
```

**executeWithProvider() — fallback chain:**
1. Obtém provider via `AIProviderFactory.getProvider(name)`
2. `provider.checkAvailability()`
3. Se indisponível → tenta provider alternativo (claude ↔ gemini)
4. Se ambos indisponíveis → `executeClaude()` (legacy)

**selectParallelResult() para modo `consensus`:**
```javascript
const similarity = this._calculateSimilarity(output1, output2);
// Jaccard de palavras: intersection.size / union.size
if (similarity >= 0.85) {
  return { ...claudeResult, consensus: true, providers: ['claude', 'gemini'] };
}
return { ...claudeResult, consensus: false, warning: 'Providers did not reach consensus' };
```

**Dispatch log:** circular buffer de 100 entradas. Cada entrada: `{ type, timestamp, taskId, agentId, provider, attempts, duration, outputSize }`.

**Real vs Stub:**
- Roteamento, dispatch, retry, logging — REAL
- `executeParallel()` e modos — REAL (mas requer Gemini configurado)
- `getProjectContext()` — STUB simplíssimo: retorna `{rootPath, framework: 'aiox-core', timestamp}`

---

### parallel-executor.js

**Linhas:** 292 | **Classe:** `ParallelExecutor extends EventEmitter`

**5 modos implementados:**

| Modo | Implementação |
|---|---|
| `race` | `claude?.success ? claude : gemini` |
| `consensus` | Jaccard >= 0.85 → retorna claude com `{consensus: true}`; < 0.85 → retorna claude com warning |
| `best-of` | Score por: length (>100: +1, >500: +1), tem ` ``` ` (+2), tem listas (+1), tem "done/complete" (+1) |
| `merge` | Concatenação literal: `## Claude Response:\n{out1}\n\n## Gemini Response:\n{out2}` |
| `fallback` | Claude primário, Gemini se Claude falhar |

**_wrapExecution():**
```javascript
const result = await Promise.race([
  executor(),
  new Promise((_, reject) => setTimeout(() => reject(new Error('Timeout')), this.timeout)),
]);
return { ...result, provider };
```

Não é um executor real — recebe funções executor como parâmetros. É um wrapper de orquestração.

**Nota sobre `merge` mode:** A implementação é uma concatenação simples, não uma merge semântica real. O comentário no código diz "Simple merge - could be enhanced with semantic merging".

---

### wave-executor.js

**Linhas:** 397 | **Classe:** `WaveExecutor extends EventEmitter`

**Dependências:**
```javascript
WaveAnalyzer = require('../../workflow-intelligence/engine/wave-analyzer'); // try/catch
RateLimitManager = require('./rate-limit-manager');                           // try/catch
```

**executeWaves() — fluxo:**
1. `waveAnalyzer.analyze(workflowId)` → `{waves: [{index, tasks[]}]}`
2. Se WaveAnalyzer indisponível → single wave com todas as tasks do `context.tasks`
3. Para cada wave: `executeWave(wave, context)`
4. Verifica `criticalFailed` após cada wave
5. `aborted = true` se task crítica falhou e `continueOnNonCriticalFailure` é false

**executeWave() — chunking:**
```javascript
const chunks = this.chunkArray(tasks, this.maxParallel); // default: 4
for (const chunk of chunks) {
  const promises = chunk.map(task => this.executeTaskWithTimeout(task, context));
  const chunkResults = await Promise.allSettled(promises);
  // processa resultados
}
```

**executeTaskWithTimeout():**
```javascript
// Se taskExecutor configurado:
if (this.rateLimitManager) {
  executionPromise = this.rateLimitManager.executeWithRetry(() => this.taskExecutor(task, context));
} else {
  executionPromise = this.taskExecutor(task, context);
}
// Race com timeout de 10 minutos
const result = await Promise.race([executionPromise, timeoutPromise]);
```

**defaultExecutor() — placeholder:**
```javascript
async defaultExecutor(task, _context) {
  console.log(`[WaveExecutor] Executing task: ${task.id}`);
  return { success: true, output: 'Default executor - no action taken' };
}
```

**calculateMetrics():**
- `parallelEfficiency = wallTime / totalDuration` — mede ganho de paralelismo
- `wallTime` = soma dos `maxDuration` de cada wave (tempo real na parede)

---

### rate-limit-manager.js

**Linhas:** 315 | **Classe:** `RateLimitManager extends EventEmitter`

**Configuração default:**
```javascript
{
  maxRetries: 5,
  baseDelay: 1000,        // 1s
  maxDelay: 30000,        // 30s
  requestsPerMinute: 50,
}
```

**calculateDelay() — backoff:**
```javascript
// Prioridade 1: Retry-After header/message
if (error.retryAfter) return Math.min(error.retryAfter * 1000, 30000);
const match = error.message?.match(/retry.?after[:\s]*(\d+)/i);
if (match) return Math.min(parseInt(match[1]) * 1000, 30000);

// Prioridade 2: Exponential backoff com jitter
const exponential = 1000 * Math.pow(2, attempt - 1); // 1s, 2s, 4s, 8s, 16s
const jitter = Math.random() * 1000; // 0-1000ms
return Math.min(exponential + jitter, 30000);
```

**preemptiveThrottle():**
```javascript
const oneMinuteAgo = Date.now() - 60000;
this.requestLog = this.requestLog.filter(t => t > oneMinuteAgo);
const threshold = this.requestsPerMinute * 0.8; // 80%
if (this.requestLog.length >= threshold) {
  const waitTime = 60000 - (Date.now() - this.requestLog[0]);
  if (waitTime > 0) await this.sleep(waitTime);
}
```

**isRateLimitError() — detecção:**
```javascript
error.status === 429 || error.statusCode === 429
message.includes('rate limit')
message.includes('too many requests')
message.includes('throttl')
message.includes('quota exceeded')
message.includes('overloaded')   // Anthropic/Claude specific
error.code === 'RATE_LIMITED'
error.code === 'TOO_MANY_REQUESTS'
```

Singleton global via `getGlobalManager()`. Helper `withRateLimit(fn, manager)`.

**Status:** COMPLETAMENTE REAL — implementação robusta e correta de rate limiting.

---

### result-aggregator.js

**Linhas:** 485 | **Classe:** `ResultAggregator extends EventEmitter`

**aggregate() — fluxo:**
1. Coleta task results do `waveResults.results`
2. Para cada task: extrai `filesModified` (do campo ou por regex no output)
3. `detectFileConflicts()` — Map de arquivo → primeiro task que modificou
4. `collectWarnings()` — tasks com "warning" no output, duration > 5min, sem arquivos modificados
5. `calculateMetrics()` — successRate, wallTime, parallelEfficiency, conflictCount

**detectFileConflicts():**
```javascript
// Para cada arquivo modificado:
if (fileModifications.has(file)) {
  conflicts.push({
    file,
    tasks: [existingTask.taskId, task.taskId],
    type: 'concurrent_modification',
    severity: assessConflictSeverity(file),
    resolution: suggestResolution(file, task1, task2),
  });
} else {
  fileModifications.set(file, { taskId: task.taskId });
}
```

**assessConflictSeverity():**
```
critical: package.json, tsconfig.json, .env, index.(js|ts), main.(js|ts)
high: config/*, schema/*, migration/*
medium: (tudo mais)
```

**extractFilesFromOutput() — regex patterns:**
```javascript
/(?:created|modified|updated|wrote|edited|changed).*?[`'"]([^`'"]+\.[a-z]+)[`'"]/gi
/(?:file|path):\s*[`'"]?([^\s`'"]+\.[a-z]+)[`'"]?/gi
/Writing to:\s*([^\s]+)/gi
/→\s*([^\s]+\.[a-z]+)/gi
```

**generateReport():** Cria `{name}.json` e `{name}.md` em `plan/`.

---

### semantic-merge-engine.js

**Linhas:** ~1100 | **5 Classes internas**

**SemanticAnalyzer:**
- `analyzeDiff(filePath, before, after, taskId)` — compara duas versões semanticamente
- `extractElements(content, language)` — regex para imports, functions, classes, variables, JSX
- Suporta: JavaScript/TypeScript, Python, CSS, JSON, YAML, Markdown
- `computeChanges(before, after)` — diff de listas: added, removed, modified

**Regex de extração JS/TS:**
```javascript
jsImport: /^(?:import\s+(?:(?:\{[^}]*\}|\*\s+as\s+\w+|\w+)(?:\s*,\s*)?)+\s+from\s+['"][^'"]+['"]|import\s+['"][^'"]+['"])/gm
jsFunction: /(?:(?:export\s+)?(?:async\s+)?function\s+(\w+)|(?:const|let|var)\s+(\w+)\s*=\s*(?:async\s+)?(?:\([^)]*\)|[^=])\s*=>|(\w+)\s*:\s*(?:async\s+)?(?:function|\([^)]*\)\s*=>))/gm
jsClass: /(?:export\s+)?class\s+(\w+)(?:\s+extends\s+\w+)?/gm
```

**ConflictDetector:**
- Compara `FileAnalysis` de duas tasks para o mesmo arquivo
- Detecta: mesma função modificada, remoção de algo que outra task usa, import conflitante
- Retorna lista de `{type, severity: LOW/MEDIUM/HIGH/CRITICAL, changeType1, changeType2}`

**AutoMerger — resolução determinística:**
```javascript
// Estratégias por tipo de conflito:
IMPORT_ADDED + IMPORT_ADDED → COMBINE (ambos podem coexistir)
FUNCTION_ADDED → COMBINE (funções diferentes)
VARIABLE_ADDED → COMBINE
COMMENT_* → COMBINE sempre
FUNCTION_MODIFIED (mesmo nome) → AI_REQUIRED
CLASS_MODIFIED → AI_REQUIRED
CONFIG_MODIFIED → AI_REQUIRED ou HUMAN_REQUIRED
```

**AIResolver:**
```javascript
async resolve(conflict, file, baseContent) {
  const prompt = this.buildResolvePrompt(conflict, file, baseContent);
  const result = await this.claudeExecutor(prompt);  // injetado como parâmetro
  return this.parseResolvedContent(result.output);
}

buildResolvePrompt(conflict, file, base) {
  return `You are resolving a code conflict...
File: ${file.path}
Conflict: ${conflict.type}
Task 1 changed: ${conflict.change1.target}
Task 2 changed: ${conflict.change2.target}
Current content: ${base.content}
Resolve the conflict and return only the complete file content.`;
}
```

**MergeOrchestrator — pipeline:**
```javascript
async merge(taskResults, workDir) {
  // 1. Para cada arquivo modificado por múltiplas tasks:
  //    a. Ler conteúdo antes/depois de cada task
  //    b. SemanticAnalyzer.analyzeDiff()
  //    c. ConflictDetector.detect(diff1, diff2)
  //    d. AutoMerger.merge() → COMBINE ou AI_REQUIRED
  //    e. Se AI_REQUIRED: AIResolver.resolve()
  //    f. Se HUMAN_REQUIRED: adicionar à lista de pendências
  // 2. Escrever arquivos resolvidos
  // 3. Gerar relatório de merge
}
```

**Status:** Código mais completo e sofisticado do execution engine. O SemanticAnalyzer é real e funcional. O AIResolver funciona mas depende do claudeExecutor ser injetado. A integração com o build pipeline principal não está implementada no orchestrator.

---

### parallel-monitor.js

**Linhas:** 430 | **Classe:** `ParallelMonitor extends EventEmitter`

**Estado rastreado:**
```javascript
this.activeWaves = new Map();   // waveId → { id, tasks[], status, startedAt }
this.activeTasks = new Map();   // taskId → { id, waveId, agent, status, output[], startedAt }
this.history = [];              // últimas 100 entradas
this.taskLogs = new Map();      // taskId → [{ timestamp, line }] (max 1000 linhas)
this.wsConnections = new Set(); // conexões WebSocket ativas
```

**broadcast():**
```javascript
const message = JSON.stringify({ type, data, timestamp: new Date().toISOString() });
for (const ws of this.wsConnections) {
  try { ws.send(message); }
  catch (_error) { this.wsConnections.delete(ws); } // auto-cleanup
}
```

**registerConnection():** Envia status atual imediatamente ao novo cliente.

**formatProgressBar():**
```
'▓'.repeat(completedChars) + '░'.repeat(failedChars) + '▒'.repeat(runningChars) + '·'.repeat(pendingChars)
```

**Singleton:** `getMonitor(config)` retorna instância global.

**Nota:** O WebSocket funciona como código (envio/recebimento), mas não há servidor WebSocket configurado no execution engine — quem usa esse broadcast precisaria injetar conexões via `registerConnection()`.

---

### rollback-handler.js (development/scripts/)

**Linhas:** 531 | **Classe:** `RollbackHandler`

**Dependências reais (não feature-gated):**
```javascript
const TransactionManager = require('./transaction-manager');
const chalk = require('chalk');
const inquirer = require('inquirer');           // prompt interativo
const ModificationValidator = require('./modification-validator');
```

**Escopo:** Este componente é para rollback de **modificações em componentes AIOX** (criação/edição de tasks, agents, workflows), não para reverter builds autônomos. O mecanismo de isolamento para builds é o git worktree.

**Transações registradas (operação types):**
```
create, update, delete
manifest_update, metadata_update
component_created, backup_created
modification_rollback
```

**undoLast():**
1. `transactionManager.getLastTransaction()` — busca mais recente
2. Exibe detalhes na CLI (ID, tipo, data, operações)
3. `inquirer.prompt()` para confirmação (a menos que `--force`)
4. `transactionManager.rollbackTransaction(id, {continueOnError})`

**createBackup():**
```
.aiox-core/.backups/{componentType}/{componentName}.{ISO-timestamp}.backup
```

**cleanupBackups(daysToKeep=30):**
- Itera todos os componentTypes em `.aiox-core/.backups/`
- Deleta arquivos `.backup` com `mtime < cutoffDate`

---

## Diagrama de Fluxo ADE

```
*build story-8.5
       │
       ▼
BuildOrchestrator.build()
       │
       ├─[INIT]──────────→ findStoryFile() + GotchasMemory.load()
       │
       ├─[WORKTREE]──────→ WorktreeManager.create(storyId)
       │                   ↑ feature-gated (try/catch import)
       │
       ├─[PLAN]──────────→ fs.readFile('plan/implementation.yaml')
       │                   └─ se não existe → generatePlan() [STUB: regex de ACs]
       │
       ├─[EXECUTE]───────→ AutonomousBuildLoop.run(storyId, {plan, rootPath})
       │                        │
       │                        ├─ loadOrCreateState() → plan/build-state.json
       │                        │
       │                        └─ executeLoop(plan, state)
       │                              │
       │                              └─ for each subtask:
       │                                    │
       │                                    └─ executeSubtaskWithRetry() [max 10x]
       │                                          │
       │                                          └─ config.executor(subtask, {iteration})
       │                                                │
       │                                                └─ BuildOrchestrator.executeSubtaskWithClaude()
       │                                                        │
       │                                                        └─ buildSubtaskPrompt()
       │                                                        └─ runClaudeCLI(prompt, workDir)
       │                                                              │
       │                                                              └─ spawn('sh', ['-c',
       │                                                                   "echo '...' | claude
       │                                                                    --print
       │                                                                    --dangerously-skip-permissions"])
       │                                                              └─ validateSubtaskResult()
       │                                                                    [heurística de strings]
       │
       ├─[QA]────────────→ execSync('npm run lint')        [warn, não bloqueia]
       │                   execSync('npm test -- --passWithNoTests')  [BLOQUEIA se falhar]
       │                   execSync('npm run typecheck')   [silencioso]
       │
       ├─[MERGE]─────────→ WorktreeManager.mergeToBase(storyId)
       │                   ↑ feature-gated
       │
       ├─[CLEANUP]───────→ WorktreeManager.remove(storyId)
       │                   ↑ feature-gated
       │
       └─[REPORT]───────→ fs.writeFileSync('plan/build-report-{storyId}.md')


COMPONENTES AUXILIARES (não no pipeline padrão):

SubagentDispatcher ←── usado quando useSubagentDispatch: true (default: false)
     │
     ├─ resolveAgent(task) → @dev/@qa/@architect/...
     ├─ resolveProvider(task, agentId) → claude/gemini
     └─ executeClaude() ou executeWithProvider()

WaveExecutor ←── usado quando parallelMode: true (default: false)
     │
     ├─ WaveAnalyzer.analyze(workflowId) → {waves: [...]}
     ├─ chunkArray(tasks, maxParallel=4)
     └─ Promise.allSettled(chunk.map(executeTaskWithTimeout))
            │
            └─ RateLimitManager.executeWithRetry(taskExecutor)

ParallelExecutor ←── wrapper para Claude+Gemini simultâneos (não integrado ao pipeline)
     │
     └─ Promise.allSettled([claudeExecutor(), geminiExecutor()])
            └─ selectResult(mode, claudeResult, geminiResult)

SemanticMergeEngine ←── não integrado ao pipeline principal
     │
     ├─ SemanticAnalyzer.analyzeDiff()
     ├─ ConflictDetector.detect()
     ├─ AutoMerger.merge() [LOW severity → COMBINE]
     └─ AIResolver.resolve() [MEDIUM+ → Claude CLI]

ParallelMonitor ←── tracking de status, WebSocket broadcast
ResultAggregator ←── pós-execução de waves, detecção de conflitos de arquivo
RateLimitManager ←── integrado ao WaveExecutor
```

---

## Análise de Integração Entre Componentes

### Integrações que EXISTEM no código (wired up)

| De | Para | Mecanismo |
|---|---|---|
| `BuildOrchestrator` | `AutonomousBuildLoop` | Injeção de executor via `config.executor` |
| `BuildOrchestrator` | `BuildStateManager` | Instanciado no `AutonomousBuildLoop` |
| `AutonomousBuildLoop` | `RecoveryTracker` | Chamadas de startAttempt/completeAttempt |
| `WaveExecutor` | `RateLimitManager` | `executeWithRetry()` wrapping |
| `SubagentDispatcher` | `AIProviderFactory` | Provider resolution + fallback |
| `ParallelExecutor` | Executors externos | Injeção de funções executor |

### Integrações que NÃO EXISTEM (código isolado)

| Componente | Problema |
|---|---|
| `SemanticMergeEngine` | Nunca chamado pelo BuildOrchestrator ou AutonomousBuildLoop |
| `ParallelExecutor` | Criado mas não conectado ao pipeline de builds |
| `WaveExecutor` | `parallelMode: false` por padrão; `taskExecutor` não configurado automaticamente |
| `ParallelMonitor` | Nenhum componente do pipeline faz `registerWave()` ou `registerTaskStart()` |
| `ResultAggregator` | Nunca chamado após execução de waves |
| `ContextInjector` | Não usado pelo BuildOrchestrator (usa próprio `buildSubtaskPrompt()`) |
| `SubagentDispatcher` | `useSubagentDispatch: false` por padrão |

---

## Conclusão: Autonomia Real vs Prometida

### O que funciona end-to-end (testável hoje)

1. **Pipeline sequencial de 8 fases** — o `BuildOrchestrator` pode ser executado com `node build-orchestrator.js story-X` se Claude CLI estiver instalado e a story existir
2. **Retry loop com state persistence** — se o processo for interrompido, `resume` funciona via `plan/build-state.json`
3. **QA gate real** — lint, tests, typecheck são executados com comandos npm reais
4. **Rate limit management** — exponential backoff funcional para 429s
5. **Relatório de build** — gerado em markdown com fases, duração, erros

### O que existe como código mas não está integrado

1. **Execução paralela por waves** — WaveExecutor, ResultAggregator, ParallelMonitor existem mas não são acionados pelo pipeline padrão
2. **Semantic merge** — código mais sofisticado do engine, mas sem chamador no pipeline
3. **Suporte a Gemini** — SubagentDispatcher tem lógica completa, mas default é Claude-only
4. **Context injection sofisticada** — ContextInjector existe mas BuildOrchestrator usa seu próprio prompt simples
5. **Monitoramento em tempo real** — ParallelMonitor tem WebSocket, sem servidor configurado

### O que é estruturalmente ausente

1. **generatePlan() real** — atualmente regex de ACs; sem inferência de arquivos, dependências, ordem
2. **performSelfCritique()** — retorna arrays vazios; a "autocrítica" não existe
3. **validateSubtaskResult()** — busca "error: failed" no stdout livre do Claude; altamente frágil
4. **Verificação de subtasks** — `verification: null` em todas as tasks geradas pelo gerador atual

### Veredicto técnico

O ADE é um **executor de prompts com plumbing de DevOps**. O "desenvolvimento autônomo" consiste em enviar o texto de uma acceptance criterion ao Claude via `echo | claude --print --dangerously-skip-permissions` e verificar se o stdout não contém "error: failed". A infraestrutura ao redor (state machine, retry loop, QA gate, worktree isolation, rate limiting) é código real e bem escrito. A inteligência esperada do sistema autônomo — planejamento, auto-crítica, verificação semântica — está comentada como "full implementation would..." ou retorna estruturas vazias.

O gap entre a arquitetura documentada e o código real é de aproximadamente **40%**: os componentes avançados existem como módulos independentes funcionais, mas a integração que os tornaria parte do fluxo autônomo principal está ausente.
