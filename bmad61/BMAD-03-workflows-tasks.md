# BMAD-03: Workflows e Tasks — Análise Completa

> Fonte primária: `docs_old/quicktask-bmad/_bmad/bmm/workflows/`
> Versão v6.1: `z_instalacoes/bmad6/src/bmm/workflows/`
> Análise baseada em leitura direta de todos os arquivos de steps e workflow.

---

## Arquitetura Comum de Todos os Workflows

Antes de entrar em cada fase, é essencial entender o padrão arquitetural que perpassa TODOS os workflows do BMAD:

### Step-File Architecture (Micro-file Design)

Cada workflow BMAD funciona através de um mecanismo chamado **step-file architecture**. As regras são declaradas explicitamente no `workflow.md` de cada workflow:

```
- Micro-file Design: Each step is a self contained instruction file
- Just-In-Time Loading: Only the current step file is in memory
- Sequential Enforcement: no skipping or optimization allowed
- State Tracking: Document progress in output file frontmatter using `stepsCompleted`
- Append-Only Building: Build documents by appending content to output file
```

**O que isso significa na prática:** O LLM carrega UM step de cada vez, executa suas instruções, salva estado no frontmatter YAML do documento de output, e só então carrega o próximo step. Nunca há mais de um step em memória simultaneamente. Isso é progressive disclosure implementada como controle de contexto.

### Menu Padrão A/P/C

Em cada step que gera conteúdo colaborativo, o BMAD apresenta um menu fixo:

```
[A] Advanced Elicitation  — carrega workflow.xml de elicitação avançada
[P] Party Mode            — carrega workflow.md de party mode (multi-agente simulado)
[C] Continue              — salva no output e carrega próximo step
```

Se o usuário não selecionar [C], o LLM não avança. É controle de gate por input humano.

### State Tracking via Frontmatter YAML

O documento de output de cada workflow tem frontmatter YAML que é atualizado em cada step:

```yaml
---
stepsCompleted: [1, 2, 3]
lastStep: 3
inputDocuments: [brief.md, research.md]
status: in-progress
---
```

### SUCCESS/FAILURE Metrics

Cada step termina com uma seção `🚨 SYSTEM SUCCESS/FAILURE METRICS` que define explicitamente o que constitui sucesso ou falha. Exemplo do step-01 do create-product-brief:

```
❌ SYSTEM FAILURE:
- Proceeding without user selecting 'C' (Continue)
- Not updating frontmatter with discovered input documents
Master Rule: Skipping steps, optimizing sequences, or not following exact
             instructions is FORBIDDEN and constitutes SYSTEM FAILURE.
```

---

## FASE 1: Analysis Workflows

### 1.1 create-product-brief

**Arquivo raiz:** `_bmad/bmm/workflows/1-analysis/create-product-brief/workflow.md`
**Agente executante:** Business Analyst facilitator (não há um agente dedicado — o workflow assume a persona)
**Padrão:** step-file architecture com menus A/P/C

**Steps:**

| # | Arquivo | Linhas | O que faz |
|---|---------|--------|-----------|
| 1 | step-01-init.md | 178 | Detecta estado (continuação vs. novo), descobre docs de input (briefs, research, brainstorming, project-context), cria arquivo de output a partir do template, reporta ao usuário. Auto-proceed para step-02. |
| 1b | step-01b-continue.md | 162 | Recarrega contexto de sessão interrompida. Lê frontmatter, recarrega inputDocuments, apresenta progresso, determina qual step continuar. |
| 2 | step-02-vision.md | 200 | Descoberta colaborativa de visão do produto: problem statement, current solutions analysis, solution vision, unique differentiators. Gera: Executive Summary + Core Vision + Problem Statement. Menu A/P/C. |
| 3 | step-03-users.md | 203 | Definição de personas: primary users, secondary users, user journey mapping. Gera seção Target Users. Menu A/P/C. |
| 4 | step-04-metrics.md | 206 | Define success metrics: user success, business objectives, KPIs. Gera seção Success Metrics. Menu A/P/C. |
| 5 | step-05-scope.md | 220 | Define MVP scope: core features, out-of-scope boundaries, MVP success criteria, future vision. Menu A/P/C. |
| 6 | step-06-complete.md | 163 | Validação final, sugere próximos workflows (create-prd, create-ux-design), carrega help.md. |

**Output esperado:** `{planning_artifacts}/product-brief-{project_name}-{date}.md`

**Progressive disclosure:** O step-01 lê apenas a si mesmo. Não olha para steps futuros. Cada step acessa `nextStepFile` como variável de frontmatter. O LLM nunca vê o conteúdo dos steps futuros até ser carregado.

**Decision points:**
- Step 1: detecta continuação → redireciona para step-01b (auto-proceed, sem menu)
- Steps 2-5: menu A/P/C com gate humano
- Step 6: sem menu, apenas finaliza

**Tokens estimados por step (aproximado):**
| Step | Tokens estimados |
|------|-----------------|
| workflow.md | ~400 |
| step-01 | ~900 |
| step-01b | ~800 |
| step-02 | ~1.100 |
| step-03 | ~1.000 |
| step-04 | ~1.000 |
| step-05 | ~1.000 |
| step-06 | ~800 |

**Total workflow (tokens de instruções):** ~7.000 tokens de instruções + conteúdo gerado colaborativamente

---

### 1.2 Research Workflows (Domain, Market, Technical)

**Arquivo raiz (domain):** `_bmad/bmm/workflows/1-analysis/research/workflow-domain-research.md`
**Agente executante:** Domain Research Facilitator / Research Strategist
**Pré-requisito explícito:** `⛔ Web search required. If unavailable, abort and tell the user.`

**Estrutura idêntica para os 3 tipos (domain, market, technical) — 6 steps cada:**

#### Domain Research (6 steps)

| # | Arquivo | O que faz |
|---|---------|-----------|
| 1 | domain-steps/step-01-init.md | Confirma escopo: industry analysis, regulatory, technology trends, economic factors, supply chain. Apresenta [C] para continuar. |
| 2 | domain-steps/step-02-domain-analysis.md | Web research sobre estrutura da indústria, market size, key players |
| 3 | domain-steps/step-03-competitive-landscape.md | Pesquisa de competidores e análise competitiva |
| 4 | domain-steps/step-04-regulatory-focus.md | Pesquisa de frameworks regulatórios, compliance |
| 5 | domain-steps/step-05-technical-trends.md | Pesquisa de tech trends e inovação |
| 6 | domain-steps/step-06-research-synthesis.md | Síntese completa: 10 seções, executive summary, TOC, conclusões, substituição de placeholder no documento |

**Output esperado:** `{planning_artifacts}/research/domain-{topic}-research-{date}.md`

**Nota sobre step-06:** É o step mais extenso de todo o BMAD (~450 linhas). Especifica literalmente o template do documento de output completo com 10 seções numeradas, cada uma com subseções, campos `_Source: [URL]_`, e conclusões. O output pode ter dezenas de páginas.

**Market Research:** Estrutura idêntica ao domain, com foco em customer behavior, pain points, competitive analysis.

**Technical Research:** Foco em technical overview, integration patterns, architectural patterns, implementation research.

---

## FASE 2: Plan Workflows

### 2.1 create-prd

**Arquivo raiz:** `_bmad/bmm/workflows/2-plan-workflows/create-prd/workflow-create-prd.md`
**Agente executante:** PM facilitator
**Variantes:** steps-c (Create), steps-e (Edit), steps-v (Validate) — 3 sub-workflows separados

**Steps — Create (steps-c/):**

| # | Arquivo | Linhas | O que faz |
|---|---------|--------|-----------|
| 1 | step-01-init.md | 192 | Detecta continuação vs. novo. Descobre: Product Brief, Research, Project Context, Project Docs. Detecta greenfield vs brownfield (se tem projectDocs). Cria prd.md a partir do template. |
| 1b | step-01b-continue.md | — | Continuação de sessão interrompida |
| 2 | step-02-discovery.md | 225 | Classifica o projeto: carrega project-types.csv e domain-complexity.csv. Descobre tipo de projeto (API, mobile, SaaS...), domínio, complexidade. Menu A/P/C. |
| 2b | step-02b-vision.md | — | Product vision e executive summary |
| 2c | step-02c-executive-summary.md | — | Executive summary final |
| 3 | step-03-success.md | — | Success criteria |
| 4 | step-04-journeys.md | — | User journeys |
| 5 | step-05-domain.md | — | Domain requirements (condicional: só para domínios complexos) |
| 6 | step-06-innovation.md | — | Innovation analysis |
| 7 | step-07-project-type.md | — | Requisitos específicos do tipo de projeto |
| 8 | step-08-scoping.md | — | Scoping e boundary definition |
| 9 | step-09-functional.md | — | Functional requirements (capability contract) |
| 10 | step-10-nonfunctional.md | — | Non-functional requirements |
| 11 | step-11-polish.md | — | Polish e coerência do documento |
| 12 | step-12-complete.md | 125 | Conclusão, sugere validation workflow, recomenda check-implementation-readiness |

**Steps — Validate (steps-v/):** 13 steps de validação
| # | Arquivo | O que valida |
|---|---------|--------------|
| v-01 | step-v-01-discovery.md | Descobre formato do documento |
| v-02 | step-v-02-format-detection.md | Detecta formato (v1, v2, legacy) |
| v-02b | step-v-02b-parity-check.md | Check de paridade entre versões |
| v-03 | step-v-03-density-validation.md | Valida densidade de conteúdo |
| v-04 | step-v-04-brief-coverage-validation.md | Cobertura do product brief |
| v-05 | step-v-05-measurability-validation.md | Mensurabilidade dos requisitos |
| v-06 | step-v-06-traceability-validation.md | Rastreabilidade |
| v-07 | step-v-07-implementation-leakage-validation.md | Detecta vazamentos de implementação |
| v-08 | step-v-08-domain-compliance-validation.md | Compliance de domínio |
| v-09 | step-v-09-project-type-validation.md | Validação de tipo de projeto |
| v-10 | step-v-10-smart-validation.md | SMART criteria validation |
| v-11 | step-v-11-holistic-quality-validation.md | Qualidade holística |
| v-12 | step-v-12-completeness-validation.md | Completude |
| v-13 | step-v-13-report-complete.md | Relatório final |

**Steps — Edit (steps-e/):** 4 steps
| # | O que faz |
|---|-----------|
| e-01 | Discovery do PRD existente |
| e-01b | Conversão de PRD legado |
| e-02 | Review das mudanças propostas |
| e-03 | Edição colaborativa |
| e-04 | Completion |

**Output esperado:** `{planning_artifacts}/prd.md`

**Data files usados:** `project-types.csv`, `domain-complexity.csv`, `prd-purpose.md` — o LLM usa esses dados CSV para classificar o projeto sem precisar de hardcoding.

---

### 2.2 create-ux-design

**Agente executante:** UX Designer facilitator
**Total de steps:** 14 (+ step-01b para continuação)

| # | Arquivo | O que faz |
|---|---------|-----------|
| 1 | step-01-init.md | Inicialização, descoberta de docs |
| 1b | step-01b-continue.md | Continuação |
| 2 | step-02-discovery.md | Discovery de contexto UX |
| 3 | step-03-core-experience.md | Core experience definition |
| 4 | step-04-emotional-response.md | Emotional response mapping |
| 5 | step-05-inspiration.md | Inspiração e referências |
| 6 | step-06-design-system.md | Design system decisions |
| 7 | step-07-defining-experience.md | Defining experience principles |
| 8 | step-08-visual-foundation.md | Visual foundation (cores, tipografia) |
| 9 | step-09-design-directions.md | Design directions |
| 10 | step-10-user-journeys.md | User journeys detalhados |
| 11 | step-11-component-strategy.md | Component strategy |
| 12 | step-12-ux-patterns.md | UX patterns |
| 13 | step-13-responsive-accessibility.md | Responsive design e acessibilidade |
| 14 | step-14-complete.md | Completion |

**Output esperado:** `{planning_artifacts}/ux-design.md` (baseado em `ux-design-template.md`)

---

## FASE 3: Solutioning

### 3.1 create-architecture

**Arquivo raiz:** `_bmad/bmm/workflows/3-solutioning/create-architecture/workflow.md`
**Agente executante:** Architectural facilitator
**Total steps:** 8 (+ step-01b)

| # | Arquivo | Linhas | O que faz |
|---|---------|--------|-----------|
| 1 | step-01-init.md | 154 | Inicialização. Descobre: PRD (OBRIGATÓRIO), UX Design, Research, Project docs. Se não há PRD: HALT. Cria architecture.md a partir de architecture-decision-template.md. |
| 1b | step-01b-continue.md | — | Continuação |
| 2 | step-02-context.md | — | Análise de contexto do projeto |
| 3 | step-03-starter.md | — | Starter template / boilerplate decisions |
| 4 | step-04-decisions.md | — | Architectural decisions (tech stack, patterns) |
| 5 | step-05-patterns.md | — | Code patterns e convenções |
| 6 | step-06-structure.md | — | Estrutura de pastas e arquivos |
| 7 | step-07-validation.md | — | Validação da arquitetura |
| 8 | step-08-complete.md | 78 | Atualiza frontmatter com `status: complete`, carrega help.md |

**Output esperado:** `{planning_artifacts}/architecture.md`
**Data files:** `data/domain-complexity.csv`, `data/project-types.csv`

**Regra notável:** `⚠️ ABSOLUTELY NO TIME ESTIMATES - AI development speed has fundamentally changed` — aparece em múltiplos steps da arquitetura.

---

### 3.2 create-epics-and-stories

**Total steps:** 4

| # | Arquivo | Linhas | O que faz |
|---|---------|--------|-----------|
| 1 | step-01-validate-prerequisites.md | 260 | Valida PRD (obrigatório), Architecture (obrigatório), UX Design (opcional). Extrai TODOS os FRs e NFRs numerados. Extrai requisitos adicionais de Architecture (ex: starter template para Epic 1 Story 1). Inicializa `epics.md` a partir do template. |
| 2 | step-02-design-epics.md | — | Design colaborativo dos epics — cada epic deve entregar valor de usuário, não milestones técnicos |
| 3 | step-03-create-stories.md | — | Criação das stories com acceptance criteria em formato BDD |
| 4 | step-04-final-validation.md | 150 | Validação: todo FR coberto por pelo menos uma story? Dependencies corretas (sem forward dependencies)? Cada story completável por um único dev agent? |

**Output esperado:** `{planning_artifacts}/epics.md`

**Regra de dependências (explícita no step-04):**
```
✅ RIGHT: Tables created as part of the first story that needs them
❌ WRONG: Epic 1 creates all tables upfront

✅ RIGHT: Each story builds only on previous stories
❌ WRONG: "This story depends on a future story"
```

---

### 3.3 check-implementation-readiness

**Total steps:** 6

| # | Arquivo | O que faz |
|---|---------|-----------|
| 1 | step-01-document-discovery.md | Inventário de todos os docs. Detecta duplicatas (whole + sharded). Exige resolução antes de prosseguir. |
| 2 | step-02-prd-analysis.md | Análise profunda do PRD |
| 3 | step-03-epic-coverage-validation.md | Validação de cobertura de epics |
| 4 | step-04-ux-alignment.md | Alinhamento UX vs epics |
| 5 | step-05-epic-quality-review.md | Revisão de qualidade dos epics |
| 6 | step-06-final-assessment.md | Assessment final com readiness report |

**Output esperado:** `{planning_artifacts}/implementation-readiness-report-{date}.md`

---

## FASE 4: Implementation

### 4.1 dev-story

**Arquivo de instruções:** `_bmad/bmm/workflows/4-implementation/dev-story/instructions.xml`
**Arquivo de configuração:** `_bmad/bmm/workflows/4-implementation/dev-story/workflow.yaml`
**Formato:** XML (não step-file markdown)

Este é o workflow mais técnico do BMAD. Usa XML estruturado com `<step>`, `<check>`, `<action>`, `<output>`, `<critical>` tags.

**Total de steps:** 10

| # | Tag XML | O que faz |
|---|---------|-----------|
| 1 | `step n="1" tag="sprint-status"` | Descobre a próxima story. Se sprint-status.yaml existe: lê COMPLETAMENTE e acha primeira story com status `ready-for-dev`. Se não existe: busca em implementation_artifacts. Opções ao usuário se não encontrar: criar story, validar story, especificar path. |
| 2 | `step n="2"` | Carrega project-context.md. Extrai Dev Notes da story (arquitetura, learnings anteriores, specs técnicas). |
| 3 | `step n="3"` | Detecta review continuation: verifica se existe seção "Senior Developer Review (AI)" na story. Se sim: extrai review outcome, conta action items pendentes. |
| 4 | `step n="4" tag="sprint-status"` | Atualiza status da story para `in-progress` no sprint-status.yaml. |
| 5 | `step n="5"` | **Implementação com Red-Green-Refactor:** escreve testes falhando PRIMEIRO, depois implementação mínima, depois refactoring. Executa continuamente até todas as tasks/subtasks estarem completas. HALT conditions: 3 falhas consecutivas, dependência bloqueante, ambiguidade. |
| 6 | `step n="6"` | Authoring de testes abrangentes: unit, integration, E2E para flows críticos. |
| 7 | `step n="7"` | Executa testes (infere framework da estrutura do projeto), linting, validações. Se regressão: STOP e fix. |
| 8 | `step n="8"` | Valida e marca task completa SOMENTE quando todas as condições passam. Anti-lying gate: `NEVER mark a task complete unless ALL conditions are met - NO LYING OR CHEATING`. Atualiza File List na story. |
| 9 | `step n="9" tag="sprint-status"` | Conclusão: verifica que TODAS as tasks estão [x], roda suite completa, atualiza story status para `review`, atualiza sprint-status.yaml. |
| 10 | `step n="10"` | Comunicação: informa o usuário, pergunta se precisa de explicações (adaptado ao user_skill_level), sugere próximos passos (code-review, tea:automate). |

**Critical rule mais importante:**
```xml
<critical>Execute continuously without pausing until all tasks/subtasks are complete
or explicit HALT condition. Do NOT propose to pause for review until Step 9.</critical>
```

**Configuração YAML:**
```yaml
name: dev-story
story_file: ""  # Explicit story path; auto-discovered if empty
sprint_status: "{implementation_artifacts}/sprint-status.yaml"
project_context: "**/project-context.md"
```

---

### 4.2 create-story

**Arquivo de instruções:** `_bmad/bmm/workflows/4-implementation/create-story/instructions.xml`
**Formato:** XML
**Total de steps:** 6

Este é o "Context Engine" — cria o arquivo de story com TODO o contexto que o dev agent precisará.

| # | O que faz |
|---|-----------|
| 1 | Determina story alvo: do path fornecido, ou do sprint-status.yaml (primeira story com status `backlog`). Se primeiro story do epic, atualiza epic status para `in-progress`. |
| 2 | **Análise exaustiva de artefatos:** carrega epics, PRD, architecture, UX, project_context. Analisa story anterior (se > story 1): aprende com Dev Notes e review feedback. Git intelligence: últimos 5 commits para patterns. |
| 3 | **Architecture guardrails:** extrai stack técnico, convenções de código, API patterns, DB schemas, security requirements, testing standards, deployment patterns. |
| 4 | **Web research:** para tecnologias específicas mencionadas na arquitetura — versão mais recente, breaking changes, security updates. |
| 5 | Cria o arquivo da story a partir do template. Seções: story header, requirements, **Dev Notes (a seção mais importante)**, technical requirements, architecture compliance, file structure, testing requirements, previous story intelligence, git intelligence, latest tech. Status: `ready-for-dev`. |
| 6 | Valida contra checklist.md. Atualiza sprint-status.yaml para `ready-for-dev`. |

**Frase mais relevante do XML:**
```xml
<critical>🔥 CRITICAL MISSION: You are creating the ULTIMATE story context engine
that prevents LLM developer mistakes! Your purpose is NOT to copy from epics -
it's to create a comprehensive, optimized story file that gives the DEV agent
EVERYTHING needed for flawless implementation</critical>
```

---

### 4.3 code-review

**Arquivo de instruções:** `_bmad/bmm/workflows/4-implementation/code-review/instructions.xml`
**Formato:** XML
**Total de steps:** 5

| # | O que faz |
|---|-----------|
| 1 | Carrega story, usa git (`git status`, `git diff --name-only`, `git diff --cached`) para descobrir mudanças REAIS vs o que a story diz. |
| 2 | Monta "attack plan": lista de ACs, tasks com status, files para revisar. |
| 3 | **Revisão adversarial:** valida CADA AC (IMPLEMENTED/PARTIAL/MISSING), audita CADA task [x] marcada como completa (CRITICAL finding se mentiu), code quality (security, performance, error handling, test quality). Regra: `Find 3-10 specific issues in every review minimum - no lazy "looks good" reviews`. |
| 4 | Apresenta findings categorizados (HIGH/MEDIUM/LOW). Pergunta: [1] Fix automático [2] Create action items [3] Show details. |
| 5 | Atualiza status da story: se tudo OK → `done`, se issues → `in-progress`. Sincroniza sprint-status.yaml. |

**Regra adversarial explícita:**
```xml
<critical>🔥 YOU ARE AN ADVERSARIAL CODE REVIEWER - Find what's wrong or missing! 🔥</critical>
<check if="total_issues_found lt 3">
  <critical>NOT LOOKING HARD ENOUGH - Find more problems!</critical>
```

---

### 4.4 correct-course

**Formato:** XML (via workflow.yaml)
**Propósito:** Gerencia mudanças significativas durante execução do sprint — adiciona, remove, ou modifica stories. Atualiza sprint-status.yaml.

---

### 4.5 retrospective

**Formato:** XML com PARTY MODE integrado
**Total de steps:** Formato simulado de equipe

O workflow simula uma reunião de retrospectiva com múltiplos agentes:
```
PARTY MODE PROTOCOL:
- ALL agent dialogue MUST use format: "Name (Role): dialogue"
- Example: Bob (Scrum Master): "Let's begin..."
- Create natural back-and-forth with user actively participating
```

Descobre o epic completado, analisa stories, extrai lições aprendidas, gera action items. Output: arquivo de retrospectiva YAML.

---

### 4.6 sprint-planning

**Formato:** XML
**Total de steps:** 5

| # | O que faz |
|---|-----------|
| 1 | Carrega todos os epic files (ou sharded version). Extrai epic numbers e story IDs. Converte formato `Story 1.1: Title` → chave kebab-case `1-1-title`. |
| 2 | Constrói estrutura de status: epic entry, story entries, retrospective entry (optional). |
| 3 | Detecção inteligente de status: se já existe arquivo de story, status = `ready-for-dev`. Nunca downgreda status (não muda `done` → `ready-for-dev`). |
| 4 | Gera sprint-status.yaml com YAML comentado (metadados aparecem DUAS vezes: como comments `#` e como key:value para parsing). |
| 5 | Valida e reporta: count de epics, stories, status breakdown. |

---

### 4.7 sprint-status

**Formato:** XML
**Propósito:** Lê sprint-status.yaml e apresenta resumo visual com riscos. Read-only — não modifica nada.

---

## Quick Flow

### quick-dev

**Arquivo raiz:** `_bmad/bmm/workflows/bmad-quick-flow/quick-dev/workflow.md`
**Propósito:** Implementação rápida para features pequenas — bypass do ciclo completo BMM.
**Total de steps:** 6 (step-01 a step-06, com bifurcação no step-01)

| # | Arquivo | O que faz |
|---|---------|-----------|
| 1 | step-01-mode-detection.md | **Bifurcação:** Mode A (tech-spec fornecido) → vai para step-03 diretamente. Mode B (instrução direta) → avalia escalation threshold. Se 2+ sinais de complexidade → sugere PRD workflow. Se simples → menu [P/E]. |
| 2 | step-02-context-gathering.md | Coleta contexto adicional (apenas Mode B) |
| 3 | step-03-execute.md | Executa implementação: loop por todas as tasks, implementa, escreve testes, roda testes, marca [x]. Executa CONTINUAMENTE sem parar para aprovação. HALT conditions: 3 falhas consecutivas, bloqueio, ambiguidade. |
| 4 | step-04-self-check.md | Auto-revisão: verifica que tudo foi implementado conforme solicitado |
| 5 | step-05-adversarial-review.md | Revisão adversarial interna (sem precisar de código-review separado) |
| 6 | step-06-resolve-findings.md | Resolve findings da revisão adversarial |

**Escalation logic (step-01):**
```
Triggers escalation (if 2+ signals present):
- Multiple components mentioned (dashboard + api + database)
- System-level language (platform, integration, architecture)
- Uncertainty about approach ("how should I", "best way to")
→ Redirect: "This sounds like platform/system work. Start BMad Method instead."
```

---

### quick-spec

**Arquivo raiz:** `_bmad/bmm/workflows/bmad-quick-flow/quick-spec/workflow.md`
**Propósito:** Cria um tech-spec leve para uso com quick-dev.
**Total de steps:** 4

| # | Arquivo | O que faz |
|---|---------|-----------|
| 1 | step-01-understand.md | Verifica WIP file existente (continuação). Faz quick orient scan no código. Faz perguntas INFORMADAS pelo código encontrado (ex: "AuthService handles validation in the controller — should..."). Inicializa tech-spec-wip.md. Menu A/P/C. |
| 2 | step-02-investigate.md | Deep investigation: lê arquivos relevantes, mapeia dependências, identifica riscos. |
| 3 | step-03-generate.md | Gera tech-spec completo com: tasks, acceptance criteria, test strategy, file changes list. |
| 4 | step-04-review.md | Revisão final do tech-spec antes de passar para quick-dev. |

**Output:** `{implementation_artifacts}/tech-spec-wip.md` (e arquivos arquivados quando substituídos)

---

## Outros Workflows

### document-project

**Propósito:** Documenta projeto existente (brownfield)
**Sub-workflows:** `full-scan.yaml` e `deep-dive.yaml`
**Templates:** project-overview, source-tree, index, deep-dive
**Formato:** YAML + Markdown

---

### generate-project-context

**Total de steps:** 3

| # | O que faz |
|---|-----------|
| 1 | Descobre arquivos e estrutura do projeto |
| 2 | Gera project-context.md (o documento mais importante para o dev agent) |
| 3 | Completa e reporta |

**Output:** `project-context.md` — referenciado por TODOS os outros workflows como `{project_context}`.

---

### qa-generate-e2e-tests

**Formato:** Checklist + instructions
**Propósito:** Gera testes E2E usando TEA (Test Architecture). Invoca sub-workflow de teste.

---

## Sumário Quantitativo

| Workflow | Steps | Output Principal | Formato |
|----------|-------|-----------------|---------|
| create-product-brief | 6+1b | product-brief-{date}.md | Markdown step-files |
| domain-research | 6 | research/domain-{topic}-{date}.md | Markdown step-files |
| market-research | 6 | research/market-{topic}-{date}.md | Markdown step-files |
| technical-research | 6 | research/technical-{topic}-{date}.md | Markdown step-files |
| create-prd (create) | 12+1b | prd.md | Markdown step-files |
| create-prd (validate) | 13 | validation report | Markdown step-files |
| create-prd (edit) | 4+1b | prd.md atualizado | Markdown step-files |
| create-ux-design | 14+1b | ux-design.md | Markdown step-files |
| create-architecture | 8+1b | architecture.md | Markdown step-files |
| create-epics-and-stories | 4 | epics.md | Markdown step-files |
| check-implementation-readiness | 6 | readiness-report-{date}.md | Markdown step-files |
| dev-story | 10 | modifica story file | XML |
| create-story | 6 | {story-key}.md | XML |
| code-review | 5 | modifica story file | XML |
| correct-course | — | modifica sprint-status | XML |
| retrospective | — | retrospective-epic-N.yaml | XML |
| sprint-planning | 5 | sprint-status.yaml | XML |
| sprint-status | — | (display only) | XML |
| quick-dev | 5+1 (bifurcação) | modifica codebase | Markdown step-files |
| quick-spec | 4 | tech-spec-wip.md | Markdown step-files |
| document-project | — | project-docs/ | YAML+Markdown |
| generate-project-context | 3 | project-context.md | Markdown step-files |
| qa-generate-e2e-tests | — | test files | Checklist |

**Total de workflows:** 23
**Total de steps únicos (estimado):** ~160 step files

---

## O que torna os workflows do BMAD diferentes

### 1. Just-In-Time Context Loading

A diferença mais fundamental: o LLM nunca vê o conteúdo de steps futuros. Cada step é um arquivo independente carregado sob demanda. Isso tem consequências diretas para o token budget:

- Em vez de carregar um workflow completo de 5.000 tokens de uma vez
- O LLM carrega ~800-1.100 tokens por step
- O conteúdo gerado cresce incrementalmente no documento de output
- O documento de output é o "estado persistido" entre steps

### 2. Append-Only Document Building

O documento de output nunca é reescrito — sempre recebe append. Cada step adiciona sua seção. O frontmatter YAML é a única parte que sofre updates. Isso garante que conteúdo de steps anteriores não seja sobrescrito por erro.

### 3. Anti-Hallucination Gates

Múltiplos mecanismos explícitos contra alucinação:
- `NEVER generate content without user input` — em TODOS os steps
- Code review step instrui: `Find 3-10 specific issues minimum — no lazy "looks good" reviews`
- dev-story: `NEVER mark a task complete unless ALL conditions are met - NO LYING OR CHEATING`
- check if no issues found: `NOT LOOKING HARD ENOUGH - Find more problems!`

### 4. Escalation Routing

O quick-flow tem lógica de escalação automática: se o pedido for complexo demais para quick-dev, o sistema instrui o LLM a redirecionar o usuário para o fluxo completo (PRD → architecture → epics). Isso é roteamento baseado em análise semântica do pedido.

### 5. Estado Distribuído em YAML

O sprint-status.yaml é o único arquivo de estado do BMAD que múltiplos workflows escrevem e leem. Serve como "banco de dados" simples do sprint:
```yaml
development_status:
  epic-1: in-progress
  1-1-user-auth: done
  1-2-tasks: in-progress
  epic-1-retrospective: optional
```

### 6. Formato XML para Workflows de Implementação

Os workflows da Fase 4 (dev-story, create-story, code-review) usam XML estruturado com `<check if="condition">`, `<action>`, `<critical>`, `<goto anchor="...">` — uma linguagem de programação imperativa para LLMs. Isso dá muito mais controle de fluxo do que markdown.
