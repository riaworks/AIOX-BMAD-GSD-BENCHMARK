# COMPARATIVE-00 — Modelos de Controle: A Diferença Fundamental

> Fase 4 — Análise Comparativa Técnica
> Data: 2026-03-13
> Base: Reports BMAD-00/05, aiox-00/01/02, GSD2-00/02/04

---

## 1. Tabela: Arquitetura de Controle (3-Way)

| Pergunta | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|----------|-----------|---------|--------------|
| **Onde vive o runtime?** | Dentro do LLM (Claude Code) — tudo são arquivos de texto lidos pelo LLM | Dentro do Claude Code + hooks Node.js executados pelo sistema | Fora do Claude Code — CLI TypeScript externo (`gsd` process) que controla Claude como subprocess |
| **Quem controla o fluxo?** | LLM lê `workflow.md` e `step-XX.md` e decide o próximo passo | Sistema duplo: hooks JS decidem o que injetar; LLM decide o que executar | TypeScript state machine (`auto.ts`, 2.959 linhas) — programático e determinístico |
| **Como injeta contexto?** | Slash commands (`/bmad:...`) carregam arquivos no contexto Claude Code; workflow.md instrui LLM a carregar step files progressivamente | Hook `UserPromptSubmit` (`synapse-engine.cjs`) injeta XML `<synapse-rules>` em cada prompt; layers L0-L7 | `buildXxxPrompt()` em TypeScript lê arquivos do disco e os serializa como string — injeção única antes de spawnar cada sessão |
| **Sessão limpa entre tarefas?** | Não — uma sessão contínua no Claude Code; estado via frontmatter YAML nos docs | Não — sessão acumulativa no Claude Code; estado em `.synapse/sessions/{uuid}.json` | **Sim** — `cmdCtx.newSession()` antes de cada unidade de trabalho; context window zerado entre tasks |
| **Git automation?** | Prompt-based — instruções textuais para o Claude executar git manualmente | Prompt-based — instruções via Synapse system context; Claude Code executa com permissões | **Programático real** — `git-service.ts` (770 linhas) usa `execSync` diretamente; `autoCommit()`, `mergeSliceToMain()`, branches automáticas `gsd/M001/S01` |
| **Pode rodar sem humano?** | Limitado — todo workflow tem `HALT` gates: "ALWAYS halt at menus and wait for user input" | Parcial — ADE pipeline (`build-orchestrator.js`) pode executar autônomo, mas `generatePlan()` é stub; `performSelfCritique()` retorna arrays vazios | **Sim** — `gsd auto` entra em loop autônomo completo: research → plan → execute → summarize → merge → próximo milestone |
| **Precisa de Claude Code IDE?** | Sim — slash commands e contexto de sessão requerem Claude Code | Sim — hooks `UserPromptSubmit` e `PreToolUse` são APIs do Claude Code | Sim — controla Claude Code como subprocess via `echo '...' \| claude --print --dangerously-skip-permissions` |
| **Funciona com outros LLMs?** | Teoricamente sim (qualquer IDE com slash commands); na prática foi testado apenas com Claude | Não — hooks são APIs do Claude Code; sintaxe `@agente` é específica do Claude Code | **Sim** — `@gsd/pi-ai` abstrai 8+ provedores (Anthropic, OpenAI, Google, Azure, Bedrock, Mistral, Codex, GitHub Copilot) |

---

## 2. Diagrama de Controle por Framework

### 2.1 BMAD v6.1 — Controle via Prompt Engineering

```
USUÁRIO
  │
  ▼ /bmad:bmm:create-prd
CLAUDE CODE
  │ carrega .claude/commands/bmad-bmm-create-prd.md (7-16 linhas)
  │
  ▼ LLM recebe instrução: "load workflow.md"
WORKFLOW.MD (~400 tokens)
  │ instrução: "load config.yaml, then load step-01-init.md"
  │
  ▼ STEP-01-INIT.MD (~900 tokens) ← apenas 1 step em memória por vez
LLM EXECUTA + ESCREVE OUTPUT
  │
  ▼ menu [A] [P] [C]
HALT — AGUARDA USUÁRIO
  │ usuário escolhe [C]
  ▼ STEP-02-*.MD (step-01 descartado)
LLM EXECUTA
  │
  [repete por N steps]
```

**Evidência**: `bmad-05-arquitetura-completa.md` — "Just-In-Time Loading: Only the current step file is in memory — never load future step files until told to do so"; "⏸️ ALWAYS halt at menus and wait for user input"

**Natureza do controle**: O LLM é o "executor" e o "interpretador de programa" ao mesmo tempo. Os arquivos `.md` são o programa. Não há processo separado.

---

### 2.2 AIOX V5 — Controle via Hooks + LLM Híbrido

```
USUÁRIO DIGITA PROMPT
  │
  ▼ [Claude Code: evento UserPromptSubmit]
  │ JSON via stdin → .claude/hooks/synapse-engine.cjs
  │
  ▼ SYNAPSE ENGINE (Node.js, ~5 segundos max)
  │ ├─ loadSession(sessionId) → .synapse/sessions/{uuid}.json
  │ ├─ calculateBracket(promptCount) → FRESH/MODERATE/DEPLETED/CRITICAL
  │ ├─ layers L0 (constitution) + L1 (global) + L2 (se agente ativo)
  │ └─ formatSynapseRules() → XML <synapse-rules>...</synapse-rules>
  │
  ▼ CLAUDE CODE injeta additionalContext no prompt
  │
  ▼ LLM VÊ: prompt original + <synapse-rules>
LLM EXECUTA (com contexto enriquecido)
  │
  ▼ [opcional: /AIOX:agents:dev ativa um agente]
  │ LLM carrega .aiox-core/development/agents/dev.md
  │
  ▼ build autonomo: ADE via "echo '...' | claude --print --dangerously-skip-permissions"
```

**Evidência**: `aiox-01-context-injection.md` — synapse-engine.cjs linha 1-114; `aiox-02-autonomous-engine.md` — "O mecanismo concreto de execução é: o prompt é enviado ao processo `claude` via `echo '...' | claude --print --dangerously-skip-permissions`"

**Natureza do controle**: Híbrida — Node.js decide o que injetar no contexto, LLM decide como agir. O ADE usa o Claude como subprocess mas não tem state machine programática.

---

### 2.3 GSD2 v2.10.6 — Controle via State Machine Programática

```
USUÁRIO: gsd auto
  │
  ▼ auto.ts: startAuto()
  │ ├─ detecta crash? → synthesizeCrashRecovery()
  │ ├─ deriveState() ← lê TUDO do disco em .gsd/
  │ └─ dispatchNextUnit()
  │
  ▼ STATE MACHINE DETERMINA próxima unidade:
  │   research-milestone | plan-milestone | research-slice | plan-slice |
  │   execute-task | complete-slice | run-uat | replan-slice | complete-milestone
  │
  ▼ buildXxxPrompt() ← TypeScript lê arquivos do disco, serializa como string
  │
  ▼ cmdCtx.newSession() ← SESSÃO FRESCA (context zerado)
  │
  ▼ pi.sendMessage(prompt) ← Claude executa em sessão isolada
  │
  ▼ handleAgentEnd()
  │ ├─ autoCommitCurrentBranch() ← git via execSync (programático)
  │ ├─ runGSDDoctor(fix: true) ← verifica e corrige artefatos
  │ ├─ rebuildState() ← relê disco
  │ └─ dispatchNextUnit() ← loop
  │
  ▼ [se slice completo] mergeSliceToMain() ← squash-merge automático
  │
  ▼ [se milestone completo] stopAuto() ou próximo milestone
```

**Evidência**: `GSD2-02-auto-mode.md` — "auto.ts é um motor de autonomia maduro e funcional com 2.959 linhas de código real"; `GSD2-03-git-automation.md` — "Toda operação git é executada pelo processo Node via `execSync`"

**Natureza do controle**: Programática pura — TypeScript toma todas as decisões estruturais. Claude é chamado apenas como "executor" de unidades específicas, sem poder sobre o fluxo global.

---

## 3. Implicações da Diferença de Controle

### 3.1 O que cada modelo PERMITE que os outros não permitem

| Capacidade | BMAD | AIOX | GSD2 |
|-----------|------|------|------|
| **Progressive disclosure real** (LLM apenas vê 1 step por vez) | ✅ Nativo | ❌ Não — task inteira é carregada | ✅ Parcial — task plan inline |
| **Agentes especializados com personas** | ✅ 10 agentes + módulos externos | ✅ 12 agentes + authority rules | ❌ Um agente genérico "GSD" |
| **Autonomia sem intervenção humana** | ❌ HALT em cada step | ⚠️ ADE parcial (generatePlan=stub) | ✅ Auto mode completo |
| **Git automático programático** | ❌ Prompt-based | ❌ Prompt-based | ✅ TypeScript execSync |
| **Sessão fresca por tarefa** | ❌ Manual | ❌ Acumulativa | ✅ newSession() automático |
| **Crash recovery forense** | ❌ Manual | ⚠️ Parcial (build-state.json) | ✅ JSONL forensics + auto.lock |
| **Multi-LLM (não-Claude)** | ❌ Específico de IDE | ❌ Específico de Claude Code | ✅ 8+ provedores |
| **Creative/facilitation workflows** | ✅ CIS + Party Mode + TEA | ⚠️ Limitado | ❌ Não — apenas coding |
| **Token efficiency por step** | ✅ ~900 tokens/step | ❌ 6.000+ tokens/agente ativo | ✅ Fresh session (zero acúmulo) |
| **Budget ceiling automático** | ❌ Não | ❌ Não | ✅ budget_ceiling em preferences |

### 3.2 O que cada modelo IMPOSSIBILITA

**BMAD impossibilita:**
- Rodar autônomo por horas sem aprovação humana
- Git automation — cada operação é manual
- Sessões limpas — contexto acumula ao longo do workflow

**AIOX impossibilita:**
- Uso com Claude CLI sem hooks configurados (hooks são API do Claude Code)
- Sessões verdadeiramente frescas por task
- State machine determinística — a "inteligência" ainda é prompt-based

**GSD2 impossibilita:**
- Agentes especializados com personas distintas por domínio
- Party Mode / brainstorming multi-perspectiva
- Facilitation workflows (CIS) ou test architecture (TEA)
- Controle de fluxo pelo humano a cada step (é auto ou manual; não há meio-termo estruturado)

### 3.3 Resiliência a Mudanças na API do Claude

| Risco | BMAD | AIOX | GSD2 |
|-------|------|------|------|
| **Mudança na API de hooks (UserPromptSubmit)** | Não afeta — não usa hooks | **Crítico** — toda injeção Synapse para | Não afeta diretamente |
| **Mudança no formato de slash commands** | **Crítico** — 76 commands dependem do formato | Moderado — 12 commands | Menor — não usa slash commands nativos |
| **Mudança no `--print` flag do Claude CLI** | Não afeta | **Crítico** — ADE usa `echo '...' \| claude --print` | **Crítico** — toda execução usa este pattern |
| **Mudança no contexto de sessão** | Leve — não persiste sessão | Moderado — session manager pode quebrar | Não afeta — cria nova sessão por unidade |
| **Upgrade de modelo Claude** | Não afeta — prompts são texto | Não afeta | Não afeta — abstrai provider |

**Mais resiliente**: BMAD (tudo é texto, zero dependência de APIs específicas)
**Mais frágil**: AIOX (hooks + ADE via `--print` são dupla dependência)
**Mais flexível a troca de provider**: GSD2 (pi-ai abstrai 8 providers)

---

## 4. Classificação Técnica dos Frameworks

| Framework | Classificação Primária | Classificação Secundária |
|-----------|----------------------|------------------------|
| **BMAD v6.1** | Sistema de Prompt Engineering Estruturado | Protocolo de Colaboração Humano-LLM |
| **AIOX V5** | Meta-Framework de Orquestração de Agentes | Runtime JS híbrido com LLM como executor |
| **GSD2 v2.10.6** | Coding Agent Autônomo (CLI externo) | State machine TypeScript com LLM como motor |

### Analogia para entendimento

- **BMAD**: Um **livro de metodologia** muito bem escrito. O valor está na estrutura, nos templates, na progressão. O LLM lê e segue.
- **AIOX**: Um **gerente de projeto com assistentes**. O gerente (JS runtime) organiza o contexto e delega; os assistentes (agentes LLM) executam com regras claras.
- **GSD2**: Uma **máquina de produção**. Programada externamente em TypeScript, opera autonomamente, chama o LLM apenas quando precisa de "inteligência" criativa, retoma de qualquer falha.

---

## 5. Tabela de Dependências Técnicas

| Dependência | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|-------------|-----------|---------|--------------|
| Claude Code (IDE) | Sim — slash commands | Sim — hooks APIs | Sim — subprocess target |
| Node.js runtime externo | Não | Sim — hooks CJS | Sim — CLI TypeScript |
| npm packages | Não | 115 packages | 5 sub-pacotes + Playwright |
| Rust bindings | Não | Não | Sim — `@gsd/native` (opcional) |
| API key de LLM | Não (usa Claude Code auth) | Não (usa Claude Code auth) | Sim — configurável por provider |
| Arquivos de configuração | `_bmad/_config/` + YAML | `.synapse/` + `.aiox-core/` | `.gsd/` (Markdown files) |
| State persistence | YAML frontmatter em docs | `.synapse/sessions/*.json` | `.gsd/` filesystem completo |

**Conclusão**: BMAD tem zero dependências técnicas externas além da IDE; AIOX requer Node.js runtime configurado; GSD2 requer instalação npm global com binários nativos por plataforma.
