# AIOX V5 — Autonomous Development Engine (ADE)

> Engenharia reversa baseada na leitura integral do código-fonte.
> Data da análise: 2026-03-13

---

## Visão Geral

O ADE (Autonomous Development Engine) é o núcleo de execução autônoma do AIOX V5. Sua proposta é: dado um `storyId`, executar um pipeline completo de desenvolvimento — criar worktree isolada, gerar plano, executar subtarefas via Claude CLI em loop, rodar QA, fazer merge e gerar relatório — sem intervenção humana.

O ponto de entrada real é o `BuildOrchestrator`, que instancia o `AutonomousBuildLoop`, que por sua vez delega execução de cada subtarefa ao `SubagentDispatcher` (ou diretamente ao Claude CLI). O mecanismo concreto de execução é: o prompt é enviado ao processo `claude` via `echo '...' | claude --print --dangerously-skip-permissions`.

A arquitetura existe em código funcional, mas apresenta pontos críticos onde a "inteligência" da autonomia é simplesmente ausente ou delegada ao próprio Claude sem estrutura programática — notavelmente na geração de plano (stub real no código) e no `performSelfCritique()` (retorna objeto vazio).

---

## As 8 Fases do Build Orchestrator

| Fase | O que faz | Status Real/Stub |
|---|---|---|
| INIT | Localiza o arquivo da story em `docs/stories/`. Carrega gotchas opcionais via `GotchasMemory`. | REAL — código funcional de busca por arquivo |
| WORKTREE | Cria worktree git isolada via `WorktreeManager`. Verifica se já existe antes de criar. | FEATURE-GATED — `WorktreeManager` carregado com `try/catch`; se ausente, fase é pulada silenciosamente |
| PLAN | Tenta carregar `plan/implementation.yaml`. Se não existe, chama `generatePlan()`. | STUB — `generatePlan()` é um parser de regex de ACs da story; não usa IA para gerar plano real |
| EXECUTE | Instancia `AutonomousBuildLoop` com executor injetado. Roda o loop principal. | REAL — estrutura de loop funcional; a qualidade depende do Claude |
| QA | Executa `npm run lint`, `npm test -- --passWithNoTests`, `npm run typecheck` via `execSync`. | REAL — comandos reais; falha de lint é não-bloqueante, falha de test bloqueia |
| MERGE | Delega a `WorktreeManager.mergeToBase()` com mensagem `feat: implement {storyId} [autonomous build]`. | FEATURE-GATED — requer `WorktreeManager` disponível |
| CLEANUP | Remove worktree via `WorktreeManager.remove()`. Respeitável apenas se `keepWorktree` for false. | FEATURE-GATED — mesmo que MERGE |
| REPORT | Gera arquivo markdown em `plan/build-report-{storyId}.md` com fases, erros, stats. | REAL — escrita de arquivo real e funcional |

---

## Comando Exato de Execução

O `BuildOrchestrator.runClaudeCLI()` e o `SubagentDispatcher.executeClaude()` usam o mesmo padrão:

```bash
echo 'PROMPT_ESCAPADO' | claude --print --dangerously-skip-permissions
```

Internamente, a implementação é:

```javascript
// build-orchestrator.js, linha 520
const escapedPrompt = prompt.replace(/'/g, "'\\''");
const fullCommand = `echo '${escapedPrompt}' | claude ${args.join(' ')}`;
const child = spawn('sh', ['-c', fullCommand], {
  cwd: workDir,
  env: { ...process.env },
  timeout: config.subtaskTimeout,
});
```

**Flags utilizadas:**
- `--print` — modo não-interativo (output para stdout)
- `--dangerously-skip-permissions` — permite escrita de arquivos sem confirmação
- `--model <model>` — opcional, só adicionado se `config.claudeModel` for definido

**Observação crítica:** O prompt é escapado substituindo `'` por `'\''`, o que funciona para shell padrão, mas é frágil para prompts com caracteres especiais complexos.

---

## Estrutura do Prompt de Subtarefa

O método `buildSubtaskPrompt()` monta o seguinte formato:

```
You are implementing Story {storyId}.

## Current Subtask
ID: {subtask.id}
Description: {subtask.description}
Files to modify: {subtask.files}  // se definido
Acceptance Criteria:              // se definido
- AC1
- AC2

## Instructions
1. Implement the subtask completely
2. Write clean, working code
3. Follow existing patterns in the codebase
4. Run tests if available
5. Fix any errors before completing

## Iteration Info
This is attempt {N} of {maxIterations}.
Previous attempt failed. Review the error and try a different approach.  // se iteration > 1

## Known Gotchas (IMPORTANT - Review Before Coding)
### {gotcha.title}
{gotcha.description}
Workaround: {gotcha.workaround}

## Verification
After implementing, run: {subtask.verification.command}
The subtask is complete only when verification passes.
```

O contexto de gotchas vem de `GotchasMemory`, se disponível. Caso contrário, a seção é omitida.

---

## Geração de Plano — Stub Real

O método `generatePlan()` (linhas 857-885) **não usa Claude** para gerar plano:

```javascript
async generatePlan(ctx) {
  // For now, return a basic plan structure
  // In a full implementation, this would use Claude to analyze the story
  const storyContent = fs.readFileSync(ctx.storyPath, 'utf-8');
  const acMatches = storyContent.match(/- \[ \] AC\d+:.*$/gm) || [];

  const subtasks = acMatches.map((ac, i) => ({
    id: `1.${i + 1}`,
    description: ac.replace(/- \[ \] AC\d+:\s*/, ''),
    files: [],
    verification: null,
  }));
  // ...
}
```

Cada acceptance criterion não-marcado vira uma subtask com `files: []` e `verification: null`. Não há análise de dependências, ordem de execução, ou inferência de arquivos. O comentário `// For now` no código confirma que é placeholder.

---

## Autonomous Build Loop

### Como itera

O `AutonomousBuildLoop.executeLoop()` itera sobre `plan.phases[]` e, para cada fase, sobre `phase.subtasks[]`. Para cada subtarefa chama `executeSubtaskWithRetry()`.

```
for phase in plan.phases:
    for subtask in phase.subtasks:
        verificar timeout global
        verificar isPaused
        pular se já completada (skip via Set de IDs)
        resultado = executeSubtaskWithRetry(subtask)
```

### Retry Logic

- `maxIterations`: 10 por padrão (configurável via `--max-iterations`)
- Timeout global: 30 minutos (autônomo) / 45 minutos (via orchestrator)
- Timeout por subtarefa: 5 minutos (autônomo) / 10 minutos (via orchestrator)
- Verificação de timeout: feita a cada subtarefa e a cada iteração, via `Date.now() - startTime > globalTimeout`

### executeSubtask() — Stub com hook

```javascript
async executeSubtask(subtask, iteration) {
  // Hook externo (injetado pelo BuildOrchestrator)
  if (this.config.executor) {
    return await this.config.executor(subtask, { iteration, storyId, config });
  }

  // Fallback: simula execução (só para testes)
  this.log(`Executing subtask ${subtask.id} (iteration ${iteration})`, 'info');
  // ...
  return { success: true, filesModified: subtask.files || [] };
}
```

Quando chamado pelo `BuildOrchestrator`, o `executor` injetado é `executeSubtaskWithClaude()`. Quando chamado diretamente (sem orchestrator), o fallback retorna `success: true` trivialmente — puro stub de teste.

### runVerification() — Real

O método executa um comando real via `execSync`:

```javascript
if (verification.type === 'command') {
  execSync(verification.command, { timeout: this.config.subtaskTimeout, stdio: 'pipe' });
} else if (verification.type === 'test') {
  execSync(verification.testCommand || 'npm test', { ... });
}
```

Porém, `verification` nos subtasks gerados por `generatePlan()` é sempre `null` (stub de geração não preenche esse campo).

### performSelfCritique() — Stub Completo

```javascript
async performSelfCritique(subtask, failedResult, iteration) {
  this.emit(BuildEvent.SELF_CRITIQUE, { subtaskId: subtask.id, iteration, failedResult });

  const critique = {
    predictedBugs: [],
    edgeCases: [],
    errorHandling: [],
    patternAdherence: [],
  };

  // In a full implementation, this would analyze...
  this.log(`Self-critique for ${subtask.id}: analyzing failure...`, 'info');

  return critique;  // retorna arrays vazios
}
```

Não há análise real. O objeto retornado é vazio. O log imprime "analyzing failure..." mas nenhum código de análise existe.

### Controles (pause, resume, stop)

```javascript
// pause() — seta flag, verificada no loop
this.isPaused = true;

// resume() — cria novo BuildStateManager, carrega estado, chama run() novamente
const resumeContext = stateManager.resumeBuild();
return this.run(storyId, { ...options, plan: resumeContext.plan });

// stop() — seta isRunning = false
this.isRunning = false;
```

`pause()` e `stop()` são síncronos e não interrompem execução em andamento — apenas previnem próxima iteração. Uma subtarefa em execução no Claude CLI continua até seu timeout.

---

## Build State Manager

### Schema do estado JSON (plan/build-state.json)

```json
{
  "storyId": "string",
  "status": "pending|running|paused|completed|failed",
  "startedAt": "ISO string",
  "updatedAt": "ISO string",
  "config": { "maxIterations": 10, ... },
  "plan": { /* estrutura completa do plano */ },
  "worktree": { /* info da worktree */ },
  "checkpoints": [
    {
      "id": "hash-MD5",
      "subtaskId": "string",
      "completedAt": "ISO string",
      "filesModified": ["..."],
      "attempts": 1
    }
  ],
  "currentSubtask": null,
  "completedSubtasks": ["1.1", "1.2"],
  "attempts": { "1.1": 1, "1.2": 3 },
  "metrics": {
    "totalSubtasks": 5,
    "completedSubtasks": 2,
    "failedSubtasks": 0,
    "totalIterations": 4
  },
  "errors": []
}
```

### Checkpoints

Salvo em `plan/build-state.json` após cada `completeSubtask()`. O ID do checkpoint é gerado via MD5 do `subtaskId + timestamp`:

```javascript
const checkpointId = crypto.createHash('md5')
  .update(`${subtaskId}-${Date.now()}`)
  .digest('hex')
  .substring(0, 8);
```

### Resume de Checkpoint

```javascript
resumeBuild() {
  const state = this.loadState();
  if (!state) throw new Error('No build state found');
  if (!state.completedSubtasks.length) {
    throw new Error('No checkpoints to resume from');
  }
  state.status = 'running';
  this.saveState();
  return {
    lastCheckpoint: state.checkpoints[state.checkpoints.length - 1],
    completedSubtasks: state.completedSubtasks,
    plan: state.plan,
    worktree: state.worktree,
  };
}
```

### BuildStatus enum

```javascript
const BuildStatus = {
  PENDING: 'pending',
  RUNNING: 'running',
  PAUSED: 'paused',
  COMPLETED: 'completed',
  FAILED: 'failed',
};
```

Detecção de build abandonado: verifica se `updatedAt` é mais de 1 hora atrás e status é `running`.

---

## Context Injector

6 seções de contexto injetadas no prompt:

| Seção | Fonte | Real/Stub |
|---|---|---|
| Task | Campos do objeto subtarefa | REAL |
| Project | `.aiox/codebase-map.json` + `package.json` | REAL (mas arquivo pode não existir) |
| Files | Explícitos em `task.files` + inferidos por regex no description | REAL |
| Memory | `MemoryQuery.query()` com limit=5 | FEATURE-GATED (MemoryQuery pode ser null) |
| Gotchas | `GotchasMemory.getContextForTask()` | FEATURE-GATED |
| Decisions | `SessionMemory.getDecisions()` limit=5 | FEATURE-GATED |

**Token budget management:** Budget padrão de 4000 tokens (4 chars/token = 16000 chars). Truncamento por seção: preserva task section primeiro, adiciona outras até limite. Fallback: hard truncate com aviso.

**File inference:** Regex em backticks e aspas no description da task:
```javascript
const backtickMatches = description.match(/`([^`]+\.[a-zA-Z]+)`/g) || [];
const quotedMatches = description.match(/['"]([^'"]+\.[a-zA-Z]+)['"]/g) || [];
```

---

## Subagent Dispatcher

### Roteamento por tipo de task

```
database/db/migration → @data-engineer
api/backend/frontend/component/feature/bugfix → @dev
test/testing/review → @qa
deploy/infrastructure/ci → @devops
architecture/design → @architect
documentation/docs/planning → @pm
analysis/research → @analyst
```

Prioridade: `task.agent` explícito > `task.type` > `task.tags` > inferência por keywords no description > `@dev` (default).

### Modos paralelos (parallelMode)

| Modo | Lógica |
|---|---|
| `race` | Retorna o primeiro resultado com `success: true` (Claude ou Gemini) |
| `consensus` | Ambos devem ter `success: true` E similaridade de output >= 85% (Jaccard de palavras) |
| `best-of` | Ambos executam, escolhe pelo score: `output.length > 100` (+1), `> 500` (+1), tem ` ``` ` (+2), tem listas (+1), tem "done/complete" (+1) |
| `fallback` | Claude primário, Gemini só se Claude falhar |
| `merge` | Ambos executam, output concatenado como `## Claude Response:\n...\n\n## Gemini Response:\n...` |

**Padrão atual:** `fallback`. O modo paralelo real requer `AIProviderFactory` disponível (carregamento condicional).

### executeClaude() — comando exato

```javascript
executeClaude(prompt) {
  const args = ['--print', '--dangerously-skip-permissions'];
  const escapedPrompt = prompt.replace(/'/g, "'\\''");
  const fullCommand = `echo '${escapedPrompt}' | claude ${args.join(' ')}`;

  const child = spawn('sh', ['-c', fullCommand], {
    cwd: this.rootPath,
    env: { ...process.env },
    stdio: ['pipe', 'pipe', 'pipe'],
  });
  // ...
}
```

Idêntico ao `runClaudeCLI()` do BuildOrchestrator, sem timeout explícito no spawn (confiariam no timeout externo da wave/loop).

---

## Parallel Execution (Wave Executor + Parallel Executor)

### Wave Executor

Executa tasks em ondas baseadas em análise de dependências pelo `WaveAnalyzer` (componente externo, carregado condicionalmente). Se `WaveAnalyzer` não está disponível, trata todas as tasks como uma única wave.

Chunks de `maxParallel` (padrão: 4) tasks por vez dentro de cada wave via `Promise.allSettled()`. Timeout por task: 10 minutos.

### Parallel Executor (Claude + Gemini)

Wrapper para execução dual via `Promise.allSettled([claudeExecutor(), geminiExecutor()])`. Não executa Claude CLI diretamente — recebe funções executor como parâmetro.

Similaridade calculada via Jaccard de conjuntos de palavras:
```javascript
intersection.size / union.size
```

Threshold de consensus: 0.85 (85% de overlap).

### Rate Limit Manager

Exponential backoff real: `baseDelay * 2^(attempt-1) + jitter(0-1000ms)`, cap em 30s.

Throttle preventivo: se atingiu 80% de `requestsPerMinute` (padrão: 50) nos últimos 60s, espera até o request mais antigo expirar.

Detecta rate limit por: status 429, mensagens "rate limit/too many requests/throttl/quota exceeded/overloaded", código `RATE_LIMITED`.

---

## Semantic Merge Engine

O mais completo componente do ADE. Possui 5 sub-componentes:

1. **SemanticAnalyzer** — Extrai elementos semânticos (imports, funções, classes, variáveis, JSX) usando regex para JS/TS, Python, CSS. Calcula diff semântico entre versões do arquivo.

2. **ConflictDetector** — Compara diffs de duas tasks para detectar conflitos: modificação da mesma função, remoção que outra task depende, import conflitante.

3. **AutoMerger** — Resolve automaticamente conflitos de severidade LOW: imports diferentes podem coexistir (COMBINE), variáveis independentes (COMBINE), comentários (sempre COMBINE).

4. **AIResolver** — Para conflitos MEDIUM/HIGH, chama Claude CLI com prompt estruturado descrevendo o conflito e pedindo código resolvido.

5. **MergeOrchestrator** — Coordena o pipeline: lê arquivos, analisa, detecta conflitos, tenta auto-merge, escalona para IA, gera relatório.

**Status:** O SemanticAnalyzer tem código real extenso. O AIResolver usa o mesmo padrão `echo '...' | claude --print --dangerously-skip-permissions`. O pipeline completo está implementado mas requer que o estado de "before/after" dos arquivos seja fornecido externamente.

---

## Recovery System (Rollback Handler)

O `RollbackHandler` opera sobre `TransactionManager` (arquivo separado). Suporta:

- **undoLast()** — busca última transação, exibe detalhes, pede confirmação (interativa via `inquirer`), chama `transactionManager.rollbackTransaction()`
- **selectiveRollback()** — cria nova transação de rollback para operações específicas
- **createBackup()** — copia arquivo para `.aiox-core/.backups/{componentType}/{name}.{timestamp}.backup`
- **restoreFromBackup()** — lê backup e sobrescreve target
- **cleanupBackups()** — deleta backups com mais de N dias (padrão: 30)

**Observação importante:** O `RollbackHandler` (`development/scripts/rollback-handler.js`) é um sistema de rollback para **criação/modificação de componentes AIOX** (tasks, agents, workflows), não um rollback do build autônomo. O build autônomo usa git worktree como mecanismo de isolamento/rollback.

---

## Classificação: REAL vs ASPIRACIONAL

| Componente | Status | Justificativa |
|---|---|---|
| Build Orchestrator — pipeline de 8 fases | 75% REAL | Fases existem com código funcional; WORKTREE/MERGE/CLEANUP são feature-gated por dependência externa |
| Build Orchestrator — runClaudeCLI() | REAL | Comando spawn real com `--print --dangerously-skip-permissions` |
| Build Orchestrator — generatePlan() | STUB | Regex de ACs; comentário "For now" no código; zero análise de IA |
| Build Orchestrator — validateSubtaskResult() | ASPIRACIONAL | Verifica strings "error: failed" e "test failed" no stdout do Claude — heurística ingênua |
| Autonomous Build Loop — estrutura de loop | REAL | Iteração funcional com retry, timeout, skip de completados, state persistence |
| Autonomous Build Loop — performSelfCritique() | STUB VAZIO | Retorna objeto com 4 arrays vazios; log imprime "analyzing failure..." sem fazer nada |
| Autonomous Build Loop — executeSubtask() sem executor | STUB | Retorna `{success: true}` trivialmente — apenas para testes unitários |
| Build State Manager | REAL | Persistência de estado, checkpoints, resume, detecção de abandono — tudo funcional |
| Context Injector | 60% REAL | Leitura de package.json e codebase-map é real; Memory/Gotchas/Decisions são feature-gated e podem ser null |
| Subagent Dispatcher — roteamento | REAL | Lógica de resolução de agente por tipo/tags/description funcional |
| Subagent Dispatcher — modos paralelos | ASPIRACIONAL | Código existe mas requer `AIProviderFactory` e Gemini configurados; path default é Claude-only |
| Parallel Executor | REAL | Lógica de `Promise.allSettled` e seleção de resultado funcional; mas sem executores reais injetados, é inutilizável |
| Wave Executor | 70% REAL | Chunking e execução paralela real; depende de `WaveAnalyzer` externo para planejamento de waves |
| Rate Limit Manager | REAL | Exponential backoff, jitter, throttle preventivo — código completo e correto |
| Result Aggregator | REAL | Detecção de conflitos por arquivo, métricas, relatório markdown — funcional |
| Semantic Merge Engine | 80% REAL | Parser semântico real; AIResolver funcional; pipeline completo; mas integração com build flow não está feita |
| Parallel Monitor | REAL | Tracking de waves/tasks, broadcast WebSocket (ws não vem configurado), histórico — funcional |
| Rollback Handler | REAL | Sistema de backup/restore de arquivos funcional; mas é para componentes AIOX, não para builds autônomos |

**Estimativa global:**
- **55% código real funcional** — estrutura de execução, state management, rate limiting, aggregation
- **25% prompt engineering** — o trabalho real de implementação é delegado ao Claude via `--print --dangerously-skip-permissions`
- **20% stub/aspiracional** — geração de plano, self-critique, parallel providers, integração de memories

---

## Dependências Externas Críticas (Feature-Gated)

Todos carregados com `try/catch`; ausência não causa erro, apenas desativa funcionalidade:

| Dependência | Path | Funcionalidade |
|---|---|---|
| `WorktreeManager` | `infrastructure/scripts/worktree-manager` | Fases WORKTREE, MERGE, CLEANUP |
| `GotchasMemory` | `core/memory/gotchas-memory` | Contexto de gotchas no prompt |
| `RecoveryTracker` | `infrastructure/scripts/recovery-tracker` | Rastreamento de tentativas |
| `StuckDetector` | `infrastructure/scripts/stuck-detector` | Detecção de build travado |
| `AIProviderFactory` | `infrastructure/integrations/ai-providers` | Suporte a Gemini e modos paralelos |
| `WaveAnalyzer` | `workflow-intelligence/engine/wave-analyzer` | Planejamento de waves paralelas |
| `MemoryQuery` | `core/memory/memory-query` | Contexto de memória no prompt |
| `SessionMemory` | `core/memory/session-memory` | Decisões recentes no prompt |

---

## CLI Flags Disponíveis

### build-orchestrator
```
build-orchestrator <story-id> [options]
  --dry-run             Simula sem executar
  --no-merge            Pula fase de merge
  --keep-worktree       Não limpa worktree após build
  --no-worktree         Executa no diretório principal
  --no-qa               Pula fase de QA
  --verbose, -v         Output verboso
  --timeout <ms>        Timeout global (padrão: 2700000 = 45min)
```

### autonomous-build-loop
```
autonomous-build-loop <command> <story-id> [options]
  run/resume/status
  --max-iterations <n>  Máx iterações por subtask (padrão: 10)
  --timeout <ms>        Timeout global (padrão: 1800000 = 30min)
  --no-self-critique    Desativa self-critique
  --no-verification     Desativa verificação
  --pause-on-failure    Pausa em primeiro erro
  --worktree            Executa em worktree isolada
  --no-worktree-cleanup Mantém worktree após sucesso
  --verbose, -v
  --plan <path>         Caminho para plano de implementação
```
