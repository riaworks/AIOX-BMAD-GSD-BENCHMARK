# AIOX V5 — Topologia Completa e Fluxos de Execução

> Engenharia reversa baseada na leitura integral do código-fonte.
> Data: 2026-03-13
> Referências cruzadas: aiox-01 (Synapse), aiox-02 (ADE), aiox-03 (Constitution), aiox-09 (Orchestration)

---

## 1. Topologia do Sistema — 8 Camadas

```
╔══════════════════════════════════════════════════════════════════════════════════╗
║  CAMADA 8: HOOKS (JavaScript CJS — runtime, evento-driven)                     ║
║  ├── synapse-engine.cjs          [UserPromptSubmit] timeout 5s                  ║
║  ├── precompact-session-digest.cjs [PreCompact]     compacta contexto de sessão  ║
║  └── code-intel-pretool.cjs      [PreToolUse]       ⚠️ BUG: referencia .aios-core║
╠══════════════════════════════════════════════════════════════════════════════════╣
║  CAMADA 7: SYNAPSE ENGINE (JavaScript — injeção de contexto dinâmica)           ║
║  ├── hook-runtime.js     → engine.js → context-tracker.js → layer-processor.js ║
║  ├── L0: Constitution (ALWAYS_ON)                                               ║
║  ├── L1: Global rules  (ALWAYS_ON)                                              ║
║  ├── L2: Agent context (ativo quando @agente na sessão)                         ║
║  ├── L3: Workflow      (INATIVO por padrão — NOG-18)                            ║
║  ├── L4: Task          (INATIVO por padrão — NOG-18)                            ║
║  ├── L5: Squad         (INATIVO por padrão — NOG-18)                            ║
║  ├── L6: Keyword       (INATIVO por padrão — NOG-18)                            ║
║  └── L7: Star-commands (INATIVO por padrão — NOG-18)                            ║
╠══════════════════════════════════════════════════════════════════════════════════╣
║  CAMADA 6: RULES (Markdown estático — carregado pelo Claude Code)               ║
║  ├── .claude/CLAUDE.md                   (regras principais do projeto)         ║
║  ├── .claude/rules/agent-authority.md    (matriz de delegação)                  ║
║  ├── .claude/rules/agent-handoff.md      (protocolo de troca de agente)         ║
║  ├── .claude/rules/workflow-execution.md (4 workflows primários)                ║
║  ├── .claude/rules/mcp-usage.md          (regras de uso de MCPs)                ║
║  ├── .claude/rules/story-lifecycle.md    (transições de status de story)        ║
║  └── .claude/rules/ids-principles.md    (princípios do sistema IDS)             ║
╠══════════════════════════════════════════════════════════════════════════════════╣
║  CAMADA 5: AGENTS (Markdown — persona + comandos + MEMORY)                     ║
║  ├── @dev (Dex)           558 linhas  ~6.121 tokens  — implementação            ║
║  ├── @qa (Quinn)                      ~4.500 tokens  — qualidade e testes       ║
║  ├── @architect (Aria)                ~5.200 tokens  — decisões de arquitetura  ║
║  ├── @pm (Morgan)                     ~5.100 tokens  — orchestração + Bob Mode  ║
║  ├── @po (Pax)                        ~4.800 tokens  — validação de stories     ║
║  ├── @sm (River)          285 linhas  ~3.164 tokens  — criação de stories       ║
║  ├── @analyst (Alex)                  ~4.200 tokens  — pesquisa e análise       ║
║  ├── @data-engineer (Dara)            ~4.600 tokens  — banco de dados           ║
║  ├── @ux-design-expert (Uma)          ~4.100 tokens  — UX/UI design             ║
║  ├── @devops (Gage)                   ~4.900 tokens  — CI/CD, git push EXCLUSIVO║
║  ├── @squad-creator                   ~4.500 tokens  — criação de squads        ║
║  └── @aiox-master                     ~5.200 tokens  — governança do framework  ║
║  Total: 12 agentes × ~4.818 tokens médios = ~57.816 tokens total               ║
║  Replicados em 6 IDEs: .claude, .codex, .cursor, .gemini, .antigravity, .agent ║
╠══════════════════════════════════════════════════════════════════════════════════╣
║  CAMADA 4: EXECUTION ENGINE — ADE (JavaScript — autonomia)                     ║
║  ├── build-orchestrator.js      8 fases: INIT→WORKTREE→PLAN→EXECUTE→           ║
║  │                                        QA→MERGE→CLEANUP→REPORT              ║
║  ├── autonomous-build-loop.js   loop de subtarefas com retry (max 10)          ║
║  ├── subagent-dispatcher.js     roteamento de tarefas por tipo para agentes     ║
║  ├── build-state-manager.js     checkpoints + resume em build-state.json        ║
║  ├── context-injector.js        6 seções de contexto no prompt do Claude        ║
║  ├── semantic-merge-engine.js   merge semântico de arquivos (5 sub-componentes) ║
║  ├── wave-executor.js           execução paralela por ondas (max 4 simultâneas) ║
║  └── rate-limit-manager.js      exponential backoff + throttle preventivo       ║
╠══════════════════════════════════════════════════════════════════════════════════╣
║  CAMADA 3: ORCHESTRATION (JavaScript — Bob Mode + MasterOrchestrator)          ║
║  ├── master-orchestrator.js     epics 3→4→(5)→6, state machine, tech detection ║
║  ├── bob-orchestrator.js        decision tree, project state detection          ║
║  ├── workflow-executor.js       pipeline de 6 fases do ciclo de desenvolvimento ║
║  ├── terminal-spawner.js        delega para pm.sh (script externo), env detect  ║
║  ├── lock-manager.js            mutex para evitar orquestrações concorrentes    ║
║  ├── recovery-handler.js        4 estratégias: RETRY/ROLLBACK/SKIP/ESCALATE    ║
║  ├── gate-evaluator.js          quality gates entre epics                       ║
║  ├── agent-invoker.js           invocação de agentes para epics                 ║
║  ├── session-state.js           persistência de sessão Bob em .aiox/            ║
║  └── executors/epic-3-6.js      implementações específicas de cada epic        ║
╠══════════════════════════════════════════════════════════════════════════════════╣
║  CAMADA 2: TASKS / WORKFLOWS (YAML/Markdown — receitas declarativas)           ║
║  ├── 204 tasks em .aiox-core/development/tasks/  (14 categorias)               ║
║  ├── 14 workflows em .aiox-core/development/workflows/                          ║
║  │   ├── story-development-cycle.yaml   (ciclo principal)                       ║
║  │   ├── qa-loop.yaml                   (review-fix iterativo, max 5 rounds)    ║
║  │   ├── spec-pipeline.yaml             (6 fases, 3 classes de complexidade)    ║
║  │   └── brownfield-discovery.yaml      (10 fases para legado)                  ║
║  └── 5 team configs (all, fullstack, ide-minimal, no-ui, qa-focused)           ║
╠══════════════════════════════════════════════════════════════════════════════════╣
║  CAMADA 1: CONSTITUTION (Markdown — governança declarativa)                    ║
║  ├── Artigo I:   CLI First           [NON-NEGOTIABLE] enforcement: prompt texto  ║
║  ├── Artigo II:  Agent Authority     [NON-NEGOTIABLE] enforcement: hook git      ║
║  ├── Artigo III: Story-Driven Dev    [MUST]           enforcement: prompt texto  ║
║  ├── Artigo IV:  No Invention        [MUST]           enforcement: prompt texto  ║
║  ├── Artigo V:   Quality First       [MUST]           enforcement: prompt texto  ║
║  └── Artigo VI:  Absolute Imports    [SHOULD]         enforcement: ESLint (REAL) ║
╚══════════════════════════════════════════════════════════════════════════════════╝
```

**Notas arquiteturais:**
- Camadas 6-8 operam no processo do Claude Code (hooks, rules, injeção de contexto).
- Camadas 1-5 operam como contexto interpretado pelo modelo LLM.
- Camadas 3-4 criam subprocessos `claude --print` (processos filhos independentes).
- A separação entre camada 6 (rules estáticas carregadas pelo Claude Code) e camada 7 (Synapse Engine — injeção dinâmica via hook) é a distinção mais importante da arquitetura.

---

## 2. Fluxo 1 — Prompt Simples (sem agente ativo)

```
Usuário digita: "Qual é a capital do Brasil?"
        │
        ▼
[Claude Code — evento UserPromptSubmit]
        │ stdin JSON:
        │ { cwd, session_id, prompt: "Qual é a capital...", ... }
        │
        ▼
.claude/hooks/synapse-engine.cjs                   [timeout: 5s]
        │
        ├─ readStdin() → parse JSON
        ├─ resolveHookRuntime(input)
        │     ├─ verifica existência de .synapse/
        │     ├─ loadSession(sessionId) → { prompt_count: 3, active_agent: {id: null} }
        │     └─ new SynapseEngine(synapsePath)
        │
        ▼
engine.js.process(prompt, session)
        │
        ├─ 1. estimateContextPercent(promptCount=3)
        │       usedTokens = 3 × 1500 × 1.2 = 5.400
        │       contextPercent = 100 - (5.400 / 200.000 × 100) = 97,3%
        │
        ├─ 2. calculateBracket(97,3%) → FRESH
        │
        ├─ 3. activeLayers = [0, 1, 2]             ← NOG-18 (sempre fixo)
        │
        ├─ 4. buildLayerContext(...)
        │
        ├─ 5. LOOP de layers:
        │       ├─ L0: l0-constitution.js           [timeout: 5ms]
        │       │     → carrega .synapse/constitution
        │       │     → retorna 6 artigos da Constitution (~200 tokens)
        │       │
        │       ├─ L1: l1-global.js                 [timeout: 10ms]
        │       │     → carrega .synapse/global + .synapse/context (FRESH rules)
        │       │     → retorna regras globais + regras de bracket (~300 tokens)
        │       │
        │       └─ L2: l2-agent.js                  [timeout: 15ms]
        │             → session.active_agent.id = null
        │             → retorna null (sem agente ativo)
        │
        ├─ 6. MemoryBridge: NÃO ativado (bracket FRESH)
        │
        ├─ 7. _persistHookMetrics() → fire-and-forget
        │
        └─ 8. formatter.js → monta XML
                │
                ▼
        <synapse-rules>
          [CONTEXT BRACKET]
          CONTEXT BRACKET: [FRESH] (97.3% remaining)
          [FRESH] CONTEXT RULES:
            1. (regras de .synapse/global)
            2. (regras de .synapse/context)

          [CONSTITUTION] (NON-NEGOTIABLE)
            Artigo I: CLI First
            Artigo II: Agent Authority
            Artigo III: Story-Driven Development
            Artigo IV: No Invention
            Artigo V: Quality First
            Artigo VI: Absolute Imports

          [LOADED DOMAINS SUMMARY]
            [CONSTITUTION] active layer (6 rules)
        </synapse-rules>
        │
        ▼
stdout JSON → Claude Code injeta em additionalContext do prompt
        │
        ▼
updateSession() → persiste last_bracket=FRESH     [fire-and-forget]
        │
        ▼
Claude recebe prompt + contexto injetado
        │
        ▼
Claude responde: "Brasília"
```

**Tokens adicionados neste fluxo:** ~500-600 tokens (L0 + L1 apenas)
**Latência do hook:** < 5ms (I/O mínimo, sem agente, sem memory hints)

---

## 3. Fluxo 2 — Ativação de Agente (@dev)

```
Usuário digita: "@dev preciso implementar a autenticação JWT"
        │
        ▼
[UserPromptSubmit Hook] synapse-engine.cjs
        │
engine.js.process(prompt, session)
        │
        ├─ calculateBracket() → FRESH (hipótese: sessão nova)
        ├─ activeLayers = [0, 1, 2]
        │
        ├─ L0: Constitution → ~200 tokens
        ├─ L1: Global rules → ~300 tokens
        └─ L2: l2-agent.js
               │ session.active_agent.id = "dev"      ← agente ativo na sessão
               ├─ busca manifest por dominio com agentTrigger = "dev"
               ├─ localiza dominio AGENT_DEV → arquivo .synapse/agent-dev
               ├─ carrega regras do arquivo (~6.121 tokens do @dev agent.md)
               └─ verifica se alguma regra contém 'AUTH' (authority boundaries)
                    ─ retorna regras específicas do @dev
        │
        ▼
formatter.js monta XML com 3 seções:
  [CONTEXT BRACKET]     (~300 tokens)
  [CONSTITUTION]        (~200 tokens)
  [ACTIVE AGENT: @dev]  (~6.121 tokens)
  [LOADED DOMAINS SUMMARY]
        │
        ▼
Claude Code injeta no prompt
        │
        ▼
Claude assume persona de @dev (Dex):
  - Segue autoridade restrita (sem git push, sem gh pr create)
  - Referencia comandos *develop-story, *task, etc.
  - Responde com foco em implementação de código
        │
        ▼
PARALELAMENTE (Claude Code nativo, fora do Synapse):
  .claude/rules/ são carregadas automaticamente:
    - agent-authority.md    → regras de delegação
    - workflow-execution.md → 4 workflows primários
    - agent-handoff.md      → protocolo de troca de agente
    (carregadas pelo Claude Code, não pelo Synapse Engine)

HANDOFF (quando usuário troca de @dev para @qa):
  - @dev full persona (~6.121 tokens) DESCARTADA
  - Handoff artifact gerado (~379 tokens):
      { from_agent: "dev", to_agent: "qa",
        story_context: {...}, decisions: [...],
        files_modified: [...] }
  - @qa full persona (~4.500 tokens) CARREGADA
  - Resultado: ~4.879 tokens vs ~10.621 tokens sem handoff (54% de redução)
```

**Tokens adicionados com @dev:** ~6.621 tokens (L0 + L1 + L2-dev)
**Tokens adicionados sem agente:** ~500 tokens
**Overhead de ativação de agente:** ~6.121 tokens adicionais

---

## 4. Fluxo 3 — Build Autônomo Completo (*build story-id)

```
Usuário (ou @pm) dispara: *build STORY-42
        │
        ▼
build-orchestrator.js.run("STORY-42")
        │
        ╔═══════════════════════════════════════════════════╗
        ║  FASE 1: INIT                                     ║
        ║  ├─ busca docs/stories/ por "STORY-42"            ║
        ║  ├─ localiza arquivo story (glob + regex)         ║
        ║  └─ carrega GotchasMemory (feature-gated)         ║
        ╚═══════════════════════════════════════════════════╝
        │
        ╔═══════════════════════════════════════════════════╗
        ║  FASE 2: WORKTREE                                 ║
        ║  ├─ WorktreeManager.create("story-42-build")      ║
        ║  │   → git worktree add .worktrees/story-42 -b   ║
        ║  │     build/story-42                             ║
        ║  └─ [feature-gated: pula se WorktreeManager      ║
        ║       não disponível]                             ║
        ╚═══════════════════════════════════════════════════╝
        │
        ╔═══════════════════════════════════════════════════╗
        ║  FASE 3: PLAN                                     ║
        ║  ├─ tenta carregar plan/implementation.yaml       ║
        ║  │   (criado pelo @architect via spec-pipeline)   ║
        ║  └─ SE não existe → generatePlan() [STUB]         ║
        ║       ├─ lê story file                            ║
        ║       ├─ regex: /- \[ \] AC\d+:.*$/gm            ║
        ║       └─ cada AC não-marcado → uma subtask        ║
        ║          { id, description, files:[], verify:null}║
        ╚═══════════════════════════════════════════════════╝
        │
        ╔═══════════════════════════════════════════════════╗
        ║  FASE 4: EXECUTE                                  ║
        ║  AutonomousBuildLoop.executeLoop()                ║
        ║                                                   ║
        ║  for phase in plan.phases:                        ║
        ║    for subtask in phase.subtasks:                 ║
        ║      ╔═══════════════════════════════════════╗    ║
        ║      ║ executeSubtaskWithRetry(subtask)      ║    ║
        ║      ║                                       ║    ║
        ║      ║  iteration 1..10:                     ║    ║
        ║      ║   ├─ buildSubtaskPrompt()             ║    ║
        ║      ║   │   "You are implementing STORY-42" ║    ║
        ║      ║   │   "## Current Subtask"            ║    ║
        ║      ║   │   "## Instructions"               ║    ║
        ║      ║   │   "## Known Gotchas"              ║    ║
        ║      ║   │   "## Verification"               ║    ║
        ║      ║   │                                   ║    ║
        ║      ║   ├─ SPAWN SUBPROCESS:                ║    ║
        ║      ║   │   echo 'PROMPT' | claude \        ║    ║
        ║      ║   │     --print \                     ║    ║
        ║      ║   │     --dangerously-skip-permissions║    ║
        ║      ║   │                                   ║    ║
        ║      ║   ├─ aguarda stdout (timeout: 10min)  ║    ║
        ║      ║   ├─ validateSubtaskResult() [heurística]  ║
        ║      ║   │   → verifica "error: failed" no output ║
        ║      ║   │   → verifica "test failed" no output   ║
        ║      ║   │                                   ║    ║
        ║      ║   ├─ SE falhou E iteration < 10:      ║    ║
        ║      ║   │   performSelfCritique() [STUB]    ║    ║
        ║      ║   │   → retorna 4 arrays vazios       ║    ║
        ║      ║   │   → tenta novamente               ║    ║
        ║      ║   │                                   ║    ║
        ║      ║   └─ completeSubtask() → checkpoint   ║    ║
        ║      ║       → salva build-state.json        ║    ║
        ║      ╚═══════════════════════════════════════╝    ║
        ╚═══════════════════════════════════════════════════╝
        │
        ╔═══════════════════════════════════════════════════╗
        ║  FASE 5: QA                                       ║
        ║  execSync("npm run lint")       [não-bloqueante]  ║
        ║  execSync("npm test --          [BLOQUEANTE]      ║
        ║            --passWithNoTests")                    ║
        ║  execSync("npm run typecheck")  [não-bloqueante]  ║
        ╚═══════════════════════════════════════════════════╝
        │
        ╔═══════════════════════════════════════════════════╗
        ║  FASE 6: MERGE                                    ║
        ║  WorktreeManager.mergeToBase()  [feature-gated]  ║
        ║  → commit: "feat: implement STORY-42             ║
        ║             [autonomous build]"                   ║
        ╚═══════════════════════════════════════════════════╝
        │
        ╔═══════════════════════════════════════════════════╗
        ║  FASE 7: CLEANUP                                  ║
        ║  WorktreeManager.remove()       [feature-gated]  ║
        ║  → git worktree remove          (se !keepWorktree)║
        ╚═══════════════════════════════════════════════════╝
        │
        ╔═══════════════════════════════════════════════════╗
        ║  FASE 8: REPORT                                   ║
        ║  → gera plan/build-report-STORY-42.md            ║
        ║  → inclui: fases, erros, stats, checkpoints       ║
        ╚═══════════════════════════════════════════════════╝
        │
        ▼
Build completo (ou failed com estado salvo para resume)
```

**Timeouts:**
- Global: 45 min (via orchestrator) / 30 min (standalone)
- Por subtarefa: 10 min (via orchestrator) / 5 min (standalone)
- Por iteração: 10 por subtarefa (máx)

**Mecanismo de resume:**
```
build-orchestrator resume STORY-42
  → carrega build-state.json
  → lê completedSubtasks: ["1.1", "1.2"]
  → pula subtarefas já concluídas (Set de IDs)
  → continua do ponto de falha
```

---

## 5. Fluxo 4 — Modo Bob (usuário não-técnico → app completo)

```
Usuário digita para @pm: "Quero criar um app de gestão de tarefas"
        │
        ▼
@pm (Morgan) detecta intenção → chama BobOrchestrator
        │
        ▼
BobOrchestrator.orchestrate({ userGoal: "..." })
        │
        ├─ 1. detectEducationalModeToggle() → null (não é toggle)
        │
        ├─ 2. LockManager.acquireLock("bob-orchestration")
        │       → cria .aiox/locks/bob-orchestration.lock
        │       → SE já existe: retorna erro (outra orquestração ativa)
        │
        ├─ 3. ObservabilityPanel.start()
        │       → painel CLI em tempo real (modo MINIMAL ou DETAILED)
        │
        ├─ 4. DataLifecycleManager.runStartupCleanup()
        │       → remove dados obsoletos de .aiox/
        │
        ├─ 5. detectProjectState(projectRoot)
        │       │
        │       ├─ NO_CONFIG:           sem .aiox/ e sem docs/
        │       ├─ EXISTING_NO_DOCS:    .aiox/ existe, sem docs/stories/
        │       ├─ EXISTING_WITH_DOCS:  .aiox/ + docs/stories/ existem
        │       └─ GREENFIELD:          novo projeto sem histórico
        │
        ├─ 6. _checkExistingSession()
        │       → lê .aiox/session-state.json
        │       SE sessão existe:
        │         SurfaceChecker.shouldSurface() → pergunta ao usuário
        │         SE must_surface: retorna resume_prompt
        │
        └─ 7. _routeByState(projectState)
               │
               ├─ GREENFIELD / NO_CONFIG:
               │   GreenfieldHandler.handle()
               │     ├─ fase: "spec"    → WorkflowExecutor spawna @analyst
               │     ├─ fase: "design"  → WorkflowExecutor spawna @architect
               │     └─ fase: "build"   → WorkflowExecutor spawna @dev
               │
               └─ EXISTING_WITH_DOCS:
                   BrownfieldHandler.handle()
                     ├─ fase: "discovery"   → spawna @architect
                     ├─ fase: "assessment"  → spawna @data-engineer
                     └─ fase: "planning"    → spawna @pm

SPAWN DE AGENTES EM TERMINAIS (via TerminalSpawner):
        │
        ├─ detectEnvironment()
        │   ├─ CI/CD → supportsVisualTerminal: false
        │   ├─ Docker → supportsVisualTerminal: false
        │   ├─ SSH → supportsVisualTerminal: false
        │   ├─ VSCode → tipo: VSCODE
        │   └─ Terminal nativo → tipo: NATIVE_TERMINAL
        │
        └─ spawnAgent(agentId, task, projectRoot)
               → delega para pm.sh (script shell externo)
               → pm.sh abre terminal com claude --agent @agentId
               → poll por resultado via arquivo de status
               → timeout: 5 minutos (DEFAULT_TIMEOUT_MS)
               → retries: 3 (MAX_RETRIES)

CALLBACKS DE OBSERVABILIDADE (tempo real):
  workflowExecutor.onPhaseChange()
    → ObservabilityPanel.setPipelineStage()
    → BobStatusWriter.updatePhase() → .aiox/dashboard/bob-status.json
    → DashboardEmitter.emitBobPhaseChange() → WebSocket

  workflowExecutor.onAgentSpawn()
    → ObservabilityPanel.setCurrentAgent()
    → BobStatusWriter.updateAgent()

  workflowExecutor.onTerminalSpawn()
    → ObservabilityPanel.addTerminal()
    → DashboardEmitter.emitBobAgentSpawned()

SAÍDA:
  .aiox/dashboard/status.json         ← estado em tempo real
  .aiox/master-orchestrator/{id}.json ← estado persistido
  .aiox/logs/{story-id}.log           ← log completo
```

**Exit codes do *orchestrate:**
```
0 → Sucesso
1 → Pipeline falhou
2 → Bloqueado por quality gate
3 → Argumentos inválidos
```

**ProjectState enum (BobOrchestrator):**
```
NO_CONFIG          → sem .aiox/, sem docs/
EXISTING_NO_DOCS   → .aiox/ existe, sem docs/stories/
EXISTING_WITH_DOCS → .aiox/ + docs/stories/ presentes
GREENFIELD         → projeto novo sem histórico
```

---

## 6. Fluxo 5 — Recovery e Stuck Detection

```
MasterOrchestrator.executeFullPipeline()
        │
        ├─ executeEpic(3)  → Epic3Executor (Spec Pipeline)
        ├─ gate evaluation → GateEvaluator.evaluate()
        ├─ executeEpic(4)  → Epic4Executor (Execution Engine)
        │       │
        │       └─ FALHA no Epic 4
        │
        ▼
RecoveryHandler.handleEpicFailure(epicNum=4, error)
        │
        ├─ 1. registra attempt { number, timestamp, error, approach }
        │
        ├─ 2. _checkIfStuck(epicNum=4)
        │       StuckDetector.check(formattedAttempts)
        │       ├─ SE mesma "approach" repetida 2+ vezes → stuck = true
        │       │   reason: "circular approach detected"
        │       └─ SE não → stuck = false
        │
        ├─ 3. _selectRecoveryStrategy():
        │       │
        │       ├─ attempt >= maxRetries(3) E autoEscalate?
        │       │     → ESCALATE_TO_HUMAN
        │       │
        │       ├─ stuckResult.stuck E circular?
        │       │     → ROLLBACK_AND_RETRY
        │       │
        │       ├─ "gate failure" no error?
        │       │     → SKIP_PHASE
        │       │
        │       ├─ attempt == 1?
        │       │     → RETRY_SAME_APPROACH
        │       │
        │       └─ attempt >= 2?
        │             → TRIGGER_RECOVERY_WORKFLOW (Epic 5)
        │
        └─ 4. _executeRecoveryStrategy(strategy):
               │
               ├─ RETRY_SAME_APPROACH:
               │     → reexecuta o epic imediatamente
               │
               ├─ ROLLBACK_AND_RETRY:
               │     RollbackManager.rollbackToCheckpoint()
               │     → git reset para último checkpoint
               │     → reexecuta com approach diferente
               │
               ├─ SKIP_PHASE:
               │     → marca epic como SKIPPED
               │     → continua para próximo epic
               │     → registra skip nas insights
               │
               ├─ TRIGGER_RECOVERY_WORKFLOW:
               │     → ativa Epic5Executor (onDemand: true)
               │     → Epic 5: Recovery System
               │
               └─ ESCALATE_TO_HUMAN:
                     → para o pipeline
                     → emite evento 'escalation'
                     → estado salvo em {storyId}.json
                     → aguarda intervenção manual

OrchestratorState machine:
  INITIALIZED → READY → IN_PROGRESS → BLOCKED → IN_PROGRESS (retry)
                                              ↘ COMPLETE (sucesso)
                                              ↘ BLOCKED (escalado)
```

**Módulos de recovery carregados via try/catch (feature-gated):**
```
StuckDetector     → infrastructure/scripts/stuck-detector.js
RollbackManager   → infrastructure/scripts/rollback-manager.js
RecoveryTracker   → infrastructure/scripts/recovery-tracker.js
```

---

## 7. Fluxo 6 — Context Bracket Progression

```
Fórmula base:
  usedTokens     = promptCount × 1.500 × 1,2
  contextPercent = 100 - (usedTokens / 200.000 × 100)

Cálculo de promptCount que dispara cada transição:
  FRESH→MODERATE:   contextPercent < 60% → promptCount > 55
  MODERATE→DEPLETED: contextPercent < 40% → promptCount > 74
  DEPLETED→CRITICAL: contextPercent < 25% → promptCount > 92

─────────────────────────────────────────────────────────────
 FRESH  (promptCount 0-55  │ contextPercent >= 60%)
─────────────────────────────────────────────────────────────
  layers ativos:  [0, 1, 2]  (NOG-18 padrão)
  token budget:   800 tokens
  memory hints:   NÃO
  handoff warn:   NÃO
  behavior:       Operação normal, contexto abundante

─────────────────────────────────────────────────────────────
 MODERATE  (promptCount 55-74  │ 40-60% restante)
─────────────────────────────────────────────────────────────
  layers ativos:  [0, 1, 2]  (NOG-18 padrão)
                  [0-7]      (LEGACY_MODE=true)
  token budget:   1.500 tokens
  memory hints:   NÃO
  handoff warn:   NÃO
  behavior:       Budget aumentado, sessão longa mas estável

─────────────────────────────────────────────────────────────
 DEPLETED  (promptCount 74-92  │ 25-40% restante)
─────────────────────────────────────────────────────────────
  layers ativos:  [0, 1, 2]  (NOG-18 padrão)
                  [0-7]      (LEGACY_MODE=true)
  token budget:   2.000 tokens
  memory hints:   SIM (MemoryBridge.getMemoryHints())
  handoff warn:   NÃO
  behavior:       MemoryBridge ativada, compactação aproximando

─────────────────────────────────────────────────────────────
 CRITICAL  (promptCount > 92  │ < 25% restante)
─────────────────────────────────────────────────────────────
  layers ativos:  [0, 1, 2]  (NOG-18 padrão)
                  [0-7]      (LEGACY_MODE=true)
  token budget:   2.500 tokens
  memory hints:   SIM
  handoff warn:   SIM (flag de handoff iminente no output)
  behavior:       precompact-session-digest.cjs disparado
                  pelo Claude Code (evento PreCompact)

Truncamento do formatter (ordem de remoção por prioridade):
  1. SUMMARY (primeiro a ser removido)
  2. KEYWORD
  3. MEMORY_HINTS
  4. SQUAD
  5. STAR_COMMANDS
  6. DEVMODE
  7. TASK
  8. WORKFLOW
  [CONTEXT_BRACKET, CONSTITUTION, AGENT] → NUNCA removidos
```

**Observação crítica sobre NOG-18:**
Em produção, o bracket afeta apenas `tokenBudget` e ativação de `MemoryBridge`. A seleção de layers é sempre `[0,1,2]` independente do bracket. Para reativar os 8 layers com comportamento diferenciado por bracket, definir `SYNAPSE_LEGACY_MODE=true`.

---

## 8. Mapa de Delegação Entre Agentes

```
FLUXO PRINCIPAL: Story Development Cycle (SDC)
══════════════════════════════════════════════

@sm (River)          @po (Pax)          @dev (Dex)          @qa (Quinn)       @devops (Gage)
    │                    │                   │                   │                  │
    │ *create-story       │                   │                   │                  │
    ├──────────────────►  │                   │                   │                  │
    │   story.md Draft    │ *validate-story   │                   │                  │
    │                     ├──────────────────►│                   │                  │
    │                     │   GO/NO-GO        │ *develop-story    │                  │
    │                     │   (10 checks)     ├──────────────────►│                  │
    │                     │                   │   PASS/FAIL       │                  │
    │                     │                   │   (7 checks)      │ *push            │
    │                     │                   │                   ├─────────────────►│
    │                     │                   │                   │   gh pr create   │
    │                     │                   │ ◄── fix ──────────│   git push       │
    │                     │                   │   (QA Loop        │                  │
    │                     │                   │    max 5 rounds)  │                  │

FLUXO SPEC PIPELINE
═══════════════════

@pm (Morgan)    @architect (Aria)    @analyst (Alex)    @qa (Quinn)
    │                │                    │                 │
    │ *gather-req    │                    │                 │
    ├───────────────►│                    │                 │
    │ *assess-complexity                  │                 │
    │                ├───────────────────►│                 │
    │ *research      │                    │                 │
    │ (se STANDARD+) │◄────────────────── │                 │
    │ *write-spec    │                    │                 │
    ├──────────────────────────────────────────────────────►│
    │                │                    │  *critique-spec  │
    │                │◄──────────────────────────────────────│
    │                │ (APPROVED→*plan)   │                 │
    └────────────────│ (NEEDS_REV→revise) │                 │

FLUXO BOB MODE (@pm)
════════════════════

@pm/BobOrchestrator
    │
    ├─ GREENFIELD / NO_CONFIG:
    │   ├─ GreenfieldHandler → TerminalSpawner → pm.sh → @analyst (spec)
    │   ├─ GreenfieldHandler → TerminalSpawner → pm.sh → @architect (design)
    │   └─ GreenfieldHandler → TerminalSpawner → pm.sh → @dev (build)
    │
    └─ EXISTING_WITH_DOCS:
        ├─ BrownfieldHandler → TerminalSpawner → pm.sh → @architect (discovery)
        ├─ BrownfieldHandler → TerminalSpawner → pm.sh → @data-engineer (schema)
        └─ BrownfieldHandler → TerminalSpawner → pm.sh → @pm (planning)

FLUXO BUILD AUTÔNOMO (ADE)
═══════════════════════════

SubagentDispatcher.resolveAgent(task):
  task.type == "database|db|migration"       → @data-engineer
  task.type == "api|backend|component|bugfix"→ @dev (padrão)
  task.type == "test|testing|review"         → @qa
  task.type == "deploy|infrastructure|ci"    → @devops
  task.type == "architecture|design"         → @architect
  task.type == "documentation|planning"      → @pm
  task.type == "analysis|research"           → @analyst

  Prioridade: task.agent > task.type > task.tags > keyword > @dev

DELEGAÇÕES EXCLUSIVAS (@devops obrigatório)
═══════════════════════════════════════════

Qualquer agente          @devops (Gage) EXCLUSIVO
     │                        │
     │  precisa fazer git push ├─ git push / git push --force
     ├───────────────────────►│  gh pr create / gh pr merge
     │  precisa criar PR       ├─ MCP add/remove/configure
     ├───────────────────────►│  CI/CD pipeline management
     │  precisa add MCP        ├─ Release management
     └───────────────────────►│

Enforcement: git hook verifica $AIOX_ACTIVE_AGENT antes de push
```

---

## 9. Token Cost Total

### Overhead Fixo (injetado em todo prompt)

| Componente | Fonte | Tokens Estimados |
|---|---|---|
| L0 Constitution | .synapse/constitution | ~200 |
| L1 Global rules | .synapse/global + .synapse/context | ~300 |
| XML wrapper + LOADED DOMAINS SUMMARY | formatter.js | ~50 |
| **Subtotal fixo (sem agente)** | | **~550** |

### Variável por Agente (L2)

| Agente | agent.md | MEMORY.md | Authority rules | Total L2 |
|---|---|---|---|---|
| @dev (Dex) | ~6.121 | ~622 | ~300 | ~7.043 |
| @pm (Morgan) | ~5.100 | ~500 | ~300 | ~5.900 |
| @architect (Aria) | ~5.200 | ~480 | ~300 | ~5.980 |
| @po (Pax) | ~4.800 | ~450 | ~300 | ~5.550 |
| @devops (Gage) | ~4.900 | ~460 | ~300 | ~5.660 |
| @qa (Quinn) | ~4.500 | ~420 | ~300 | ~5.220 |
| @data-engineer | ~4.600 | ~430 | ~300 | ~5.330 |
| @analyst (Alex) | ~4.200 | ~400 | ~300 | ~4.900 |
| @sm (River) | ~3.164 | ~350 | ~300 | ~3.814 |
| @ux-design-expert | ~4.100 | ~390 | ~300 | ~4.790 |
| @squad-creator | ~4.500 | ~420 | ~300 | ~5.220 |
| @aiox-master | ~5.200 | ~480 | ~300 | ~5.980 |

### Custos por Cenário

| Cenário | Componentes | Total Tokens |
|---|---|---|
| Prompt simples (sem agente) | L0 + L1 | ~550 |
| @dev ativo | L0 + L1 + L2-dev | ~7.593 |
| @dev + DEPLETED (memory hints) | L0 + L1 + L2 + memory | ~8.200+ |
| Handoff @dev → @qa | L0 + L1 + L2-qa + handoff artifact | ~6.149 |
| L0-L7 TODOS ativos (LEGACY_MODE) | L0-L7 completos | ~12.000-15.000 |
| **Pico teórico: @dev + L3-L7 + squads** | todos os layers | **~20.000+** |

### Regras estáticas (.claude/rules/) — carregadas pelo Claude Code

| Arquivo | Tokens Estimados | Carregamento |
|---|---|---|
| CLAUDE.md | ~3.500 | Sempre |
| agent-authority.md | ~800 | Sempre |
| workflow-execution.md | ~1.200 | Sempre |
| agent-handoff.md | ~600 | Sempre |
| mcp-usage.md | ~700 | Sempre |
| story-lifecycle.md | ~500 | Sempre |
| ids-principles.md | ~400 | Sempre |
| **Total rules estáticas** | **~7.700** | **Sempre** |

**Overhead total mínimo real:**
Rules estáticas (~7.700) + Synapse L0+L1 (~550) = **~8.250 tokens por prompt** sem agente ativo.

Com @dev ativo: **~15.843 tokens** (~8.250 rules + ~7.593 Synapse).

---

## 10. Comparação com GSD2

| Aspecto | AIOX V5 | GSD2 |
|---|---|---|
| **Arquitetura geral** | Framework dentro do Claude Code | Orquestrador externo ao Claude Code |
| **Injeção de contexto** | Hook JS (UserPromptSubmit) — dentro do processo | Prompt engineering externo — pré-processado |
| **State de sessão** | session-manager.js (.synapse/sessions/) | Controle programático no orquestrador |
| **Seleção de camadas** | Dinâmica por bracket + agente ativo | Estática (definida pelo orquestrador) |
| **Ativação de agente** | @agent-name → L2 injeta persona | Cada tarefa = nova sessão do agente |
| **Multi-agente** | TerminalSpawner → pm.sh (visual terminals) | Processos independentes paralelos |
| **Git automation** | @devops com git hook de enforcement | git automation externo ao Claude |
| **Build autônomo** | `echo | claude --print` (subprocess do Claude) | Claude como ferramenta do orquestrador |
| **Token overhead fixo** | ~8.250 tokens/prompt (rules + Synapse) | Sessões limpas por tarefa |
| **Token overhead agente** | ~57.816 tokens total (todos 12) | Carregado sob demanda por tarefa |
| **Recovery de falha** | RecoveryHandler + StuckDetector (no código) | Lógica no orquestrador externo |
| **Qualidade do plano** | generatePlan() é STUB (regex de ACs) | Planejamento externo antes de chamar Claude |
| **Self-critique** | performSelfCritique() retorna arrays vazios | Avaliação programática externa |
| **Enforcement de regras** | Maioria via prompt (artigos I-V = texto) | Código externo valida antes de executar |
| **Persistência** | build-state.json + .synapse/sessions/ | Estado no processo orquestrador |
| **Paralelismo** | WaveExecutor + Promise.allSettled (max 4) | Paralelo real no orquestrador |
| **Observabilidade** | ObservabilityPanel + WebSocket dashboard | Logs e monitoramento externo |
| **Portabilidade** | Requer Claude Code instalado | Agnóstico de IDE |
| **Curva de onboarding** | Alta (204 tasks, 12 agentes, 8 layers) | Depende da implementação |

**Conclusão da comparação:**
O AIOX V5 é um framework que vive **dentro** do Claude Code, usando hooks e context injection para criar um runtime de orquestração. O GSD2 é um orquestrador **externo** que usa Claude como ferramenta. O trade-off fundamental: AIOX tem integração nativa com o Claude (sem contexto perdido entre chamadas), mas paga com token overhead alto e menos controle programático real. GSD2 tem controle total externo e sessões limpas por tarefa, mas perde o histórico conversacional entre subtarefas.

---

## 11. Diagrama de Componentes — Visão de Runtime

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLAUDE CODE PROCESS                       │
│                                                                 │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                     HOOKS (CJS)                          │  │
│  │  UserPromptSubmit: synapse-engine.cjs ──────────────►    │  │
│  │  PreCompact:       precompact-session-digest.cjs         │  │
│  │  PreToolUse:       code-intel-pretool.cjs [⚠️ BUG]       │  │
│  └──────────────────────────────┬───────────────────────────┘  │
│                                 │                               │
│  ┌──────────────────────────────▼───────────────────────────┐  │
│  │                   SYNAPSE ENGINE                          │  │
│  │  hook-runtime.js → engine.js → layers [L0-L7]            │  │
│  │  session-manager.js → .synapse/sessions/*.json           │  │
│  │  formatter.js → <synapse-rules>...</synapse-rules>        │  │
│  └──────────────────────────────┬───────────────────────────┘  │
│                                 │ additionalContext             │
│  ┌──────────────────────────────▼───────────────────────────┐  │
│  │                  CLAUDE LLM MODEL                         │  │
│  │                                                           │  │
│  │  Contexto recebido:                                       │  │
│  │  [CLAUDE.md + rules/*.md] + [synapse-rules XML]          │  │
│  │  + [agent persona] + [user prompt]                        │  │
│  │                                                           │  │
│  │  Quando executa *build:                                   │  │
│  └──────────────────────────────┬───────────────────────────┘  │
│                                 │ spawn('sh', ['-c',           │
│                                 │   "echo '...' | claude       │
│                                 │    --print --dangerously..."))│
└─────────────────────────────────┼───────────────────────────────┘
                                  │
         ┌────────────────────────▼─────────────────────────────┐
         │              SUBPROCESS: claude --print               │
         │  (novo processo Claude Code, headless, sem hooks)     │
         │                                                       │
         │  BuildOrchestrator / SubagentDispatcher               │
         │  AutonomousBuildLoop → subtask execution              │
         │  WaveExecutor → parallelismo (max 4)                  │
         │  SemanticMergeEngine → conflito de arquivos           │
         └──────────────────────────────────────────────────────┘

PROCESSOS EXTERNOS (spawned por TerminalSpawner):
         ┌──────────────────────────────────────────────────────┐
         │  pm.sh (script shell)                                 │
         │  ├─ abre terminal visual (NATIVE / VSCODE)           │
         │  ├─ executa: claude --agent @architect               │
         │  └─ poll por resultado via arquivo de status         │
         └──────────────────────────────────────────────────────┘

PERSISTÊNCIA:
  .synapse/sessions/{uuid}.json     ← estado do Synapse Engine
  .synapse/metrics/hook-metrics.json← métricas de performance
  .aiox/session-state.json          ← estado do Bob Mode
  .aiox/locks/bob-orchestration.lock← mutex de orquestração
  .aiox/dashboard/bob-status.json   ← status em tempo real
  plan/build-state.json             ← checkpoints do ADE
  plan/build-report-{id}.md         ← relatório final do build
```

---

## 12. Pontos Críticos e Gaps Arquiteturais

| Item | Descrição | Impacto |
|---|---|---|
| **BUG: code-intel-pretool.cjs** | Referencia `.aios-core` (nome antigo) em vez de `.aiox-core` | Hook falha silenciosamente em todos os projetos |
| **STUB: generatePlan()** | Regex de ACs, sem análise de IA real | Planos sem dependências, ordem ou arquivos definidos |
| **STUB: performSelfCritique()** | Retorna 4 arrays vazios | Loop de retry sem melhoria entre tentativas |
| **NOG-18: L3-L7 inativos** | Workflow/task/squad/keyword layers nunca ativados no modo padrão | session.active_workflow/task/squad nunca populados |
| **validateSubtaskResult() heurístico** | Detecta falha por strings no stdout | Falsos negativos frequentes |
| **WorktreeManager feature-gated** | 3 das 8 fases do build puladas silenciosamente se ausente | Build sem isolamento, sem merge controlado |
| **Artigos I-V da Constitution** | Enforcement somente via texto no prompt (L0) | Claude pode ignorar; sem verificação programática |
| **pm.sh externo** | TerminalSpawner depende de script shell externo | Acoplamento frágil, comportamento varia por OS |
| **Parallelism aspiracional** | AIProviderFactory + Gemini raramente configurados | Modo padrão é sempre Claude-only (fallback) |
| **Token overhead alto** | ~8.250 tokens fixos + ~7.593 por agente | 15%+ da janela de contexto consumida antes do trabalho |
