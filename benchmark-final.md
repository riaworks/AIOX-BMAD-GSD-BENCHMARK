# Benchmark Final — 3 Frameworks Enterprise de AI-Assisted Development

> **Gerado em**: 2026-03-14
> **Base**: Engenharia reversa read-only realizada em 2026-03-13 (Fases 1–4)
> **Escopo**: BMAD-METHOD v6.1, AIOX V5 (aiox-Core 5.0.3), GSD2 (gsd-pi v2.10.6)
> **Metodologia**: Todas as afirmações são rastreadas a evidências de código-fonte ou arquivos de configuração. Nenhuma premissa de marketing ou README foi usada como fonte primária.

---

## 1. Ficha Técnica

| Métrica | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|---------|-----------|---------|--------------|
| **Versão** | 6.1.0 (npm: bmad-method) | 5.0.3 (installer) / 4.31.1 (package @aiox-fullstack/core) | 2.10.6 (npm: gsd-pi) |
| **Licença** | MIT | Não especificada (Synkra AI — proprietary) | MIT |
| **Linguagem principal** | Markdown / YAML / XML (prompt engineering) | JavaScript (Node.js) + Markdown + YAML | TypeScript |
| **Total de arquivos (sem node_modules)** | 276 (source v6.1) / 658 (legado v6.0.3 com 5 módulos) | 1.108 | 402 arquivos `.ts` |
| **Linhas de código executável** | **0** (zero — são prompts lidos pelo LLM) | **~191.569** linhas JS totais (~69.958 em `core/` apenas) | **~140.153** linhas TS |
| **Linhas de prompt engineering (MD/YAML)** | ~8.136 linhas (source v6.1) / ~65.807 linhas (legado 5 módulos) | ~354 arquivos MD + ~87 YAML (tasks, agents, workflows) | ~3 arquivos MD de agentes (researcher, scout, worker) |
| **Agentes especializados** | 10 BMM + 1 bmad-master + 6 CIS + 3 BMB + 1 TEA = **21 total** (5 módulos, 4 externos) | **12** (11 personas + aiox-master) | **1** (genérico "GSD") |
| **Slash commands (IDE)** | 76 commands (legado v6.0.3) / 17 SKILL.md (source v6.1) | 12 slash commands | Não usa slash commands nativos |
| **Instalação** | Local no projeto (`_bmad/`) via `npx bmad-method install` | Local no projeto (`.aiox-core/`) | Global npm (`gsd-pi` instalado globalmente) |
| **Dependências externas** | Zero (apenas arquivos de texto) | Node.js runtime + 115 npm packages | TypeScript + 5 sub-pacotes + Playwright + Rust bindings (`@gsd/native`) |
| **Multi-LLM** | Não (específico de IDE; testado apenas com Claude) | Não (hooks são API do Claude Code) | **Sim** — `@gsd/pi-ai` abstrai 8+ provedores (Anthropic, OpenAI, Google, Azure, Bedrock, Mistral, GitHub Copilot, Codex) |
| **Overhead de contexto por prompt** | **0 tokens** | **800–2.500 tokens** (synapse XML, varia por bracket) | **0 tokens** (fresh session por unidade) |

**Fontes**: `BMAD-00-inventario.md`, `aiox-00-inventario.md`, `GSD2-00-inventario.md`.

---

## 2. Arquiteturas Comparadas

```
BMAD v6.1                    AIOX V5                        GSD2 v2.10.6
─────────────────────────    ────────────────────────────   ─────────────────────────────
Usuário                      Usuário digita prompt          Usuário: gsd auto
    ↓ /bmad:bmm:create-prd       ↓                              ↓
Claude Code                  [Claude Code: UserPromptSubmit]  auto.ts: startAuto()
    ↓ lê command file (7-16t)    ↓ synapse-engine.cjs (5s)      ↓ deriveState() ← lê .gsd/
LLM recebe instrução         Node.js injeta XML               TypeScript state machine
    ↓ "load workflow.md"         <synapse-rules>                ↓ dispatchNextUnit()
workflow.md (~400 tokens)    [L0-constitution]                buildXxxPrompt() ← inline
    ↓ "load step-01.md"          [L1-global+context]            ↓ cmdCtx.newSession()
step-01.md (~900 tokens)     [L2-agent-rules]                 Sessão FRESCA (ctx=0)
    ↓ LLM executa                </synapse-rules>               ↓ pi.sendMessage()
menu [A] [P] [C]                 ↓ +800-2500t overhead        Claude executa (isolado)
    ↓                        LLM recebe: prompt + XML           ↓
⏸️ HALT — aguarda usuário        ↓                          handleAgentEnd()
    ↓ [C]                    /AIOX:agents:dev (opcional)        ↓ autoCommit() via execSync
step-01 descartado           agente.md (~6.121t) carregado      ↓ runGSDDoctor()
step-02.md carregado         L2 injeta regras do agente         ↓ rebuildState()
    ↓                        em todos os prompts seguintes      ↓ dispatchNextUnit()
[repete N steps]                 ↓                          [se slice completo]
    ↓                        ADE (opcional):                mergeSliceToMain()
Output                       echo '...' | claude --print    squash-merge automático
                             LLM executa como subprocess    Output + git history limpo
```

**Fontes**: `BMAD-05-arquitetura-completa.md`, `aiox-10-topologia-fluxos.md`, `GSD2-08-topologia-fluxos.md`, `COMPARATIVE-00-modelos-controle.md`.

### Classificação técnica dos frameworks

| Framework | Classificação Primária | Analogia |
|-----------|----------------------|---------|
| **BMAD v6.1** | Sistema de Prompt Engineering Estruturado — Protocolo de Colaboração Humano-LLM | Livro de metodologia muito bem escrito: o LLM lê e segue |
| **AIOX V5** | Meta-Framework de Orquestração de Agentes — Runtime JS híbrido com LLM como executor | Gerente de projeto com assistentes: JS organiza contexto, agentes LLM executam |
| **GSD2 v2.10.6** | Coding Agent Autônomo (CLI externo) — State machine TypeScript com LLM como motor | Máquina de produção: programada em TypeScript, chama o LLM apenas para inteligência criativa |

---

## 3. Agentes — Comparação Direta (BMAD v6.1 vs AIOX V5)

> GSD2 tem 1 agente genérico "GSD" sem especialização de papel — não comparável nesta tabela.

| Agente | BMAD v6.1 | AIOX V5 | Tokens BMAD¹ | Tokens AIOX² | Cmds BMAD | Cmds AIOX | Vencedor |
|--------|-----------|---------|:------------:|:------------:|:---------:|:---------:|---------|
| **Dev** | Amelia | Dex | ~950 | ~7.783 | 6 | 35 | AIOX (+11 pts³) |
| **QA** | Quinn | Quinn | ~1.200 | ~6.122 | 5 | 25 | AIOX (+15 pts) |
| **PM** | John | Morgan | ~1.000 | ~5.519 | 19 | 16 | AIOX (+4 pts) |
| **Architect** | Winston | Aria | ~750 | ~6.527 | 2 | 21 | AIOX (+8 pts) |
| **SM** | Bob | River | ~950 | ~4.485 | 7 | 7 | AIOX (+1 pt, empate técnico) |
| **Analyst** | Mary | Atlas | ~1.000 | ~4.294 | 7 | 14 | BMAD (+1 pt, empate técnico) |
| **UX Designer** | Sally | Uma | ~750 | ~6.305 | 1 | 27 | AIOX (+10 pts) |
| **BMAD-Master** | — | Orion (aiox-master) | ~800 | ~5.892 | 2 | 40+ | AIOX |
| **Quick-Flow Solo Dev** | Barry | **Não existe** | ~900 | N/A | 4 | N/A | **BMAD** |
| **Tech Writer** | Paige | **Não existe** | ~1.500 | N/A | 6 | N/A | **BMAD** |
| **TEA (Test Architect)** | Murat | **Não existe** | ~1.200 | N/A | 9 sub-wf | N/A | **BMAD** |
| **Data Engineer** | **Não existe** | Dara | N/A | ~6.786 | N/A | 28 | **AIOX** |
| **DevOps** | **Não existe** | Gage | N/A | ~7.099 | N/A | 35 | **AIOX** |
| **PO (Product Owner)** | **Não existe** | Pax | N/A | ~4.970 | N/A | 18 | **AIOX** |
| **Squad Creator** | **Não existe** | Craft | N/A | ~4.514 | N/A | 14 | **AIOX** |
| **CIS — 6 agentes criativos** | Carson, Quinn, Maya, Victor, Caravaggio, Sophia | **Não existe** | ~2.000–3.000/agente | N/A | 4–6/agente | N/A | **BMAD** |
| **GSD2** | N/A | N/A | N/A | N/A | N/A | N/A | *1 coding agent genérico (proposição diferente)* |

¹ Tokens de ativação do agente BMAD (arquivo .md compilado, 1× por sessão). Fonte: `BMAD-INDEX.md`.
² Tokens totais: agente.md + MEMORY.md + rules compartilhadas (~1.040t). Fonte: `agents/INDICE.md`.
³ Scores de 7 critérios (0-10 cada) baseados em `COMPARATIVE-01-agents-comparison.md`.

**Vitórias por contagem**: AIOX V5 vence 8 dos 12 papéis comparáveis; BMAD vence 4 (módulos únicos). AIOX vence em profundidade de execução e recovery; BMAD vence em token efficiency (5–9x) e coverage de research/testing/criatividade.

---

## 4. Inovações Técnicas Exclusivas

### 4.1 BMAD v6.1 — Inovações Exclusivas

| Inovação | Status | Impacto Prático |
|----------|:------:|-----------------|
| **Progressive disclosure via step-files** (LLM vê apenas 1 step por vez; steps futuros nunca carregados) | **REAL** | Reduz tokens por chamada de API (~900t/step vs workflow inteiro); previne que LLM gere conteúdo prematuro ("🚫 FORBIDDEN to generate executive summary — that's step-03 territory") |
| **Compilation pipeline YAML→MD** (src/ → compilado com expansão de 78%) | **REAL** | Garante consistência nos agentes compilados; validators garantem conformidade; ferramenta de build real em `tools/cli/` |
| **XML formatting no prompt** (lógica condicional `<check if>`, `<goto anchor>`, `<invoke-protocol>`) | **REAL** | Mais legível e menos ambíguo que markdown para expressar lógica condicional complexa; guardrails anti-hallucination embutidos (`<critical>NEVER lie about tests</critical>`) |
| **TEA — knowledge base com CSV index seletivo** (~151K tokens; loading 63-90% mais barato via `tea-index.csv`) | **REAL** | Arquiteto de testes enterprise com 9 sub-workflows; carrega apenas fragments relevantes por tarefa |
| **CIS — Creative Intelligence Suite** (6 agentes: brainstorming-coach, design-thinking, innovation-strategist, storyteller, etc.) | **REAL (PROMPT)** | Único framework com agentes de criatividade como cidadãos de primeira classe; domínio completamente diferente dos demais |
| **BMB — Meta-module builder** (cria agentes/módulos/workflows via agentes especializados + validators) | **REAL (PROMPT)** | Auto-extensibilidade por design; único framework onde os próprios agentes criam outros agentes seguindo o padrão |
| **Party Mode** | **PROMPT (roleplay)** | Simulação de multi-agente dentro de 1 único contexto LLM; valor: perspectivas múltiplas; limitação: NÃO é multi-agent real — é role-play estruturado |
| **State persistence via YAML frontmatter** (`stepsCompleted: [1,2,3]` no documento de output) | **REAL** | Permite retomar workflows entre sessões sem dependência do histórico de conversa; sessão pode ser encerrada e retomada dias depois |

**Fonte**: `BMAD-05-arquitetura-completa.md`, `BMAD-02-compilation-pipeline.md`, `BMAD-tea.md`, `BMAD-cis.md`, `BMAD-bmb.md`.

---

### 4.2 AIOX V5 — Inovações Exclusivas

| Inovação | Status | Impacto Prático |
|----------|:------:|-----------------|
| **Synapse Engine** — Hook `UserPromptSubmit` JS com pipeline de 8 layers, executa em <100ms por prompt | **REAL** | Injeção de contexto dinâmico e automático em cada interação; layers L0 (constitution), L1 (global), L2 (agente ativo) ativos por padrão |
| **Context brackets** FRESH/MODERATE/DEPLETED/CRITICAL — token budget cresce com uso do contexto (800→2.500t) | **REAL** | Adaptação do contexto injetado ao estado real da janela de contexto; memory hints ativados automaticamente em DEPLETED/CRITICAL |
| **ADE — Autonomous Development Engine** — pipeline de 8 fases: spec→plan→implement→verify→QA→git→done | **PARCIAL** | Execute phase e QA loop são funcionais; `generatePlan()` é stub com regex ("For now, return a basic plan structure"); `performSelfCritique()` retorna 4 arrays vazios |
| **Wave-executor** — paralelismo real de subagentes (não simulação) | **REAL** | Único framework dos 3 com execução paralela real de múltiplos agentes em instâncias independentes |
| **Recovery system** — `recovery-tracker.js`, `stuck-detector.js`, `approach-manager.js`, `rollback-manager.js` (maxAttempts=3) | **REAL** | Recovery programático independente do LLM para agentes travados; rollback real de código quando necessário |
| **Multi-provider routing** Claude + Gemini | **REAL** | `ai-providers/` com `claude-provider.js` e `gemini-provider.js`; roteamento por tarefa configurável |
| **Constitution — governance multi-artigo** (6 artigos, L0 injeta em todo prompt) | **PROMPT + ESLint parcial** | Art. I–V: instrucional (LLM pode ignorar). Art. VI (absolute imports): enforçado via ESLint real. Enforcement misto. |
| **5 replications cross-IDE** (Claude Code, Cursor, Gemini CLI, Antigravity, Codex) — cada agente sincronizado em todos | **REAL** | Agente criado 1× e disponível em todos os IDEs suportados automaticamente via squad-creator sync |

**Fonte**: `aiox-07-synapse-engine-deep.md`, `aiox-02-autonomous-engine.md`, `aiox-03-constitution.md`, `aiox-09-orchestration-deep.md`.

---

### 4.3 GSD2 v2.10.6 — Inovações Exclusivas

| Inovação | Status | Impacto Prático |
|----------|:------:|-----------------|
| **State machine TypeScript autônoma** (`auto.ts`, 2.959 linhas) — 11 estados, loop sem supervisão | **REAL** | Framework único com autonomia real; executa por horas sem intervenção humana; state machine determinística, não prompt-based |
| **Sessões frescas por unidade** (`cmdCtx.newSession()` antes de cada task) | **REAL** | Zero acumulação de contexto entre tarefas; cada unidade começa com 200K tokens disponíveis; elimina context bloat por design |
| **Git automation programático** (`git-service.ts`, 770 linhas, `execSync()`) | **REAL** | Branches automáticas `gsd/MID/SID`, commits, squash-merge — tudo via TypeScript, não via prompt; único framework com git real |
| **Crash recovery forense** (`session-forensics.ts`, 500 linhas; `auto.lock`; JSONL) | **REAL** | Reconstrói estado de crash automaticamente; resume de onde parou sem perda de progresso; 100% programático |
| **Stuck detection** (`MAX_UNIT_DISPATCHES=3`) + timeout supervisor (soft=20min, idle=10min, hard=30min) | **REAL** | Para execução automaticamente em unidades com loop infinito; 3 níveis de timeout independentes do LLM |
| **Budget ceiling** (pausa automática ao atingir limite $ em `preferences.ts`) | **REAL** | Controle de custo programático; framework para se ele próprio ao atingir o limite configurado |
| **Doctor check** (`runGSDDoctor(fix: true)` após cada unidade) | **REAL** | Verifica e corrige artefatos automaticamente após cada execução; equivalente a um QA automático de sanidade |
| **Skill discovery** (`skill-discovery.ts`, 137 linhas) | **REAL** | Detecta automaticamente skills/extensões relevantes para o projeto no início do auto-mode |
| **Carry-forward summaries** — LLM resume sessão anterior para injetar como contexto comprimido na próxima | **REAL** | Memória eficiente entre sessões frescas: compressão semântica de histórico sem acumulação de tokens brutos |

**Fonte**: `GSD2-02-auto-mode.md`, `GSD2-03-git-automation.md`, `GSD2-05-observabilidade.md`, `GSD2-00-inventario.md`.

---

## 5. Token Economy (com números reais)

### 5.1 Overhead Fixo por Prompt

| Componente | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|------------|:---------:|:-------:|:------------:|
| Entry point (slash command) | 7–16 tokens | ~50 tokens | N/A — CLI externo |
| **Overhead de framework por prompt** | **0 tokens** | **800–2.500 tokens** (synapse XML, bracket-dependente) | **0 tokens** (fresh session por unidade) |
| Agente ativo (carga única por sessão) | 750–1.500 tokens (1× na ativação) | 4.294–7.783 tokens (1× na ativação) | N/A — agente genérico |
| Instrução ativa (por chamada) | ~900–1.200 tokens/step (1 step por vez) | Tarefas carregadas integralmente (sem paginação) | ~2–10K tokens inline por unidade |

**Fontes**: `BMAD-05-arquitetura-completa.md` — "Token budget por sessão: workflow.md (~400) + step (~1.000)"; `aiox-07-synapse-engine-deep.md` — brackets {FRESH: 800, MODERATE: 1.500, DEPLETED: 2.000, CRITICAL: 2.500}; `GSD2-02-auto-mode.md` — `cmdCtx.newSession()`.

### 5.2 Crescimento de Contexto ao Longo do Tempo

| Dimensão | BMAD | AIOX | GSD2 |
|----------|------|------|------|
| **Acumulação por prompt** | Baixa — step descartado após uso; frontmatter ~50 tokens persiste | **Alta** — synapse XML (800–2.500t) + histórico de conversa acumulam por sessão | **Zero** — nova sessão por unidade (cmdCtx.newSession()) |
| **Contexto disponível em sessão longa (44+ prompts)** | Alto — steps descartados; contexto não cresce com número de prompts | **Baixo** — 44 prompts → bracket MODERATE; 56 prompts → DEPLETED; 69 prompts → CRITICAL (<25% restante) | **Alto** — tamanho fixo por unidade, independente do histórico total |
| **Compressão** | Automática — step anterior descartado | Memory Bridge: hints em DEPLETED/CRITICAL (se módulo `pro/` instalado) | **Carry-forward summaries**: LLM resume sessão anterior de forma comprimida |
| **Eficiência em projetos longos** | Alta | **Decresce** — bracket degrada conforme prompts acumulam; token budget de contexto reduz espaço para trabalho real | Alta — tamanho fixo independente do histórico |

### 5.3 Custo Total: Implementar 1 User Story (complexidade média)

| Fase | BMAD (dev-story, 10 steps) | AIOX (@dev + ADE execute) | GSD2 (execute-task) |
|------|----------------------------|---------------------------|---------------------|
| Overhead de framework | 0/prompt | ~800–1.500t/prompt (L0+L1+L2) | 0 (fresh session) |
| Instruções totais | ~12.000t em 10 chamadas (~1.200/step) | Agent.md 1× (~6.121t) | Task prompt: ~2–10K (1 sessão) |
| Acumulação na sessão | Baixa (steps descartados) | Média-Alta (prompts acumulam) | Zero (sessão termina com a unidade) |
| Distribuição temporal | 10 chamadas API + HALTs humanos | 1 sessão longa com múltiplos prompts | 1 sessão por unidade |

**Conclusão**: BMAD distribui custo em chamadas pequenas com overhead zero. AIOX impõe penalidade fixa de 800–2.500 tokens em *cada prompt*. GSD2 elimina acumulação via sessões frescas, com custo inicial concentrado por unidade.

**Razão AIOX/BMAD de overhead por prompt**: AIOX tem 800–2.500× mais overhead por prompt do que BMAD (que tem zero). Em uma sessão de 20 prompts com AIOX em FRESH bracket, o overhead do Synapse consome 16.000 tokens que o BMAD não usa.

---

## 6. Autonomia Deconstructed

| Componente | Framework | Tipo | Status | Impacto para autonomia |
|-----------|-----------|------|:------:|----------------------|
| `workflow.xml` / step-files | BMAD | XML/MD prompt | **REAL** | Progressive disclosure (facilitation) — mas HALT gates obrigatórios impedem execução autônoma |
| `tea-index.csv` | BMAD | CSV | **REAL** | Loading seletivo de knowledge — economia de tokens, não autonomia |
| `synapse-engine.cjs` (L0/L1/L2) | AIOX V5 | Node.js JS | **REAL** | Injeção de contexto dinâmico automática; atua em cada prompt sem ação do usuário |
| `build-orchestrator.js` (ADE 8 fases) | AIOX V5 | Node.js JS | **PARCIAL** | Execução real; planejamento (`generatePlan()`) é stub com regex; QA self-critique retorna 4 arrays vazios |
| `autonomous-build-loop.js` | AIOX V5 | Node.js JS | **PARCIAL** | Loop com retry real; mas dependente de planejamento que é stub |
| `wave-executor.js` / `parallel-executor.js` | AIOX V5 | Node.js JS | **REAL** | Único componente no comparativo com paralelismo real de subagentes |
| `auto.ts` (state machine, 2.959 linhas) | GSD2 | TypeScript | **REAL** | Motor de autonomia completo e funcional; 11 estados, zero stubs |
| `git-service.ts` (770 linhas) | GSD2 | TypeScript | **REAL** | Git real via `execSync()` — branches, commits, squash-merge sem prompt |
| `session-forensics.ts` (500 linhas) + `auto.lock` | GSD2 | TypeScript | **REAL** | Crash recovery programático e forense completo |
| `crash-recovery.ts` (85 linhas) | GSD2 | TypeScript | **REAL** | Lock file + detecção de crash na inicialização |
| Flags `autoClaude` nos agentes | AIOX V5 | YAML | **Prompt eng.** | Declaram capabilities (canExecute, canRollback); não são enforcement — o LLM pode ignorar |
| Constitution artigos I–V | AIOX V5 | MD | **Prompt eng.** | Restrições comportamentais; Art. VI único com enforcement real (ESLint) |
| `⏸️ HALT gates` em todos os workflows | BMAD | MD prompt | **Prompt eng.** | Enforçados apenas por compliance do LLM; nenhum mecanismo externo bloqueia avanço |
| `MAX_UNIT_DISPATCHES=3` + stuck detection | GSD2 | TypeScript | **REAL** | Para execução programaticamente se unidade exceder 3 tentativas — independente do LLM |
| `budget_ceiling` em preferences | GSD2 | TypeScript | **REAL** | Pausa automática ao atingir limite de $ configurado; monitoring real de custos |

**Fonte**: `COMPARATIVE-03-autonomia-deconstructed.md`, `COMPARATIVE-02-architecture-comparison.md`, `GSD2-02-auto-mode.md`, `aiox-07-synapse-engine-deep.md`.

**Posicionamento no espectro de autonomia**:
```
MANUAL ◄────────────────────────────────────────────────────► AUTÔNOMO

[BMAD v6.1]            [AIOX V5]                    [GSD2 v2.10.6]
     ●                      ●                                ●
HALT em cada step      ADE parcial:                 Loop completo:
Aprovação humana       - execute = real             - state machine TS
obrigatória            - plan = STUB                - git automático
Git = manual           - QA self-critique = STUB    - crash recovery
Party Mode = roleplay  - wave-executor = REAL       - budget ceiling
                       - git = prompt-based         - stuck detection
```

---

## 7. Score Card Final (3-way)

### Metodologia

- **7 critérios** com pesos que totalizam 100%
- Escala 1–10; notas abaixo de 7 requerem evidência de limitação; acima de 7 requerem evidência de qualidade
- GSD2 avaliado por **fit-for-purpose**: framework de execução, não de discovery/planning
- Scores gerados do zero com base nos reports desta análise

---

| Critério (peso) | BMAD v6.1 | Justificativa | AIOX V5 | Justificativa | GSD2 v2.10.6 | Justificativa |
|-----------------|:---------:|---------------|:-------:|---------------|:------------:|---------------|
| **Qualidade dos agentes especializados (15%)** | **8** | 10 BMM + módulos externos; TEA ~151K tokens knowledge base; CIS 6 agentes criativos únicos; compilation pipeline garante qualidade. Gap: sem recovery por agente. | **9** | 12 agentes com personas ricas (dev: 558 linhas/6.121t, 35 cmds); recovery systems por agente (recovery-tracker, stuck-detector, rollback-manager); CodeRabbit integrado em 5 agentes; authority rules. | **2** | 1 agente genérico sem persona especializada. Prompt construído por TypeScript, não por arquivo de agente. Sem knowledge base de domínio. Sem especialização por papel. |
| **Autonomia real — programática (20%)** | **1** | 0/8 dimensões de autonomia implementadas programaticamente. HALT gates obrigatórios em TODOS os workflows. Party Mode é roleplay, não paralelismo. Git é manual. Sem crash recovery. Evidência: "⏸️ ALWAYS halt at menus and wait for user input" (regra crítica universal em todo workflow.md). | **4** | 1/8 real (wave-executor para paralelismo). 2/8 parcial (ADE loop, recovery handler). 2/8 stubs críticos: `generatePlan()` retorna "basic plan structure" hardcoded; `performSelfCritique()` retorna 4 arrays vazios. Git = prompt-based. | **9** | 5/8 real: loop completo (auto.ts 2.959 linhas), git programático (execSync), research/plan milestones autônomos, crash recovery forense, budget ceiling. Nenhum stub nos componentes core. |
| **Token efficiency / economia de contexto (15%)** | **9** | Zero overhead por prompt. ~900 tokens/step, 1 step por vez. Workflow de 12 steps distribui ~10.800t em 12 chamadas. State persistence em frontmatter YAML (~50t). Contexto não degrada com número de prompts. | **4** | 800–2.500 tokens de overhead fixo em CADA prompt (synapse XML). Agente ativo adiciona ~6.121t na ativação. Sessão acumula histórico: 69 prompts → CRITICAL (<25% restante). Context bracket degrada sistematicamente. | **9** | `cmdCtx.newSession()` = zero acumulação entre unidades. Cada tarefa começa com 200K tokens disponíveis. Carry-forward summaries comprimem histórico. Overhead de framework = 0. |
| **Cobertura do ciclo SDLC (15%)** | **9** | Cobertura completa: brief → PRD → arquitetura → epics → stories → dev → QA. 14+ workflows BMM, TEA (9 sub-wf de test architecture), CIS (facilitation), BMB (meta-criação). 4 fases do ciclo de desenvolvimento com workflows dedicados por fase. | **8** | 12 agentes cobrem todas as fases técnicas. Gap principal: sem facilitation equivalente ao CIS; planning do ADE é stub. Squad system permite extensão. 5 replications cross-IDE ampliam alcance. | **5** | Cobre bem implementação + QA + planejamento técnico de slices. Não cobre: discovery de produto, PRD, arquitetura de sistema, facilitation criativa. Começa assumindo plano já definido em `.gsd/`. |
| **Guardrails / resiliência a falhas (15%)** | **2** | 0 guardrails programáticos. Todos são texto de instrução — LLM pode ignorar qualquer um. Recovery = HALT + orientação humana obrigatória. Sem proteção a crash. Sem idempotência. O código não executa independentemente do LLM. | **5** | ~4–5 guardrails programáticos: ESLint (Art.VI), token budget formatter, circuit-breaker, operation-guard, governor. Recovery handler parcial. Mas QA self-critique stub reduz confiabilidade do loop QA. Sem crash recovery forense. | **9** | 9 guardrails 100% programáticos independentes do LLM: timeout supervisor (3 níveis), stuck detection, doctor check, budget ceiling, durability inspection, idempotência (`completed-units.json`), crash recovery forense (500 linhas), git safety (smartStage), conflict resolution diferenciada. |
| **Customização e manutenção (10%)** | **8** | BMB permite criar agentes/módulos/workflows com validators e templates — auto-extensível por design. Markdown/YAML: baixa barreira de entrada. Compilation pipeline garante consistência. Gap: sem squad marketplace para distribuição. | **7** | Squad system para distribuição; 5 IDE replications; hooks programáticos (PreToolUse, PostToolUse, PreCompact). Gap: 191K linhas de complexidade aumenta custo de manutenção. Marketplace de squads ainda em desenvolvimento (Sprint 8). | **5** | Extension system em TypeScript (18 extensões incluindo o próprio GSD). Barreira técnica: TypeScript obrigatório para extensão. Sem meta-ferramenta de criação. `npm publish` para distribuição. |
| **Resiliência técnica / independência de API (10%)** | **9** | Zero dependências técnicas além da IDE. Tudo é texto (MD, XML, YAML). Mudança no modelo Claude = sem impacto nos prompts. Mais resiliente a mudanças de versão de qualquer componente. | **3** | Dupla dependência crítica: (1) hooks `UserPromptSubmit`/`PreToolUse` são API exclusiva do Claude Code; (2) ADE usa `echo '...' \| claude --print --dangerously-skip-permissions`. Mudança em qualquer uma = Synapse ou ADE param. BUG já encontrado: `code-intel-pretool.cjs` usa `.aios-core` (nomenclatura antiga) — falha silenciosamente em todas instalações. | **7** | Dependência do `--print` flag do Claude CLI (risco compartilhado com AIOX). Mas `@gsd/pi-ai` abstrai 8+ providers — pode migrar para outro LLM se Claude CLI mudar. Rust bindings por plataforma adicionam complexidade de instalação. |

---

### 7.1 Tabela de Scores Ponderados

| Critério | Peso | BMAD v6.1 | Contrib. | AIOX V5 | Contrib. | GSD2 v2.10.6 | Contrib. |
|----------|:----:|:---------:|:--------:|:-------:|:--------:|:------------:|:--------:|
| Qualidade dos agentes | 15% | 8 | **1,20** | 9 | **1,35** | 2 | **0,30** |
| Autonomia real | 20% | 1 | **0,20** | 4 | **0,80** | 9 | **1,80** |
| Token efficiency | 15% | 9 | **1,35** | 4 | **0,60** | 9 | **1,35** |
| Cobertura SDLC | 15% | 9 | **1,35** | 8 | **1,20** | 5 | **0,75** |
| Guardrails/resiliência | 15% | 2 | **0,30** | 5 | **0,75** | 9 | **1,35** |
| Customização/manutenção | 10% | 8 | **0,80** | 7 | **0,70** | 5 | **0,50** |
| Resiliência técnica | 10% | 9 | **0,90** | 3 | **0,30** | 7 | **0,70** |
| **TOTAL PONDERADO** | **100%** | | **6,10** | | **5,70** | | **6,75** |
| **Ranking** | | | **2º** | | **3º** | | **1º** |

> **Nota importante**: O ranking GSD2 (1º) reflete os pesos escolhidos, que valorizam autonomia e guardrails (35% combinados). BMAD perde nesses dois critérios mas domina em 5 dos 7 demais. AIOX tem arquitetura mais rica que ambos em agentes especializados, mas stubs críticos limitam o potencial declarado. Não há vencedor universal.

---

## 8. Recomendações por Cenário

| Cenário | 1º lugar | 2º lugar | 3º lugar | Razão técnica |
|---------|:--------:|:--------:|:--------:|---------------|
| **Greenfield: concept → backlog** | **BMAD** | AIOX | GSD2 | BMAD é o único com workflows completos de brief → PRD → arquitetura → epics. GSD2 começa assumindo plano existente. AIOX tem planning stub. |
| **Implementação autônoma de backlog definido** | **GSD2** | AIOX | BMAD | GSD2 é a única máquina de execução real. AIOX tem ADE parcial. BMAD tem HALT em cada step. |
| **Sprint paralelo com agentes especializados** | **AIOX** | BMAD | GSD2 | AIOX é o único com wave-executor real. BMAD não tem paralelismo. GSD2 tem 1 agente genérico. |
| **QA profundo / test architecture** | **BMAD (TEA)** | AIOX | GSD2 | TEA tem 9 sub-workflows dedicados + 151K tokens de knowledge. AIOX QA tem CodeRabbit Full Mode. GSD2 não tem especialização de QA. |
| **Discovery e planning criativo** | **BMAD** | AIOX | GSD2 | BMAD CIS (6 agentes criativos) é único no comparativo. Party Mode para perspectivas múltiplas. Nenhum dos outros tem facilitation. |
| **DevOps e git automation rigorosa** | **GSD2** | AIOX | BMAD | GSD2 tem git-service.ts 770 linhas com execSync real. AIOX tem @devops com authority rules mas git ainda prompt-based. BMAD não tem git automation. |
| **Criar custom agents/squads** | **BMAD** | AIOX | GSD2 | BMB cria agentes seguindo padrão com validators. AIOX squad-creator + marketplace (em desenvolvimento). GSD2 requer TypeScript para extensão. |
| **"Walk away, come back to a built project"** | **GSD2** | AIOX | BMAD | GSD2 é o único com loop verdadeiramente autônomo + crash recovery forense. AIOX tem ADE parcial. BMAD impossibilita autonomia por design. |
| **Solo dev, produtividade máxima** | **BMAD ou GSD2** | AIOX | — | BMAD: menor fricção, sem setup complexo, melhor token efficiency. GSD2: autonomia máxima se plano definido. AIOX: overhead de 12 agentes para 1 pessoa. |
| **Times grandes com múltiplos papéis** | **AIOX** | BMAD | GSD2 | AIOX tem authority rules formais por papel, wave-executor para paralelismo, 12 agentes distintos. BMAD adequado para planning. GSD2 sem papéis. |
| **Maximo controle sem surpresas** | **BMAD** | AIOX | GSD2 | BMAD tem HALT gates em cada step — nenhuma ação acontece sem aprovação. AIOX tem circuit-breaker programático. GSD2 rodarage de forma autônoma. |
| **Usando os 3 em conjunto** | **Pipeline híbrido** | — | — | Ver Seção 9. |

---

## 9. Estratégia de Coexistência

Os três frameworks são mais complementares do que concorrentes quando usados no momento certo do ciclo.

### 9.1 Pipeline BMAD → GSD2 (Recomendado para projetos com fase de produto)

```
FASE 1 — BMAD (planning):
  /bmad:agent:bmm:pm → create-prd (12 steps com progressive disclosure)
  /bmad:agent:bmm:architect → create-architecture (8 steps)
  /bmad:agent:bmm:sm → create-epics-and-stories
  Resultado: {planning_artifacts}/ completo com PRD + arch + stories aprovadas
      ↓
FASE 2 — GSD2 (execução):
  Converte stories BMAD para .gsd/ format (script de transformação necessário)
  gsd auto → executa autonomamente
  Resultado: implementação + git history limpo com squash-merges por slice

Vantagem combinada:
- BMAD garante qualidade dos artefatos de planejamento (progressive disclosure + aprovação humana)
- GSD2 garante execução autônoma sem HALT gates de implementação
- Handoff claro: stories aprovadas por humano → implementação sem supervisão

Ponto de atenção: estruturas de story BMAD e GSD2 são incompatíveis nativamente.
Requer script de conversão ou transformação manual.
```

### 9.2 Pipeline BMAD → AIOX (Para equipes com múltiplos papéis simultâneos)

```
FASE 1 — BMAD (planning):
  Idem acima — gera artefatos de planejamento de alta qualidade
      ↓
FASE 2 — AIOX (execução paralela especializada):
  @dev executa stories | @qa revisa em paralelo (wave-executor)
  @architect monitora arquitetura | @devops gerencia git push
  Recovery systems: @dev não fica preso em loops

Vantagem combinada:
- BMAD para product e architecture (onde AIOX tem generatePlan stub)
- AIOX para execução com especialização de papéis e paralelismo real
```

### 9.3 Uso Paralelo Independente (Times especializados por domínio)

```
Time de Produto:      BMAD — PRD, roadmap, facilitation (CIS), Party Mode para validação
Time de Engineering:  GSD2 — implementação autônoma de histórias bem-definidas
Time de Qualidade:    AIOX @qa — review de código, CodeRabbit Full Mode, QA Loop 5 iterações
```

### 9.4 Conflitos se os 3 estiverem ativos simultaneamente

Se BMAD (via `.claude/commands/`), AIOX (via `.claude/hooks/synapse-engine.cjs`) e GSD2 (`gsd auto` como processo externo) estiverem todos ativos no mesmo Claude Code:

| Conflito | Impacto | Resolução |
|----------|---------|-----------|
| Synapse Engine (AIOX) injeta contexto em CADA prompt — incluindo prompts do BMAD | Overhead de 800–2.500 tokens por step BMAD; latência adicional de ~5s por prompt | Desabilitar hook Synapse ao usar BMAD; reabilitar ao usar @agents AIOX |
| GSD2 controla Claude Code como subprocess via `--print` | GSD2 e AIOX disputam o mesmo processo Claude | GSD2 deve ser usado isoladamente; não iniciar `gsd auto` enquanto AIOX hooks ativos |
| Slash commands BMAD (`bmad-*`) e AIOX (`AIOX:agents:*`) coexistem em `.claude/commands/` sem conflito | Zero conflito — namespace separado | Nenhuma ação necessária |

---

## 10. Limitações desta Análise

**O que foi feito**: Engenharia reversa read-only completa de código-fonte, arquivos de configuração, agentes, workflows e scripts. Contagem real de linhas, tokens estimados por heurística (4 chars/token), leitura integral de arquivos-chave.

**O que NÃO foi testado**:
- Execução end-to-end de nenhum dos frameworks (análise read-only por design)
- Qualidade real dos outputs LLM (PRDs, código gerado, testes) — depende do modelo base, não do framework
- Performance em produção (latência, taxa de falha, comportamento em projetos reais de larga escala)
- Integração simultânea dos 3 frameworks no mesmo projeto

**Discrepâncias e ressalvas de contagem**:
- Tokens estimados via heurística simples (chars/4), não tokenizador real. Erro típico: ±15-20%
- AIOX V5: versão discrepante (5.0.3 installer vs 4.31.1 package vs 2.1.0 schema) — três artefatos distintos, não contraditórios
- BMAD source v6.1 (276 arquivos, ~8.136 linhas) vs legado v6.0.3 (658 arquivos, ~65.807 linhas) — a análise técnica principal usou o source v6.1 como referência canônica
- Linhas de código não equivalem a qualidade de código. GSD2 tem ~140K linhas TS; não implica que seja mais complexo ou melhor que BMAD com ~0 linhas de código executável

**Bias potencial**:
- BMAD e AIOX têm documentação interna extensa (análise mais rica)
- GSD2 é TypeScript puro (mais fácil verificar o que o código realmente faz vs o que declara fazer)
- Modules externos do BMAD (TEA, CIS, BMB) foram analisados apenas na instalação legada v6.0.3, não no source v6.1

**O que pode mudar**:
- AIOX: stubs críticos (`generatePlan`, `performSelfCritique`) são gaps de implementação, não de arquitetura — quando corrigidos, elevam o score significativamente
- AIOX: squad marketplace está em Sprint 8 (em desenvolvimento) — extensibilidade muda quando lançado
- GSD2: 1 agente genérico é escolha deliberada de design — pode mudar em versões futuras
- BMAD: v6.2 pode introduzir capabilities de autonomia que hoje são zero

---

## 11. Veredicto em 5 Frases

**Autonomia**: GSD2 v2.10.6 é o único framework dos três com autonomia real e verificável — `auto.ts` com 2.959 linhas de TypeScript funcional, estado derivado do filesystem, git programático via `execSync`, crash recovery forense, e loop autônomo sem intervenção humana; BMAD tem HALT gates obrigatórios em todos os workflows por design; AIOX tem infraestrutura de autonomia real mas planejamento e self-critique são stubs críticos.

**Agentes especializados**: AIOX V5 vence em 6 de 7 comparações diretas de agentes — personas mais ricas (dev: 558 linhas, 35 commands), recovery programático por agente, CodeRabbit integrado, authority rules formais, e wave-executor para paralelismo real — mas BMAD vence em cobertura de domínios únicos (TEA para test architecture enterprise, CIS para criatividade, e token efficiency 5–9× superior por agente ativado.

**Token economy**: BMAD e GSD2 são equivalentes na eficiência de tokens (ambos score 9/10) por razões opostas — BMAD por just-in-time loading de 1 step por vez (~900 tokens/chamada, overhead zero); GSD2 por sessões frescas que zeram o contexto entre tarefas; AIOX penaliza 800–2.500 tokens de overhead em cada prompt, e seu context bracket degrada sistematicamente a partir de 44 prompts.

**Customização e ecossistema**: BMAD v6.1 é o mais fácil de estender (Markdown/YAML, BMB meta-builder, zero dependências externas, compilation pipeline com validators) e o mais resiliente a mudanças de API (tudo é texto); AIOX tem o ecossistema mais ambicioso (5 IDEs, squad marketplace, 115 npm packages) mas com 191K linhas JS de complexidade e dupla dependência frágil em APIs do Claude Code; GSD2 requer TypeScript para qualquer extensão e é o mais complexo de contribuir.

**Recomendação de uso conjunto**: Para o ciclo completo de desenvolvimento — BMAD para discovery, planning e design (onde é insuperável); GSD2 para execução autônoma de backlog bem-definido (onde os outros não chegam perto); AIOX para equipes maiores que precisam de agentes especializados trabalhando em paralelo com roles distintos — os três são complementares, não concorrentes, e cada um otimiza para uma fase diferente do ciclo.

---

*Relatório gerado em 2026-03-14 por análise read-only das fases 1–4. Base total de evidências: ~60 arquivos de engenharia reversa, ~3.500 linhas de reports de análise, código-fonte real de três frameworks.*
