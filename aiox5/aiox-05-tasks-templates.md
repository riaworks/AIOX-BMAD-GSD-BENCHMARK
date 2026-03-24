# AIOX V5 — Tasks, Templates e Team Configs

**Data da análise:** 2026-03-13
**Base analisada:** `z_instalacoes/aiox5/.aiox-core/development/`
**Analista:** Engenharia Reversa automatizada

---

## 1. Tasks

### 1.1 Estatísticas

- **Total de tasks:** 204 (incluindo a pasta `blocks/`)
- **Formato predominante:** Markdown (`.md`) com YAML frontmatter ou embedded YAML
- **Exceção:** `health-check.yaml` (único arquivo YAML puro)

**Distribuição por categoria:**

| Categoria | Prefixo/Padrão | Quantidade | Percentual |
|---|---|---|---|
| QA / Review | `qa-*`, `review-*` | 18 | 8,8% |
| Database | `db-*` | 13 | 6,4% |
| Squad Creator | `squad-creator-*` | 11 | 5,4% |
| Product Owner / Stories | `po-*`, `sm-*`, `brownfield-create-*`, `create-next-*` | 10 | 4,9% |
| Development | `dev-*`, `build-*` | 9 | 4,4% |
| Orchestration | `orchestrate-*`, `waves`, `session-*`, `plan-*` | 9 | 4,4% |
| Spec / Planning | `spec-*`, `analyze-*` | 8 | 3,9% |
| GitHub / DevOps | `github-devops-*`, `ci-cd-*`, `pr-*`, `release-*`, `setup-github*` | 7 | 3,4% |
| Worktree | `*-worktree`, `create-worktree`, `list-worktrees` | 6 | 2,9% |
| Design System / UX | `ux-*`, `bootstrap-shadcn`, `run-design-system-*`, `setup-design-*` | 6 | 2,9% |
| MCP | `mcp-*`, `search-mcp`, `add-mcp`, `remove-mcp`, `list-mcps` | 5 | 2,5% |
| IDS (Decision Engine) | `ids-*` | 3 | 1,5% |
| Security | `security-*`, `qa-security-checklist` | 3 | 1,5% |
| Session / Workflow | `session-*`, `run-workflow*`, `validate-workflow` | 3 | 1,5% |
| Outros / Utilitários | demais | ~93 | ~45,5% |

---

### 1.2 Categorização Completa

| Task | Categoria | Agente Primário | Complexidade |
|---|---|---|---|
| `build.md` | development | @dev | alta |
| `build-autonomous.md` | development | @dev | alta |
| `build-resume.md` | development | @dev | média |
| `build-status.md` | development | @dev | baixa |
| `build-component.md` | development | @dev | média |
| `dev-develop-story.md` | development | @dev (Dex) | muito alta |
| `dev-apply-qa-fixes.md` | development | @dev | média |
| `dev-backlog-debt.md` | development | @dev | média |
| `dev-improve-code-quality.md` | development | @dev | média |
| `dev-optimize-performance.md` | development | @dev | média |
| `dev-suggest-refactoring.md` | development | @dev | média |
| `dev-validate-next-story.md` | development | @dev | baixa |
| `qa-gate.md` | review/qa | @qa (Quinn) | média |
| `qa-review-build.md` | review/qa | @qa | alta |
| `qa-review-story.md` | review/qa | @qa | alta |
| `qa-review-proposal.md` | review/qa | @qa | média |
| `qa-fix-issues.md` | review/qa | @qa | média |
| `qa-after-creation.md` | review/qa | @qa | média |
| `qa-generate-tests.md` | review/qa | @qa | média |
| `qa-run-tests.md` | review/qa | @qa | baixa |
| `qa-nfr-assess.md` | review/qa | @qa | média |
| `qa-risk-profile.md` | review/qa | @qa | média |
| `qa-test-design.md` | review/qa | @qa | média |
| `qa-trace-requirements.md` | review/qa | @qa | média |
| `qa-browser-console-check.md` | review/qa | @qa | baixa |
| `qa-false-positive-detection.md` | review/qa | @qa | média |
| `qa-evidence-requirements.md` | review/qa | @qa | baixa |
| `qa-library-validation.md` | review/qa | @qa | média |
| `qa-migration-validation.md` | review/qa | @qa | média |
| `qa-security-checklist.md` | review/qa | @qa | média |
| `qa-backlog-add-followup.md` | review/qa | @qa | baixa |
| `qa-create-fix-request.md` | review/qa | @qa | baixa |
| `review-contributor-pr.md` | review/qa | @qa | média |
| `db-analyze-hotpaths.md` | database | @data-engineer | média |
| `db-apply-migration.md` | database | @data-engineer | média |
| `db-bootstrap.md` | database | @data-engineer | alta |
| `db-domain-modeling.md` | database | @data-engineer | alta |
| `db-dry-run.md` | database | @data-engineer | baixa |
| `db-env-check.md` | database | @data-engineer | baixa |
| `db-explain.md` | database | @data-engineer | média |
| `db-impersonate.md` | database | @data-engineer | baixa |
| `db-load-csv.md` | database | @data-engineer | média |
| `db-policy-apply.md` | database | @data-engineer | média |
| `db-rls-audit.md` | database | @data-engineer | média |
| `db-rollback.md` | database | @data-engineer | alta |
| `db-run-sql.md` | database | @data-engineer | baixa |
| `db-schema-audit.md` | database | @data-engineer | média |
| `db-seed.md` | database | @data-engineer | baixa |
| `db-smoke-test.md` | database | @data-engineer | baixa |
| `db-snapshot.md` | database | @data-engineer | média |
| `db-squad-integration.md` | database | @data-engineer | alta |
| `db-supabase-setup.md` | database | @data-engineer | alta |
| `db-verify-order.md` | database | @data-engineer | baixa |
| `github-devops-github-pr-automation.md` | deployment | @devops | alta |
| `github-devops-pre-push-quality-gate.md` | deployment | @devops | alta |
| `github-devops-repository-cleanup.md` | deployment | @devops | média |
| `github-devops-version-management.md` | deployment | @devops | média |
| `github-issue-triage.md` | deployment | @devops | baixa |
| `ci-cd-configuration.md` | deployment | @devops | alta |
| `pr-automation.md` | deployment | @devops | alta |
| `release-management.md` | deployment | @devops | alta |
| `setup-github.md` | deployment | @devops | média |
| `publish-npm.md` | deployment | @devops | média |
| `mcp-workflow.md` | mcp | @devops | média |
| `search-mcp.md` | mcp | @devops | baixa |
| `add-mcp.md` | mcp | @devops | média |
| `remove-mcp.md` | mcp | @devops | baixa |
| `list-mcps.md` | mcp | @devops | baixa |
| `setup-mcp-docker.md` | mcp | @devops | alta |
| `squad-creator-analyze.md` | squad | @aiox-master | alta |
| `squad-creator-create.md` | squad | @aiox-master | alta |
| `squad-creator-design.md` | squad | @aiox-master | alta |
| `squad-creator-download.md` | squad | @aiox-master | média |
| `squad-creator-extend.md` | squad | @aiox-master | alta |
| `squad-creator-list.md` | squad | @aiox-master | baixa |
| `squad-creator-migrate.md` | squad | @aiox-master | alta |
| `squad-creator-publish.md` | squad | @aiox-master | alta |
| `squad-creator-sync-ide-command.md` | squad | @aiox-master | média |
| `squad-creator-sync-synkra.md` | squad | @aiox-master | alta |
| `squad-creator-validate.md` | squad | @aiox-master | média |
| `orchestrate.md` | orchestration | @aiox-master | alta |
| `orchestrate-resume.md` | orchestration | @aiox-master | média |
| `orchestrate-status.md` | orchestration | @aiox-master | baixa |
| `orchestrate-stop.md` | orchestration | @aiox-master | baixa |
| `waves.md` | orchestration | @dev | média |
| `next.md` | orchestration | @dev | média |
| `session-resume.md` | orchestration | @pm (Bob) | média |
| `plan-create-context.md` | orchestration | @architect | alta |
| `plan-create-implementation.md` | orchestration | @architect | alta |
| `plan-execute-subtask.md` | orchestration | @architect | média |
| `po-backlog-add.md` | agents/stories | @po | baixa |
| `po-close-story.md` | agents/stories | @po | baixa |
| `po-manage-story-backlog.md` | agents/stories | @po | média |
| `po-pull-story.md` | agents/stories | @po | baixa |
| `po-pull-story-from-clickup.md` | agents/stories | @po | média |
| `po-stories-index.md` | agents/stories | @po | baixa |
| `po-sync-story.md` | agents/stories | @po | média |
| `po-sync-story-to-clickup.md` | agents/stories | @po | média |
| `sm-create-next-story.md` | agents/stories | @sm | alta |
| `brownfield-create-epic.md` | agents/stories | @pm | alta |
| `brownfield-create-story.md` | agents/stories | @pm | alta |
| `create-next-story.md` | agents/stories | @sm | alta |
| `analyst-facilitate-brainstorming.md` | agents/stories | @analyst | alta |
| `spec-assess-complexity.md` | planning | @architect | média |
| `spec-critique.md` | planning | @qa | média |
| `spec-gather-requirements.md` | planning | @pm | alta |
| `spec-research-dependencies.md` | planning | @analyst | alta |
| `spec-write-spec.md` | planning | @pm | alta |
| `analyze-brownfield.md` | planning | @analyst | alta |
| `analyze-cross-artifact.md` | planning | @architect | alta |
| `analyze-framework.md` | planning | @architect | alta |
| `ids-governor.md` | IDS | @aiox-master | alta |
| `ids-health.md` | IDS | @aiox-master | baixa |
| `ids-query.md` | IDS | @aiox-master | baixa |
| `health-check.yaml` | devops/diagnóstico | @devops | média |
| `improve-self.md` | meta/framework | @aiox-master | muito alta |
| `security-audit.md` | security | @qa/@devops | alta |
| `security-scan.md` | security | @devops | alta |
| `create-agent.md` | framework | @aiox-master | alta |
| `create-task.md` | framework | @aiox-master | média |
| `create-workflow.md` | framework | @aiox-master | alta |
| `modify-agent.md` | framework | @aiox-master | alta |
| `modify-task.md` | framework | @aiox-master | média |
| `modify-workflow.md` | framework | @aiox-master | alta |
| `update-aiox.md` | framework | @devops | alta |

---

### 1.3 Análise de Tasks Representativos

---

#### `build.md`

**Comando:** `*build {story-id}`
**Agente:** @dev
**Complexidade:** Alta

**Propósito:** Ponto de entrada principal para desenvolvimento autônomo. Orquestra todo o pipeline de build de uma story, do início ao fim.

**Pipeline de 6 fases:**
```
WORKTREE → PLAN → EXECUTE → QA → MERGE → CLEANUP
```

1. **WORKTREE** — Cria worktree isolada em `.aiox/worktrees/{story-id}`
2. **PLAN** — Carrega ou gera `plan/implementation.yaml` a partir dos ACs da story
3. **EXECUTE** — Executa cada subtask via Claude CLI com retry loop
4. **QA** — Lint, tests, typecheck
5. **MERGE** — Merge do branch da worktree para main
6. **CLEANUP** — Remove worktree, gera relatório

**Flags disponíveis:** `--dry-run`, `--no-merge`, `--keep-worktree`, `--no-worktree`, `--no-qa`, `--verbose`, `--timeout`

**Output:** `plan/build-report-{story-id}.md` com status de cada fase e duração.

**Integrações:**
- `BuildOrchestrator` em `core/execution/build-orchestrator.js`
- `AutonomousBuildLoop` em `core/execution/autonomous-build-loop.js`
- `WorktreeManager` em `infrastructure/scripts/worktree-manager.js`
- `GotchasMemory` em `core/memory/gotchas-memory.js`

**Comandos relacionados:** `*build-autonomous`, `*build-resume`, `*build-status`

---

#### `dev-develop-story.md`

**Comando:** `*develop {story-id} [mode]`
**Agente:** @dev (Dex)
**Complexidade:** Muito alta

**Propósito:** Executar o desenvolvimento de uma story com suporte a 3 modos de automação.

**Modos de execução:**

| Modo | Prompts do usuário | Caso de uso |
|---|---|---|
| `yolo` | 0–1 | Tarefas simples, determinísticas |
| `interactive` (padrão) | 5–10 | Aprendizado, decisões complexas |
| `preflight` | Todos upfront, zero depois | Requisitos ambíguos, trabalho crítico |

**Sections principais do arquivo:**
- Constitutional Gates (Article III — Story-Driven, Article I — CLI First)
- Pre-Conditions / Post-Conditions / Acceptance Criteria (em YAML)
- Workflow detalhado para cada modo
- CodeRabbit Self-Healing Loop (max 2 iterações, apenas CRITICAL)
- Decision Log Format (ADR compliant, salvo em `.ai/decision-log-{story-id}.md`)
- Story File Updates — lista exata do que pode ser modificado
- Blocking Conditions — quando HALT e perguntar ao usuário
- Handoff: `@qa *review {story-id}`

**Característica distintiva:** O modo YOLO registra TODAS as decisões arquiteturais via API de decision-log (`initializeDecisionLogging`, `recordDecision`, `completeDecisionLogging`). O ADR gerado inclui contexto, alternativas, rollback via git hash.

**Tabela de severidades do CodeRabbit self-healing:**

| Severidade | Comportamento |
|---|---|
| CRITICAL | Auto-fix, max 2 tentativas; HALT se persistir |
| HIGH | Documenta na story Dev Notes |
| MEDIUM | Ignora (para @qa tratar) |
| LOW | Ignora |

---

#### `orchestrate.md`

**Comando:** `*orchestrate {story-id} [options]`
**Agente:** @aiox-master
**Complexidade:** Alta

**Propósito:** Iniciar o pipeline ADE (Autonomous Development Engine) completo para uma story.

**Comportamento:**
1. Valida story ID
2. Inicializa MasterOrchestrator
3. Detecta tech stack (pre-flight)
4. Executa epics em sequência: 3 → 4 → 6 → 7
5. Avalia quality gates entre epics
6. Recuperação automática de erros
7. Salva estado para capacidade de resume
8. Atualiza status no dashboard

**Outputs:**
- Progress em tempo real no terminal
- Dashboard: `.aiox/dashboard/status.json`
- Estado: `.aiox/master-orchestrator/{story-id}.json`
- Logs: `.aiox/logs/{story-id}.log`

**Exit codes:** 0 (sucesso), 1 (falha), 2 (bloqueado por gate), 3 (argumentos inválidos)

**Flags:** `--epic N`, `--dry-run`, `--strict`

---

#### `qa-gate.md`

**Comando:** `*gate {story-id}`
**Agente:** @qa (Quinn)
**Complexidade:** Média

**Propósito:** Criar ou atualizar um arquivo de quality gate decision para uma story.

**Estrutura do gate file (YAML):**
```yaml
schema: 1
story: '{epic}.{story}'
gate: PASS|CONCERNS|FAIL|WAIVED
status_reason: '1-2 sentences'
reviewer: 'Quinn'
updated: '{ISO-8601}'
top_issues: []
waiver: { active: false }
```

**Critérios de decisão:**

| Veredicto | Critério |
|---|---|
| PASS | Todos ACs atendidos, sem issues high, coverage OK |
| CONCERNS | Issues não-bloqueantes presentes |
| FAIL | ACs não atendidos ou issues high presentes |
| WAIVED | Issues explicitamente aceitos com aprovação |

**Sistema de prefixos para IDs de issues:** SEC-, PERF-, REL-, TEST-, MNT-, ARCH-, DOC-, REQ-

**Code Intelligence opcional:** Se disponível, adiciona Blast Radius e Test Coverage ao gate report. Nunca bloqueia por ausência do sistema.

**Handoff:**
- PASS → @devops `*push`
- FAIL/CONCERNS → @dev `*apply-qa-fixes`
- WAIVED → @po `*close-story`

---

#### `qa-review-build.md`

**Comando:** `*review-build {story-id} [flags]`
**Agente:** @qa (Quinn)
**Complexidade:** Alta

**Propósito:** Review estruturado em 10 fases de um build completo.

**10 fases:**

| Fase | Nome | Bloqueante |
|---|---|---|
| 0 | Load Context | Sim |
| 1 | Verify Subtasks Completed | Sim |
| 2 | Initialize Environment | Sim |
| 3 | Automated Testing (unit, integration, e2e) | Sim |
| 4 | Browser Verification (Playwright, acessibilidade) | Não |
| 5 | Database Validation (migrations, schema) | Não |
| 6 | Code Review (segurança, lint, padrões) | Sim |
| 7 | Regression Testing | Sim |
| 8 | Generate Report | Sim |
| 9 | Update Implementation Plan | Não |
| 10 | Signal Completion (APPROVE/REJECT) | Sim |

**Subphases absorvidas (origem: Auto-Claude):**
- 1.2 — Evidence Requirements Check
- 4.2 — Browser Console Check
- 5.3 — False Positive Detection (protocolo de 4 passos)
- 6.0 — Library Validation via Context7
- 6.1 — Security Checklist (8 padrões: eval, innerHTML, XSS, SQL injection, etc.)
- 6.2 — Migration Validation (Supabase, Prisma, Drizzle, Django, Rails)
- 6.3 — Code Quality & Patterns (CodeRabbit)

**Output:** `docs/stories/{storyId}/qa/qa_report.md` + atualização de `status.json`

**Lógica de sinal:**
- APPROVE: zero CRITICAL, zero HIGH não resolvidos, build OK, unit tests passando, subtasks completos
- REJECT: qualquer CRITICAL, HIGH não resolvido, build falho, unit tests falhando ou subtasks incompletos

**Flags:** `--quick`, `--skip-browser`, `--skip-db`

---

#### `next.md`

**Comando:** `*next [--story path] [--all] [--help]`
**Agente:** @dev
**Complexidade:** Média

**Propósito:** Sugerir próximos comandos baseado no contexto atual do workflow (Workflow Intelligence System — WIS).

**Funcionamento:**
1. Runtime-first: lê `workflow-state-manager` para recomendação determinística baseada em story_status, qa_status, ci_status e uncommitted_changes
2. Fallback/enriquecimento: WIS suggestion engine com análise de histórico de comandos, agente atual, git branch e story ativa
3. Exibe top 3 sugestões com confidence scores (ou todas com `--all`)

**Output exemplo:**
```
Workflow: story_development
State: in_development (confidence: 92%)

1. *review-qa ... - Run QA review
2. *run-tests - Execute test suite
3. *pre-push-quality-gate - Final checks
```

**Performance:** Target < 100ms, zero chamadas de API (processamento local)

---

#### `waves.md`

**Comando:** `*waves [workflow-name] [--visual] [--json]`
**Agente:** @dev
**Complexidade:** Média

**Propósito:** Analisar dependências de tasks em um workflow para identificar "ondas" (waves) que podem executar em paralelo, mostrando oportunidades de otimização e o critical path.

**Output padrão:**
```
Wave 1 (parallel): read-story, setup-branch
Wave 2: implement
Wave 3 (parallel): write-tests, update-docs
Wave 4: run-tests

Total Sequential: 57min | Total Parallel: 42min | Optimization: 26% faster
Critical Path: read-story → implement → write-tests → run-tests
```

**Detecção de dependências circulares:** Emite erro com ciclo identificado e sugestão de remoção.

**Integração com `*next`:** Adiciona contexto de "Wave atual" ao output do *next.

**Performance:** < 10ms para 5 tasks, < 50ms para 50 tasks.

---

#### `improve-self.md`

**Comando:** `*improve-self`
**Agente:** @aiox-master (Orion)
**Complexidade:** Muito alta

**Propósito:** Permitir que o meta-agente melhore suas próprias capacidades com salvaguardas obrigatórias.

**Pipeline de 9 etapas:**
1. Request Validation (checar safety rules, detectar recursão)
2. Capability Analysis
3. Improvement Planning
4. Safety Validation (breaking changes, interfaces, segurança, rollback)
5. Backup Creation (full backup + checkpoint git)
6. Sandbox Testing
7. User Approval (OBRIGATÓRIO — apresenta plano, resultados, riscos)
8. Change Application
9. Post-Implementation (docs, métricas, follow-up)

**Salvaguardas mandatórias:**
- Não pode modificar arquivos de bootstrap, validadores de segurança, mecanismos de rollback ou safety checks
- Proteção recursiva: máximo 1 nível de profundidade
- Todas as interfaces públicas devem permanecer compatíveis
- Todas as alterações devem ter testes, cobertura não pode diminuir
- User approval obrigatório

**Safe mode bypass:** `AIOX_SAFE_MODE=true` desabilita completamente

---

#### `health-check.yaml`

**Comando:** `*health-check [--fix] [--verbose]` | alias `*hc`
**Agente:** @devops
**Formato:** YAML puro (único task neste formato)
**Versão:** 3.0.0

**Propósito:** Diagnóstico unificado do projeto AIOX. Delega TODA lógica de checagem para `aiox doctor --json` (15 checks) e adiciona interpretação de governança via Constituição.

**Mapeamento Constituição → Checks:**

| Artigo | Checks cobertos |
|---|---|
| Article I (CLI First) | core-config, graph-dashboard |
| Article II (Agent Authority) | settings-json, rules-files, agent-memory, claude-md, ide-sync, skills-count, commands-count |
| Article III (Story-Driven Dev) | entity-registry, code-intel |
| Article V (Quality First) | git-hooks, node-version, npm-packages, hooks-claude-count |

**Distinção importante:**
- `aiox doctor` = CLI standalone, output técnico
- `*health-check` = Task agente, contextual, governance-aware
- `core/health-check/` = Sistema legado HCS-2, não usado por esta task

---

#### `session-resume.md`

**Responsável:** Bob (@pm)
**Complexidade:** Média

**Propósito:** Tratar o resume de sessão quando Bob detecta `.session-state.yaml` existente.

**Fluxo de execução:**
1. `loadSessionState(projectRoot)` — carrega estado
2. `manager.detectCrash()` — detecta crash (última atualização > X minutos)
3. Apresenta resumo: epic, progresso (X de Y stories), última story, fase quando pausou
4. Elicita escolha do usuário: Continue / Revisar / Recomeçar story / Novo épico
5. Executa ação selecionada

**Integrado com:** `pm.md` durante o greeting, quando session state é detectado

---

### 1.4 Comparação com BMAD

| Conceito BMAD | Equivalente AIOX V5 | Diferenças |
|---|---|---|
| Workflow `*create-story` | `sm-create-next-story.md`, `create-next-story.md` | AIOX tem criação brownfield específica |
| Workflow `*doc-sharding` | `shard-doc.md` | Similar, AIOX mais automatizado |
| Workflow `*create-next-story` | `po-*` tasks | AIOX separa PO e SM claramente |
| QA Review | `qa-gate.md`, `qa-review-build.md` | AIOX tem 10 fases vs BMAD mais simples |
| Nenhum equivalente | `waves.md`, `next.md` (WIS) | AIOX tem sistema de navegação de workflow |
| Nenhum equivalente | `improve-self.md` | AIOX tem auto-melhoria com safeguards |
| Nenhum equivalente | `health-check.yaml` | AIOX tem diagnóstico integrado à Constituição |
| Nenhum equivalente | `session-resume.md` | AIOX tem persistência de sessão |
| Nenhum equivalente | `orchestrate.md` | AIOX tem orquestrador ADE de múltiplos epics |
| Nenhum equivalente | `db-*` (13 tasks) | AIOX tem suite completa de tarefas de DB |

---

## 2. Templates

### 2.1 Estrutura Geral de Templates

O diretório `templates/` contém:

| Item | Tipo | Propósito |
|---|---|---|
| `agent-handoff-tmpl.yaml` | YAML | Template para handoff entre agentes (protocolo de compactação de contexto) |
| `aiox-doc-template.md` | Markdown | Template padrão para documentos AIOX |
| `code-intel-integration-pattern.md` | Markdown | Padrão de integração com code intelligence |
| `ptc-entity-validation.md` | Markdown | Template PTC para validação de entidades |
| `ptc-qa-gate.md` | Markdown | Template PTC para quality gate |
| `ptc-research-aggregation.md` | Markdown | Template PTC para agregação de pesquisa |
| `research-prompt-tmpl.md` | Markdown | Template para prompts de pesquisa |
| `subagent-step-prompt.md` | Markdown | Template para prompts de subagentes |
| `service-template/` | Diretório | Templates Handlebars para criar services |
| `squad-template/` | Diretório | Template completo de squad |
| `squad/` | Diretório | Templates de componentes de squad |

---

### 2.2 service-template (Handlebars)

**Localização:** `.aiox-core/development/templates/service-template/`

**Arquivos:**

| Arquivo | Propósito |
|---|---|
| `package.json.hbs` | Package.json com variáveis Handlebars (`{{serviceName}}`, `{{description}}`, etc.) |
| `index.ts.hbs` | Entry point do service com TypeScript |
| `client.ts.hbs` | HTTP client (condicional: `{{#if isApiIntegration}}`) |
| `types.ts.hbs` | Definições de tipos TypeScript |
| `errors.ts.hbs` | Hierarquia de erros do service |
| `README.md.hbs` | Documentação do service |
| `__tests__/index.test.ts.hbs` | Suite de testes |
| `jest.config.js` | Configuração do Jest (estático) |
| `tsconfig.json` | Configuração TypeScript (estático) |

**Variáveis do template:**
- `{{serviceName}}` — Nome do service (usado com `{{kebabCase ...}}` para normalização)
- `{{description}}` — Descrição
- `{{storyId}}` — Story que gerou o service
- `{{generatedAt}}` — Timestamp de geração
- `{{isApiIntegration}}` — Flag booleana que ativa client.ts e keywords adicionais

**Característica:** O `package.json.hbs` gera um pacote NPM completo com exports dual (ESM + CJS), scripts de build/test/lint, TypeScript 5.3+, Jest 29+, Node >=18.

**Metadado AIOX:** Inclui seção `"aiox"` no package.json com storyId, tipo e timestamp de geração.

---

### 2.3 squad-template

**Localização:** `.aiox-core/development/templates/squad-template/`

**Estrutura:**

```
squad-template/
├── LICENSE
├── README.md
├── package.json
├── squad.yaml           # Manifesto do squad
├── agents/
│   └── example-agent.yaml
├── tasks/
│   └── example-task.yaml
├── templates/
│   └── example-template.md
├── tests/
│   └── example-agent.test.js
└── workflows/
    └── example-workflow.yaml
```

**Propósito:** Template completo para criar squads publicáveis no marketplace Synkra. Um squad é uma coleção de agentes, tasks, workflows e templates empacotados como uma unidade instalável.

---

### 2.4 Templates de Componentes de Squad

**Localização:** `.aiox-core/development/templates/squad/`

| Template | Propósito | Variáveis principais |
|---|---|---|
| `agent-template.md` | Define persona, comandos, dependências de um agente | `{{COMPONENTNAME}}`, `{{SQUADNAME}}`, `{{DESCRIPTION}}`, `{{ICON}}`, `{{USECASE}}` |
| `task-template.md` | Define task com frontmatter YAML (entrada, saída, checklist), steps de execução, error handling | `{{COMPONENTNAME}}`, `{{AGENTID}}`, `{{STORYID}}`, `{{CODE_INTEL_AVAILABLE}}` |
| `checklist-template.md` | Template para checklists de validação | — |
| `data-template.yaml` | Template para arquivos de dados | — |
| `script-template.js` | Template para scripts JavaScript | — |
| `tool-template.js` | Template para tools externas | — |
| `workflow-template.yaml` | Template para workflows multi-step | — |
| `template-template.md` | Template para templates (meta-template) | — |

**Detalhe `task-template.md`:** Contém seção condicional `{{#IF CODE_INTEL_AVAILABLE}}` que injeta uma checagem de artefatos duplicados via `checkDuplicateArtefact()` — integração opcional com code intelligence.

**Detalhe `agent-template.md`:** Inclui seção `{{#IF CODE_INTEL_AVAILABLE}}` que popula automaticamente `PROJECT_STRUCTURE`, `CONVENTIONS` e `RELATED_ENTITIES` se o provider estiver disponível.

---

## 3. Team Configurations

### 3.1 team-all.yaml

```yaml
bundle:
  name: Team All
  icon: (ícone)
  description: Includes every core system agent.
agents:
  - aiox-orchestrator
  - aiox-developer
  - '*'           # Wildcard: carrega TODOS os agentes disponíveis
workflows:
  - brownfield-fullstack.yaml
  - brownfield-service.yaml
  - brownfield-ui.yaml
  - greenfield-fullstack.yaml
  - greenfield-service.yaml
  - greenfield-ui.yaml
```

**Análise:** O wildcard `'*'` indica que este team carrega todos os agentes do sistema. Inclui os 6 workflows principais (3 brownfield + 3 greenfield). Indicado para instalações completas do AIOX onde todos os agentes serão usados.

---

### 3.2 team-fullstack.yaml

```yaml
bundle:
  name: Team Fullstack
  description: Team capable of full stack, front end only, or service development.
agents:
  - aiox-orchestrator
  - analyst
  - pm
  - ux-expert
  - architect
  - po
workflows: (todos os 6 brownfield/greenfield)
```

**Análise:** Time focado em desenvolvimento fullstack completo. Inclui UX Expert (diferentemente do team-no-ui). Não inclui `dev`, `qa`, `sm` e `devops` explicitamente — sugere que esses agentes são carregados por outros meios, ou que este team é focado na fase de planejamento/arquitetura.

---

### 3.3 team-ide-minimal.yaml

```yaml
bundle:
  name: Team IDE Minimal
  description: Only the bare minimum for the IDE PO SM dev qa cycle.
agents:
  - po
  - sm
  - dev
  - qa
workflows: null
```

**Análise:** Team mínimo para uso no IDE (Claude Code). Cobre apenas o ciclo PO → SM → Dev → QA, sem workflows pré-configurados. Ideal para projetos que já têm documentação e precisam apenas do ciclo de implementação.

---

### 3.4 team-no-ui.yaml

```yaml
bundle:
  name: Team No UI
  description: Team with no UX or UI Planning.
agents:
  - aiox-orchestrator
  - analyst
  - pm
  - architect
  - po
workflows:
  - greenfield-service.yaml
  - brownfield-service.yaml
```

**Análise:** Team para desenvolvimento de services/backends, sem UX Expert. Workflows limitados a service (sem UI). Diferença do team-fullstack: sem `ux-expert` e apenas workflows de service.

---

### 3.5 team-qa-focused.yaml

**O mais detalhado dos configs de team — inclui purpose, quality_gates, coderabbit_integration e usage_example.**

```yaml
bundle:
  name: Team QA-Focused
  description: Quality-focused team using CodeRabbit integration.
agents:
  - dev
  - qa
  - github-devops
workflows:
  - code-quality-gate.yaml
  - pr-validation.yaml
  - deployment-safety-check.yaml
tasks:
  - run-tests.md
  - github-pr-automation.md
```

**4 fases de quality gates:**

| Fase | Trigger | Agente | Threshold |
|---|---|---|---|
| pre_commit | Developer marca story completa | @dev | 0 CRITICAL |
| pre_pr | Antes de criar PR | @github-devops | 0 CRITICAL, lint PASS, tests PASS |
| pre_merge | PR aberto/atualizado | @github-devops | Quality gate PASS via CI |
| pre_deployment | Antes de deploy produção | @github-devops | 0 CRITICAL, ≤3 HIGH, env 100%, tests PASS |

**CodeRabbit thresholds:**
- CRITICAL: 0 (bloqueia em todos os gates)
- HIGH: max 10 em dev, max 3 em produção
- MEDIUM: tracked (não bloqueia)
- LOW: opcional

---

### 3.6 Análise: Seleção de Teams

**Como o usuário seleciona um team?**

Com base na análise dos arquivos, a seleção acontece durante a inicialização do projeto via `aiox init`. O processo é:

1. Durante `aiox init`, o sistema lê os arquivos `agent-teams/*.yaml`
2. Apresenta as opções ao usuário (os 5 bundles disponíveis)
3. O usuário seleciona o team
4. Os agentes listados são instalados/configurados no projeto

**É dinâmico?** Parcialmente. O wildcard `'*'` em `team-all.yaml` é dinâmico — carrega todos os agentes disponíveis. Os outros teams têm listas estáticas. O campo `workflows: null` em `team-ide-minimal.yaml` indica que a seleção de workflows é opcional.

**Observação:** `team-qa-focused.yaml` referencia workflows (`code-quality-gate.yaml`, `pr-validation.yaml`, `deployment-safety-check.yaml`) que não estão presentes no diretório `workflows/`, sugerindo que este team foi planejado para uma versão futura ou usa workflows externos ao diretório padrão.

---

## 4. Workflows

### 4.1 Lista completa de workflows

| Workflow | Tipo | Propósito |
|---|---|---|
| `auto-worktree.yaml` | utilidade | Criação automática de worktrees |
| `brownfield-discovery.yaml` | brownfield | Descoberta e avaliação de código legado (10 fases) |
| `brownfield-fullstack.yaml` | brownfield | Melhoria de apps fullstack existentes |
| `brownfield-service.yaml` | brownfield | Melhoria de services existentes |
| `brownfield-ui.yaml` | brownfield | Melhoria de interfaces existentes |
| `design-system-build-quality.yaml` | design | Pipeline de build e qualidade para design systems |
| `development-cycle.yaml` | development | Ciclo completo PO → Dev → QA → DevOps → Push |
| `epic-orchestration.yaml` | orchestration | Orquestração de epics completos |
| `greenfield-fullstack.yaml` | greenfield | Desenvolvimento fullstack do zero |
| `greenfield-service.yaml` | greenfield | Desenvolvimento de service do zero |
| `greenfield-ui.yaml` | greenfield | Desenvolvimento de UI do zero |
| `qa-loop.yaml` | qa | Loop iterativo review → fix → re-review |
| `spec-pipeline.yaml` | planning | Pipeline de especificação (requirements → spec) |
| `story-development-cycle.yaml` | development | Ciclo de desenvolvimento por story |

---

### 4.2 development-cycle.yaml

**ID:** `development-cycle`
**Versão:** 1.0.0
**Orquestrador:** @po
**Story de origem:** 11.3 (Projeto Bob)

**Característica central:** Executor dinâmico — o agente que executa o desenvolvimento é atribuído dinamicamente a partir da story (`${story.executor}`), não fixo em @dev.

**6 fases:**

| Fase | ID | Agente | Task | Spawn Terminal |
|---|---|---|---|---|
| 1 | validation | @po | validate-story-draft | Não |
| 2 | development | `${story.executor}` (dinâmico) | develop | Sim |
| 3 | self_healing | @dev | self-heal (condicional) | Não |
| 4 | quality_gate | `${story.quality_gate}` (dinâmico, ≠ executor) | quality-review | Sim |
| 5 | push | @devops | push-and-pr | Sim |
| 6 | checkpoint | @po | story-checkpoint (elicit: true) | Não |

**Validações de separação de responsabilidades:**
- `story.executor != null`
- `story.quality_gate != null`
- `story.executor != story.quality_gate` (executor e quality gate DEVEM ser agentes diferentes)

**Checkpoint (Fase 6 — human decision):**
- GO → Next story (loop back para Fase 1)
- PAUSE → Salva estado, para
- REVIEW → Mostra resumo, re-apresenta checkpoint
- ABORT → Para o epic

**State management:** YAML persistido em `.aiox/workflow-state/`, recovery automático com checkpoint a cada 5 minutos.

**Self-healing config:** max 3 iterações, severity CRITICAL + HIGH, auto-fix ativado.

---

### 4.3 brownfield-fullstack.yaml

**ID:** `brownfield-fullstack`
**Versão:** 1.0
**Tipo:** brownfield

**Propósito:** Orquestrar melhorias de features em aplicações fullstack existentes, com análise de sistema existente e integração segura.

**4 fases principais:**

**Fase 1 — Enhancement Classification & Routing (com elicit)**

O agente @analyst classifica o escopo e roteia:
- Single story (< 4h) → `brownfield-create-story` (exit workflow)
- Small feature (1–3 stories) → `brownfield-create-epic` (exit workflow)
- Major enhancement → continua para Fase 2

**Fase 2 — Planning & Documentation**

1. @analyst verifica se documentação existente é adequada
2. Se inadequada: @architect executa `document-project` → gera `brownfield-architecture.md`
3. @pm cria PRD usando `brownfield-prd-tmpl` → `prd.md`
4. Decisão: arquitetura necessária?
5. Se sim: @architect cria `architecture.md`
6. @po valida todos os artefatos via `po-master-checklist`
7. @po delega correções se encontrar issues

**Fase 3 — Document Sharding**

@po fragmenta documentos para uso no IDE:
- `docs/prd/` e `docs/architecture/` com conteúdo fragmentado

**Fase 4 — Development Cycle**

Ciclo repetido para cada story:
- @sm cria story (`create-next-story` ou `create-brownfield-story`)
- @pm/analyst (opcional) revisa draft
- @dev implementa
- @qa (opcional) revisa
- @dev resolve feedback se necessário
- @po faz retrospectiva no final do epic (opcional)

**Inclui diagrama Mermaid** completo do fluxo de decisões.

---

### 4.4 qa-loop.yaml

**ID:** `qa-loop`
**Versão:** 1.0
**Tipo:** loop
**Max iterações:** 5 (configurável via `autoClaude.qaLoop.maxIterations`)

**Propósito:** Loop automatizado de review → fix → re-review para uma story, com escalação para humano quando esgotado.

**Comandos de controle:**
- `*qa-loop {storyId}` — Inicia loop
- `*qa-loop-review` — Começa na fase de review
- `*qa-loop-fix` — Começa na fase de fix
- `*stop-qa-loop` — Para e salva estado
- `*resume-qa-loop` — Retoma de onde parou
- `*escalate-qa-loop` — Força escalação

**5 steps do loop:**

| Step | Agente | Task |
|---|---|---|
| 1. review | @qa | `qa-review-story.md` |
| 2. check_verdict | system | Lógica condicional |
| 3. create_fix_request | @qa | `qa-create-fix-request.md` |
| 4. fix_issues | @dev | `dev-apply-qa-fixes.md` |
| 5. increment_iteration | system | Verifica max_iterations |

**Lógica de veredictos:**
- APPROVE → Completa, marca Done
- REJECT → Gera fix request → @dev aplica fixes → incrementa iteração → volta para step 1
- BLOCKED → Escalação imediata

**Escalação:** Acionada por `max_iterations_reached`, `verdict_blocked`, `fix_failure` ou `manual_escalate`. Inclui pacote de contexto completo (loop-status.json, todos gate files, todos fix requests) para o humano.

**Integração com dashboard:** Atualiza `.aiox/dashboard/status.json` a cada iteração com storyId, status, currentIteration, lastVerdict.

**Timeouts:** 30min por review, 60min por fix.

---

## 5. Conclusão

### 5.1 Equivalência com BMAD

| Conceito BMAD | Equivalente AIOX V5 | Nível de equivalência |
|---|---|---|
| `orchestrator.md` | `aiox-master.md` + `orchestrate.md` | Alto |
| Story creation workflow | `sm-create-next-story.md` + `create-next-story.md` | Alto |
| PRD creation | `spec-write-spec.md` + workflows brownfield/greenfield | Médio |
| Doc sharding | `shard-doc.md` | Alto |
| Developer agent | `dev.md` + `dev-develop-story.md` | Alto |
| QA review | `qa.md` + `qa-gate.md` | Médio (AIOX mais sofisticado) |
| Workflow execution | Sistema de workflows YAML | Alto |
| Checklist system | Tasks com pre/post conditions | Médio |

**O que BMAD tem que AIOX não tem explicitamente:**
- Templates de PRD standalone mais simples
- Fluxo de elicitação mais conversacional no orchestrator principal

---

### 5.2 Inovações vs BMAD

**1. Workflow Intelligence System (WIS)**
`*next` e `*waves` — AIOX introduz um sistema de navegação inteligente de workflows ausente no BMAD. O `*next` usa análise determinística de estado + IA para sugerir próximos comandos. O `*waves` otimiza paralelismo de tasks.

**2. Modos de Desenvolvimento Adaptáveis**
AIOX oferece 3 modos (YOLO, Interactive, Pre-Flight) em `dev-develop-story.md`. BMAD não tem equivalente — todos os modos são conversacionais.

**3. CodeRabbit Self-Healing Loop**
AIOX integra revisão de código automatizada com auto-fix em 2 passos para issues CRITICAL. Essa integração com ferramentas externas de code review não existe no BMAD.

**4. QA em 10 Fases com Subphases Absorvidas**
`qa-review-build.md` é substancialmente mais sofisticado que qualquer task de QA no BMAD, com detecção de false positives, validação de bibliotecas via Context7, security checklist de 8 pontos e análise de migration por framework.

**5. Session State Persistence**
`session-resume.md` — AIOX persiste estado de sessão entre conversas. BMAD não tem mecanismo equivalente.

**6. Executor Dinâmico no Workflow**
`development-cycle.yaml` usa `${story.executor}` e `${story.quality_gate}` como agentes dinâmicos, com separação obrigatória entre executor e quality gate. BMAD usa agentes fixos.

**7. Auto-Melhoria do Framework**
`improve-self.md` — Capacidade única de o meta-agente propor e executar melhorias em si mesmo, com sandbox testing e user approval obrigatório.

**8. Sistema de Diagnóstico Integrado à Constituição**
`health-check.yaml` mapeia cada check de diagnóstico a um Artigo da Constituição, criando rastreabilidade governança ↔ saúde técnica.

**9. Suite Completa de Database Tasks**
13 tasks `db-*` cobrindo desde bootstrap a impersonation, hotpath analysis, RLS audit e Supabase setup. BMAD não tem equivalência.

**10. Squad Ecosystem**
11 tasks `squad-creator-*` + templates completos para criar squads publicáveis no marketplace Synkra. BMAD não tem conceito equivalente de empacotamento e distribuição de agentes.

---

*Análise gerada por engenharia reversa do AIOX V5*
*Base: `z_instalacoes/aiox5/.aiox-core/development/`*
*Arquivos analisados: 204 tasks + 5 team configs + 14 workflows + templates*
