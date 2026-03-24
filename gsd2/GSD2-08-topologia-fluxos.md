# GSD2-08 — Topologia Completa e Fluxos
**gsd-pi v2.10.6 · Engenharia Reversa · 2026-03-13**

---

## 1. Topologia do Sistema

### Diagrama de Camadas

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        USUÁRIO (terminal)                               │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │ digita `gsd` / `/gsd auto`
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     gsd CLI (dist/loader.js)                            │
│                     bootstrapa pi-coding-agent                          │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │ inicializa
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                   pi-coding-agent (TUI interativa)                      │
│  - Session Manager (JSONL incremental por sessão)                      │
│  - Extension Loader (carrega extensões de src/resources/extensions/)   │
│  - Slash Commands, Keybindings, Tools Registry                         │
│  - pi-tui (componentes de terminal)                                     │
└───────────────────┬─────────────────────────┬───────────────────────────┘
                    │ registra/usa             │ before_agent_start hook
                    ▼                          ▼
┌────────────────────────┐      ┌─────────────────────────────────────────┐
│   GSD Extension        │      │       System Prompt Injection           │
│   (src/gsd/index.ts)   │      │  system.md + preferences + skills      │
│                        │      │  + task/slice plan context              │
│  Hooks registrados:    │      └─────────────────────────────────────────┘
│  - before_agent_start  │
│  - agent_end           │
│  - session_before_comp │
│  - session_shutdown    │
│  - tool_call           │
│  - tool_result         │
│                        │
│  Commands:             │
│  /gsd /gsd auto        │
│  /gsd next /gsd stop   │
│  /gsd status /gsd prefs│
│  /gsd doctor /gsd queue│
│  /worktree /kill       │
└──────────┬─────────────┘
           │ startAuto() → dispatchNextUnit()
           ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     Auto Mode Orchestrator (auto.ts)                    │
│                                                                         │
│  Estado derivado de: .gsd/ (puro filesystem)                           │
│  deriveState() → fase → tipo de unidade → prompt builder               │
│                                                                         │
│  Unidades:                                                              │
│  research-milestone → plan-milestone                                    │
│  → research-slice → plan-slice                                          │
│  → execute-task (×N)                                                    │
│  → complete-slice → [run-uat] → [reassess-roadmap]                     │
│  → completing-milestone                                                 │
│                                                                         │
│  Por unidade:                                                           │
│  1. cmdCtx.newSession()     ← context window LIMPO                     │
│  2. writeLock()             ← .gsd/auto.lock                           │
│  3. resolveModel()          ← por tipo de unidade                      │
│  4. pi.sendMessage()        ← injeta prompt no agent                   │
│  5. [timeout supervisor]    ← soft/idle/hard                           │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ pi.sendMessage() → triggerTurn: true
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                    pi-agent-core (agent-loop.ts)                        │
│                                                                         │
│  agentLoop() / agentLoopContinue()                                      │
│  - Inner loop: tool calls + steering messages                          │
│  - Outer loop: follow-up messages após agent_end                       │
│  - EventStream<AgentEvent>: agent_start, turn_start,                   │
│    message_start, message_update, message_end,                         │
│    tool_execution_start/update/end, turn_end, agent_end               │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ streamFn(model, context, options)
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                     pi-ai / providers                                   │
│                                                                         │
│  streamSimple() → fetch POST → SSE stream → AssistantMessageEvent      │
│                                                                         │
│  Providers:                                                             │
│  - Anthropic API (Claude 3.5/4.x etc.) ← mais comum com GSD           │
│  - OpenAI API (GPT, Codex)                                             │
│  - Google Gemini (direto / Vertex / CLI)                               │
│  - Amazon Bedrock, Azure OpenAI, GitHub Copilot, Mistral               │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ HTTP/SSE (porta 443)
                                ▼
                    ┌───────────────────────┐
                    │  LLM Provider API     │
                    │  (Anthropic/OpenAI/   │
                    │   Google/etc.)        │
                    └───────────────────────┘
```

---

## 2. Diagrama de Estado (.gsd/ como fonte da verdade)

```
.gsd/
├── auto.lock              ← detecta crash (PID + sessão + unidade ativa)
├── completed-units.json   ← idempotência entre sessões
├── metrics.json           ← tokens/custo por unidade
├── STATE.md               ← cache (reconstruído via deriveState())
├── REQUIREMENTS.md        ← especificação original
└── milestones/
    └── M001-PAYMENT/
        ├── M001-META.json         ← integration branch
        ├── M001-ROADMAP.md        ← [x] S01 [x] S02 [ ] S03  ← estado dos slices
        ├── M001-CONTEXT.md        ← brief do milestone
        ├── M001-RESEARCH.md       ← pesquisa de milestone
        ├── M001-DISCUSSION.md     ← log de perguntas/respostas
        ├── M001-SUMMARY.md        ← milestone completo (cria quando tudo done)
        └── slices/
            └── S01/
                ├── S01-PLAN.md    ← [ ] T01 [x] T02 [ ] T03  ← estado das tarefas
                ├── S01-RESEARCH.md
                ├── S01-CONTINUE.md  ← resume state (se interrompido)
                ├── S01-SUMMARY.md   ← slice completo
                ├── S01-UAT.md       ← critérios de aceitação
                ├── S01-UAT-RESULT.md← resultado do UAT
                ├── S01-REPLAN.md    ← existe? loop protection ativo
                └── tasks/
                    ├── T01-PLAN.md
                    ├── T01-SUMMARY.md  ← blocker_discovered: true?
                    └── T02-PLAN.md
```

---

## 3. Fluxo 1 — `gsd` Básico (Interativo, Sem Auto)

```
Usuário → `gsd`
    ↓
pi-coding-agent inicia TUI
    ↓
session_start hook: mostra logo GSD + status remote
    ↓
Usuário digita mensagem ou /gsd
    ↓
/gsd (sem args): showSmartEntry()
    ↓
deriveState() → determina fase
    ↓
SE pre-planning/complete:
    → showDiscuss() → guided-flow.ts → perguntas ao usuário
    → gera CONTEXT.md para o milestone
SE executando/planejando:
    → showQueue() → mostra próximas ações
    → usuário escolhe e agent executa interativamente
    ↓
before_agent_start hook: injeta GSD system prompt
    ↓
pi-agent-core: agentLoop() com tools disponíveis
    ↓
agent_end hook: NÃO ativa auto (isAutoActive() = false)
    ↓
Usuário continua interação manual
```

---

## 4. Fluxo 2 — `gsd auto` (Autonomia Completa)

```
Usuário: /gsd auto
    ↓
startAuto(ctx, pi, cwd, verbose=false)
    ↓
[1] Verifica git repo (init se necessário)
    ↓
[2] ensureGitignore() + untrackRuntimeFiles()
    ↓
[3] Lê crash lock → synthesizeCrashRecovery() se existir
    ↓
[4] deriveState() → determina milestone ativo e fase
    ↓
[5] SE phase=complete/pre-planning sem context → showSmartEntry()
    ↓
[6] captureIntegrationBranch() → registra branch onde usuário estava
    ↓
[7] initMetrics() + snapshotSkills()
    ↓
[8] collectSecretsFromManifest() → pede API keys se necessário
    ↓
[9] selfHealRuntimeRecords() → limpa registros órfãos
    ↓
[10] dispatchNextUnit() ─────────────────────────────────────┐
      │                                                       │
      ├── deriveState() → fase atual                         │
      ├── [merge guard] SE em gsd/MID/SID e slice done       │
      │   → switchToMain() + mergeSliceToMain()              │
      │   → squash merge → redrive state                    │
      ├── detecta UAT pendente → "run-uat"                   │
      ├── detecta reassessment → "reassess-roadmap"          │
      ├── mapa fase → tipo de unidade:                        │
      │   pre-planning → research-milestone/plan-milestone   │
      │   planning     → research-slice/plan-slice           │
      │   executing    → execute-task                        │
      │   summarizing  → complete-slice                      │
      │   completing-milestone → complete-milestone          │
      ├── getPriorSliceCompletionBlocker() → guard ordering  │
      ├── idempotencyKey check → skip se já completado       │
      ├── stuck detection (MAX_UNIT_DISPATCHES=3)            │
      ├── snapshotUnitMetrics() da unidade ANTERIOR          │
      ├── writeUnitRuntimeRecord() → .gsd/runtime/           │
      ├── cmdCtx.newSession() ← CONTEXT WINDOW LIMPO        │
      ├── writeLock() → .gsd/auto.lock + sessionFile path   │
      ├── buildFinalPrompt():                                 │
      │   = basePrompt                                        │
      │     + [crash recovery se aplicável]                  │
      │     + [retry diagnostic se re-dispatch]              │
      │     + [observability repair se gaps]                  │
      ├── resolveModelWithFallbacksForUnit() → setModel()    │
      ├── inicia timeout supervisor (soft/idle/hard)         │
      └── pi.sendMessage(finalPrompt, {triggerTurn:true})   │
            │                                                 │
            ▼                                                 │
    before_agent_start hook:                                 │
    - injeta GSD system.md + prefs + skills no systemPrompt │
    - injeta task/slice plan como context injection message  │
            │                                                 │
            ▼                                                 │
    pi-agent-core executa agentLoop()                        │
    - LLM recebe prompt com contexto focado                  │
    - usa tools: bash, write, read, edit, ask_user_questions│
    - executa tarefas, escreve arquivos, roda testes        │
    - escreve artifacts: PLAN.md, SUMMARY.md, etc.          │
    - marca checkboxes em PLAN.md/ROADMAP.md                │
            │                                                 │
            ▼                                                 │
    agent_end event → handleAgentEnd()                       │
    - clearUnitTimeout()                                     │
    - autoCommitCurrentBranch() (500ms delay)               │
    - runGSDDoctor(fix=true, fixLevel="task")               │
    - rebuildState() → regenera STATE.md                    │
    - SE stepMode: showStepWizard() → pausa para usuário    │
    - SE auto: dispatchNextUnit() ←─────────────────────────┘
```

---

## 5. Fluxo 3 — Recovery após Crash

```
[CRASH durante execute-task M001/S02/T03]
    ↓
Pi escreve JSONL incrementalmente → arquivo sobrevive ao crash
.gsd/auto.lock contém:
  { pid, unitType: "execute-task", unitId: "M001/S02/T03",
    sessionFile: "/home/user/.pi/sessions/abc123.jsonl" }
    ↓
Usuário reinicia: /gsd auto
    ↓
startAuto() → readCrashLock() → lock existe!
    ↓
synthesizeCrashRecovery(base, "execute-task", "M001/S02/T03", sessionFile, activityDir)
    ↓
session-forensics.ts analisa o JSONL:
  - conta tool calls até o crash
  - identifica arquivos escritos
  - extrai último raciocínio do modelo
  - identifica comandos executados
  - registra erros encontrados
    ↓
SE trace.toolCallCount > 0:
  pendingCrashRecovery = briefing completo (cap 50.000 chars)
  ctx.ui.notify("Recovered N tool calls from crashed session")
    ↓
clearLock() → remove auto.lock
    ↓
deriveState() → determina estado atual do disco
    ↓
selfHealRuntimeRecords() → verifica artifacts vs runtime records
    ↓
dispatchNextUnit() → cmdCtx.newSession()
    ↓
finalPrompt = crashRecoveryBriefing + "---" + basePrompt
    ↓
LLM recebe contexto completo do que foi feito antes do crash
```

---

## 6. Fluxo 4 — Git Automation (Branch → Commit → Merge)

```
[Início de slice S02]
    ↓
ensurePreconditions() → ensureSliceBranch()
  → git checkout -b gsd/M001/S02 (branch nomeado por milestone/slice)
    ↓
LLM executa tarefas em gsd/M001/S02
  → escreve código, testes, documentação
    ↓
agent_end → autoCommitCurrentBranch()
  → git add (excluindo .gsd/runtime/, .gsd/activity/, etc.)
  → git commit -m "gsd: auto-commit execute-task M001/S02/T01"
    ↓
[Após complete-slice]
    ↓
dispatchNextUnit() → merge guard:
  current branch = gsd/M001/S02
  roadmap S02 done = true
    ↓
switchToMain() → git checkout main (ou integration branch)
    ↓
mergeSliceToMain(base, "M001", "S02", title)
  SE merge_strategy = "squash":
    → git merge --squash gsd/M001/S02
    → git commit -m "feat(M001/S02): Title"
  SE merge_strategy = "merge":
    → git merge --no-ff gsd/M001/S02
    → git branch -d gsd/M001/S02
    ↓
SE auto_push = true:
    → git push origin main
    ↓
Re-derive state from main
```

---

## 7. Fluxo 5 — Sessão Fresca por Unidade (Token Management)

```
Unidade N termina
    ↓
handleAgentEnd():
  snapshotUnitMetrics(ctx, type, id, startedAt, model)
    → lê ctx.sessionManager.getEntries()
    → extrai: input/output/cacheRead/cacheWrite tokens
    → calcula custo via model pricing
    → appenda a .gsd/metrics.json
    ↓
dispatchNextUnit():
  cmdCtx.newSession()
    → pi-coding-agent cria nova sessão
    → JSONL session file novo
    → context window = ZERO mensagens
    → nenhum token acumulado da sessão anterior
    ↓
before_agent_start hook:
  → injeta system prompt (GSD contrato)
  → injeta task plan + slice plan como context injection
  → injeta prefs + skills instaladas
    ↓
pi.sendMessage(finalPrompt, {triggerTurn: true})
  → LLM vê: system prompt + task plan + prompt focado
  → NÃO vê: histórico de mensagens de outras unidades
```

**Custo por unidade (típico com claude-3-5-sonnet):**
- research-milestone: ~$0.15–$0.50 (pesquisa intensiva)
- plan-milestone: ~$0.10–$0.30
- execute-task: ~$0.20–$1.50 (depende da complexidade)
- complete-slice: ~$0.10–$0.30

---

## 8. Overhead de Latência: Sessão Fresca vs Hook Inline

### GSD2 — Sessão Fresca por Unidade

```
Por unidade:
- cmdCtx.newSession(): ~100-500ms (limpa context, nova JSONL)
- writeLock(): ~1ms (escrita de arquivo)
- resolveModel() + setModel(): ~10-50ms
- before_agent_start hook: ~50-200ms
  (lê system.md + prefs + task plan do disco)
- pi.sendMessage() → primeira resposta LLM: ~500-2000ms
  (TTFT — Time To First Token)

Total overhead por unidade: ~660ms - 2.750ms
```

### AIOX V5 — Hook per-prompt

```
Por mensagem:
- before_agent_start (Synapse hook): ~200-1000ms
  (processa 7 layers, lê múltiplos arquivos YAML)
Mas: sem overhead de nova sessão — context acumula
```

### BMAD — Sem inject automático

```
Por sessão: zero overhead de context injection
Usuário aciona slash commands manualmente
```

---

## 9. Escalabilidade de Tokens

```
PROBLEMA: Um projeto grande pode ter:
  - 5 milestones × 6 slices × 5 tasks = 150 unidades
  - Se context acumulasse: ~500K-2M tokens por projeto
  - Custo: $50-$200 apenas em tokens de entrada

SOLUÇÃO GSD2: Sessão fresca por unidade
  - Cada unidade: 8K-30K tokens (context focado)
  - Carry-forward: apenas summaries das tarefas anteriores
  - Total por projeto: 150 × 20K = 3M tokens (input+output)
  - Mas em múltiplas sessões separadas → $15-$60 total estimado
```

---

## 10. Modo RPC (Embedding)

O `rpc-mode.ts` permite que outras aplicações embutam o GSD2 como subprocesso:

```
App externa → spawn("node dist/cli.js --mode rpc")
    ↓ stdin JSONL
{type: "prompt", text: "execute this task..."}
    ↓ stdout JSONL
{type: "message_start", message: {...}}
{type: "message_update", ...}
{type: "message_end", ...}
{type: "tool_execution_start", ...}
{type: "tool_execution_end", ...}
{type: "agent_end", messages: [...]}
```

**20+ comandos RPC**: set_model, set_system_prompt, register_tool, send_message, abort, get_state, get_session_info, list_tools, etc.

O `rpc-client.ts` (no pi-coding-agent) usa este protocolo para EMBEDDING — ou seja, o proprio GSD pode ser usado como subprocesso por uma app maior. Esse é o unico cenário onde há "controle de subprocesso".
