# GSD2-06 — Comandos, Guided Flow e Migração

**Versão analisada:** gsd-pi v2.10.6
**Arquivos fonte:** `commands.ts`, `guided-flow.ts`, `index.ts`, `migrate/*.ts`
**Data da análise:** 2026-03-13

---

## 1. Tabela Completa de Comandos

### 1.1 Comando Principal: `/gsd`

O comando `/gsd` é o único ponto de entrada. Todos os sub-comandos são passados como argumento string para o handler.

```
/gsd [subcomando] [argumentos...]
```

**Descrição interna:** `"GSD — Get Shit Done: /gsd next|auto|stop|status|queue|prefs|doctor|migrate|remote"`

---

### 1.2 Sub-Comandos — Tabela Completa

| Sub-comando | Variantes | O que faz | Pré-condições |
|-------------|-----------|-----------|---------------|
| `/gsd` (bare) | — | Entra no modo step: executa uma unidade e pausa. Equivale a `/gsd next`. | Nenhuma (inicializa projeto se ausente) |
| `/gsd next` | `next --verbose` | Executa a próxima unidade de trabalho e pausa após conclusão. Modo passo a passo. | `.gsd/` (criado automaticamente se ausente) |
| `/gsd auto` | `auto --verbose` | Inicia auto-mode contínuo: executa unidades em loop até milestone completo. | `.gsd/` deve existir ou ser criado |
| `/gsd stop` | — | Para o auto-mode graciosamente. | Auto-mode deve estar ativo ou pausado |
| `/gsd status` | — | Abre o dashboard overlay (TUI interativa). | `.gsd/milestones/` deve existir |
| `/gsd queue` | — | Inicia fluxo conversacional para enfileirar futuros milestones. | `.gsd/` deve existir com pelo menos 1 milestone |
| `/gsd discuss` | — | Picker de slices para entrevista de contexto (loop). | `.gsd/` com milestone ativo + roadmap |
| `/gsd prefs` | — | Abre/cria arquivo de preferências globais no editor | — |
| `/gsd prefs global` | — | Mesmo que `/gsd prefs` | — |
| `/gsd prefs project` | — | Abre/cria arquivo de preferências do projeto | — |
| `/gsd prefs status` | — | Mostra status das preferências (global/project, skills resolvidos/não resolvidos) | — |
| `/gsd prefs wizard` | `wizard global`, `wizard project` | Wizard interativo de preferências (perguntas via UI) | — |
| `/gsd prefs setup` | `setup global`, `setup project` | Alias para `wizard` | — |
| `/gsd doctor` | — | Roda diagnóstico no escopo ativo (auto-detecta milestone/slice) | `.gsd/milestones/` deve existir |
| `/gsd doctor audit [scope]` | `audit M001`, `audit M001/S01` | Diagnóstico completo incluindo warnings (até 50 issues) | `.gsd/milestones/` deve existir |
| `/gsd doctor fix [scope]` | `fix M001`, `fix M001/S01` | Diagnóstico + auto-correção de issues fixáveis | `.gsd/milestones/` deve existir |
| `/gsd doctor heal [scope]` | `heal M001`, `heal M001/S01` | Diagnóstico + auto-correção + dispara LLM para corrigir issues não-fixáveis mecanicamente | `.gsd/milestones/` deve existir |
| `/gsd migrate [path]` | `migrate .`, `migrate ~/projeto` | Migra `.planning/` (formato v1) para `.gsd/` (formato v2) | Path deve ter diretório `.planning/` |
| `/gsd remote` | — | Gerencia integração com canais remotos (Slack/Discord) | — |
| `/gsd remote slack` | — | Configura canal Slack | — |
| `/gsd remote discord` | — | Configura canal Discord | — |
| `/gsd remote status` | — | Mostra status da conexão remota | — |
| `/gsd remote disconnect` | — | Desconecta do canal remoto | — |

### 1.3 Outros Comandos Registrados

| Comando | O que faz | Pré-condições |
|---------|-----------|---------------|
| `/exit` | Para auto-mode + encerra Pi graciosamente (com cleanup de locks) | — |
| `/kill` | Encerra Pi imediatamente via `process.exit(0)` (sem cleanup) | — |
| `/worktree` | Gerencia worktrees Git isoladas para desenvolvimento paralelo | Repositório Git |

### 1.4 Atalho de Teclado

| Atalho | Ação |
|--------|------|
| `Ctrl+Alt+G` | Toggle do dashboard overlay (mesmo que `/gsd status`) |

---

## 2. Fluxo do Zero ao Primeiro Milestone Executado

### 2.1 Visão Geral

```
Usuário                          GSD2                              LLM
   │                               │                                │
   ├─ /gsd ──────────────────────► │                                │
   │                               ├─ git init (se necessário)      │
   │                               ├─ mkdir .gsd/milestones         │
   │                               ├─ ensureGitignore()             │
   │                               ├─ ensurePreferences()           │
   │                               ├─ git commit "chore: init gsd"  │
   │                               │                                │
   │                               ├─ isFirst=true → dispatchWorkflow("discuss", M001)
   │                               │                                │
   │                               │ ◄──── discuss prompt ─────────►│
   │ ◄─ LLM faz perguntas ─────────│◄──── ask_user_questions() ────►│
   │                               │                                │
   ├─ responde perguntas ─────────►│                                │
   │                               │ ◄──── tool_result salva ───────│
   │                               │       em DISCUSSION.md         │
   │                               │                                │
   │  (loop de perguntas)          │ ◄──── depth_verification ──────│
   │                               │       gate detectado           │
   │                               │                                │
   │  (LLM conclui conversa)       │ ◄──── write M001-CONTEXT.md ───│
   │                               │       (desbloqueado após gate) │
   │                               │                                │
   │                               ├─ agent_end detectado           │
   │                               ├─ checkAutoStartAfterDiscuss()  │
   │                               │   CONTEXT.md existe → startAuto()
   │                               │                                │
   │                               ├─ initMetrics()                 │
   │                               ├─ saveSkillSnapshot()           │
   │                               ├─ writeLockFile()               │
   │                               │                                │
   │                               ├─ dispatch "research-milestone M001"
   │                               │                                │
   │                               │ ◄──── LLM executa research ───►│
   │                               │       escreve M001-RESEARCH.md │
   │                               │                                │
   │                               ├─ agent_end → snapshotUnitMetrics()
   │                               ├─ saveActivityLog()             │
   │                               ├─ newSession() (wipe contexto)  │
   │                               │                                │
   │                               ├─ dispatch "plan-milestone M001"│
   │                               │                                │
   │                               │ ◄──── LLM cria ROADMAP.md ────►│
   │                               │                                │
   │                               ├─ agent_end → snapshotUnitMetrics()
   │                               ├─ newSession()                  │
   │                               │                                │
   │                               ├─ dispatch "plan-slice M001/S01"│
   │                               │                                │
   │                               │ ◄──── LLM cria S01-PLAN.md ───►│
   │                               │                                │
   │                               ├─ agent_end → snapshotUnitMetrics()
   │                               ├─ newSession()                  │
   │                               │                                │
   │                               ├─ dispatch "execute-task M001/S01/T01"
   │                               │                                │
   │                               │ ◄──── LLM executa T01 ────────►│
   │                               │       escreve código           │
   │                               │       escreve T01-SUMMARY.md   │
   │                               │       marca T01 done no PLAN   │
   │                               │                                │
   │ ◄─ [MILESTONE EXECUTADO!] ────│                                │
```

---

### 2.2 Detalhamento Passo a Passo

#### Passo 1: Inicialização (`/gsd` bare)

1. `showSmartEntry()` é chamada com `step: true`
2. Verifica se `.git` existe → se não, `git init -b main`
3. `ensureGitignore()` adiciona padrões GSD ao `.gitignore`
4. `untrackRuntimeFiles()` remove arquivos runtime do git tracking
5. Cria `.gsd/milestones/` se não existe
6. `ensurePreferences()` cria template de preferências
7. `git add -A .gsd .gitignore && git commit -m 'chore: init gsd'`

#### Passo 2: Verificação de Crash

8. `readCrashLock()` verifica se existe `LOCK.json` de sessão anterior
9. Se sim: mostra wizard de recuperação com opções "Resume" ou "Continue manually"

#### Passo 3: Detecção de Estado

10. `deriveState()` lê disco e infere estado atual
11. Como `!state.activeMilestone` e `isFirst=true`: pula wizard, vai direto para discuss

#### Passo 4: Discuss (Elicitação de Requisitos)

12. `pendingAutoStart` é configurado com `{ctx, pi, basePath, milestoneId: "M001", step: true}`
13. `dispatchWorkflow(pi, buildDiscussPrompt("M001", "New project, milestone M001..."))` envia o workflow + prompt ao LLM
14. LLM usa `ask_user_questions()` para fazer perguntas ao usuário
15. Hook `tool_result` persiste cada exchange em `M001-DISCUSSION.md`
16. Hook `tool_call` **bloqueia** escrita em `M001-CONTEXT.md` até que `depth_verification` seja detectado na `id` de uma questão
17. LLM confirma profundidade (`ask_user_questions` com `id: "depth_verification"`) → `depthVerificationDone = true`
18. LLM escreve `M001-CONTEXT.md` (agora permitido)

#### Passo 5: Auto-Start Pós-Discuss

19. `agent_end` é disparado após o LLM terminar
20. `checkAutoStartAfterDiscuss()` detecta `pendingAutoStart` + verifica que `M001-CONTEXT.md` existe
21. Chama `startAuto(ctx, pi, basePath, false, { step: true })`

#### Passo 6: Auto-Mode Loop

22. `initMetrics(basePath)` inicializa ledger de métricas
23. `saveSkillSnapshot()` registra skills instaladas
24. `writeLockFile()` cria `LOCK.json` para detecção de crash
25. Loop: para cada unidade pendente:
    a. `deriveState()` determina próxima unidade
    b. Carrega `GSD-WORKFLOW.md` e prompt específico da unidade
    c. `newSession()` limpa contexto anterior
    d. `sendMessage()` dispara LLM com workflow + prompt
    e. LLM executa a unidade (escreve arquivos, lê código, executa bash)
    f. `agent_end` → `handleAgentEnd()`:
       - `snapshotUnitMetrics()` captura métricas antes do wipe
       - `saveActivityLog()` salva sessão completa como JSONL
       - `newSession()` limpa contexto
       - Loop para próxima unidade

#### Passo 7: Sequência de Unidades para M001

Para um milestone novo, a sequência típica é:

```
1. research-milestone  M001           → escreve M001-RESEARCH.md
2. plan-milestone      M001           → escreve M001-ROADMAP.md
3. plan-slice          M001/S01       → escreve S01-PLAN.md
4. execute-task        M001/S01/T01   → escreve código + T01-SUMMARY.md
5. execute-task        M001/S01/T02   → escreve código + T02-SUMMARY.md
   ... (uma unidade por task)
6. complete-slice      M001/S01       → escreve S01-SUMMARY.md + S01-UAT.md
                                       → marca S01 done no ROADMAP
                                       → squash-merge para main
7. plan-slice          M001/S02       → escreve S02-PLAN.md
   ... (repete para cada slice)
8. complete-milestone  M001           → escreve M001-SUMMARY.md
                                       → atualiza registro
```

---

## 3. Guided Flow — Wizard de Entrada Inteligente

### 3.1 Visão Geral

`showSmartEntry()` é o ponto de entrada para `/gsd` (bare) e `/gsd next`. Analisa o estado atual do projeto e apresenta um wizard contextual via `showNextAction()` (UI de seleção de ação).

### 3.2 Fluxograma de Decisão do Smart Entry

```
showSmartEntry()
│
├─ git init (se não existe)
├─ ensureGitignore()
│
├─ crashLock existe?
│  ├─ SIM → wizard "Resume" / "Continue manually"
│  └─ NÃO → continua
│
├─ state.activeMilestone = null?
│  ├─ pendingAutoStart já ativo? → notify "Discussion in progress"
│  │
│  ├─ isFirst (sem milestones)?
│  │  └─ dispatchWorkflow("discuss") → CONTEXT.md → auto-start
│  │
│  └─ tem milestones mas nenhum ativo?
│     └─ wizard: "Create next milestone"
│        └─ dispatchWorkflow("discuss") → auto-start
│
├─ state.phase = "complete"?
│  └─ wizard: "Start new milestone" | "View status"
│
├─ state.activeSlice = null?
│  ├─ sem roadmap?
│  │  ├─ sem context → wizard: "Plan" | "Discuss first" | "Skip" | "Discard"
│  │  └─ com context → wizard: "Plan" | "Skip" | "Discard"
│  │     ├─ "Plan" → dispatchWorkflow("guided-plan-milestone")
│  │     ├─ "Discuss" → dispatchWorkflow("guided-discuss-milestone")
│  │     ├─ "Skip milestone" → cria próximo milestone ID, dispatchWorkflow("discuss")
│  │     └─ "Discard milestone" → confirm → rmSync(mDir) → recursão
│  │
│  └─ com roadmap (mas sem slice ativo)?
│     └─ wizard: "Go auto" | "View status"
│        └─ "Go auto" → startAuto()
│
├─ state.phase = "planning"?
│  │  (slice ativo sem PLAN.md)
│  └─ wizard: "Plan SXX" | "Discuss first" | "Research first" | "View status"
│     ├─ "Plan"     → dispatchWorkflow("guided-plan-slice")
│     ├─ "Discuss"  → dispatchWorkflow("guided-discuss-slice") [com contexto inline]
│     └─ "Research" → dispatchWorkflow("guided-research-slice")
│
├─ state.phase = "summarizing"?
│  │  (todas tasks done, falta slice summary)
│  └─ wizard: "Complete SXX" | "View status"
│     └─ "Complete" → dispatchWorkflow("guided-complete-slice")
│
└─ state.activeTask existe?
   └─ wizard: "Resume/Execute TXX" | "Go auto" | "View status"
      ├─ "Execute" → dispatchWorkflow("guided-execute-task") ou "guided-resume-task"
      ├─ "Go auto" → startAuto()
      └─ fallback → fireStatusViaCommand()
```

---

### 3.3 Prompts Disparados pelo Guided Flow

| Prompt | Quando | O que o LLM deve fazer |
|--------|--------|----------------------|
| `discuss` | Novo projeto / novo milestone | Conversar com usuário, capturar contexto, escrever CONTEXT.md + ROADMAP.md |
| `guided-discuss-milestone` | Milestone sem context, usuário quer discutir primeiro | Capturar decisões antes de planejar |
| `guided-plan-milestone` | Milestone com context, sem ROADMAP | Decompor em slices com boundary map |
| `guided-discuss-slice` | Slice sem context | Entrevistar usuário sobre slice específico, escrever CONTEXT.md |
| `guided-plan-slice` | Slice com context/research, sem PLAN | Decompor em tasks com must-haves |
| `guided-research-slice` | Slice sem research, usuário quer pesquisar primeiro | Explorar codebase e docs relevantes |
| `guided-execute-task` | Task ativa sem continue.md | Executar task seguindo PLAN.md |
| `guided-resume-task` | Task ativa com continue.md | Retomar tarefa de onde parou |
| `guided-complete-slice` | Todas tasks done | Escrever summary, UAT, marcar done, squash-merge |
| `queue` | `/gsd queue` | Enfileirar novos milestones futuros (não interfere com execução atual) |
| `guided-discuss-slice` (deep) | `/gsd discuss` | Loop de entrevistas de slice com contexto inline pré-carregado |

---

### 3.4 Fluxo `/gsd queue` — Enfileiramento de Milestones Futuros

O `/gsd queue` é seguro para rodar durante execução do auto-mode:

1. Verifica `.gsd/` existe
2. `deriveState()` para obter milestone ativo e pendências
3. `buildExistingMilestonesContext()` coleta:
   - `PROJECT.md` (visão geral)
   - `DECISIONS.md` (decisões arquiteturais)
   - Para cada milestone: status, CONTEXT.md, SUMMARY.md (se completo), ROADMAP.md (se ativo/pendente)
   - `QUEUE.md` (histórico de queue anterior)
4. Calcula próximos IDs disponíveis (`nextId`, `nextIdPlus1`)
5. Dispara prompt `queue` com todo esse contexto
6. LLM conversa com usuário, escreve CONTEXT.md de novos milestones (sem ROADMAP — JIT)
7. Auto-mode os pegará naturalmente quando avançar até eles

---

### 3.5 Fluxo `/gsd discuss` — Entrevista de Slice

O `/gsd discuss` roda um loop interativo de entrevistas de slice:

1. Verifica `.gsd/`, milestone ativo e roadmap existem
2. Filtra slices não-concluídos do roadmap atual
3. Exibe picker com todos os slices pendentes
4. Usuário seleciona um slice
5. `buildDiscussSlicePrompt()` constrói prompt com contexto inline pré-carregado:
   - ROADMAP.md do milestone (para ver slices adjacentes)
   - CONTEXT.md do milestone (intenção geral)
   - RESEARCH.md do milestone (contexto técnico)
   - DECISIONS.md do projeto (decisões arquiteturais)
   - SUMMARY.md de slices concluídos (o que já foi construído)
6. LLM faz entrevista, escreve `S01-CONTEXT.md` no diretório do slice
7. `ctx.waitForIdle()` espera LLM terminar
8. Volta para o picker (loop) — usuário pode entrevistar múltiplos slices

---

### 3.6 Preferências Wizard — Perguntas Realizadas

O `/gsd prefs wizard` faz as seguintes perguntas via UI de input:

#### Modelos por Fase
Para cada fase (`research`, `planning`, `execution`, `completion`):
- Pergunta: `Model for {phase} phase (current: {model}):`
- Placeholder: `e.g. claude-sonnet-4-20250514`
- Ação: Salva em `preferences.models.{phase}`

#### Timeouts do Auto-Supervisor
Para cada campo (`soft_timeout_minutes`, `idle_timeout_minutes`, `hard_timeout_minutes`):
- Pergunta: `{label} (current/default):`
- Validação: deve ser número inteiro
- Defaults: 20, 10, 30 minutos respectivamente

#### Git Main Branch
- Pergunta: `Git main branch (current: {branch}):`
- Default: `main`
- Salva em `preferences.git.main_branch`

#### Skill Discovery Mode
- Pergunta: `Skill discovery mode (current: {mode}):`
- Opções: `auto`, `suggest`, `off`, `(keep current)`
- Salva em `preferences.skill_discovery`

---

### 3.7 Contexto Injetado em Execução de Tasks

Para cada `execute-task`, o `before_agent_start` hook injeta automaticamente:

**Conteúdo da injeção (`[GSD Guided Execute Context]`):**
1. **Resume State** — lê `CONTINUE.md` (se existe) com: status, progresso (step/totalSteps), trabalho concluído, trabalho restante, decisões, próxima ação
2. **Carry-Forward Context** — lê SUMMARYs de tasks anteriores do slice com: title, one-liner, provides, decisions, patterns, diagnostics
3. **Inlined Task Plan** — conteúdo do `T01-PLAN.md` (contrato de execução local autorizado)
4. **Slice Plan Excerpt** — extrai Goal, Demo, Verification e Observability/Diagnostics do `S01-PLAN.md`
5. **Backing Source Artifacts** — paths relativos do plano do slice e da task para referência

---

## 4. Migrate: Migração v1 (.planning) para v2 (.gsd)

### 4.1 O que é o .planning (v1)

O formato `.planning` é a versão anterior do GSD. As diferenças estruturais são:

| Aspecto | v1 (.planning) | v2 (.gsd) |
|---------|----------------|-----------|
| Hierarquia | `phases/NN-slug/` com plans/summaries | `milestones/MNN/slices/SNN/tasks/` |
| Identificadores | Números (ex: `29-01`) + slugs | IDs estruturados (M001, S01, T01) |
| Planos | XML-in-Markdown (`<objective>`, `<tasks>`, `<verification>`) | Markdown puro com seções `## Tasks` |
| Summaries | YAML frontmatter com hífens (`key-files:`, `tech-stack:`) | YAML frontmatter com underscores (`key_files:`) |
| Roadmap | Flat (`- [x] Phase 25: Title`) ou milestone-sectioned (`## v2.0 — Title`) | `- [x] **S01: Title** \`risk:medium\`` |
| Milestones | `milestones/` dir com `vX.Y-ROADMAP.md` | `milestones/M001/M001-ROADMAP.md` |
| Quick tasks | `quick/NNN-slug/` | Sem equivalente direto |
| Requirements | Status como heading ou bullet checkbox | Seções `## Active/Validated/Deferred/Out of Scope` com `### R001 — Title` |
| Research | `research/` no root ou por phase | Por milestone e por slice |
| Config | `config.json` | `preferences.md` (YAML frontmatter) |
| State | `STATE.md` estático | `STATE.md` recalculado dinamicamente via `deriveState()` |

---

### 4.2 Pipeline de Migração

```
/gsd migrate [path]
       │
       ▼
 1. VALIDAÇÃO (validator.ts)
    ├─ Verifica que o diretório existe
    ├─ Warnings: ROADMAP.md, PROJECT.md, REQUIREMENTS.md, STATE.md, phases/ ausentes
    └─ Fatal: diretório não existe → bloqueia
       │
       ▼
 2. PARSING (parser.ts)
    ├─ PROJECT.md → string raw
    ├─ ROADMAP.md → PlanningRoadmap (3 estratégias de parse)
    ├─ REQUIREMENTS.md → PlanningRequirement[]
    ├─ STATE.md → PlanningState (currentPhase, status)
    ├─ config.json → PlanningConfig
    ├─ phases/ → Record<dirName, PlanningPhase>
    │   └─ NN-slug/  → plans{}, summaries{}, research[], verifications[], extraFiles[]
    ├─ quick/ → PlanningQuickTask[]
    ├─ milestones/ → PlanningMilestone[]
    └─ research/ → PlanningResearch[]
       │
       ▼
 3. TRANSFORMAÇÃO (transformer.ts)
    ├─ PlanningProject → GSDProject
    ├─ Detecta estrutura do roadmap:
    │   ├─ Multi-milestone: cada seção → um GSDMilestone (M001, M002, ...)
    │   ├─ Flat phases: tudo → M001 "Migration"
    │   └─ Sem roadmap: filesystem phases → M001 "Migration"
    ├─ Para cada milestone:
    │   ├─ Ordena phases por número
    │   ├─ phase → GSDSlice (S01, S02, ...)
    │   │   ├─ plano N → GSDTask (T01, T02, ...)
    │   │   ├─ summary existindo → task.done = true
    │   │   └─ agrega research das phases
    │   └─ requirements: normaliza status (complete/done/shipped → validated)
    └─ Deriva vision do PROJECT.md ou roadmap title
       │
       ▼
 4. PREVIEW (preview.ts)
    ├─ milestoneCount, totalSlices, totalTasks
    ├─ doneSlices, doneTasks, percentuais
    └─ requirements breakdown (active/validated/deferred)
       │
       ▼
 5. CONFIRMAÇÃO (UI showNextAction)
    ├─ Mostra estatísticas do preview
    ├─ Avisa se .gsd/ já existe (será sobrescrito)
    └─ Espera: "Write .gsd directory" | "Cancel"
       │
       ▼
 6. ESCRITA (writer.ts)
    ├─ .gsd/PROJECT.md (passthrough ou stub)
    ├─ .gsd/DECISIONS.md (key_decisions extraídas ou template vazio)
    ├─ .gsd/STATE.md (stub — será recalculado)
    ├─ .gsd/REQUIREMENTS.md (grouped by status: Active/Validated/Deferred/Out of Scope)
    └─ Para cada milestone:
        ├─ M001/M001-ROADMAP.md (formato v2 parseável)
        ├─ M001/M001-CONTEXT.md (stub mínimo)
        ├─ M001/M001-RESEARCH.md (se existe research)
        └─ Para cada slice:
            ├─ M001/slices/S01/S01-PLAN.md (Goal, Demo, Tasks checklist)
            ├─ M001/slices/S01/S01-RESEARCH.md (se existe)
            ├─ M001/slices/S01/S01-SUMMARY.md (se slice done, com frontmatter v2)
            └─ Para cada task:
                ├─ M001/slices/S01/tasks/T01-PLAN.md (Description, Must-Haves, Files)
                └─ M001/slices/S01/tasks/T01-SUMMARY.md (se task done, com frontmatter v2)
       │
       ▼
 7. REVIEW OFFER (pós-escrita)
    └─ Offer: "Review migration" (LLM audita output) | "Skip review"
       └─ Review: agent verifica estrutura, deriveState() round-trip, requirement statuses
```

---

### 4.3 Parsing do ROADMAP.md v1 (3 Estratégias)

O parser `parseOldRoadmap()` suporta três formatos históricos:

**Estratégia 1: `<details><summary>` blocks**
```html
<details>
<summary>v2.0 Foundation (Phases 1-5)</summary>
- [x] Phase 1: Setup
- [ ] Phase 2: Auth
</details>
```
→ Cada `<details>` vira um `PlanningRoadmapMilestone`

**Estratégia 2: `## heading` sections**
```markdown
## v2.0 — Foundation
- [x] Phase 1: Setup
- [ ] Phase 2: Auth

## v3.0 — Advanced
- [ ] Phase 10: Search
```
→ Cada `##` heading vira um `PlanningRoadmapMilestone`

**Estratégia 3: Flat (sem milestones)**
```markdown
- [x] Phase 1: Setup
- [x] Phase 2: Auth
- [ ] Phase 3: API
```
→ Todas as linhas de checkbox vão para `phases[]` (um único milestone sintético M001)

**Formatos de linha de fase aceitos:**
- `- [x] Phase 25: Auth System (3/3 plans) -- completed`
- `- [x] 25: Auth System`
- `- [x] Phase 25 — Auth System`
- `- [x] 25 — Auth System`
- `- [x] **Phase 25: Auth System**` (com bold)

---

### 4.4 Parsing do PLAN.md v1 (XML-in-Markdown)

Os planos v1 usavam XML embutido em markdown:

```markdown
---
phase: "25"
plan: "01"
type: feature
wave: 1
depends_on: ["24-02"]
files_modified: ["src/auth/routes.ts"]
autonomous: true
must_haves:
  truths:
    - JWT tokens are validated
  artifacts:
    - src/auth/middleware.ts exists
  key_links:
    - https://jwt.io/docs
---

<objective>
Implement JWT authentication middleware
</objective>

<tasks>
<task>Create src/auth/middleware.ts</task>
<task>Add validation logic</task>
</tasks>

<context>
Using jsonwebtoken library
</context>

<verification>
Run: npm test src/auth
</verification>
```

→ O transformer extrai `objective` → `GSDTask.description` e `must_haves.truths` → `GSDTask.mustHaves`

---

### 4.5 Mapeamento de IDs v1 → v2

| v1 | v2 | Lógica |
|----|----|----|
| `phases/29-auth-system/` | `M001/slices/S01/` | Posição no roadmap ordenado por número |
| `29-01-PLAN.md` | `M001/slices/S01/tasks/T01-PLAN.md` | Posição no array de plans ordenado por número |
| `29-01-SUMMARY.md` | `M001/slices/S01/tasks/T01-SUMMARY.md` | Mesmo índice que o PLAN |
| `milestones/v2.2-ROADMAP.md` | `M002-ROADMAP.md` | Posição no array de milestones |
| `REQUIREMENTS.md` R-bullet | `REQUIREMENTS.md` `### R001 — Title` | Preserva IDs se existem, gera Rnnn se não |

---

### 4.6 Normalização de Status de Requisitos

| Status v1 | Status v2 |
|-----------|-----------|
| `active` | `active` |
| `validated` | `validated` |
| `deferred` | `deferred` |
| `complete` | `validated` |
| `completed` | `validated` |
| `done` | `validated` |
| `shipped` | `validated` |
| qualquer outro | `active` |

---

### 4.7 O que NÃO é Migrado

| Dado v1 | Situação na migração |
|---------|---------------------|
| `quick/` tasks | Parsed mas não escritos como estrutura GSD v2 (sem mapeamento direto) |
| `milestones/` dir | Parsed mas não integrado à estrutura de saída (só `phases/` viram slices) |
| `config.json` | Parsed mas não convertido (sem equivalente direto em preferências v2) |
| Verification files | Preservados em `extraFiles` mas não escritos separadamente |
| Estado de resumo (`STATE.md`) | Stub criado — será recalculado por `deriveState()` na primeira execução |
| Boundary map | Ausente no v1 — criado vazio `[]` |
| Milestone CONTEXT | Stub mínimo criado: "Migrated milestone — no upstream dependencies." |

---

## 5. Hooks do Sistema (index.ts)

### 5.1 Hooks Registrados

| Evento | O que faz |
|--------|-----------|
| `session_start` | Renderiza logo ASCII + status da conexão remota |
| `before_agent_start` | Injeta system context GSD, preferências, skills, worktree context, contexto de task |
| `agent_end` | Avança auto-mode (next unit) ou inicia auto após discuss |
| `session_before_compact` | Bloqueia compactação durante auto-mode; salva `CONTINUE.md` durante execução manual |
| `session_shutdown` | Salva activity log da unidade atual em crash/Ctrl+C |
| `tool_call` | Bloqueia escrita em `CONTEXT.md` até `depth_verification` durante discuss |
| `tool_result` | Persiste exchanges `ask_user_questions` em `DISCUSSION.md`; detecta depth gate |

### 5.2 Ferramentas Dinâmicas Registradas

O `index.ts` sobrescreve as ferramentas built-in do Pi para suporte a worktrees:

| Ferramenta | Por que sobrescrita |
|------------|---------------------|
| `bash` | Lê `process.cwd()` dinamicamente (worktree muda cwd via `process.chdir()`); injeta timeout padrão de 120s |
| `write` | Cria novo `createWriteTool(process.cwd())` em cada chamada |
| `read` | Cria novo `createReadTool(process.cwd())` em cada chamada |
| `edit` | Cria novo `createEditTool(process.cwd())` em cada chamada |

**Motivação:** As ferramentas built-in do Pi capturam `cwd` no startup. Quando `/worktree switch` chama `process.chdir()`, as ferramentas estáticas ainda apontam para o diretório original. As versões dinâmicas resolvem isso.
