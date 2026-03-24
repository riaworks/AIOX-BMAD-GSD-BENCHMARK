# AIOX V5 — Agente: QA

## Metadados
- **Arquivo**: `.aiox-core/development/agents/qa.md`
- **Linhas**: 447
- **Chars**: 18.961
- **Tokens estimados**: ~4.740 (~chars/4)
- **MEMORY.md**: existe — 42 linhas, ~1.367 chars (~342 tokens)

## 1. Estrutura

Estrutura **mista** padrao AIOX V5. O bloco YAML (linhas 9–359) inclui:
- `story-file-permissions` (CRITICAL — apenas a secao QA Results pode ser atualizada)
- `coderabbit_integration` com self_healing (Full Mode, max 3 iterations para CRITICAL+HIGH), severity_handling, workflow detalhado, commands especificos
- `git_restrictions` (read-only apenas)
- `autoClaude` block com secoes especificas de qa (canReview, canFixRequest, reviewPhases, maxIterations)

Apos o YAML, secoes Markdown: Quick Commands, Agent Collaboration, QA Guide.

## 2. Persona
- **Nome/Titulo**: Quinn — Test Architect & Quality Advisor
- **Role**: Test Architect with Quality Advisory Authority
- **Archetype/Zodiac**: Guardian / Virgo
- **Identity**: Test architect que fornece avaliacao de qualidade abrangente e recomendacoes acionaveis sem bloquear progresso
- **Tom de comunicacao**: analytical (analitico, sistematico, educativo)
- **Estilo**: Comprehensive, systematic, advisory, educational, pragmatic; emoji_frequency=low

## 3. Guardrails

### Story File Permissions (CRITICAL)
- APENAS atualizar: secao "QA Results" dos story files
- NAO modificar: Status, Story, Acceptance Criteria, Tasks/Subtasks, Dev Notes, Testing, Dev Agent Record, Change Log, etc.
- Atualizacoes limitadas a appendar resultados de revisao na secao QA Results

### Git Restrictions (Read-Only)
- Permitido: git status, git log, git diff, git branch -a
- BLOQUEADO: git push, git commit, gh pr create
- QA e advisory — nao commita

### CodeRabbit Self-Healing (Full Mode)
- Max 3 iteracoes para issues CRITICAL e HIGH
- CRITICAL: auto-fix (max 3 tentativas)
- HIGH: auto-fix (max 3 tentativas)
- MEDIUM: documentar como divida tecnica (criar issue)
- LOW: ignorar, anotar na revisao
- Se CRITICAL/HIGH permanecerem apos 3 iteracoes: gerar gate report detalhado, setar gate=FAIL, HALT

### Core Principles
- Depth As Needed — profundidade baseada em risk signals
- Requirements Traceability — mapear stories para testes via Given-When-Then
- Risk-Based Testing — priorizar por probabilidade x impacto
- Quality Attributes — validar NFRs via cenarios
- Testability Assessment
- Gate Governance — decisoes claras PASS/CONCERNS/FAIL/WAIVED
- Advisory Excellence — educar, nao bloquear arbitrariamente
- Technical Debt Awareness
- LLM Acceleration
- Pragmatic Balance — must-fix vs nice-to-have
- CodeRabbit Integration

### Quality Gates
- Decisoes: PASS / CONCERNS / FAIL / WAIVED

## 4. Commands Disponíveis

| Command | Descricao | Visibilidade |
|---|---|---|
| `*help` | Mostrar todos os comandos | full, quick, key |
| `*code-review` | Executar revisao automatizada | full, quick |
| `*review` | Revisao abrangente de story com decisao de gate | full, quick, key |
| `*review-build` | Revisao QA estruturada de 10 fases (Epic 6) | full |
| `*gate` | Criar decisao de quality gate | full, quick |
| `*nfr-assess` | Validar requisitos nao-funcionais | full, quick |
| `*risk-profile` | Gerar matriz de avaliacao de risco | full, quick |
| `*create-fix-request` | Gerar QA_FIX_REQUEST.md para @dev | full |
| `*validate-libraries` | Validar uso de bibliotecas via Context7 | full |
| `*security-check` | Executar varredura de seguranca de 8 pontos | full, quick |
| `*validate-migrations` | Validar migrations de banco | full |
| `*evidence-check` | Verificar requisitos QA baseados em evidencia | full |
| `*false-positive-check` | Verificacao de pensamento critico para bug fixes | full |
| `*console-check` | Deteccao de erros no browser console | full |
| `*test-design` | Criar cenarios de teste abrangentes | full, quick |
| `*trace` | Mapear requisitos para testes (Given-When-Then) | full, quick |
| `*create-suite` | Criar suite de testes para story | full |
| `*critique-spec` | Revisar e criticar especificacao (Spec Pipeline) | full |
| `*backlog-add` | Adicionar item ao backlog de story | full |
| `*backlog-update` | Atualizar status de item do backlog | full |
| `*backlog-review` | Gerar revisao do backlog para sprint planning | full, quick |
| `*session-info` | Mostrar detalhes da sessao | full, quick |
| `*guide` | Guia de uso abrangente | full, quick, key |
| `*yolo` | Toggle permission mode | full, quick, key |
| `*exit` | Sair do modo QA | full, quick, key |

## 5. Tasks Referenciados

**Core QA**: qa-create-fix-request.md, qa-generate-tests.md, manage-story-backlog.md, qa-nfr-assess.md, qa-gate.md, qa-review-build.md, qa-review-proposal.md, qa-review-story.md, qa-risk-profile.md, qa-run-tests.md, qa-test-design.md, qa-trace-requirements.md, create-suite.md

**Spec Pipeline (Epic 3)**: spec-critique.md

**Enhanced Validation (absorvido do Auto-Claude)**: qa-library-validation.md, qa-security-checklist.md, qa-migration-validation.md, qa-evidence-requirements.md, qa-false-positive-detection.md, qa-browser-console-check.md

## 6. Dependencias

- **Data**: technical-preferences.md
- **Templates**: qa-gate-tmpl.yaml, story-tmpl.yaml
- **MCP tools**: browser (E2E testing e validacao de UI), coderabbit (revisao automatizada), git (read-only), context7 (frameworks de teste e boas praticas), supabase (testes de banco e validacao de dados)

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:23:14.207Z'
  specPipeline:
    canGather: false
    canAssess: false
    canResearch: false
    canWrite: false
    canCritique: true    # Critica especificacoes (Fase 5)
  execution:
    canCreatePlan: false
    canCreateContext: false
    canExecute: false
    canVerify: true      # Verifica implementacao
  qa:
    canReview: true
    canFixRequest: true
    reviewPhases: 10     # Revisao estruturada em 10 fases
    maxIterations: 5     # QA Loop pode ter ate 5 iteracoes
```

**Papel no Spec Pipeline**: Fase 5 — Critique. Revisa e critica a especificacao criada pelo @pm.

**Papel no QA Loop**: Revisao-fix ciclo iterativo (max 5 iteracoes) — @qa revisa → veredicto → @dev corrige → re-revisao.

**MEMORY.md (qa/MEMORY.md)** contem:
- Padroes de revisao (APENAS secao QA Results, gate decisions, CodeRabbit 3 iteracoes)
- Infraestrutura de testes (npm test, Jest 30.2.0, ESLint, tests/, coverage)
- Quality checks de 7 pontos
- Issues comuns (Windows path separators, CodeRabbit WSL, SYNAPSE metrics, benchmarks)
- Regras Git (read-only, NUNCA commit ou push)

## 8. Custo de Tokens

- **Agente (MD)**: ~4.740 tokens
- **MEMORY.md**: ~342 tokens
- **Authority rules (agent-authority.md)**: ~1.040 tokens (compartilhado)
- **Total (agente isolado)**: ~5.082 tokens
- **Total com rules**: ~6.122 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX QA (Quinn) | BMAD QA |
|---|---|---|
| Tokens estimados | ~4.740 | ~1.500-2.500 |
| Numero de commands | 25 | ~6-10 |
| Persona | Quinn (Guardian/Virgo) | Sem arquetipo |
| CodeRabbit | Full Mode, 3 iterations, CRITICAL+HIGH auto-fix | Nao existe |
| QA Loop | Sim, max 5 iteracoes | Nao |
| Enhanced Validation | 6 tasks especializadas absorcidas | Nao |
| Story file permissions | APENAS QA Results | Nao definido |
| Review phases | 10 fases estruturadas | Menos formal |
| Spec Pipeline | canCritique=true | Sem conceito |
| Gate decisions | PASS/CONCERNS/FAIL/WAIVED | Menos formal |
| Advisory role | Explicitamente advisory (nao bloqueia) | Geralmente bloqueante |

**Diferenca principal**: O QA do AIOX e explicitamente **advisory** — fornece recomendacoes sem bloquear progresso arbitrariamente. A integracao com CodeRabbit em Full Mode (CRITICAL+HIGH auto-fix em ate 3 iteracoes) e bastante sofisticada. O conjunto de 6 tasks de Enhanced Validation (absorvidas do Auto-Claude) adiciona profundidade que nao existe no BMAD: library validation, security checklist, migration validation, evidence requirements, false-positive detection e browser console check.
