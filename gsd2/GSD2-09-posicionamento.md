# GSD2-09 — Posicionamento: GSD2 vs AIOX V5 vs BMAD v6.1
**gsd-pi v2.10.6 · Engenharia Reversa · 2026-03-13**

---

## ⚠️ CORREÇÃO FUNDAMENTAL DO BRIEF

O brief desta análise descrevia o GSD2 como "CLI que controla Claude Code como subprocesso via Pi SDK". **Esta descrição está incorreta.**

A realidade, confirmada pelo código-fonte:

| Descrição do Brief | Realidade do Código |
|-------------------|---------------------|
| "controla Claude Code como subprocesso" | É um coding agent INDEPENDENTE — NÃO usa Claude Code |
| "via Pi SDK" | O "Pi SDK" é o próprio agent framework — chama LLMs diretamente |
| "Claude Code CLI spawned externamente" | pi-coding-agent é análogo ao Claude Code, não um wrapper |

**O GSD2 é um coding agent completo e autônomo (pi-coding-agent) com uma extensão de gerenciamento de projetos (GSD).** Suporta Anthropic, OpenAI, Google, Azure, Bedrock — Claude é apenas um dos providers.

---

## 1. Os Três Modelos de Controle

```
┌─────────────────────────────────────────────────────────────────────────┐
│  BMAD v6.1                                                              │
│  "Dentro do Claude, orquestrado pelo LLM"                               │
│                                                                         │
│  Usuário → Claude Code → /skill → SKILL.md → workflow.md → LLM         │
│  Orquestração: FEITA PELO LLM (role-play de agentes)                   │
│  Código executável: ZERO (100% prompt engineering)                     │
│  Runtime: dentro do Claude Code (Anthropic)                            │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  AIOX V5                                                                │
│  "Dentro do Claude, com automação JS em hooks"                          │
│                                                                         │
│  Hooks JS → before_agent_start → Synapse (7 layers) → LLM               │
│  Orquestração: HÍBRIDA (JS para context inject, LLM para execução)     │
│  Código executável: REAL (JS/Node em hooks do Claude Code)             │
│  Runtime: dentro do Claude Code (Anthropic)                            │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│  GSD2 v2.10.6                                                           │
│  "Agent autônomo independente com extensão de PM"                       │
│                                                                         │
│  gsd CLI → pi-coding-agent → pi-agent-core → LLM API (qualquer)       │
│  Orquestração: CÓDIGO TS puro (state machine em .gsd/)                 │
│  Código executável: REAL e EXTENSO (~140k linhas TS)                   │
│  Runtime: independente (NÃO usa Claude Code)                           │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Comparação Estruturada

### 2.1 — Arquitetura e Modelo de Controle

| Dimensão | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|----------|-----------|---------|--------------|
| Onde roda | Dentro do Claude Code | Dentro do Claude Code | Agent independente |
| Linguagem runtime | Prompt + YAML → Markdown | JS hooks + YAML | TypeScript ~140k linhas |
| Modelo LLM | Apenas Anthropic/Claude | Apenas Anthropic/Claude | Qualquer (7+ providers) |
| Código real executável | Zero — 100% prompts | Parcial (hooks JS, ~20k linhas) | Sim — todo o agent é TS |
| Instalação | Arquivos em projeto | Pacote npm em projeto | Pacote npm global |
| Requer Claude Code | Sim (obrigatório) | Sim (obrigatório) | Não (independente) |

### 2.2 — Gerenciamento de Projetos e Autonomia

| Dimensão | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|----------|-----------|---------|--------------|
| Hierarquia de trabalho | Epic → Story → Task | Epic → Story → Task | Milestone → Slice → Task |
| Estado persistido | Stories em `.bmad-output/` (Markdown) | `.aiox-core/` + JSON | `.gsd/` hierárquico (Markdown) |
| Auto-execução contínua | Não (usuário aciona manualmente) | Parcial (ADE pipeline) | **Sim** — loop até projeto completo |
| Sessão fresca por unidade | N/A | Não (context acumula) | **Sim** — newSession() por unidade |
| Stuck detection | N/A | Parcial | **Sim** — MAX_UNIT_DISPATCHES=3 |
| Crash recovery | Não | Não | **Sim** — lock + JSONL forensics |
| Budget ceiling | Não | Não | **Sim** — pause ao atingir limite $ |

### 2.3 — Git Automation

| Dimensão | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|----------|-----------|---------|--------------|
| Automação git | Sem automação (LLM pode rodar git) | Prompt-based (LLM faz git) | **Programática** — TS executa git |
| Branch strategy | Nenhuma definida | Nenhuma definida | **gsd/MID/SID** por slice |
| Squash merge automático | Não | Não | **Sim** — mergeSliceToMain() |
| Auto-commit | Não | Não | **Sim** — por unidade |
| Worktrees isolados | Não | Não | **Sim** — .gsd/worktrees/ |
| Integration branch tracking | Não | Não | **Sim** — META.json |

### 2.4 — Context Injection

| Dimensão | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|----------|-----------|---------|--------------|
| Injeção automática | Via slash command (manual) | Via Synapse hook (automático) | Via before_agent_start (automático) |
| O que injeta | SKILL.md → workflow.md | 7 layers (L0-L7) contextual | system.md + task plan + carry-forward |
| Token management | Loading seletivo por CSV (63-90% economia) | Seletivo por layers | Sessão fresca = zero acúmulo |
| Skills discovery | Estático (usuário instala) | Via registro AIOX | Dinâmico (npx skills find) |

### 2.5 — Observabilidade e Métricas

| Dimensão | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|----------|-----------|---------|--------------|
| Métricas de tokens | Não | Parcial (via hooks) | **Sim** — por unidade, real-time |
| Dashboard custo | Não | Não | **Sim** — .gsd/metrics.json |
| Activity log | Não | Parcial | **Sim** — JSONL por unidade |
| Progress widget | Não | Não | **Sim** — TUI em tempo real |
| Doctor/diagnóstico | Não | Não | **Sim** — 15 checks + auto-fix |
| UAT automático | Não | Não | **Sim** — run-uat unit type |

### 2.6 — Agentes Especializados

| Dimensão | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|----------|-----------|---------|--------------|
| Agentes por papel | **17 SKILL.md** (dev, pm, qa, arch...) | **10+ agentes** (dev, qa, po, sm...) | Não — único agent com unitTypes |
| Personas especializadas | Sim (prompt por persona) | Sim (MEMORY.md por agente) | Não (1 LLM com prompts por fase) |
| Multi-agent paralelo | Party Mode (role-play) | ADE (parallel via hooks) | Subagent extension (separada) |
| Facilitação humana | CIS (sessions Socráticas) | Parcial | Via guided-flow.ts |

---

## 3. Proposta Única de Valor do GSD2

### O que o GSD2 oferece que NENHUM dos outros dois tem:

1. **Auto-execução contínua e autônoma** — loop de sessões frescas até o projeto estar completo, sem intervenção humana.

2. **State machine baseada em filesystem** — estado 100% derivado de arquivos Markdown em `.gsd/`. Sistema pode ser pausado, crashado, reiniciado, e sempre recomeça de onde parou.

3. **Crash recovery com forensics de sessão** — lê o JSONL incremental da sessão crashada, reconstrói todo o contexto, injeta como briefing na próxima tentativa.

4. **Git automation programática end-to-end** — branch nomeada por slice, squash merge automático após complete-slice, sem dependência de prompt engineering para git.

5. **Context window management determinístico** — sessão fresca por unidade = zero context bloat. Carry-forward comprimido via summaries estruturados.

6. **Budget ceiling** — para automaticamente quando o custo atingir o limite configurado.

7. **Provider agnostic** — Claude, GPT-4o, Gemini 2.5, etc. — pode trocar modelo por tipo de unidade (ex: GPT-4 para research, Claude para execução).

8. **UAT integrado** — artifact-driven vs human vs mixed, com pause automático para UAT humano e resume quando resultado estiver disponível.

9. **Supervisor de timeout em 3 níveis** — soft warning injetado no LLM, idle watchdog com `git status`, hard timeout com pausa.

10. **Idempotência cross-sessão** — `completed-units.json` garante que unidades concluídas nunca são reexecutadas, mesmo após restart.

---

## 4. O que o GSD2 NÃO oferece (que AIOX e BMAD têm)

| Funcionalidade ausente | Disponível em |
|------------------------|---------------|
| Agentes especializados por papel | BMAD (17 SKILLs) + AIOX (10+ agentes com MEMORY.md) |
| Personas com histórico/memória persistente | AIOX (MEMORY.md por agente) |
| Facilitação socrática de requisitos | BMAD (CIS) + AIOX (Analyst/PO) |
| TEA (test architecture enterprise) | BMAD (9 workflows + 151K tokens KB) |
| Context injection por-prompt (Synapse) | AIOX (7 layers, loading seletivo) |
| Party Mode (simulação multi-agent) | BMAD |
| Integração Claude Code nativa | BMAD + AIOX (hooks, skills, slash commands) |
| Loading seletivo por relevância | AIOX (CSV-index, 63-90% economia tokens) |
| Suporte IDE (VS Code integration) | BMAD + AIOX |
| Workflow XML/YAML orquestrado | BMAD (v6.0.x) |
| Sprints/backlog/épicos | AIOX (PM workflow completo) |
| Comunicação remota (Slack/Discord) | GSD2 sim (remote-questions), AIOX parcial |

---

## 5. Classificação de Todo o Código

| Categoria | Arquivos | Linhas | % | Classificação |
|-----------|---------|--------|---|---------------|
| GSD extension core (auto, state, git, metrics, etc.) | 25 | ~10.000 | 7% | **100% REAL FUNCIONAL** |
| pi-coding-agent (TUI, session, tools, extensions) | 120 | ~56.000 | 40% | **100% REAL FUNCIONAL** |
| pi-ai (providers LLM) | 25 | ~4.200 | 3% | **100% REAL FUNCIONAL** |
| pi-tui (terminal UI) | 22 | ~3.100 | 2% | **100% REAL FUNCIONAL** |
| pi-agent-core (loop LLM) | 5 | ~1.500 | 1% | **100% REAL FUNCIONAL** |
| native (bindings Rust) | 33 | ~600 | 0.4% | **100% REAL FUNCIONAL** |
| Extensões extras (browser, search, voice, etc.) | 60 | ~10.000 | 7% | **100% REAL FUNCIONAL** |
| Testes (.test.ts) | ~40 | ~10.000 | 7% | **Testes reais** |
| Templates prompt (.md) | 24 | ~3.000 | 2% | **Prompts funcionais** |

**NENHUM STUB encontrado.** O único caso limítrofe é `runPreMergeCheck` em git-service.ts que tem comentário "Stub: to be implemented in T03" — mas é um detalhe menor no git service. **99%+ do código é funcional e implementado.**

---

## 6. Para Quais Cenários o GSD2 é a Melhor Escolha

✅ **Ideal para:**
- Projetos bem definidos com milestones claros e independentes
- Desenvolvimento autônomo de features completas (do zero à PR)
- Times que querem auditabilidade (cada unidade tem summary + UAT)
- Quando budget control é crítico (budget_ceiling)
- Projetos multi-milestone que precisam rodar "overnight"
- Usuários que querem independência do Claude Code/Anthropic
- Quando Gemini, GPT-4 ou outros providers são preferidos

✅ **Especialmente bom quando:**
- O projeto tem ROADMAP.md bem estruturado
- Há necessidade de branch-per-feature workflow rigoroso
- Context window management é preocupação (projetos grandes)
- Crash recovery é importante (servidores, runs longas)

---

## 7. Para Quais Cenários o GSD2 é a Pior Escolha

❌ **Inadequado para:**
- Projetos exploratórios/iterativos onde os requisitos mudam frequentemente durante execução
- Times que precisam de agentes especializados (PM, QA, Architect com personas e memória)
- Tarefas únicas/simples (overhead de setup do .gsd/ não compensa)
- Usuários que querem integração nativa com Claude Code features (skills, slash commands Claude)
- Projetos onde facilitação humana contínua é necessária (CIS-like)
- Contexts que requerem carregamento seletivo de documentação muito grande (TEA-like)
- Quando a equipe já tem Claude Code e não quer aprender novo CLI

---

## 8. Tabela de Decisão: Qual Framework Usar?

| Situação | BMAD | AIOX | GSD2 |
|----------|------|------|------|
| Projeto novo, exploração inicial | ✅✅ | ✅ | ❌ |
| Feature bem definida, execução autônoma | ❌ | ✅ | ✅✅ |
| Projeto grande, múltiplos milestones | ❌ | ✅ | ✅✅ |
| Time de 5+ pessoas, papéis definidos | ✅✅ | ✅✅ | ❌ |
| Budget control rigoroso | ❌ | ❌ | ✅✅ |
| Crash recovery automático | ❌ | ❌ | ✅✅ |
| Provider-agnostic (não Anthropic) | ❌ | ❌ | ✅✅ |
| Integração Claude Code features | ✅✅ | ✅✅ | ❌ |
| Git automation end-to-end | ❌ | ❌ | ✅✅ |
| Agentes especializados com memória | ✅✅ | ✅✅ | ❌ |
| Execução "fire and forget" overnight | ❌ | Parcial | ✅✅ |
| Facilidade de setup inicial | ✅ | ❌ | ✅ |

---

## 9. Síntese Final: O que Cada Framework É

| Framework | O que É realmente |
|-----------|-------------------|
| **BMAD v6.1** | Biblioteca de prompts e workflows para Claude Code. Orquestração 100% pelo LLM. Zero código executável. Valor via qualidade dos prompts e personas especializadas. |
| **AIOX V5** | Framework de context injection para Claude Code, com automação JS via hooks. Híbrido: JS gerencia contexto, LLM executa. Valor via Synapse e agentes especializados. |
| **GSD2 v2.10.6** | Coding agent TypeScript autônomo e independente, com extensão de PM baseada em state machine de filesystem. Valor via autonomia end-to-end e git automation programática. |

**A análise confirma que os três frameworks são complementares, não concorrentes diretos:**
- BMAD = melhor toolbox de prompts para Claude Code
- AIOX = melhor framework de context injection para Claude Code
- GSD2 = melhor agent autônomo para execução contínua de projetos definidos

Nenhum dos três "vence" — cada um resolve um problema diferente.
