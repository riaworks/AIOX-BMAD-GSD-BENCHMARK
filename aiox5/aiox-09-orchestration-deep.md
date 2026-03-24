# AIOX V5 — Sistema de Orquestração: Análise de Código Profunda

> Análise por engenharia reversa. Data: 2026-03-13.

---

## Inventário de Arquivos

| Arquivo | Linhas | Status | Descrição |
|---|---|---|---|
| `index.js` | 323 | REAL | Barrel de exports — agrega todos os módulos de orquestração |
| `master-orchestrator.js` | 1542 | REAL | Máquina de estados ADE, executa pipeline Epics 3→4→6 |
| `workflow-orchestrator.js` | 907 | REAL | Executa workflows YAML multi-agente com pre-flight detection |
| `recovery-handler.js` | 721 | REAL | Recovery automático com 5 estratégias classificadas por tipo de erro |
| `bob-orchestrator.js` | 1031 | REAL | Entry point do Projeto Bob, árvore de decisão por estado do projeto |
| `terminal-spawner.js` | 1043 | REAL | Spawna agentes via `pm.sh`, com fallback inline e detecção de ambiente |
| `workflow-executor.js` | 1180 | REAL | Executa development cycle (validation → dev → self_healing → qa → push) |
| `session-state.js` | 877 | REAL | Persistência de sessão em YAML (`docs/stories/.session-state.yaml`) |
| `lock-manager.js` | 326 | REAL | Locks baseados em arquivo com PID/TTL, previne execução concorrente |
| `bob-status-writer.js` | 481 | REAL | Escreve `bob-status.json` para dashboard via atomic writes |
| `bob-surface-criteria.yaml` | 272 | REAL | Critérios codificados (C001-C007) para surfacing ao humano |
| `agent-invoker.js` | 611 | REAL | Interface para invocar agentes por nome com timeout e retry |
| `skill-dispatcher.js` | 363 | REAL | Mapeia agent IDs para AIOX Skills (`AIOX:agents:*`) |
| `parallel-executor.js` | 225 | REAL | Execução paralela de fases com controle de concorrência (max 3) |

**Total**: 10.402 linhas de código de orquestração.

---

## MasterOrchestrator

### Descrição Geral

O `MasterOrchestrator` é o componente central do "ADE" (Autonomous Development Engine) — Epic 0. Coordena a execução sequencial dos Epics 3 (Spec Pipeline), 4 (Execution Engine) e 6 (QA Loop). O Epic 5 (Recovery System) é acionado sob demanda em falhas.

### Máquina de Estados (OrchestratorState)

```
INITIALIZED → READY → IN_PROGRESS → COMPLETE
                                  ↘
                  BLOCKED ←→ IN_PROGRESS
                  BLOCKED → READY (ao resumir)
                  BLOCKED → COMPLETE (se recuperado)
```

**Estados**:

| Estado | Descrição | Transições permitidas |
|---|---|---|
| `INITIALIZED` | Recém construído, antes de `initialize()` | READY, BLOCKED |
| `READY` | Pre-flight concluído, pronto para executar | IN_PROGRESS, BLOCKED |
| `IN_PROGRESS` | Executando epics | COMPLETE, BLOCKED, IN_PROGRESS (multi-epic) |
| `BLOCKED` | Falha ou requer intervenção humana | READY, IN_PROGRESS, COMPLETE |
| `COMPLETE` | Pipeline finalizado com sucesso | (terminal — nenhuma transição) |

**EpicStatus** (status individual por epic):

| Status | Descrição |
|---|---|
| `PENDING` | Aguardando execução |
| `IN_PROGRESS` | Sendo executado agora |
| `COMPLETED` | Executado com sucesso |
| `FAILED` | Falhou |
| `SKIPPED` | Pulado (já estava completo em resume) |

### Epics Configurados

| Epic | Nome | Executor | OnDemand |
|---|---|---|---|
| 3 | Spec Pipeline | `Epic3Executor` | false — sempre executa |
| 4 | Execution Engine | `Epic4Executor` | false — sempre executa |
| 5 | Recovery System | `Epic5Executor` | **true** — apenas em falhas |
| 6 | QA Loop | `Epic6Executor` | false — sempre executa |

**Sequência do pipeline**: 3 → 4 → 6 (5 é acionado dentro do recovery handler)

### Persistência de Estado

Estado salvo em `.aiox/master-orchestrator/{storyId}.json` após cada epic. Permite resume de ponto de falha:

```javascript
// resumeFromEpic(epicNum) filtra epics já completos e executa o restante
async resumeFromEpic(fromEpic) {
  if (this._state === OrchestratorState.BLOCKED) {
    this._transitionTo(OrchestratorState.READY, { action: 'resume', fromEpic });
  }
  return this.executeFullPipeline();
}
```

### Componentes Internos Instanciados

- `TechStackDetector` — Detecta stack do projeto (database, frontend, TypeScript) via filesystem
- `RecoveryHandler` — Gerencia recovery de falhas por epic
- `GateEvaluator` — Avalia quality gates entre epics
- `AgentInvoker` — Invoca agentes para tasks específicas
- `DashboardIntegration` — Integração opcional com dashboard (autoUpdate: false por padrão em testes)

---

## RecoveryHandler

### Descrição

Gerencia recovery automático de falhas de epic com 5 estratégias distintas, detecção de loops circulares, e escalação para humano após `maxRetries` (padrão: 3).

### Estratégias de Recovery (RecoveryStrategy)

| Estratégia | Quando usada | Ação real |
|---|---|---|
| `RETRY_SAME_APPROACH` | Erros transientes (timeout, network) ou < 2 tentativas | Define `shouldRetry = true`, sem alteração de estado |
| `ROLLBACK_AND_RETRY` | State corruption, circular approach detectado, 2+ falhas | Chama `RollbackManager.rollback()` (lazy-loaded), depois `shouldRetry = true` |
| `SKIP_PHASE` | Erros de configuração em epic não-crítico | Define `skipped = true`, pipeline continua |
| `ESCALATE_TO_HUMAN` | Max retries atingido, erro fatal, muitas falhas consecutivas | Gera relatório JSON em `.aiox/escalations/`, emite evento `escalation` |
| `TRIGGER_RECOVERY_WORKFLOW` | Dependency errors (module not found) | Chama `orchestrator.executeEpic(5)` — Epic Recovery System |

### Classificação de Erros

```javascript
// Detecção por regex no message de erro
'transient'     → timeout, ECONNREFUSED, network, fetch failed
'state'         → state corrupt, inconsistent, invalid state
'configuration' → config missing, env not set
'dependency'    → cannot find module, module not found
'fatal'         → fatal, critical, out of memory, heap overflow
'unknown'       → fallback: retry < 2 vezes, depois rollback
```

### Módulos Externos (lazy-loaded)

O RecoveryHandler tenta carregar módulos externos que podem não existir:
- `StuckDetector` (`../../infrastructure/scripts/stuck-detector`) — detecta loops circulares
- `RollbackManager` (`../../infrastructure/scripts/rollback-manager`) — gerencia rollback de arquivos
- `RecoveryTracker` (`../../infrastructure/scripts/recovery-tracker`) — rastreia histórico de recovery

**Graceful degradation**: Se os módulos não existirem, o recovery continua sem eles (com log de aviso).

### Epics Críticos

Epics 3 e 4 são críticos — falha deles na estratégia `SKIP_PHASE` é substituída por `ESCALATE_TO_HUMAN`.

---

## Projeto Bob

O "Projeto Bob" é o sistema de orquestração autônoma de desenvolvimento de projetos completos. Bob é o agente @pm que age como PM autônomo. Os componentes foram desenvolvidos nas Epics 11 e 12.

### BobOrchestrator

**Arquivo**: `bob-orchestrator.js` — 1031 linhas

**Propósito**: Entry point principal. Detecta o estado do projeto e roteia para o workflow apropriado. Filosofia: "Router, not God Class" (PRD §3.7).

#### Detecção de Estado do Projeto (detectProjectState)

Implementado como if/else puro — sem LLM:

```javascript
// Verificação determinística via filesystem
if (!hasPackageJson && !hasGit && !hasDocs) → GREENFIELD
if (!configExists) → NO_CONFIG
if (!hasArchDocs) → EXISTING_NO_DOCS   // → Brownfield
return EXISTING_WITH_DOCS               // → Projeto maduro
```

| Estado | Condição | Roteamento |
|---|---|---|
| `GREENFIELD` | sem package.json, .git, docs/ | `GreenfieldHandler.handle()` |
| `NO_CONFIG` | sem config AIOX | Mensagem de onboarding, `run_aiox_init` |
| `EXISTING_NO_DOCS` | tem código, sem docs/architecture | `BrownfieldHandler.handle()` |
| `EXISTING_WITH_DOCS` | projeto configurado com docs | Pergunta objetivo ao usuário |

#### Fluxo Principal (`orchestrate()`)

1. Detecta toggle de modo educativo na entrada do usuário (regex PT/EN)
2. Adquire lock de orquestração (`LockManager.acquireLock('bob-orchestration')`)
3. Inicia painel de observabilidade CLI (`ObservabilityPanel.start()`)
4. Inicializa `BobStatusWriter` (escreve `bob-status.json`)
5. Roda limpeza de dados stale (`DataLifecycleManager.runStartupCleanup()`)
6. Detecta estado do projeto (`detectProjectState()`)
7. Verifica sessão existente (oferece resume)
8. Roteia para handler apropriado (`_routeByState()`)
9. Para painel e completa status writer
10. Libera lock

#### Callbacks de Observabilidade

Configura callbacks em `WorkflowExecutor` e `GreenfieldHandler` para:
- `onPhaseChange` → atualiza painel CLI + `bob-status.json` + WebSocket (dashboard)
- `onAgentSpawn` → atualiza agente atual no painel
- `onTerminalSpawn` → adiciona terminal ao painel

#### Modo Educativo (Story 12.7)

Toggle por comando natural de linguagem (PT/EN):
```
"ativa modo educativo" | "modo educativo on" | "educational mode on"
"desativa modo educativo" | "modo educativo off" | "educational mode off"
```

Persiste em sessão ou permanentemente no user config (L5).

---

### TerminalSpawner

**Arquivo**: `terminal-spawner.js` — 1043 linhas

**Propósito**: Spawna agentes em terminais separados via `pm.sh` para manter isolamento de contexto.

#### Arquitetura de Spawn

O TerminalSpawner delega a execução real para um shell script `pm.sh`:

```
PATH: .aiox-core/scripts/pm.sh
```

**Importante**: O arquivo `pm.sh` **não está incluído no módulo de orquestração**. O spawner apenas chama `bash pm.sh <agent> <task> [params] [--context file.json]`.

#### Detecção de Ambiente (detectEnvironment)

Detecta automaticamente o ambiente de execução e escolhe estratégia:

| Ambiente | Detecção | Suporta Terminal Visual |
|---|---|---|
| `CI` | `CI=true`, `GITHUB_ACTIONS`, `GITLAB_CI`, etc. | NÃO — usa inline |
| `DOCKER` | `/.dockerenv`, cgroup com docker/containerd | NÃO — usa inline |
| `SSH` | `SSH_CLIENT`, `SSH_TTY`, `SSH_CONNECTION` | NÃO — usa inline |
| `VSCODE` | `TERM_PROGRAM=vscode`, `VSCODE_PID` | NÃO — usa inline |
| `NATIVE_TERMINAL` | default (Windows, macOS, Linux nativo) | SIM |

#### Dois Modos de Execução

**1. Visual Terminal (spawnAgent)**:
- Executa `bash pm.sh <agent> <task>` via `execSync`
- `pm.sh` abre um terminal separado (xterm, Windows Terminal, etc.)
- Output é escrito em arquivo temporário (`aiox-output-*.md`)
- Lock file (`aiox-lock-*`) indica que processo está rodando
- `pollForOutput()` monitora o lock file a cada 500ms
- Retry automático 3x em falha; fallback para inline

**2. Inline (spawnInline)**:
- Executa `bash pm.sh <agent> <task>` via `spawn()` (child_process)
- Output capturado via pipe de stdout/stderr
- Env var `AIOX_INLINE_MODE=true` sinaliza para `pm.sh`
- Timeout de 5 minutos por padrão
- Cleanup automático de processos filhos em SIGINT/SIGTERM

#### Passagem de Contexto

```javascript
// Cria arquivo JSON temporário com contexto para o agente
const context = {
  story: 'path/to/story.md',
  files: ['src/index.js'],
  instructions: 'Texto adicional',
  metadata: {},
  createdAt: '2026-03-13T...',
};
// Arquivo: aiox-context-{timestamp}.json
// Passado via: bash pm.sh <agent> <task> --context /tmp/aiox-context-xxx.json
```

#### Limpeza de Processos

Registra handlers em `process.on('exit'|'SIGINT'|'SIGTERM'|'uncaughtException')` para:
- Remover lock files
- Enviar SIGTERM para processos filhos

#### OS Compatibility Matrix

Define testes obrigatórios (`must_pass`) e recomendados (`should_pass`):
- must_pass: macOS Sonoma (arm64/x64), Windows 11 WSL2, Ubuntu 22.04
- should_pass: Windows 10, macOS Ventura, Ubuntu 24.04

---

### WorkflowExecutor

**Arquivo**: `workflow-executor.js` — 1180 linhas

**Propósito**: Executa o ciclo de desenvolvimento completo (Development Cycle) story por story.

#### Fases do Development Cycle

```
1_validation  → Valida story e contexto
2_development → @dev implementa via TerminalSpawner
3_self_healing → @qa + CodeRabbit, máx 2 iterações
4_quality_gate → @qa executa gate formal
5_push        → @devops push + PR
6_checkpoint  → Human checkpoint (GO/PAUSE/REVIEW/ABORT)
```

#### Callbacks de Observabilidade (Story 12.6)

```javascript
// Registra callbacks para integração com BobOrchestrator
workflowExecutor.onPhaseChange((phase, storyId, executor) => { ... });
workflowExecutor.onAgentSpawn((agent, task) => { ... });
workflowExecutor.onTerminalSpawn((agent, pid, task) => { ... });
```

#### Integração com SessionState

Usa `SessionState` (ADR-011) como fonte única de verdade para estado do workflow:
- Salva estado a cada 5 minutos automaticamente (interval)
- Registra cada transição de fase: `ActionType.PHASE_CHANGE`
- Permite resume de onde parou após crash ou pausa

#### Timeouts

| Operação | Timeout |
|---|---|
| Workflow completo | 7.200.000 ms (2 horas) |
| Checkpoint (aguarda humano) | 1.800.000 ms (30 minutos) |
| Salvamento de estado | 300.000 ms (5 minutos, interval) |

---

### SessionState e LockManager

#### SessionState

**Arquivo**: `session-state.js` — 877 linhas

**Armazenamento**: `docs/stories/.session-state.yaml` (YAML, versionado como v1.2)

**Estrutura do estado**:
```yaml
session_state:
  version: "1.2"
  last_updated: "2026-03-13T..."
  epic:
    id: "EPIC-12"
    title: "Projeto Bob"
    total_stories: 13
  progress:
    current_story: "12.3"
    stories_done: ["12.1", "12.2"]
    stories_pending: ["12.3", "12.4", ...]
  workflow:
    current_phase: "development"
    attempt_count: 0
    phase_results: {}
    started_at: "..."
  git:
    branch: "feature/bob-orchestrator"
  session_overrides:
    educational_mode: true
```

**Detecção de Crash**: Se `last_updated` está há mais de 30 minutos (`CRASH_THRESHOLD_MINUTES`), considera crash.

**Opções de Resume** (ResumeOption):
1. `continue` — Continua da fase onde pausou
2. `review` — Mostra resumo detalhado, re-prompt
3. `restart` — Recomeça a story do início
4. `discard` — Apaga sessão, começa do zero

**Migração de legacy**: Auto-migra estado do diretório antigo `.aiox/workflow-state/` para o novo formato.

#### LockManager

**Arquivo**: `lock-manager.js` — 326 linhas

**Armazenamento**: `.aiox/locks/{resource}.lock` (YAML)

**Schema do lock file**:
```yaml
pid: 12345
owner: bob-orchestrator
created_at: "2026-03-13T..."
ttl_seconds: 300
resource: bob-orchestration
```

**Detecção de locks stale**:
- TTL expirado (criado há mais de `ttl_seconds` segundos)
- PID morto (`process.kill(pid, 0)` lança erro → processo não existe)

**Proteção contra race condition**: Usa `fs.writeFile(path, data, { flag: 'wx' })` (cria novo arquivo, falha se já existir). Em EEXIST, retenta.

---

### BobStatusWriter

**Arquivo**: `bob-status-writer.js` — 481 linhas

**Propósito**: Escreve `bob-status.json` em `.aiox/dashboard/` para consumo pelo dashboard web.

**Escrita atômica**: Escreve em arquivo temporário + rename para evitar leitura parcial:
```javascript
// Temp file → rename (atômico no mesmo filesystem)
await fs.writeFile(tmpPath, JSON.stringify(status), 'utf8');
await fs.rename(tmpPath, statusPath);
```

**Schema** (BOB_STATUS_VERSION: "1.0"):
- `orchestration` — estado ativo, epic_id, current_story
- `pipeline` — stages, current_stage, story_progress, completed_stages
- `current_agent` — id, name, task, reason, started_at
- `active_terminals` — array de terminais ativos com PID
- `educational` — modo educativo, trade-offs, reasoning

---

### BobSurfaceCriteria

**Arquivo**: `bob-surface-criteria.yaml` — 272 linhas

**Propósito**: Define critérios codificados (sem LLM) para quando Bob deve "subir à superfície" e pedir decisão humana.

**7 Critérios** (avaliados em ordem de prioridade):

| Critério | ID | Condição | Bypass em YOLO | Severidade |
|---|---|---|---|---|
| Destructive Action | C005 | `action_type IN destructive_actions` | **NÃO** | critical |
| Risk Threshold | C002 | `risk_level == 'HIGH'` | sim | critical |
| Consecutive Errors | C004 | `errors_in_task >= 2` | **NÃO** | error |
| Cost Threshold | C001 | `estimated_cost > 5` (USD) | sim | warning |
| Scope Change | C006 | `requested_scope > approved_scope` | sim | warning |
| Multiple Options | C003 | `valid_options_count >= 2` | **NÃO** | info |
| External Dependency | C007 | `requires_api_key OR ...` | sim | info |

**Ações destrutivas que sempre requerem confirmação**:
`delete_files, drop_table, drop_database, force_push, rm_rf, truncate, reset_hard, clean_f, format_disk`

---

### AgentInvoker

**Arquivo**: `agent-invoker.js` — 611 linhas

**Propósito**: Interface de alto nível para invocar agentes por nome durante a orquestração.

**Agentes suportados**: `pm, architect, analyst, dev, qa, devops, po`

**Funcionalidades**:
- Timeout configurável (padrão: 5 minutos)
- Retry em falhas transientes (padrão: 3x)
- Validação de output após execução
- Log de auditoria de todas invocações (array `invocations` em memória)

**Limitação crítica**: A função `executor` que realmente chama o agente deve ser injetada externamente (`options.executor`). Se não for fornecida, o invoker não tem mecanismo de execução próprio — depende do código chamador fornecer a implementação.

---

### SkillDispatcher

**Arquivo**: `skill-dispatcher.js` — 363 linhas

**Propósito**: Mapeia agent IDs para nomes de AIOX Skills e constrói payloads de dispatch.

**Mapeamento agente → skill**:
```
architect  → AIOX:agents:architect
dev        → AIOX:agents:dev
qa         → AIOX:agents:qa
devops     → AIOX:agents:devops
pm         → AIOX:agents:pm
...
```

Skills correspondem a arquivos em `.claude/commands/AIOX/agents/` — os "skills" do Claude Code.

**Personas dos agentes** (usadas para formatação de log):

| Agent | Persona | Título |
|---|---|---|
| architect | Aria | System Architect |
| dev | Dex | Senior Developer |
| qa | Quinn | QA Guardian |
| devops | Gage | DevOps Engineer |
| pm | Priya | Project Manager |
| po | Oscar | Product Owner |
| sm | Sam | Scrum Master |
| analyst | Alex | Business Analyst |
| aiox-master | Orion | Master Orchestrator |

**Parsing de output**: Tenta JSON block em markdown → JSON puro → plain text. Output normalizado em `SkillResult` com `status`, `output_path`, `summary`, `findings`.

---

### ParallelExecutor

**Arquivo**: `parallel-executor.js` — 225 linhas

**Propósito**: Execução paralela de fases com controle de concorrência.

**Concorrência máxima**: 3 tarefas simultâneas (configurável, range 1-10).

**Mecanismo**: `Promise.allSettled()` + controle de pool via `Promise.race(executing)`.

**Limitação**: O método `cancelAll()` apenas marca tarefas como `cancelled` no mapa interno — não pode realmente cancelar Promises em execução (JavaScript não tem cancelamento de Promise nativo).

---

## WorkflowOrchestrator

**Arquivo**: `workflow-orchestrator.js` — 907 linhas

**Propósito**: Executa workflows YAML multi-agente (ex.: `brownfield-discovery.yaml`, `greenfield-fullstack.yaml`).

### Fluxo de Execução

1. **Pre-flight (Phase 0)**: `TechStackDetector.detect()` — detecta DB, frontend, backend, TypeScript via filesystem
2. **Group phases**: Separa fases paralelas das sequenciais (conforme `orchestration.parallel_phases` no YAML)
3. **Execute groups**: Para cada grupo, paralelo via `Promise.allSettled` ou sequencial via `for` loop
4. **Per phase**:
   a. Avalia condição da fase via `ConditionEvaluator` (baseado em `TechStackProfile`)
   b. Verifica dependências (arquivos requeridos existem?)
   c. `preparePhase()` — cria diretórios, verifica pre-conditions (determinístico, sem AI)
   d. Constrói prompt via `SubagentPromptBuilder`
   e. Constrói payload via `SkillDispatcher.buildDispatchPayload()`
   f. **Dispatch**: Chama `options.dispatchSubagent(payload)` — função injetada externamente
   g. `validatePhaseOutput()` — verifica arquivos criados, executa checklists (determinístico)
   h. Salva resultado no `ContextManager`

### Confidence Gate

Ao final do workflow, avalia `deliveryConfidence.score` (calculado pelo ContextManager) contra threshold:
- Padrão: 70% (configurável via `AIOX_DELIVERY_CONFIDENCE_THRESHOLD` env)
- Se score < threshold: status = `failed_confidence_gate`

### Determinismo

O WorkflowOrchestrator é explicitamente "determinístico" nas operações de arquivo e diretorios (comentários `// DETERMINISTIC` no código). A dependência de AI está apenas no dispatch para subagentes.

---

## Classificação Final

| Componente | Status | Detalhes |
|---|---|---|
| `MasterOrchestrator` | REAL | Máquina de estados completa, persistência, recovery integration |
| `WorkflowOrchestrator` | REAL | Pre-flight detection funcional, phase grouping, confidence gate |
| `RecoveryHandler` | REAL | 5 estratégias com classificação de erro por regex, lazy-loading de módulos externos |
| `BobOrchestrator` | REAL | Decision tree determinística, educational mode, session management |
| `TerminalSpawner` | REAL (depende de pm.sh) | Código completo mas runtime depende de `pm.sh` externo não visto |
| `WorkflowExecutor` | REAL | 6 fases, callbacks de observabilidade, integration com SessionState |
| `SessionState` | REAL | Persistência YAML completa, migração de legacy, detecção de crash |
| `LockManager` | REAL | Locks com PID/TTL, detecção de stale, proteção contra race condition |
| `BobStatusWriter` | REAL | Atomic writes, schema completo, integração dashboard |
| `AgentInvoker` | REAL (executor externo requerido) | Estrutura completa, mas executor real deve ser injetado |
| `SkillDispatcher` | REAL | Mapeamento completo, parsing de output normalizado |
| `ParallelExecutor` | REAL | Pool de concorrência funcional, cancelAll() é fake por limitação JS |
| `SurfaceCriteria` | REAL | 7 critérios codificados em YAML, avaliação determinística |

---

## Conclusão: Maturidade do Sistema de Orquestração

### Pontos Fortes

**1. Arquitetura bem estruturada**: O sistema segue claramente o princípio de separação de responsabilidades. Cada componente tem responsabilidade única e bem definida. O `BobOrchestrator` age como roteador, não como Deus — delega para handlers especializados.

**2. Determinismo onde importa**: As decisões de roteamento (detectProjectState, SurfaceCriteria) são implementadas como código determinístico (if/else, regex, filesystem checks) — sem dependência de raciocínio LLM para decisões críticas de fluxo.

**3. Observabilidade completa**: A integração entre WorkflowExecutor → BobOrchestrator → ObservabilityPanel → BobStatusWriter é bem orquestrada via callbacks. CLI First é arquiteturalmente respeitado (painel CLI independente do dashboard).

**4. Recovery robusto**: RecoveryHandler com 5 estratégias, classificação de erros por regex, detecção de loops circulares, escalação automática após maxRetries.

**5. Persistência resiliente**: SessionState persiste contexto completo permitindo resume após crash. LockManager previne execução concorrente com detecção de processos mortos.

### Limitações Identificadas

**1. Dependência crítica de `pm.sh` ausente**: O `TerminalSpawner` depende completamente de um script `pm.sh` que não está no módulo de orquestração. Sem esse script, o spawn de agentes em terminais separados falha. O fallback inline também depende do mesmo script.

**2. AgentInvoker requer executor externo**: A classe `AgentInvoker` não executa agentes por conta própria — a função `executor` deve ser injetada. Sem injeção, o invoker não funciona.

**3. Epic Executors são stubs**: O `MasterOrchestrator` carrega `Epic3Executor`, `Epic4Executor`, `Epic5Executor`, `Epic6Executor` do diretório `./executors/`. Esses executores existem como arquivos separados e podem ser stubs — a avaliação do gate pelo `GateEvaluator` inclusive tem lógica especial para "skip gate evaluation if result is from stub executor".

**4. Módulos de infraestrutura lazy-loaded podem não existir**: `StuckDetector`, `RollbackManager`, `RecoveryTracker` são carregados lazily e podem não estar presentes. O sistema degrada graciosamente mas perde funcionalidade de recovery avançado.

**5. dispatchSubagent requer injeção**: No `WorkflowOrchestrator`, a função `dispatchSubagent` deve ser injetada pelo chamador. Se não for fornecida, as fases retornam `status: 'pending_dispatch'` — o workflow executa a parte determinística mas não invoca realmente os agentes.

### Maturidade Geral

O sistema de orquestração é **substancialmente real e funcional para as partes de infraestrutura**: locks, sessions, status writing, surface criteria, skill dispatch e state management são código produção-ready.

A orquestração de alto nível (MasterOrchestrator pipeline, BobOrchestrator decision tree) é **real mas incompleta**: o código estrutural existe, mas a execução real de agentes depende de: (a) `pm.sh` script, (b) executor functions injetadas externamente, (c) Epic Executors que podem ser stubs.

**Veredicto**: O sistema é um **framework de orquestração sólido** com infraestrutura real de suporte. A camada de execução de agentes tem dependências externas não avaliadas nesta análise que determinam se o sistema funciona end-to-end na prática.
