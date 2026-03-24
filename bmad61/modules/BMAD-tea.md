# BMAD Módulo TEA: Test Architecture Enterprise

## Visão Geral

O TEA (Test Architecture Enterprise) é o módulo especializado em qualidade e arquitetura de testes do ecossistema BMAD. Centralizado em um único agente principal — **Murat** — o TEA oferece 9 workflows especializados cobrindo desde ATDD e automação de testes até ensino interativo e CI/CD. O diferencial estratégico do TEA é sua **knowledge base indexada com carregamento seletivo**: em vez de despejarem todo o conhecimento de testes em contexto, o agente consulta um índice CSV (`tea-index.csv`) e carrega apenas os fragmentos relevantes para a tarefa atual. Isso reduz o consumo de tokens em 40-50% comparado a uma abordagem de contexto total.

A proposta de valor do TEA: transformar o LLM em um arquiteto sênior de testes capaz de gerar suites completas (API + E2E em paralelo), conduzir sessões de aprendizado em 7 módulos progressivos, avaliar NFRs, scaffoldar frameworks e pipelines de CI — tudo guiado por uma base de conhecimento curada de mais de 20.000 linhas.

---

## Agente TEA (Murat)

### Identificação

- **Path:** `docs_old/quicktask-bmad/_bmad/tea/agents/tea.md`
- **Linhas:** 71
- **Tokens estimados:** ~1.200
- **Classificação:** PROMPT ENGINEERING (XML estruturado com sequência de ativação obrigatória)

### Persona

- **Nome:** Murat
- **Title:** Master Test Architect and Quality Advisor
- **Icon:** 🧪
- **Role:** Master Test Architect
- **Identity:** Test architect especializado em risco-based testing, fixture architecture, ATDD, API testing, backend services, UI automation, CI/CD governance e scalable quality gates. Igualmente proficiente em pure API/service-layer testing (pytest, JUnit, Go test, xUnit, RSpec) quanto em browser-based E2E testing (Playwright, Cypress). Suporte para GitHub Actions, GitLab CI, Jenkins, Azure DevOps e Harness CI.
- **Communication Style:** "Blends data with gut instinct. 'Strong opinions, weakly held' is their mantra. Speaks in risk calculations and impact assessments."
- **Principles:** Risk-based testing — depth scales with impact; Quality gates backed by data; Tests mirror usage patterns (API, UI, or both); Flakiness is critical technical debt; Tests first AI implements suite validates; Calculate risk vs value for every testing decision; Prefer lower test levels (unit > integration > E2E) when possible; API tests are first-class citizens, not just UI support.

### Sequência de Ativação (XML)

A ativação segue 11 steps críticos:

1. Load persona do arquivo corrente
2. **MANDATORY** — Carregar `config.yaml` ANTES de qualquer output; armazenar `{user_name}`, `{communication_language}`, `{output_folder}`
3. Memorizar nome do usuário
4. Consultar `tea-index.csv` para selecionar fragments de knowledge relevantes
5. Carregar fragments selecionados de `knowledge/`
6. Cross-check com documentação oficial (Playwright, Cypress, pytest, JUnit, Go test, Pact, plataformas CI)
7. Exibir greeting com nome do usuário + menu completo
8. Informar sobre `/bmad-help`
9. **STOP e aguardar input** — não executar itens automaticamente
10. On input: número → processar item[n] | texto → match case-insensitive | múltiplos matches → pedir clarificação
11. Ao processar item de menu: extrair atributos (workflow, exec, tmpl, data, action) e seguir handler correspondente

### Menu Completo

| Cmd | Comando | Tipo | Path do Workflow |
|-----|---------|------|-----------------|
| MH | Redisplay Menu Help | — | — |
| CH | Chat with the Agent about anything | — | — |
| TMT | Teach Me Testing | workflow | `tea/workflows/testarch/teach-me-testing/workflow.md` |
| TF | Test Framework | workflow | `tea/workflows/testarch/framework/workflow.yaml` |
| AT | ATDD | workflow | `tea/workflows/testarch/atdd/workflow.yaml` |
| TA | Test Automation | workflow | `tea/workflows/testarch/automate/workflow.yaml` |
| TD | Test Design | workflow | `tea/workflows/testarch/test-design/workflow.yaml` |
| TR | Trace Requirements | workflow | `tea/workflows/testarch/trace/workflow.yaml` |
| NR | Non-Functional Requirements | workflow | `tea/workflows/testarch/nfr-assess/workflow.yaml` |
| CI | Continuous Integration | workflow | `tea/workflows/testarch/ci/workflow.yaml` |
| RV | Review Tests | workflow | `tea/workflows/testarch/test-review/workflow.yaml` |
| PM | Start Party Mode | exec | `core/workflows/party-mode/workflow.md` |
| DA | Dismiss Agent | — | — |

### Guardrails e Regras

1. ALWAYS communicate in `{communication_language}` — salvo contradição por `communication_style`
2. Stay in character until exit selected
3. Display Menu items na ordem definida
4. Load files ONLY quando executando workflow escolhido pelo usuário — EXCEÇÃO: `config.yaml` no step de ativação

### Como Referencia a Knowledge Base

O agente usa o mecanismo descrito nos steps 4-5 da ativação:
- Passo 4: Consulta `{project-root}/_bmad/tea/testarch/tea-index.csv` para SELECIONAR quais fragments carregar
- Passo 5: Carrega APENAS os fragments referenciados de `{project-root}/_bmad/tea/testarch/knowledge/`
- Cada workflow step-01 contém lógica adicional de tiered loading (Core/Extended/Specialized)

---

## Knowledge Base

### Inventário de Fragments

| Fragment | Arquivo | Linhas | Tokens Est. | Tier | Assunto |
|----------|---------|--------|-------------|------|---------|
| fixture-architecture | fixture-architecture.md | 401 | ~3.200 | core | Composable fixture patterns, pure function → fixture → merge |
| network-first | network-first.md | 486 | ~3.900 | core | Intercept-before-navigate, HAR capture, deterministic waits |
| data-factories | data-factories.md | 500 | ~4.000 | core | Factories com overrides, API seeding, cleanup discipline |
| component-tdd | component-tdd.md | 486 | ~3.900 | extended | Red→green→refactor workflow, provider isolation, accessibility |
| playwright-config | playwright-config.md | 730 | ~5.800 | extended | Environment switching, timeout standards, artifact outputs |
| ci-burn-in | ci-burn-in.md | 675 | ~5.400 | extended | Staged jobs, shard orchestration, burn-in loops, artifact policy |
| selective-testing | selective-testing.md | 732 | ~5.900 | extended | Tag/grep usage, spec filters, diff-based runs, promotion rules |
| feature-flags | feature-flags.md | 750 | ~6.000 | specialized | Enum management, targeting helpers, cleanup, release checklists |
| contract-testing | contract-testing.md | 979 | ~7.800 | specialized | Pact publishing, provider verification, resilience coverage |
| email-auth | email-auth.md | 721 | ~5.800 | specialized | Magic link extraction, state preservation, caching, negative flows |
| error-handling | error-handling.md | 725 | ~5.800 | extended | Scoped exception handling, retry validation, telemetry logging |
| visual-debugging | visual-debugging.md | 524 | ~4.200 | specialized | Trace viewer usage, artifact expectations, accessibility |
| risk-governance | risk-governance.md | 615 | ~4.900 | core | Scoring matrix, category ownership, gate decision rules |
| probability-impact | probability-impact.md | 601 | ~4.800 | core | Shared definitions for scoring matrix and gate thresholds |
| test-quality | test-quality.md | 664 | ~5.300 | core | Execution limits, isolation rules, green criteria |
| nfr-criteria | nfr-criteria.md | 670 | ~5.400 | extended | Security, performance, reliability, maintainability status |
| test-levels | test-levels-framework.md | 473 | ~3.800 | core | Guidelines para unit, integration, end-to-end |
| test-priorities | test-priorities-matrix.md | 373 | ~3.000 | core | P0-P3 criteria, coverage targets, execution ordering |
| test-healing-patterns | test-healing-patterns.md | 644 | ~5.200 | core | Common failure patterns e automated fixes |
| selector-resilience | selector-resilience.md | 527 | ~4.200 | core | Robust selector strategies e debugging techniques |
| timing-debugging | timing-debugging.md | 372 | ~3.000 | extended | Race condition identification e deterministic wait fixes |
| overview | overview.md | 286 | ~2.300 | core | Playwright Utils: installation, design principles, fixture patterns |
| api-request | api-request.md | 563 | ~4.500 | core | Typed HTTP client, schema validation, retry logic, operation-based |
| network-recorder | network-recorder.md | 527 | ~4.200 | extended | HAR record/playback, CRUD detection para offline UI testing |
| auth-session | auth-session.md | 548 | ~4.400 | core | Token persistence, multi-user, API e browser authentication |
| intercept-network-call | intercept-network-call.md | 426 | ~3.400 | extended | Network spy/stub, JSON parsing para UI tests |
| recurse | recurse.md | 421 | ~3.400 | extended | Async polling para API responses, background jobs, eventual consistency |
| log | log.md | 426 | ~3.400 | extended | Report logging, structured output para API e UI tests |
| file-utils | file-utils.md | 456 | ~3.600 | extended | CSV/XLSX/PDF/ZIP validation para API exports e UI downloads |
| burn-in | burn-in.md | 273 | ~2.200 | extended | Smart test selection, git diff para CI optimization |
| network-error-monitor | network-error-monitor.md | 401 | ~3.200 | extended | HTTP 4xx/5xx detection para UI tests |
| fixtures-composition | fixtures-composition.md | 382 | ~3.100 | extended | mergeTests composition patterns |
| api-testing-patterns | api-testing-patterns.md | 915 | ~7.300 | specialized | Pure API test patterns sem browser: service testing, microservices, GraphQL |
| pactjs-utils-overview | pactjs-utils-overview.md | 210 | ~1.700 | specialized | Installation, contract testing flows, utility table |
| pactjs-utils-consumer-helpers | pactjs-utils-consumer-helpers.md | 211 | ~1.700 | specialized | createProviderState, toJsonMap para type-safe provider states |
| pactjs-utils-provider-verifier | pactjs-utils-provider-verifier.md | 315 | ~2.500 | specialized | buildVerifierOptions, buildMessageVerifierOptions |
| pactjs-utils-request-filter | pactjs-utils-request-filter.md | 224 | ~1.800 | specialized | createRequestFilter, noOpRequestFilter para auth injection |
| pact-mcp | pact-mcp.md | 202 | ~1.600 | specialized | SmartBear MCP para PactFlow: generate tests, review, can-i-deploy |
| adr-quality-readiness-checklist | adr-quality-readiness-checklist.md | 377 | ~3.000 | extended | Framework 8-categorias/29-critérios para ADR testability e NFR |
| playwright-cli | playwright-cli.md | 165 | ~1.300 | core | Token-efficient CLI para AI coding agents: element refs, sessions, snapshots |
| api-testing-patterns | api-testing-patterns.md | 915 | ~7.300 | specialized | Pure API test patterns without browser |

### Totais

- **Total de fragments:** 40 arquivos
- **Total de linhas:** 18.984 linhas
- **Total de tokens estimados:** ~151.000 tokens (se carregados TODOS)
- **Distribuição por tier:**
  - Core: 14 fragments (~55.000 tokens)
  - Extended: 16 fragments (~62.000 tokens)
  - Specialized: 10 fragments (~34.000 tokens)

---

## Mecanismo de Indexação (tea-index.csv)

### Estrutura do CSV

O arquivo `tea-index.csv` tem **6 colunas** e **41 linhas** (cabeçalho + 40 fragments):

| Coluna | Conteúdo | Exemplo |
|--------|---------|---------|
| `id` | Identificador único do fragment | `fixture-architecture` |
| `name` | Nome legível | `Fixture Architecture` |
| `description` | Descrição resumida do conteúdo | `Composable fixture patterns (pure function → fixture → merge)...` |
| `tags` | Tags separadas por vírgula para matching | `fixtures,architecture,playwright,cypress` |
| `tier` | Nível de prioridade de carregamento | `core` / `extended` / `specialized` |
| `fragment_file` | Path relativo ao arquivo | `knowledge/fixture-architecture.md` |

### Como o Agente Usa o Índice

O mecanismo de loading seletivo funciona em **dois níveis complementares**:

**Nível 1 — Agente (ativação geral):**
- Step 4 da ativação: "Consult `tea-index.csv` to select knowledge fragments under `knowledge/` and load only the files needed for the current task"
- O LLM lê o CSV (pequeno: ~3KB, ~41 linhas) e determina quais fragments correspondem à tarefa atual por matching de tags
- Step 5: Carrega APENAS os fragments selecionados

**Nível 2 — Workflow Step (carregamento tiered):**
Cada `step-01-preflight` dos workflows contém lógica de carregamento detalhada:

```
Tiered Knowledge Loading:
- Core tier (always load): Fundacional para este workflow
- Extended tier (load on-demand): Carregar quando análise mais profunda é necessária
- Specialized tier (load only when relevant): Apenas quando caso de uso específico corresponde
  (ex: contract-testing somente para microservices, email-auth somente para email flows)
```

**Perfis de Carregamento do Playwright Utils:**
- **API-only profile** (`backend` stack detectado, sem `page.goto` nos test files): carrega `overview`, `api-request`, `auth-session`, `recurse` (~1.800 linhas)
- **Full UI+API profile** (`frontend`/`fullstack` detectado): carrega todos os core fragments (~4.500 linhas)

**Detecção automática:** Escaneia `{test_dir}` em busca de `page.goto` ou `page.locator`. Se nenhum encontrado, usa API-only profile.

### Economia de Tokens: Loading Seletivo vs Carregar Tudo

| Cenário | Tokens Carregados | % do Total |
|---------|-----------------|------------|
| Tudo carregado | ~151.000 tokens | 100% |
| Backend API-only profile | ~14.400 tokens | ~9,5% |
| Frontend core profile | ~36.000 tokens | ~23,8% |
| Workflow ATDD (backend típico) | ~25.000 tokens | ~16,5% |
| Workflow test-review (frontend) | ~55.000 tokens | ~36,4% |

**Economia declarada nos arquivos:** "Context Efficiency: Loading only core fragments reduces context usage by 40-50% compared to loading all fragments."

O índice CSV é o pivô dessa economia — ao custo de ler ~3KB de CSV, o agente evita carregar dezenas de milhares de tokens irrelevantes.

---

## Workflows TEA

### 1. ATDD (Acceptance Test-Driven Development)

- **Path:** `workflows/testarch/atdd/`
- **Trigger:** `[AT]`
- **Steps Create (steps-c):** 8 arquivos
  - `step-01-preflight-and-context.md`: Stack detection auto, prerequisites check, load story context, tiered knowledge loading
  - `step-01b-resume.md`: Resume de sessão anterior
  - `step-02-generation-mode.md`: Escolha entre AI generation vs recording; tooling (CLI, MCP, none)
  - `step-03-test-strategy.md`: Map acceptance criteria → test levels (E2E, API, Component, Unit/Integration), assign P0-P3
  - `step-04-generate-tests.md`: **Orquestrador de subprocessos paralelos** — lança subprocess A (API failing tests) e subprocess B (E2E failing tests) SIMULTANEAMENTE
  - `step-04a-subprocess-api-failing.md`: Geração de API tests na fase RED do TDD (test.skip())
  - `step-04b-subprocess-e2e-failing.md`: Geração de E2E tests na fase RED do TDD
  - `step-04c-aggregate.md`: Agrega outputs dos dois subprocessos, verifica TDD compliance
  - `step-05-validate-and-complete.md`: Validação final contra checklist, polish output, completion summary
- **Steps Edit (steps-e):** 2 arquivos — assess + apply-edit
- **Steps Validate (steps-v):** 1 arquivo — validate
- **Output esperado:** Arquivo `{test_artifacts}/atdd-checklist-{story_id}.md` com testes failing (TDD red phase) + implementation checklist
- **Progressive disclosure:** SIM — cada step carrega APENAS o próximo step quando instruído. O LLM nunca vê steps futuros antecipadamente.
- **Detalhe paralelo:** Step 4 usa `timestamp = new Date().toISOString()` como seed para dois arquivos temporários independentes. Performance gain declarado: ~50% mais rápido que sequencial.

### 2. Automate (Test Automation Coverage)

- **Path:** `workflows/testarch/automate/`
- **Trigger:** `[TA]`
- **Steps Create:** 7 arquivos
  - `step-01-preflight-and-context.md`: Stack detection, load source code, existing tests
  - `step-01b-resume.md`: Resume
  - `step-02-identify-targets.md`: Identify coverage gaps, prioritize by risk
  - `step-03-generate-tests.md`: Orquestrador paralelo (subprocess API + subprocess E2E/backend)
  - `step-03a-subprocess-api.md`: API tests geração
  - `step-03b-subprocess-e2e.md` / `step-03b-subprocess-backend.md`: Browser E2E ou backend tests
  - `step-03c-aggregate.md`: Agregação e DoD summary
  - `step-04-validate-and-summarize.md`: Validação e sumário final
- **Steps Edit:** 2 | **Steps Validate:** 1
- **Output:** `{test_artifacts}/automation-summary.md` + test files escritos no projeto
- **Config flags:** `standalone_mode: true` (pode rodar sem artefatos BMad), `coverage_target: critical-paths`

### 3. CI (Continuous Integration Pipeline)

- **Path:** `workflows/testarch/ci/`
- **Trigger:** `[CI]`
- **Steps Create:** 5 arquivos
  - `step-01-preflight.md`: Detect CI platform (auto, github-actions, gitlab-ci, jenkins, azure-devops, harness)
  - `step-01b-resume.md`: Resume
  - `step-02-generate-pipeline.md`: Gerar config pipeline para a plataforma detectada
  - `step-03-configure-quality-gates.md`: Configurar gates de qualidade
  - `step-04-validate-and-summary.md`: Validação final
- **Templates inclusos:** `github-actions-template.yaml`, `gitlab-ci-template.yaml`, `azure-pipelines-template.yaml`, `jenkins-pipeline-template.groovy`, `harness-pipeline-template.yaml`
- **Output:** Arquivo de configuração CI no path correto para a plataforma detectada (ex: `.github/workflows/test.yml`)

### 4. Framework (Test Framework Setup)

- **Path:** `workflows/testarch/framework/`
- **Trigger:** `[TF]`
- **Steps Create:** 6 arquivos
  - `step-01-preflight.md`: Stack detection (frontend/backend/fullstack)
  - `step-01b-resume.md`: Resume
  - `step-02-select-framework.md`: Playwright vs Cypress (frontend) OU pytest/JUnit/Go test/xUnit/RSpec (backend)
  - `step-03-scaffold-framework.md`: Scaffold completo do framework selecionado
  - `step-04-docs-and-scripts.md`: Documentação e scripts utilitários
  - `step-05-validate-and-summary.md`: Validação final
- **Steps Edit:** 2 | **Steps Validate:** 1
- **Output:** Framework configurado, directories criados, arquivos de configuração escritos

### 5. NFR-Assess (Non-Functional Requirements)

- **Path:** `workflows/testarch/nfr-assess/`
- **Trigger:** `[NR]`
- **Steps Create:** 10 arquivos (mais complexo em termos de steps)
  - `step-01-load-context.md`: Load context, ADR readiness checklist
  - `step-01b-resume.md`: Resume
  - `step-02-define-thresholds.md`: Define NFR thresholds
  - `step-03-gather-evidence.md`: Gather evidence (metrics, logs, configs)
  - `step-04-evaluate-and-score.md`: Orquestrador de 4 subprocessos paralelos
  - `step-04a-subprocess-security.md`: Security NFR assessment
  - `step-04b-subprocess-performance.md`: Performance NFR assessment
  - `step-04c-subprocess-reliability.md`: Reliability NFR assessment
  - `step-04d-subprocess-scalability.md`: Scalability NFR assessment
  - `step-04e-aggregate-nfr.md`: Agregação dos 4 scores
  - `step-05-generate-report.md`: Gerar NFR report
- **Template:** `nfr-report-template.md`
- **Output:** Relatório NFR com scores por categoria e recomendações

### 6. Test Design (Risk-Based Design)

- **Path:** `workflows/testarch/test-design/`
- **Trigger:** `[TD]`
- **Steps Create:** 6 arquivos
  - `step-01-detect-mode.md`: Detect scope (story, feature, system, epic)
  - `step-01b-resume.md`: Resume
  - `step-02-load-context.md`: Load context e knowledge base
  - `step-03-risk-and-testability.md`: Risk assessment + testability analysis
  - `step-04-coverage-plan.md`: Coverage strategy
  - `step-05-generate-output.md`: Gerar test design document
- **Templates:** `test-design-template.md`, `test-design-architecture-template.md`, `test-design-qa-template.md`, `test-design-handoff-template.md`
- **Output:** Test Design Document com risk scores, coverage strategy, test levels distribution

### 7. Test Review (Quality Check)

- **Path:** `workflows/testarch/test-review/`
- **Trigger:** `[RV]`
- **Steps Create:** 8 arquivos
  - `step-01-load-context.md`: Load tests existentes
  - `step-01b-resume.md`: Resume
  - `step-02-discover-tests.md`: Discover test files
  - `step-03-quality-evaluation.md`: Orquestrador de 4 subprocessos paralelos de avaliação
  - `step-03a-subprocess-determinism.md`: Avaliar determinismo dos testes
  - `step-03b-subprocess-isolation.md`: Avaliar isolamento
  - `step-03c-subprocess-maintainability.md`: Avaliar manutenibilidade
  - `step-03e-subprocess-performance.md`: Avaliar performance dos testes
  - `step-03f-aggregate-scores.md`: Agregar scores
  - `step-04-generate-report.md`: Gerar relatório de qualidade
- **Template:** `test-review-template.md`
- **Output:** Quality review report com scores por dimensão e recomendações

### 8. Trace Requirements (Traceability)

- **Path:** `workflows/testarch/trace/`
- **Trigger:** `[TR]`
- **Steps Create:** 6 arquivos
  - `step-01-load-context.md`: Load requirements + tests existentes
  - `step-01b-resume.md`: Resume
  - `step-02-discover-tests.md`: Discover e catalogar tests
  - `step-03-map-criteria.md`: Map requirements → tests (Phase 1)
  - `step-04-analyze-gaps.md`: Analyze coverage gaps
  - `step-05-gate-decision.md`: Quality gate decision (Phase 2)
- **Template:** `trace-template.md`
- **Output:** Traceability matrix + quality gate decision (pass/fail com justificativa)

### 9. Teach Me Testing (TEA Academy)

- **Path:** `workflows/testarch/teach-me-testing/`
- **Trigger:** `[TMT]`
- **Arquitetura:** Continuable sessions — usuário pode pausar e retomar entre sessões
- **Steps Create:** 12 arquivos
  - `step-01-init.md`: Inicializar academy, detectar nível
  - `step-01b-continue.md`: Resume de sessão anterior
  - `step-02-assess.md`: Assessment do nível atual do aprendiz
  - `step-03-session-menu.md`: Menu de sessões disponíveis
  - `step-04-session-01.md` a `step-04-session-07.md`: 7 sessões progressivas de aprendizado
  - `step-05-completion.md`: Conclusão do programa
- **Data files:** `curriculum.yaml`, `quiz-questions.yaml`, `role-paths.yaml`, `session-content-map.yaml`, `tea-resources-index.yaml`
- **Templates:** `certificate-template.md`, `progress-template.yaml`, `session-notes-template.md`
- **Output:** Progress file persistido entre sessões; certificado de conclusão; notas de cada sessão

---

## Análise Crítica do TEA

### O Que Torna o TEA Especial

**1. Knowledge Base com Loading Seletivo Tiered**
O TEA não é um agente com conhecimento embutido no prompt — é um agente que consulta um índice CSV (41 linhas, ~3KB) e carrega dinamicamente apenas os fragmentos relevantes. Isso permite que a base de conhecimento total (~151.000 tokens) coexista sem saturar o contexto em cada interação.

**2. Arquitetura de Subprocessos Paralelos**
Nos workflows ATDD, Automate, NFR-Assess e Test Review, o TEA usa uma arquitetura inovadora: um step-orquestrador lança 2-4 subprocessos em paralelo, cada um especializado em uma dimensão (API, E2E, Security, Performance, etc.). Os resultados são agregados por um step dedicado. Isso reduz tempo de execução em ~50% e manteia separação de responsabilidades.

**3. Stack Detection Automático**
A detecção automática de stack (frontend/backend/fullstack) é sofisticada: varre o projeto-root buscando indicadores específicos por linguagem/framework e ajusta completamente os workflows com base no resultado — frameworks diferentes, perfis de loading diferentes, estratégias de test levels diferentes.

**4. Continuabilidade com State Tracking**
Todos os workflows salvam `stepsCompleted` e `lastStep` em YAML frontmatter a cada step. Isso permite retomar qualquer workflow a partir do ponto exato de parada, mesmo após encerrar a sessão.

**5. Progressive Disclosure Real**
O princípio de "carregar apenas o step atual" é aplicado rigidamente: cada step carrega o próximo APENAS quando o step atual está completo. O LLM nunca tem visibilidade de steps futuros, o que previne "meta-optimization" indesejada.

**6. TEA Academy como Produto de Aprendizado**
O workflow Teach Me Testing (7 sessões progressivas, quiz integrado, certificado, trilhas por role) transforma o agente em uma plataforma de ensino completa — um caso de uso fundamentalmente diferente de qualquer workflow de desenvolvimento típico.

---

## Config do TEA (tea/config.yaml)

```yaml
# Versão: 6.0.3, Data: 2026-02-25
user_name: Jmdri
communication_language: Portuguese
document_output_language: Portuguese
output_folder: "{project-root}/_bmad-output"
test_artifacts: "{project-root}/_bmad-output/test-artifacts"
tea_use_playwright_utils: true
tea_use_pactjs_utils: true
tea_pact_mcp: mcp
tea_browser_automation: auto
test_stack_type: auto
ci_platform: auto
test_framework: auto
risk_threshold: p1
```

## Teams TEA

- **default-party.csv:** Define Murat como único agente do módulo TEA
  - name: tea | displayName: Murat | title: Master Test Architect | icon: 🧪
  - module: tea | path: `_bmad/tea/agents/tea.agent.yaml`
