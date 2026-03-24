# COMPARATIVE-02 — Comparação de Arquitetura Técnica

> Fase 4 — Análise Comparativa Técnica
> Data: 2026-03-13
> Base: BMAD-05, aiox-01/02/03, GSD2-02/03/04 + leitura direta de fonte

---

## 1. Token Economy — Números Reais

### 1.1 Custo Fixo por Invocação

| Componente | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|------------|-----------|---------|--------------|
| Entry point | 7–16 tokens (command file) | ~50 tokens (slash command) | N/A — CLI invocado diretamente |
| Overhead de framework por prompt | **0 tokens** | **800–2.500 tokens** (synapse XML, teto por bracket) | N/A — sessão fresca por unidade |
| Agente ativo (carga única por sessão) | 2.500–8.000 tokens (arquivo completo, 1×) | ~6.121 tokens (@dev, 558 linhas, 1× na ativação) | N/A — agente único genérico |
| Instrução ativa (por chamada) | **~900–1.200 tokens/step** (1 step por vez) | N/A (tarefas carregadas integralmente) | Task plan inline: ~2–10K tokens por unidade |
| Core OS (XML) | ~500–800 tokens (apenas workflows XML) | — | — |
| config.yaml | ~200 tokens | — | — |

**Evidências:**
- BMAD: `BMAD-05-arquitetura-completa.md` — tabela "Overhead Fixo": command 7-16, workflow.md 300-600, step ~900-1.200; "Token budget por sessão de step: workflow.md (~400) + step (~1.000)"
- AIOX: `aiox-01-context-injection.md` — token budget FRESH=800, MODERATE=1.500, DEPLETED=2.000, CRITICAL=2.500; dev agent 558 linhas / ~6.121 tokens
- GSD2: `GSD2-04-context-injection.md` — `buildExecuteTaskPrompt()` inlines task plan + slice excerpt + carry-forward summaries

### 1.2 Crescimento de Contexto ao Longo do Tempo

| Dimensão | BMAD | AIOX | GSD2 |
|----------|------|------|------|
| **Acumulação por prompt** | Baixa — step descartado após uso; frontmatter ~50 tokens persiste | Alta — synapse XML + histórico de conversa acumulam na sessão | **Zero** — nova sessão por unidade |
| **Contexto máximo em uma sessão** | Limitado: 1 step + documentos de input | Pode atingir CRITICAL (<25% restante) | Janela fresca por unidade (zero bloat) |
| **Compressão** | Nenhuma — step anterior descartado automaticamente | Memory Bridge injeta hints em DEPLETED/CRITICAL | **Carry-forward summaries**: resumos Markdown de sessões anteriores injetados comprimidos |
| **Eficiência em projetos longos** | Alta — contexto não cresce com o projeto | Decresce — bracket degrada conforme prompts acumulam | Alta — tamanho fixo por unidade independente do histórico |

### 1.3 Custo Total: Implementar uma User Story

Cenário comparável: 1 story de desenvolvimento, complexidade média.

| Fase | BMAD (dev-story, 10 steps) | AIOX (@dev + ADE execute) | GSD2 (execute-task) |
|------|---------------------------|---------------------------|---------------------|
| Overhead de framework | 0/prompt | ~800–1.500 tokens/prompt (L0+L1+L2) | 0 (fresh session) |
| Instruções totais | ~12.000 tokens em 10 chamadas separadas (~1.200/step) | Agent.md carregado 1× (~6.121) | Task prompt: ~2–10K tokens (1 sessão) |
| Acumulação na sessão | Baixa (steps descartados) | Média-Alta (prompts acumulam) | Zero (sessão termina com a unidade) |
| Distribuição temporal | 10 chamadas API distintas + HALTs | 1 sessão longa com múltiplos prompts | 1 sessão por unidade |
| Input documents (variável) | Carregados conforme necessários | Carregados no contexto | Inlined no prompt inicial |

**Conclusão:** BMAD distribui custo em chamadas pequenas com overhead zero por prompt. AIOX impõe penalidade fixa (800–2.500 tokens) em cada prompt. GSD2 elimina acumulação via sessões frescas, mas tem custo de contexto inicial concentrado por unidade.

---

## 2. Mecanismo de Ativação

### 2.1 BMAD v6.1 — Ativação via Slash Command → Load File

```
USUÁRIO: /bmad:agent:bmm:dev
    │
    ▼ Claude Code lê .claude/commands/bmad-agent-bmm-dev.md (16 linhas)
    │   "<agent-activation CRITICAL='TRUE'>
    │    1. LOAD the FULL agent file from _bmad/bmm/agents/dev.md"
    │
    ▼ LLM carrega dev.md COMPLETO (~2.500–3.500 tokens)
    │   persona (Amelia) + 7 critical_actions + menu 6 comandos
    │
    ▼ LLM executa activation sequence (steps 4–11):
    │   Step 4: read project-context.md
    │   Step 5: scan docs/ for existing artifacts
    │   Step 6: scan stories/ for current sprint
    │   Step 7: check sprint-status.yaml
    │   Step 8–10: análise do estado atual
    │
    ▼ Apresenta greeting personalizado + menu
    │
    ▼ ⏸️ HALT — aguarda input do usuário
```

**Estado após ativação:** Nenhum estado persistido. O contexto do LLM contém o arquivo do agente. Encerrar a sessão Claude Code = ativação perdida.

**Evidência:** `BMAD-05-arquitetura-completa.md` — Fluxo 2 "Ativação de agente via slash command"; `reports/bmad61/agents/BMAD-dev.md` — "7 critical_actions burned as activation steps (4-11)"

---

### 2.2 AIOX V5 — Ativação Dual: Slash Command + Hook Contínuo

```
NÍVEL 1 — Por prompt (sempre ativo):
    ▼ UserPromptSubmit → synapse-engine.cjs (timeout 5s)
    │   loadSession(sessionId) → .synapse/sessions/{uuid}.json
    │   calculateBracket(promptCount) → FRESH/MODERATE/DEPLETED/CRITICAL
    │   L0 (constitution) + L1 (global+context) → sempre injetados
    ▼ Claude vê: <synapse-rules>[CONSTITUTION][CONTEXT BRACKET]...</synapse-rules>

NÍVEL 2 — Ativação de agente (quando /AIOX:agents:dev executado):
    ▼ Claude Code carrega .aiox-core/development/agents/dev.md (558 linhas / ~6.121 tokens)
    │   persona (Dex) + 35 comandos + ADE integration + recovery system + MEMORY.md
    │
    ▼ active_agent.id = "dev" gravado em .synapse/sessions/{uuid}.json
    │
    ▼ A partir daí: todo prompt recebe L2 injection:
    │   l2-agent.js lê session.active_agent.id = "dev"
    │   carrega .synapse/agent-dev → regras específicas do agente
    ▼ Claude vê: <synapse-rules>[CONSTITUTION][BRACKET][ACTIVE AGENT: @dev]...</synapse-rules>
```

**Estado após ativação:** `active_agent.id` persistido no session JSON (TTL 7 dias). L2 injeta regras em TODOS os prompts subsequentes — mesmo que o usuário "esqueça" o agente ativo.

**Evidência:** `aiox-01-context-injection.md` — "L2 lê session.active_agent.id, busca no manifest um domínio com agentTrigger correspondente"; session schema v2.0

---

### 2.3 GSD2 v2.10.6 — Ativação via State Machine (sem conceito de "agente")

```
USUÁRIO: gsd auto
    │
    ▼ auto.ts: startAuto()
    │   detecta crash? → synthesizeCrashRecovery() com JSONL forensics
    │   deriveState() ← lê .gsd/ filesystem completo
    │   dispatchNextUnit() ← determina próxima unidade
    │
    ▼ Para cada unidade:
    │   buildXxxPrompt() ← TypeScript constrói prompt com contexto inline
    │   cmdCtx.newSession() ← SESSÃO FRESCA (contexto zerado)
    │   pi.sendMessage(prompt) ← Claude executa em sessão isolada
    │   handleAgentEnd() → autoCommit + runGSDDoctor + rebuildState
    ▼ dispatchNextUnit() ← loop
```

**Estado após ativação:** Estado 100% no filesystem `.gsd/`. Claude é stateless — a "ativação" é o prompt que o TypeScript constrói antes de cada sessão.

**Evidência:** `GSD2-02-auto-mode.md` — dispatchNextUnit() flow; `GSD2-00-inventario.md` — "piConfig.name = 'gsd'"

---

### 2.4 Tabela Comparativa de Ativação

| Dimensão | BMAD | AIOX | GSD2 |
|----------|------|------|------|
| **Mecanismo** | Slash command → load file | Slash command + hook contínuo | CLI + state machine autônoma |
| **Persistência de ativação** | Nenhuma (dura a sessão Claude Code) | Session JSON (TTL 7 dias) | N/A — estado no filesystem (sem expiração) |
| **Conhecimento de contexto** | LLM lê arquivos no momento da ativação | Synapse injeta contexto em cada prompt | TypeScript deriva e injeta antes de spawnar sessão |
| **Overhead por prompt** | 0 tokens (agente carregado 1× no início) | 800–2.500 tokens (synapse XML) | 0 overhead de framework |
| **Perda de estado** | Ao encerrar sessão Claude Code | Após 7 dias (cleanStaleSessions) | Nunca — filesystem é source of truth |
| **Multi-agente simultâneo** | Sequencial (1 agente por sessão) | Paralelo real (ADE: wave-executor + parallel-executor) | N/A — 1 agente genérico |

---

## 3. Arquitetura de Guardrails

### 3.1 Mapa de Guardrails por Framework

#### BMAD — 100% Textual

| Guardrail | Implementação | Tipo | Enforcement |
|-----------|--------------|------|-------------|
| Anti-hallucination (dev) | `<critical>NEVER mark a task complete unless ALL conditions met — NO LYING OR CHEATING</critical>` | Instrucional | LLM compliance |
| Progressive disclosure | `🚫 FORBIDDEN to generate executive summary (that's step-03 territory)` em step-02 | Instrucional | LLM compliance |
| Code review rigor | `<check if="total_issues_found lt 3"><critical>NOT LOOKING HARD ENOUGH</critical></check>` | Instrucional XML | LLM compliance |
| HALT gates | `⏸️ ALWAYS halt at menus and wait for user input` | Instrucional | LLM compliance |
| Output validation | step-06 verifica `stepsCompleted[]` antes de declarar workflow completo | Instrucional | LLM compliance |
| Continuous execution | `Execute continuously without pausing until all tasks are complete` (dev-story) | Instrucional | LLM compliance |

**Enforcement real:** Zero programático. Todos os guardrails dependem exclusivamente do LLM seguir as instruções. Nenhum mecanismo externo bloqueia desvios.

**Evidência:** `BMAD-05-arquitetura-completa.md` — "Não há código que 'executa' independentemente do LLM"; dev-story instructions.xml

---

#### AIOX V5 — Híbrido (Texto + Código Parcial)

| Guardrail | Implementação | Tipo | Enforcement |
|-----------|--------------|------|-------------|
| Constitution Art. I–V | L0 injeta 6 artigos em todo prompt | Instrucional | LLM compliance |
| Constitution Art. VI | ESLint config no projeto | **Programático** | Lint bloqueia código com imports relativos |
| Authority Rules (@devops exclusivo) | Regras em `.synapse/agent-dev`, `.synapse/agent-qa` | Instrucional | LLM compliance |
| Circuit Breaker | `circuit-breaker.js` | Programático | Ativado por condições definidas em código |
| Framework Governor | `framework-governor.js` | Programático | Supervisa execução do framework |
| ADE QA Loop | `build-orchestrator.js` fase QA, max 5 iterações, CodeRabbit | Semi-programático | Loop real, mas `performSelfCritique()` retorna 4 arrays vazios (stub) |
| Operation Guard | `permission-mode.js` + `operation-guard.js` | Programático | Controla operações por nível de permissão |
| Token Budget | `formatter.js`: trunca seções por prioridade (menor → maior) | **Programático** | SUMMARY → KEYWORD → MEMORY → SQUAD → STAR → DEVMODE → TASK → WORKFLOW |
| Recovery | `recovery-handler.js` + `stuck-detector.js` + `rollback-manager.js` | Programático | Detecta e tenta recovery automático |

**Enforcement real:** Híbrido. Art.VI (ESLint) e token budget são enforçados programaticamente. Authority rules, constitution Art.I-V e ADE self-critique dependem do LLM.

**Evidência:** `aiox-02-autonomous-engine.md` — "`performSelfCritique()` retorna 4 arrays vazios"; `aiox-03-constitution.md` — "Art.VI (real via ESLint)"

---

#### GSD2 v2.10.6 — 100% Programático

| Guardrail | Implementação | Tipo | Enforcement |
|-----------|--------------|------|-------------|
| Timeout Supervisor (3 níveis) | soft=20min / idle=10min / hard=30min | **Programático** | Termina processo se exceder |
| Stuck Detection | `MAX_UNIT_DISPATCHES=3` → bloqueia unidade, reporta ao usuário | **Programático** | Parada automática |
| Doctor Check | `runGSDDoctor(fix: true)` após cada unidade | **Programático** | Verifica e corrige artefatos automaticamente |
| Budget Ceiling | auto-pausa ao atingir limite $ configurável | **Programático** | Para execução, aguarda decisão |
| Durability Inspection | `inspectExecuteTaskDurability()` — 4 indicadores | **Programático** | Detecta unidades não duráveis antes de fechar |
| Idempotency | `completed-units.json` evita reexecução de unidades completadas | **Programático** | Impede execução duplicada |
| Crash Recovery | JSONL forensics (`session-forensics.ts`, 500 linhas) + `auto.lock` | **Programático** | Reconstrói estado de crash automaticamente |
| Git Safety | `smartStage()` exclui runtime paths automaticamente | **Programático** | Garante staging limpo sem intervenção |
| Conflict Resolution | Auto-resolve `.gsd/`, throw para código conflitante | **Programático** | Resolução diferenciada por tipo de arquivo |

**Enforcement real:** 100% programático. Nenhum guardrail depende do LLM.

**Evidência:** `GSD2-02-auto-mode.md` — timeout supervisor 3 níveis, MAX_UNIT_DISPATCHES; `GSD2-03-git-automation.md` — smartStage(), conflito handling

---

### 3.2 Comparação de Profundidade

| Dimensão | BMAD | AIOX | GSD2 |
|----------|------|------|------|
| **Tipo predominante** | Instrucional (texto) | Híbrido (texto + código parcial) | Programático (código puro) |
| **Independência do LLM** | Zero | Parcial | Total |
| **Guardrail mais forte** | `<critical>` tags em XML | ESLint para imports absolutos (Art.VI) | Timeout supervisor (3 níveis) + stuck detection |
| **Ponto cego crítico** | LLM pode ignorar qualquer instrução | ADE stubs: QA self-critique não funciona | Nenhum guardrail de *qualidade semântica* do output |
| **Recovery de falha** | HALT + orientação humana obrigatória | `recovery-handler.js` (parcial) | JSONL forensics + self-repair automático |
| **Número de camadas programáticas** | 0 | ~4–5 (ESLint, circuit-breaker, token-budget, operation-guard, governor) | ~9 (timeout, stuck, doctor, budget, durability, idempotency, crash, git-safety, conflict) |

---

## 4. Persistência e Memória

### 4.1 Modelo de Estado

| Dimensão | BMAD | AIOX | GSD2 |
|----------|------|------|------|
| **Estado do workflow** | YAML frontmatter em documentos de output (`stepsCompleted`, `lastStep`, `inputDocuments`) | `.synapse/sessions/{uuid}.json` (schema v2.0) | `.gsd/` filesystem completo (source of truth absoluta) |
| **Estado do agente** | Nenhum — agente recarregado a cada sessão | `active_agent.id` em session JSON | N/A — agente genérico |
| **Estado de progresso** | Frontmatter: `stepsCompleted: [1,2,3]` + `status: in-progress` | `prompt_count`, `active_task.id`, `active_workflow` | `completed-units.json` + fases derivadas de `.gsd/` |
| **Persistência entre sessões** | Sim — via arquivos Markdown/YAML (sem expiração) | Sim — via session JSON (TTL padrão 7 dias) | Sim — filesystem sem expiração |
| **Recovery automático** | Manual — usuário relê o arquivo e decide | Parcial — session JSON recarregado; `build-state.json` para ADE | Automático — `deriveState()` + JSONL forensics completo |

**Evidências:**
- BMAD: `BMAD-05-arquitetura-completa.md` — "step-01b detecta automaticamente o estado e retoma exatamente onde parou"
- AIOX: `aiox-01-context-injection.md` — session schema v2.0; `cleanStaleSessions()` TTL 7 dias
- GSD2: `GSD2-02-auto-mode.md` — `deriveState()` lê tudo de `.gsd/`; `GSD2-00-inventario.md` — "Estado 100% derivado de .gsd/ (Markdown files)"

### 4.2 Tipos de Memória

| Tipo de Memória | BMAD | AIOX | GSD2 |
|-----------------|------|------|------|
| **Episódica** (histórico de ações) | Nenhuma — sessões começam frescas | `.synapse/sessions/` — tracking de prompt_count, agents_activated, domains_loaded | Nenhuma por design (sessão descartada após cada unidade) |
| **Semântica** (conhecimento do projeto) | `project-context.md` + arquivos de planejamento carregados via Input Discovery Protocol | `learned-patterns.yaml` + Memory Bridge (pro feature) em DEPLETED/CRITICAL | Documentos `.gsd/` + carry-forward summaries (comprimidos por LLM) |
| **Procedimental** (como executar) | Step files + agent personas carregados just-in-time | Agent .md files + synapse domain files injetados por prompt | `buildXxxPrompt()` inlines task context antes de cada sessão |
| **Aritmética** (progresso numérico) | Frontmatter: `stepsCompleted[]` | `prompt_count` + bracket calculado | `completed-units.json` + JSONL de timing |

### 4.3 Atomicidade e Durabilidade

| Dimensão | BMAD | AIOX | GSD2 |
|----------|------|------|------|
| **Escrita atômica** | Não especificado — append-only minimiza risco de reescrita | `atomic-write.js` (write-to-tmp + rename) — previne corrupção em crash | `autoCommit()` por unidade = snapshot atômico no git |
| **Proteção a crash** | Nenhuma — arquivos podem ficar incompletos | Session JSON pode ficar em estado intermediário; `build-state.json` parcial | `auto.lock` + JSONL forensics + `synthesizeCrashRecovery()` |
| **Idempotência** | Manual — usuário verifica `stepsCompleted[]` | Não garantida — ADE pode reexecutar fases | `completed-units.json` garante idempotência total |

**Evidência:** `aiox-01-context-injection.md` — "Escrita atômica via atomic-write.js (write-to-tmp + rename)"; `GSD2-03-git-automation.md` — "autoCommit() chamado em 4 contextos"; `GSD2-02-auto-mode.md` — "auto.lock"

---

## 5. Espectro de Autonomia Progressiva

### 5.1 Posicionamento no Espectro

```
MANUAL ◄──────────────────────────────────────────────────────────► AUTÔNOMO

[BMAD v6.1]        [AIOX V5]                              [GSD2 v2.10.6]
     │                  │                                        │
     ●                  ●                                        ●
     │                  │                                        │
HALT em cada step   ADE parcial:                        Loop completo:
Aprovação humana    - planning = STUB                   - state machine
obrigatória         - execution = real                  - git automático
Git = manual        - QA = real mas com holes           - crash recovery
Party Mode =        - git = texto                       - budget ceiling
roleplay            - self-critique = STUB              - stuck detection
                    Paralelismo = real (wave-executor)  Paralelismo = N/A
```

### 5.2 Decomposição por Fase do Ciclo de Desenvolvimento

| Fase | BMAD | AIOX | GSD2 |
|------|------|------|------|
| **Descoberta/Briefing** | ★★★★ — Elicitation socrática, Party Mode para validação multi-perspectiva | ★★★ — CIS não existe; facilitation é básico | ★ — Não coberto |
| **Planejamento (PRD, Arquitetura)** | ★★★★★ — 6+ workflows dedicados, progressive disclosure, templates ricos | ★★ — `generatePlan()` é stub com regex | ★★★ — `research-milestone` + `plan-milestone` como unidades autônomas reais |
| **Implementação (código)** | ★★★ — `dev-story` executa continuamente mas requer aprovação no início/fim | ★★★★ — ADE execute phase real, parallel execution | ★★★★★ — `execute-task` em sessão fresca, loop completo |
| **QA/Testes** | ★★ — 1 workflow básico; TEA avançado mas manual | ★★★★ — QA Loop 5 iterações, CodeRabbit, 25 comandos | ★★★ — `run-uat` como unidade autônoma |
| **Git** | ★ — Manual, instruções de texto | ★★ — Permissões + authority rules + texto | ★★★★★ — `git-service.ts` 770 linhas, execSync programático |
| **Recovery de falha** | ★ — HALT + orientação humana | ★★★ — `recovery-handler.js` funcional | ★★★★★ — JSONL forensics, self-repair automático |

---

## 6. Customização e Extensão

### 6.1 Formas de Extensão

| Mecanismo | BMAD | AIOX | GSD2 |
|-----------|------|------|------|
| **Criar novos agentes** | BMB (BMAD Method Builder) — meta-agente que cria agents.md com templates e validators | Squad Creator agent + marketplace de squads | Extension system em `src/resources/extensions/` (TypeScript) |
| **Criar novos workflows** | BMB — cria workflow.md + step files seguindo templates | Criar tasks em `.aiox-core/development/tasks/` (Markdown) | Definir unidades no extension TypeScript |
| **Bases de conhecimento** | Sidecar files no agente (TEA: ~151K tokens curados) | Squad system — L5 merge de domains externos ao projeto | Extension pode enriquecer `buildXxxPrompt()` |
| **Hooks de ciclo de vida** | Nenhum | `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `PreCompact` | Extension lifecycle hooks |
| **Múltiplos LLMs** | Não — específico de IDE | Não — hooks são API do Claude Code | **Sim** — `@gsd/pi-ai` abstrai 8+ providers (Anthropic, OpenAI, Google, Azure, Bedrock, Mistral, GitHub Copilot) |
| **Replicação para outras IDEs** | Não (apenas Claude Code + Cursor parcial) | **Sim** — 5 replications: Claude/Codex/Cursor/Gemini/Antigravity | N/A — CLI externo, independente de IDE |
| **Compilação/Build de agentes** | **Sim** — pipeline src/ → dist/ (78% expansion ratio) | Não — edição direta | N/A |

**Evidências:**
- BMAD: `BMAD-05-arquitetura-completa.md` — Fluxo 6: BMB criação de novo agente; "pipeline de compilação"
- AIOX: `reports/aiox5/agents/INDICE.md` — "5 IDE replications per agent"; squad-creator agent
- GSD2: `GSD2-00-inventario.md` — "src/resources/extensions/ (56.3k): 18 extensões"; `@gsd/pi-ai` multi-provider

### 6.2 Barreira de Entrada para Extensão

| Habilidade necessária | BMAD | AIOX | GSD2 |
|-----------------------|------|------|------|
| Criar novos agentes | Markdown/YAML — **baixa barreira** | Markdown + YAML manifest — **baixa barreira** | TypeScript — **barreira técnica** |
| Criar novos workflows | Markdown + XML — **média barreira** | Markdown — **baixa barreira** | TypeScript — **barreira técnica** |
| Hooks programáticos | **Não suportado** | Node.js CJS — **média barreira** | TypeScript — **barreira técnica** |
| Publicar/distribuir | PR no repositório | Squad marketplace | `npm publish` |
| Testar modificações | Manual (rodar no Claude Code) | Manual + `skill-validator.js` | `gsd doctor` + extensão tests |

---

## 7. Síntese — Radar Comparativo

| Dimensão | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 | Vencedor |
|----------|:---------:|:-------:|:------------:|---------|
| **Eficiência de tokens** | ★★★★★ | ★★★ | ★★★★★ | BMAD = GSD2 |
| **Guardrails programáticos** | ★ | ★★★ | ★★★★★ | GSD2 |
| **Riqueza de memória** | ★★★ | ★★★★ | ★★★★ | AIOX = GSD2 |
| **Facilidade de extensão** | ★★★★ | ★★★★ | ★★ | BMAD = AIOX |
| **Autonomia** | ★★ | ★★★ | ★★★★★ | GSD2 |
| **Resiliência a falhas** | ★ | ★★★ | ★★★★★ | GSD2 |
| **Cobertura SDLC** | ★★★★★ | ★★★★ | ★★★ | BMAD |
| **Multi-LLM** | ★ | ★ | ★★★★★ | GSD2 |
| **Ativação persistente** | ★★ | ★★★★ | ★★★★★ | GSD2 |

**Conclusão arquitetural:** Cada framework é otimizado para um caso de uso primário diferente. BMAD para colaboração humano-LLM estruturada em todo o ciclo de desenvolvimento. AIOX para equipes que precisam de agentes especializados com contexto persistente e paralelismo. GSD2 para execução autônoma de código com garantias programáticas fortes — especificamente para a fase de implementação.
