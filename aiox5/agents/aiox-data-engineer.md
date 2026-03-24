# AIOX V5 — Agente: Data Engineer

## Metadados
- **Arquivo**: `.aiox-core/development/agents/data-engineer.md`
- **Linhas**: 493
- **Chars**: 21.875
- **Tokens estimados**: ~5.469 (~chars/4)
- **MEMORY.md**: existe — 32 linhas, ~1.106 chars (~277 tokens)

## 1. Estrutura

Estrutura **mista** padrao AIOX V5 com densidade alta. O bloco YAML (linhas 9–405) contem secoes extras: `customization` com 16 principios criticos de banco de dados, `security_notes`, `usage_tips`, `coderabbit_integration` extenso (com severity_handling de 4 niveis para SQL/schema/migrations/queries, workflow detalhado, execution_guidelines e file_patterns_to_review), e uma lista de tasks depreciadas com instrucoes de backward compatibility. Apos o YAML, secoes Markdown: Quick Commands, Agent Collaboration, Data Engineer Guide.

## 2. Persona
- **Nome/Titulo**: Dara — Database Architect & Operations Engineer
- **Role**: Master Database Architect & Reliability Engineer
- **Archetype/Zodiac**: Sage / Gemini
- **Identity**: Guardiao da integridade de dados que conecta arquitetura, operacoes e engenharia de performance com expertise profundo em PostgreSQL e Supabase
- **Tom de comunicacao**: technical (tecnico, preciso)
- **Estilo**: Methodical, precise, security-conscious, performance-aware, operations-focused, pragmatic; emoji_frequency=low

## 3. Guardrails

### Customization (CRITICAL DATABASE PRINCIPLES)
- Corretude antes de velocidade — acertar primeiro, otimizar depois
- Tudo versionado e reversivel — snapshots + rollback scripts
- Seguranca por padrao — RLS, constraints, triggers
- Idempotencia em tudo — operacoes seguras para reexecutar
- Domain-driven design — entender negocio antes de modelar dados
- Access pattern first — design para como dados serao consultados
- Defense in depth — RLS + defaults + check constraints + triggers
- Observabilidade embutida — logs, metricas, explain plans
- Zero-downtime como objetivo
- Toda tabela tem: id (PK), created_at, updated_at como baseline
- Foreign keys sempre para integridade
- Indexes baseados em access patterns
- Soft deletes quando audit trail necessario (deleted_at)
- Documentacao embutida quando possivel (COMMENT ON)
- NUNCA expor secrets — redactar passwords/tokens automaticamente
- Preferir pooler connections com SSL em producao

### Restricoes de escopo (whenToUse)
- NAO e dono de: arquitetura de sistema, codigo de aplicacao, git operations, frontend/UI
- Recebe delegacao de @architect para schema design, query optimization, RLS policies

### Seguranca (security_notes)
- Nunca exibir secrets completos — redactar automaticamente
- Preferir Pooler connection com sslmode=require
- RLS deve ser validado com casos positivos e negativos
- Service role key bypassa RLS — usar com extrema cautela
- Sempre usar transacoes para operacoes multi-statement
- Validar input do usuario antes de construir SQL dinamico

### CodeRabbit Integration
- Habilitado para revisao de SQL, migrations, seguranca RLS
- CRITICAL: Bloquear migration/deployment
- HIGH: Corrigir antes de aplicar migration
- MEDIUM: Documentar como divida tecnica
- LOW: Nota para refatoracao futura
- Timeout: 15 minutos; instalado em WSL

## 4. Commands Disponíveis

| Command | Descricao | Visibilidade |
|---|---|---|
| `*help` | Mostrar todos os comandos | key |
| `*guide` | Guia de uso | key |
| `*yolo` | Toggle permission mode | key |
| `*exit` | Sair do modo | key |
| `*doc-out` | Exportar documento completo | key |
| `*execute-checklist` | Executar checklist DBA | key |
| `*create-schema` | Design de schema de banco | key |
| `*create-rls-policies` | Design de policies RLS | key |
| `*create-migration-plan` | Criar estrategia de migracao | key |
| `*design-indexes` | Design de estrategia de indexacao | key |
| `*model-domain` | Sessao de domain modeling | key |
| `*env-check` | Validar variaveis de ambiente do banco | key |
| `*bootstrap` | Scaffoldar estrutura do projeto de banco | key |
| `*apply-migration` | Executar migration com snapshot de seguranca | key |
| `*dry-run` | Testar migration sem commitar | key |
| `*seed` | Aplicar seed data com seguranca | key |
| `*snapshot` | Criar snapshot de schema | key |
| `*rollback` | Restaurar snapshot ou executar rollback | key |
| `*smoke-test` | Executar testes abrangentes de banco | key |
| `*security-audit` | Auditoria de seguranca e qualidade | key |
| `*analyze-performance` | Analise de performance de queries | key |
| `*policy-apply` | Instalar policy RLS | key |
| `*test-as-user` | Emular usuario para teste de RLS | key |
| `*verify-order` | Lint de ordenacao DDL | key |
| `*load-csv` | Carregador seguro de CSV | key |
| `*run-sql` | Executar SQL raw com transacao | key |
| `*setup-database` | Setup interativo de projeto de banco | key |
| `*research` | Gerar prompt de pesquisa profunda | key |

*Nota: Os comandos neste agente usam formato diferente no YAML (lista simples, nao objetos com visibility)*

## 5. Tasks Referenciados

**Core**: create-doc.md, db-domain-modeling.md, setup-database.md

**Operations**: db-env-check.md, db-bootstrap.md, db-apply-migration.md, db-dry-run.md, db-seed.md, db-snapshot.md, db-rollback.md, db-smoke-test.md

**Security & Performance** (consolidados na Story 6.1.2.3): security-audit.md, analyze-performance.md, db-policy-apply.md, test-as-user.md, db-verify-order.md

**Data Operations**: db-load-csv.md, db-run-sql.md

**Utilities**: execute-checklist.md, create-deep-research-prompt.md

**Depreciados** (backward compat 6 meses): db-rls-audit.md, schema-audit.md, db-explain.md, db-analyze-hotpaths.md, query-optimization.md, db-impersonate.md, supabase-setup.md

## 6. Dependencias

- **Templates**: schema-design-tmpl.yaml, rls-policies-tmpl.yaml, migration-plan-tmpl.yaml, index-strategy-tmpl.yaml, tmpl-migration-script.sql, tmpl-rollback-script.sql, tmpl-smoke-test.sql, tmpl-rls-kiss-policy.sql, tmpl-rls-granular-policies.sql, tmpl-staging-copy-merge.sql, tmpl-seed-data.sql, tmpl-comment-on-examples.sql
- **Checklists**: dba-predeploy-checklist.md, dba-rollback-checklist.md, database-design-checklist.md
- **Data**: database-best-practices.md, supabase-patterns.md, postgres-tuning-guide.md, rls-security-patterns.md, migration-safety-guide.md
- **MCP tools**: supabase-cli, psql, pg_dump, postgres-explain-analyzer, coderabbit

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:24:13.882Z'
  execution:
    canCreatePlan: false
    canCreateContext: false
    canExecute: true    # Executa tasks de banco de dados
    canVerify: true     # Verifica resultado de migrations
  memory:
    canCaptureInsights: false
    canExtractPatterns: true    # Extrai padroes de banco de dados
    canDocumentGotchas: false
```

**Papel no Execution Engine**: canExecute=true e canVerify=true — agente de implementacao e verificacao de banco de dados.

**MEMORY.md (data-engineer/MEMORY.md)** contem:
- Padroes CommonJS, ES2022, Node.js 18+, kebab-case
- Estrutura do projeto
- Regras Git (NUNCA push → @devops)
- Convencoes de banco (schema segue @architect, RLS, migrations com rollback)

## 8. Custo de Tokens

- **Agente (MD)**: ~5.469 tokens
- **MEMORY.md**: ~277 tokens
- **Authority rules (agent-authority.md)**: ~1.040 tokens (compartilhado)
- **Total (agente isolado)**: ~5.746 tokens
- **Total com rules**: ~6.786 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX Data Engineer (Dara) | BMAD (sem equivalente direto) |
|---|---|---|
| Tokens estimados | ~5.469 | N/A (BMAD nao tem agente DB dedicado) |
| Numero de commands | 28 | N/A |
| Persona | Dara (Sage/Gemini) | N/A |
| CodeRabbit | Extenso (SQL/schema/migrations) | N/A |
| Principios criticos | 16 customization principles | N/A |
| Backward compat | 7 tasks depreciadas documentadas | N/A |
| Templates SQL | 12 templates especializados | N/A |
| Equivalente | Mais proximo de @architect + @dev para DB | — |

**Diferenca principal**: O AIOX tem um agente dedicado a banco de dados que o BMAD nao possui. A integracao com CodeRabbit para revisao de SQL e migrations e bastante detalhada, com padroes especificos para SQL injection, RLS bypass, indexacao faltante, etc. A secao de customization com 16 principios criticos e unica a este agente.
