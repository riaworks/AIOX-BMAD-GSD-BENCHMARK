# GSD2 — Auto Mode: Análise de Engenharia Reversa

**Versão analisada**: gsd-pi v2.10.6
**Base**: `<npm-global>/node_modules/gsd-pi/`
**Data**: 2026-03-13
**Escopo**: 10 arquivos do subsistema `src/resources/extensions/gsd/`

---

## 1. Inventário dos Arquivos

| Arquivo | Linhas | Classificação |
|---------|--------|---------------|
| `auto.ts` | 2.959 | CÓDIGO REAL FUNCIONAL — motor principal do auto-mode |
| `state.ts` | 460 | CÓDIGO REAL FUNCIONAL — derivação de estado a partir de disco |
| `preferences.ts` | 745 | CÓDIGO REAL FUNCIONAL — carregamento e parsing de preferências |
| `session-forensics.ts` | 500 | CÓDIGO REAL FUNCIONAL — análise forense de sessões crashadas |
| `paths.ts` | 308 | CÓDIGO REAL FUNCIONAL — resolução de caminhos ID-based |
| `unit-runtime.ts` | 184 | CÓDIGO REAL FUNCIONAL — registros de runtime por unidade |
| `types.ts` | 187 | CÓDIGO REAL FUNCIONAL — interfaces puras (sem lógica) |
| `crash-recovery.ts` | 85 | CÓDIGO REAL FUNCIONAL — lock file de crash |
| `roadmap-slices.ts` | 50 | CÓDIGO REAL FUNCIONAL — parser de slices do roadmap |
| `dispatch-guard.ts` | 65 | CÓDIGO REAL FUNCIONAL — guard de ordenação de slices |

**Total**: ~5.543 linhas de TypeScript funcional. Nenhum arquivo é stub ou feature incompleta — tudo tem implementação concreta e testável.

---

## 2. State Machine Completa do Auto-Mode

### 2.1 Estados (derivados de `state.ts` → `Phase`)

```
┌──────────────────────────────────────────────────────────────────────────┐
│                     ESTADOS DA STATE MACHINE GSD2                        │
│                                                                          │
│  pre-planning     - milestone existe mas não tem roadmap                 │
│  discussing       - fase de discussão inicial com usuário                │
│  researching      - executando research-milestone ou research-slice      │
│  planning         - slice existe mas não tem PLAN                        │
│  executing        - slice tem PLAN, tarefas em andamento                 │
│  summarizing      - todos os tasks done, falta escrever summary do slice │
│  advancing        - slice marcado done, avançando para próximo           │
│  completing-milestone - todos slices done, falta M-SUMMARY.md           │
│  replanning-slice - blocker_discovered: true em task summary             │
│  complete         - todos milestones com summary escritos                │
│  paused           - usuário pausou ou budget_ceiling atingido            │
│  blocked          - dependências não resolvidas (slice ou milestone)     │
└──────────────────────────────────────────────────────────────────────────┘
```

### 2.2 Transições de Estado (diagrama ASCII)

```
                         ┌─────────────┐
                         │  (nenhum)   │──── /gsd auto ────► showSmartEntry()
                         └─────────────┘

    ┌──────────────────────────────────────────────────────────────────┐
    │                   CICLO PRINCIPAL AUTO-MODE                      │
    │                                                                  │
    │  pre-planning                                                    │
    │    │  (sem CONTEXT) ──► showSmartEntry() [para o usuário]        │
    │    │  (tem CONTEXT, sem RESEARCH) ──► [A] research-milestone     │
    │    │  (tem RESEARCH) ──► [B] plan-milestone                      │
    │    ▼                                                             │
    │  planning (slice sem PLAN)                                       │
    │    │  (sem RESEARCH, não é S01) ──► [C] research-slice           │
    │    │  (tem RESEARCH, ou é S01 e tem M-RESEARCH) ──► [D] plan-slice│
    │    ▼                                                             │
    │  executing (slice tem PLAN, task ativa)                          │
    │    │  (blocker_discovered em task anterior, sem REPLAN) ──► [E]  │
    │    │  replan-slice                                               │
    │    │  (normal) ──► [F] execute-task                              │
    │    ▼                                                             │
    │  summarizing (todos tasks [x], sem SUMMARY)                      │
    │    │ ──► [G] complete-slice                                      │
    │    ▼                                                             │
    │  (pós complete-slice: slice marcado [x] no roadmap)              │
    │    │  (uat_dispatch=true, UAT file existe, sem RESULT) ──► [H]   │
    │    │  run-uat                                                    │
    │    │  (sem ASSESSMENT no slice anterior) ──► [I] reassess-roadmap│
    │    │  (próxima slice disponível) ──► volta para planning         │
    │    ▼                                                             │
    │  completing-milestone (todos slices [x], sem M-SUMMARY)          │
    │    │ ──► [J] complete-milestone                                  │
    │    ▼                                                             │
    │  complete ──► stopAuto() [próximo milestone ou fim]              │
    │                                                                  │
    │  blocked ──► stopAuto() + notifica usuário                       │
    └──────────────────────────────────────────────────────────────────┘

Tipos de unidade despacháveis:
  [A] research-milestone   → produz M001-RESEARCH.md
  [B] plan-milestone       → produz M001-ROADMAP.md + M001-SECRETS.md
  [C] research-slice       → produz S01-RESEARCH.md
  [D] plan-slice           → produz S01-PLAN.md
  [E] replan-slice         → produz S01-REPLAN.md + atualiza S01-PLAN.md
  [F] execute-task         → produz T01-SUMMARY.md + marca [x] no PLAN
  [G] complete-slice       → produz S01-SUMMARY.md + S01-UAT.md + marca [x] no ROADMAP
  [H] run-uat              → produz S01-UAT-RESULT.md
  [I] reassess-roadmap     → produz S01-ASSESSMENT.md
  [J] complete-milestone   → produz M001-SUMMARY.md
```

### 2.3 Diagrama de Transições Simplificado

```
INÍCIO
  │
  ▼
deriveState()
  │
  ├── phase="complete" ──────────────────────────────────────► STOP
  ├── phase="blocked" ──────────────────────────────────────► STOP + notifica
  │
  ├── (summarizing) ───────────────────────────────────────► complete-slice
  │
  ├── (needsRunUat) ─────────────────────────────────────────► run-uat
  │                                                           (pausa se não artifact-driven)
  ├── (needsReassessment) ──────────────────────────────────► reassess-roadmap
  │
  ├── phase="pre-planning" ──────────────────────────────────► research-milestone | plan-milestone
  ├── phase="planning" ────────────────────────────────────► research-slice | plan-slice
  ├── phase="replanning-slice" ────────────────────────────► replan-slice
  ├── phase="executing" ──────────────────────────────────► execute-task
  └── phase="completing-milestone" ─────────────────────────► complete-milestone
        │
        ▼
  newSession() → writeLock() → sendMessage(prompt)
        │
  [Claude executa] → handleAgentEnd()
        │
  autoCommit() → runGSDDoctor() → rebuildState()
        │
  (stepMode?) ──YES──► showStepWizard() [aguarda usuário]
        │ NO
        ▼
  dispatchNextUnit() [loop]
```

---

## 3. Como Lê o Roadmap e Deriva Slices

### 3.1 Estrutura de Arquivos em Disco

```
.gsd/
  milestones/
    M001/
      M001-CONTEXT.md       ← brief de alto nível
      M001-RESEARCH.md      ← pesquisa técnica
      M001-ROADMAP.md       ← lista de slices com checkboxes
      M001-SECRETS.md       ← secrets manifest (opcional)
      M001-SUMMARY.md       ← produzido ao fim do milestone
      slices/
        S01/
          S01-PLAN.md       ← tarefas detalhadas
          S01-RESEARCH.md   ← pesquisa específica do slice
          S01-SUMMARY.md    ← produzido ao fim do slice
          S01-UAT.md        ← casos de teste
          S01-UAT-RESULT.md ← resultado do UAT
          S01-ASSESSMENT.md ← reavaliação pós-slice
          S01-REPLAN.md     ← replanejamento se blocker
          S01-CONTINUE.md   ← checkpoint de trabalho interrompido
          tasks/
            T01-PLAN.md     ← plano da tarefa individual
            T01-SUMMARY.md  ← resultado da tarefa
            T02-PLAN.md
            T02-SUMMARY.md
  completed-units.json      ← chaves de unidades já completadas
  auto.lock                 ← lock file de crash recovery
  STATE.md                  ← cache derivado do estado atual
  runtime/
    units/
      execute-task-M001-S01-T01.json   ← runtime record por unidade
  activity/
    *.jsonl                 ← logs de atividade por unidade
  preferences.md            ← preferências de projeto (opcional)
```

### 3.2 `roadmap-slices.ts` — Parser de Slices (50 linhas, REAL)

O arquivo parseia a seção `## Slices` de um ROADMAP.md procurando o padrão:
```
- [ ] **S01: Título** `risk:high` `depends:[S00]`
> After this: descrição do que estará pronto
```

- Checkbox `[ ]` = pendente, `[x]` = done
- O campo `done` controla o fluxo do auto-mode
- Dependências são verificadas antes de despachar o slice

### 3.3 `state.ts` — Derivação de Estado (460 linhas, REAL)

A função central `deriveState(basePath)`:
1. Escaneia `.gsd/milestones/` procurando diretórios `M###`
2. Para cada milestone, verifica se ROADMAP existe e se todos os slices estão `done`
3. Verifica dependências entre milestones via `CONTEXT.md` frontmatter (`dependsOn`)
4. Identifica o milestone ativo (primeiro incompleto com deps satisfeitas)
5. Dentro do milestone, identifica o slice ativo (primeiro incompleto com deps satisfeitas)
6. Dentro do slice, verifica se há PLAN, quais tasks estão done, se existe blocker
7. Retorna `GSDState` com phase, activeMilestone, activeSlice, activeTask

**O estado é 100% derivado de arquivos em disco — não há banco de dados nem estado em memória persistente entre reinicializações.**

---

## 4. Schema do Estado Persistido (.gsd/)

### 4.1 Arquivos Principais

**`auto.lock`** (JSON) — lock file de crash:
```json
{
  "pid": 12345,
  "startedAt": "2026-03-13T10:00:00.000Z",
  "unitType": "execute-task",
  "unitId": "M001/S01/T03",
  "unitStartedAt": "2026-03-13T10:05:00.000Z",
  "completedUnits": 7,
  "sessionFile": "/home/user/.gsd/sessions/session-xyz.jsonl"
}
```

**`completed-units.json`** (JSON array) — keys de unidades completadas:
```json
["research-milestone/M001", "plan-milestone/M001", "plan-slice/M001/S01", "execute-task/M001/S01/T01"]
```

**`runtime/units/execute-task-M001-S01-T01.json`** (JSON) — runtime record:
```json
{
  "version": 1,
  "unitType": "execute-task",
  "unitId": "M001/S01/T01",
  "startedAt": 1700000000000,
  "updatedAt": 1700000000000,
  "phase": "dispatched",
  "wrapupWarningSent": false,
  "timeoutAt": null,
  "lastProgressAt": 1700000000000,
  "progressCount": 0,
  "lastProgressKind": "dispatch",
  "recovery": null,
  "recoveryAttempts": 0,
  "lastRecoveryReason": null
}
```

Fases do runtime record (`UnitRuntimePhase`):
- `dispatched` — enviado ao Claude
- `wrapup-warning-sent` — soft timeout enviou aviso
- `timeout` — hard timeout acionado
- `recovered` — recuperação iniciada
- `finalized` — artefato confirmado no disco
- `paused` — pausado por falha de recovery
- `skipped` — pulado por recovery exaustão

### 4.2 O Que É Persistido vs. Transiente

| Dado | Persistência | Local |
|------|-------------|-------|
| Progresso de milestone/slice/task | Disco (markdown checkboxes) | `ROADMAP.md`, `PLAN.md` |
| Unidades completadas (idempotência) | Disco | `completed-units.json` |
| Lock de crash | Disco | `auto.lock` |
| Runtime record por unidade | Disco | `runtime/units/*.json` |
| Ledger de métricas/custo | Disco | `metrics/*.json` (inferido) |
| Estado ativo (`active`, `paused`) | Memória | variáveis no módulo `auto.ts` |
| Contadores de dispatch/retry | Memória | `unitDispatchCount`, `unitRecoveryCount` |
| Histórico de sessão Claude | Memória + Disco | `sessionManager` do pi |
| Modelo original do usuário | Memória | `originalModelId` |

### 4.3 Resume de Estado

Quando `/gsd auto` é chamado após pausa:
1. `paused=true` → re-ativa sem reinicializar variáveis
2. Chama `rebuildState(base)` para sincronizar disco
3. Chama `runGSDDoctor(base, { fix: true })` para reparos automáticos
4. Chama `selfHealRuntimeRecords()` — limpa records órfãos onde artefato já existe
5. Chama `dispatchNextUnit()` — retoma de onde parou

Quando process morre e reinicia (crash):
1. Variáveis em memória zeraram — só disco sobrevive
2. `startAuto()` detecta `auto.lock` → chama `synthesizeCrashRecovery()`
3. Carrega `completed-units.json` para recarregar set de idempotência
4. Deriva estado do disco, pula unidades já completadas

---

## 5. Stuck Detection

### 5.1 Mecanismo Principal

Contador por unidade em `unitDispatchCount` (Map em memória):
- Incrementado toda vez que a mesma `unitType/unitId` é despachada
- `MAX_UNIT_DISPATCHES = 3` — após 3 despachos sem artefato → STOP

```typescript
const prevCount = unitDispatchCount.get(dispatchKey) ?? 0;
if (prevCount >= MAX_UNIT_DISPATCHES) {
  // Para auto-mode, notifica usuário
  await stopAuto(ctx, pi);
}
unitDispatchCount.set(dispatchKey, prevCount + 1);
```

Detecta padrão A→B→A→B (loops) porque o contador é acumulativo, não reset ao mudar de unidade.

### 5.2 Self-Repair Antes de Retry

Na segunda tentativa de `execute-task`, verifica se summary já existe mas checkbox não está marcado:
```typescript
const status = await inspectExecuteTaskDurability(basePath, unitId);
if (status?.summaryExists && !status.taskChecked) {
  // Marca [x] no PLAN e avança sem retry
  skipExecuteTask(basePath, mid, sid, tid, status, "self-repair", 0);
}
```

---

## 6. Sistema de Timeouts (Supervisor)

### 6.1 Três Camadas de Timeout

Configurado via `preferences.md` em `auto_supervisor`:

| Timeout | Default | Comportamento |
|---------|---------|--------------|
| `soft_timeout_minutes` | 20 min | Envia mensagem de "TIME BUDGET WARNING" ao Claude via `pi.sendMessage()` |
| `idle_timeout_minutes` | 10 min | Watchdog verifica a cada 15s se houve progresso — aciona `recoverTimedOutUnit()` |
| `hard_timeout_minutes` | 30 min | Timer absoluto — aciona `recoverTimedOutUnit()` |

### 6.2 Detecção de Idle

O watchdog verifica `lastProgressAt` no runtime record:
1. Se tempo_sem_progresso >= `idle_timeout_minutes` → verifica git working tree
2. Se há mudanças no working tree (`git status --porcelain`) → atualiza `lastProgressAt` (falso positivo evitado)
3. Caso contrário → aciona recovery

### 6.3 `recoverTimedOutUnit()` — Fluxo

```
recoverTimedOutUnit(unitType, unitId, reason="idle"|"hard")
  │
  ├── [execute-task]: inspectExecuteTaskDurability()
  │     ├── summary existe + checkbox [x] + state avançou? → finalized → dispatchNextUnit()
  │     ├── attempts < max? → steer message ao Claude ("write the artifact NOW")
  │     │     idle: max=2 tentativas | hard: max=1 tentativa
  │     └── attempts exausted → skipExecuteTask() → escreve placeholder BLOCKER + avança
  │
  └── [outros tipos]: verifica se artefato esperado já existe no disco
        ├── existe? → finalized → dispatchNextUnit()
        ├── attempts < max? → steer message ao Claude
        └── attempts exausted → writeBlockerPlaceholder() + avança
```

Backoff exponencial entre recovery attempts: `min(1000 * 2^(n-2), 30000)` ms

---

## 7. Crash Recovery em Detalhe

### 7.1 `crash-recovery.ts` (85 linhas)

Lock file simples em `.gsd/auto.lock`:
- Escrito em `startAuto()` e atualizado em `dispatchNextUnit()` via `writeLock()`
- Deletado em `stopAuto()` e `clearLock()`
- Se existe na próxima inicialização → crash detectado

O lock registra o caminho do arquivo JSONL de sessão do pi (`sessionFile`), que é a fonte primária para recovery.

### 7.2 `session-forensics.ts` (500 linhas)

`synthesizeCrashRecovery()` reconstrói o contexto completo:

1. **Fonte primária**: arquivo JSONL de sessão do pi (escrito incrementalmente via `appendFileSync`)
   - Limite de 20MB para evitar OOM
   - Extrai apenas a última sessão (procura por `entry.type === "session"` de trás para frente)

2. **Fallback**: último arquivo em `.gsd/activity/*.jsonl`

3. **Extração de trace** (`extractTrace()`):
   - Tool calls com inputs e resultados
   - Arquivos escritos/lidos (deduplicados, em ordem)
   - Comandos shell executados
   - Erros ocorridos
   - Último raciocínio do agente (últimos 600 chars)

4. **Estado Git**: `git status --porcelain` + `git diff --stat`

5. **Saída**: prompt estruturado com seções:
   - Crash Recovery Briefing
   - Completed Tool Calls (comprimidos)
   - Files Already Written/Edited
   - Commands Already Run
   - Errors Before Crash
   - Current Git State
   - Last Agent Reasoning
   - Resume Instructions

Este prompt é **prefixado ao prompt normal da unidade** (máximo 50.000 chars para evitar OOM).

### 7.3 `getDeepDiagnostic()` — Retry Diagnostic

Quando uma unidade é retentada (prevCount > 0), busca diagnóstico da última tentativa:
- Lê o último arquivo `.gsd/activity/*.jsonl`
- Formata como "RETRY — your previous attempt did not produce the required artifact"
- Injeta no prompt da nova tentativa

---

## 8. `dispatch-guard.ts` (65 linhas) — Validação de Ordem

Verifica se slices anteriores estão completos no branch `main` antes de despachar:

```typescript
getPriorSliceCompletionBlocker(base, mainBranch, unitType, unitId)
```

- Apenas para `SLICE_DISPATCH_TYPES`: research-slice, plan-slice, replan-slice, execute-task, complete-slice
- Para cada milestone anterior ao target (inclusive), lê ROADMAP.md via `git show <branch>:<path>`
- Se algum slice anterior não está `done=[x]`, retorna mensagem de bloqueio
- **Lê do git commit, não do working tree** — garante que o merge já foi feito

Se blocker encontrado: `stopAuto()` + notifica erro.

---

## 9. `unit-runtime.ts` (184 linhas) — Rastreamento por Unidade

### 9.1 Sessão Por Unidade

Cada unidade recebe **sessão fresca** via `cmdCtx.newSession()`:
- O histórico de conversa anterior é descartado (context window limpo)
- Todo contexto relevante é injetado via prompt (não por conversação prévia)
- Isso é intencional: evita context window overflow em projetos longos

### 9.2 `inspectExecuteTaskDurability()`

Verifica 4 indicadores de completude de um `execute-task`:
1. `summaryExists` — T01-SUMMARY.md existe no disco
2. `taskChecked` — `- [x] **T01:` encontrado no PLAN.md via regex
3. `nextActionAdvanced` — STATE.md não menciona mais "Execute T01"
4. `mustHavesMentionedInSummary` — count de must-haves do task PLAN mencionados no summary

O indicador 4 é informacional (para diagnóstico), não bloqueia recovery.

### 9.3 Persistência no Disco

Runtime records em `.gsd/runtime/units/<unitType>-<unitId>.json`:
- Criados em `dispatchNextUnit()` via `writeUnitRuntimeRecord()`
- Atualizados pelos handlers de timeout
- Deletados por `clearUnitRuntimeRecord()` quando unidade é completada com sucesso
- Self-heal: `selfHealRuntimeRecords()` limpa records onde artefato já existe

---

## 10. `preferences.ts` (745 linhas) — Configuração

### 10.1 Caminhos de Preferences

Prioridade (maior ganha):
1. `~/.gsd/preferences.md` (global)
2. `~/.pi/agent/gsd-preferences.md` (legacy global)
3. `.gsd/preferences.md` (projeto)

Merge: projeto sobrescreve global (exceto listas como `always_use_skills` que são concatenadas).

### 10.2 Campos Relevantes para Auto-Mode

```yaml
---
models:
  research: claude-opus-4-6
  planning:
    model: claude-opus-4-6
    fallbacks: [claude-sonnet-4-5]
  execution: claude-opus-4-6
  completion: claude-sonnet-4-5

auto_supervisor:
  soft_timeout_minutes: 20
  idle_timeout_minutes: 10
  hard_timeout_minutes: 30

uat_dispatch: true
budget_ceiling: 50.00

skill_discovery: auto  # auto | suggest | off

git:
  auto_push: false
  merge_strategy: squash
  main_branch: main
---
```

### 10.3 Modelos Por Fase

`resolveModelWithFallbacksForUnit(unitType)` mapeia:
- `research-milestone`, `research-slice` → `models.research`
- `plan-milestone`, `plan-slice`, `replan-slice` → `models.planning`
- `execute-task` → `models.execution`
- `complete-slice`, `run-uat` → `models.completion`

Suporta formato legado (string) e novo formato com fallbacks (objeto).

---

## 11. Fluxo Completo: Início → Milestone → Slices → Execução → Verificação → Next Milestone

```
1. Usuário: /gsd auto

2. startAuto()
   ├── git init se necessário
   ├── ensureGitignore()
   ├── bootstrap .gsd/ se não existe
   ├── detecta crash → synthesizeCrashRecovery() se auto.lock existe
   ├── deriveState() → determina fase atual
   │     └── se nenhum milestone → showSmartEntry() (interativo com usuário)
   ├── coleta secrets pendentes (M-SECRETS.md)
   ├── snapshotSkills() para detecção de novos skills
   └── dispatchNextUnit()

3. dispatchNextUnit() [loop principal]
   ├── detecta transição de milestone
   ├── merge guard: se em slice branch e slice done → mergeSliceToMain()
   ├── deriva nova state após merge
   ├── verifica budget_ceiling
   ├── determina próximo unitType + unitId + prompt
   │   (prioridade: summarizing > run-uat > reassess > pre-planning > planning >
   │    replanning > executing > completing-milestone)
   ├── getPriorSliceCompletionBlocker() — verifica ordering no git
   ├── verifica idempotência (completed-units.json)
   │   ├── se key já existe + artefato no disco → skip → dispatchNextUnit()
   │   └── se key existe mas artefato sumiu → remove key e re-run
   ├── stuck detection: unitDispatchCount >= 3 → stopAuto()
   ├── self-repair se execute-task (summary existe, checkbox não) → skipExecuteTask()
   ├── captura métricas + activity log do unit ANTERIOR
   ├── registra unit atual em currentUnit
   ├── writeUnitRuntimeRecord() → .gsd/runtime/units/
   ├── ensurePreconditions() → cria dirs, garante slice branch existe
   ├── newSession() → sessão fresca no pi
   ├── writeLock() → atualiza auto.lock com sessão atual
   ├── injeta crash recovery ou retry diagnostic no prompt se aplicável
   ├── injeta observability repair block se issues detectadas
   ├── resolve modelo por fase + fallbacks → pi.setModel()
   ├── configura supervisor (3 timers: soft/idle/hard)
   └── pi.sendMessage(finalPrompt, { triggerTurn: true })

4. Claude executa (sessão fresca)
   ├── Lê artefatos injetados inline no prompt (sem tool calls redundantes)
   ├── Executa o trabalho
   ├── Escreve artefatos no disco
   └── Emite agent_end

5. handleAgentEnd()
   ├── clearUnitTimeout()
   ├── sleep 500ms (arquivos se assentam)
   ├── autoCommitCurrentBranch()
   ├── runGSDDoctor(fix: true, scope, fixLevel: "task") — marca checkboxes
   ├── rebuildState() → atualiza STATE.md
   ├── autoCommitCurrentBranch() (segundo commit se doutor fez fixes)
   ├── (stepMode) → showStepWizard() — aguarda confirmação do usuário
   └── dispatchNextUnit() → volta ao passo 3

6. Dentro de dispatchNextUnit() pós complete-slice:
   ├── Detecta que slice branch tem slice done
   ├── mergeSliceToMain() (squash ou merge conforme preferences)
   ├── re-derive state a partir do main
   └── continua com próxima slice ou milestone

7. Fim de milestone:
   ├── complete-milestone despacha → produz M-SUMMARY.md
   ├── deriveState() retorna phase="complete"
   └── stopAuto() — verifica próximo milestone na registry
         └── se existe outro milestone ativo → captureIntegrationBranch(next)
               + dispatchNextUnit() para o novo milestone
```

---

## 12. O Que É REAL vs. ASPIRACIONAL

### 12.1 REAL — Implementado e Funcional

- State machine completa com 10+ fases derivadas de disco (state.ts, 460 linhas)
- Loop de auto-mode com 9 tipos de unidade de trabalho distintos
- Sessão fresca por unidade (newSession() no pi)
- Stuck detection: max 3 despachos por unidade + loop pattern detection
- Timeout supervisor com 3 níveis (soft/idle/hard)
- Crash recovery com análise forense do JSONL de sessão
- Dispatch guard: verificação de ordenação no git
- Self-repair: recovery de artefatos parciais sem parar o pipeline
- Idempotência via completed-units.json com verificação cross-validation
- Git integration: slice branches, auto-commit, squash merge
- Budget ceiling: pause ao atingir custo configurado
- UAT dispatch: opcional, com pausa para UAT manual
- Adaptive reassessment: reavaliação automática após cada slice
- Per-phase model selection com fallbacks
- Skill discovery: auto-install ou suggest via npx
- Progress widget em tempo real no TUI
- Inline context: artefatos são injetados no prompt, não lidos via tool calls

### 12.2 PARCIALMENTE REAL / COM RESSALVAS

- **`recoverTimedOutUnit()` para non-execute-task**: funcional, mas a mensagem de steering é genérica — não é personalizada para cada tipo de unidade como é para execute-task
- **Reassessment**: real, mas o conteúdo do ASSESSMENT é decidido pelo LLM — o framework apenas despacha e verifica existência do arquivo
- **Git push**: suportado via `git.auto_push` mas não ativado por default — a maioria dos usuários não configura
- **Remote questions** (Slack/Discord): o campo existe na schema de preferences, mas não foi visto código de implementação nos arquivos analisados — pode estar em outro arquivo

### 12.3 ASPIRACIONAL / NÃO VERIFICADO

- **Paralelismo de slices**: a arquitetura suporta dependências entre slices, mas não há código de dispatch paralelo nos arquivos analisados — execução é estritamente sequencial
- **`discussing`, `researching`, `advancing`** como fases de Phase: declaradas em types.ts mas nunca geradas por deriveState() — são usadas pelo guided-flow ou código não analisado
- **Rollback automático de merge**: se mergeSliceToMain() falha com conflito, faz `git reset --hard HEAD` (limpeza de emergência) mas não roll-back real da branch

---

## 13. Comparação: GSD2 Auto-Mode vs. AIOX V5 ADE vs. BMAD

### 13.1 Tabela Comparativa

| Dimensão | GSD2 Auto-Mode | AIOX V5 ADE | BMAD |
|----------|---------------|-------------|------|
| **Arquitetura** | State machine + disco | Orquestrador + waves | Orquestrador + agents |
| **Granularidade** | Milestone → Slice → Task | Epic → Story → Task | Epic → Story |
| **Unidade de execução** | 1 unidade = 1 sessão fresca | 1 story = 1 agente especializado | 1 story = 1 agente |
| **Persistência de estado** | Arquivos .md + JSON em .gsd/ | .aiox/  (YAML + JSON) | Estado em memória + arquivos |
| **Crash recovery** | Análise forense JSONL + blocker placeholders | Rollback + retry via doctor | Resume manual via context |
| **Stuck detection** | MAX 3 dispatches + idle watchdog | Doctor checks + circuit breaker | Manual supervision |
| **Modelo por fase** | Sim (research/plan/exec/complete) | Sim (via team configs) | Não (modelo único) |
| **Git integration** | Branch por slice, squash merge | Branch por story, PR automation | Opcional |
| **Timeout handling** | 3 níveis (soft/idle/hard) + steering messages | Não explícito nos arquivos analisados | Não |
| **Budget control** | budget_ceiling em preferences | Não observado | Não |
| **UAT automático** | Opcional (uat_dispatch) | Integrado no workflow | Via QA agent |
| **Skill discovery** | Auto-install via npx skills | Via skill dispatcher | Skills explícitos |
| **Reassessment** | Automático após cada slice | Via IDS/doctor | Manual |
| **Observabilidade** | Progress widget TUI + activity JSONL | Dashboard + events | Status files |

### 13.2 Pontos Fortes do GSD2 em Relação ao AIOX

1. **Crash recovery é mais robusta**: GSD2 analisa o JSONL de sessão para reconstruir contexto exato. AIOX depende de doctor checks que podem perder contexto do que estava sendo feito.

2. **Idempotência real**: `completed-units.json` + cross-validation de artefato. AIOX confia mais no estado dos arquivos .md sem a camada de verificação cruzada.

3. **Timeout supervision com steering**: GSD2 envia mensagens de steering ao Claude antes de parar. AIOX não tem esse mecanismo explícito nos arquivos analisados.

4. **Sessão fresca por unidade**: GSD2 garante context window limpo. AIOX acumula contexto em sessão compartilhada (potencial overflow em projetos longos).

5. **Budget ceiling**: controle de custo nativo. AIOX não tem equivalente nos arquivos analisados.

### 13.3 Pontos Fortes do AIOX em Relação ao GSD2

1. **Multi-agente especializado**: AIOX tem PO, SM, Dev, QA, Architect como agentes distintos com prompts e memórias separadas. GSD2 usa um único Claude por unidade sem especialização de papel.

2. **Paralelismo**: AIOX tem `parallel-executor.js` e wave execution. GSD2 é estritamente sequencial.

3. **IDS (Incremental Decision System)**: AIOX tem um sistema de decisão incremental com gates de qualidade entre camadas. GSD2 não tem gates — confie que o LLM escreverá o artefato correto.

4. **Rastreamento de requirements**: GSD2 tem RequirementCounts básico via REQUIREMENTS.md. AIOX tem sistema de rastreamento mais elaborado.

5. **Integração com PM tools**: AIOX tem adapters para ClickUp, Jira, GitHub. GSD2 é standalone.

### 13.4 Diferença Filosófica Central

**GSD2**: "Uma sessão fresca por unidade, com todo contexto injetado inline. O disco é a fonte de verdade. Recupere de qualquer falha lendo o disco."

**AIOX V5**: "Agentes especializados com memórias próprias colaboram via orquestrador. O estado é distribuído entre agentes e arquivos."

**BMAD**: "Orquestrador leve que despacha agentes com papéis por story, com aprovação humana nos gates críticos."

GSD2 é mais resiliente a crashes e mais determinístico (sempre pode recomeçar do disco). AIOX é mais poderoso em projetos complexos com múltiplos agentes especializados trabalhando em paralelo.

---

## 14. Conclusão

O `auto.ts` do GSD2 é um **motor de autonomia maduro e funcional** com 2.959 linhas de código real. Não é aspiracional — cada mecanismo descrito neste relatório tem implementação concreta verificada.

Os pontos de destaque técnico:
- State machine derivada de disco (stateless entre crashes)
- Recovery forense via JSONL de sessão do pi
- Stuck detection com self-repair antes de escalar
- Timeout supervisor com steering messages (não apenas interrupção)
- Idempotência com cross-validation de artefato
- Dispatch guard que verifica ordenação via git show (não filesystem)

A maior limitação atual é a execução **estritamente sequencial** — uma slice de cada vez. Para projetos com múltiplas slices independentes, o AIOX com wave execution seria mais eficiente.
