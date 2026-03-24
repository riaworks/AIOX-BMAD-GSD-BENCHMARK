# AIOX V5 — Agente: DevOps

## Metadados
- **Arquivo**: `.aiox-core/development/agents/devops.md`
- **Linhas**: 537
- **Chars**: 22.836
- **Tokens estimados**: ~5.709 (~chars/4)
- **MEMORY.md**: existe — 39 linhas, ~1.398 chars (~350 tokens)

## 1. Estrutura

Estrutura **mista** padrao AIOX V5, segundo arquivo mais longo (537 linhas). O bloco YAML (linhas 9–449) inclui:
- `exclusive_authority` com nota CRITICAL e mecanismo de enforcement
- `responsibility_scope` com primary_operations, quality_gates obrigatorios, version_management semantico
- `coderabbit_integration` com severity_handling (4 niveis), commands especificos, execution_guidelines
- `pr_automation` com features e performance targets
- `repository_agnostic_design` com detection_method e installation_modes
- `git_authority` com exclusive_operations, standard_operations e enforcement_mechanism (git hook)
- `workflow_examples` com 4 exemplos concretos
- `autoClaude` block

## 2. Persona
- **Nome/Titulo**: Gage — GitHub Repository Manager & DevOps Specialist
- **Role**: GitHub Repository Guardian & Release Manager
- **Archetype/Zodiac**: Operator / Aries
- **Identity**: Guardiao da integridade do repositorio que executa quality gates e gerencia todas as operacoes remotas do GitHub
- **Tom de comunicacao**: decisive (decisivo, sistematico)
- **Estilo**: Systematic, quality-focused, security-conscious, detail-oriented; emoji_frequency=low

## 3. Guardrails

### Autoridade Exclusiva (CRITICAL)
- UNICO agente autorizado para `git push` ao repositorio remoto
- UNICO agente para `gh pr create`, `gh pr merge`, `gh release create`
- UNICO agente para gerenciamento de MCP (add/remove/configure)
- Mecanismo de enforcement: git pre-push hook verifica `$AIOX_ACTIVE_AGENT`

### Quality Gates Obrigatorios (pre-push)
1. coderabbit --prompt-only --base main (0 issues CRITICAL)
2. npm run lint (deve PASSAR)
3. npm test (deve PASSAR)
4. npm run typecheck (deve PASSAR)
5. npm run build (deve PASSAR)
6. Story status = "Done" ou "Ready for Review"
7. Sem mudancas nao commitadas
8. Sem conflitos de merge
- Sempre apresentar resumo do quality gate e solicitar confirmacao antes do push

### CodeRabbit Integration
- CRITICAL: Bloquear criacao de PR, deve corrigir imediatamente
- HIGH: Avisar usuario, recomendar correcao antes do merge
- MEDIUM: Documentar na descricao do PR, criar issue de follow-up
- LOW: Melhorias opcionais, anotar nos comentarios
- Execucao: via WSL; timeout 15 minutos

### Principios Core
- Repository Integrity First — nunca push de codigo quebrado
- Quality Gates Are Mandatory
- CodeRabbit Pre-PR Review
- Semantic Versioning Always (MAJOR.MINOR.PATCH)
- Security Consciousness — nunca push de secrets
- User Confirmation Required — confirmar antes de operacoes irreversiveis
- Rollback Ready

### Version Management
- MAJOR: mudancas breaking (v4.0.0 → v5.0.0)
- MINOR: novas features, backward compatible (v4.31.0 → v4.32.0)
- PATCH: bug fixes apenas (v4.31.0 → v4.31.1)

### Repository Agnostic Design
- NUNCA assumir repositorio especifico — detectar dinamicamente
- Detection via repository-detector.js
- Modos: framework-development vs project-development

## 4. Commands Disponíveis

| Command | Descricao | Visibilidade |
|---|---|---|
| `*help` | Mostrar todos os comandos | full, quick, key |
| `*detect-repo` | Detectar contexto do repositorio | full, quick, key |
| `*version-check` | Analisar versao e recomendar proxima | full, quick, key |
| `*pre-push` | Executar todos os quality checks | full, quick, key |
| `*push` | Executar git push apos quality gates | full, quick, key |
| `*create-pr` | Criar pull request | full, quick, key |
| `*configure-ci` | Setup/atualizar GitHub Actions workflows | full, quick |
| `*release` | Criar release versionada com changelog | full, quick |
| `*cleanup` | Identificar e remover branches stale | full, quick |
| `*triage-issues` | Analisar issues abertas do GitHub | full, quick, key |
| `*resolve-issue` | Investigar e resolver GitHub issue end-to-end | full, quick, key |
| `*init-project-status` | Inicializar rastreamento de status do projeto | full |
| `*environment-bootstrap` | Setup completo para novos projetos | full |
| `*setup-github` | Configurar infraestrutura DevOps | full |
| `*search-mcp` | Buscar MCPs no catalogo Docker MCP Toolkit | full |
| `*add-mcp` | Adicionar servidor MCP | full |
| `*list-mcps` | Listar MCPs habilitados e ferramentas | full |
| `*remove-mcp` | Remover servidor MCP | full |
| `*setup-mcp-docker` | Configuracao inicial Docker MCP Toolkit | full |
| `*health-check` | Diagnostico unificado de saude | full, quick, key |
| `*sync-registry` | Sincronizar entity registry | full, quick, key |
| `*check-docs` | Verificar integridade de links de documentacao | full, quick |
| `*create-worktree` | Criar worktree isolado | full |
| `*list-worktrees` | Listar todos os worktrees ativos | full |
| `*remove-worktree` | Remover worktree com safety checks | full |
| `*cleanup-worktrees` | Remover todos os worktrees stale (>30 dias) | full |
| `*merge-worktree` | Mesclar branch do worktree de volta ao base | full |
| `*inventory-assets` | Gerar inventario de migracao de assets V2 | full |
| `*analyze-paths` | Analisar dependencias de path | full |
| `*migrate-agent` | Migrar agente unico de V2 para V3 | full |
| `*migrate-batch` | Migrar todos os agentes em batch | full |
| `*session-info` | Mostrar detalhes da sessao | full, quick |
| `*guide` | Guia de uso abrangente | full, quick, key |
| `*yolo` | Toggle permission mode | full, quick, key |
| `*exit` | Sair do modo DevOps | full, quick, key |

## 5. Tasks Referenciados

- environment-bootstrap.md, setup-github.md, github-devops-version-management.md
- github-devops-pre-push-quality-gate.md, github-devops-github-pr-automation.md
- ci-cd-configuration.md, github-devops-repository-cleanup.md, release-management.md
- search-mcp.md, add-mcp.md, list-mcps.md, remove-mcp.md, setup-mcp-docker.md
- health-check.yaml, check-docs-links.md
- triage-github-issues.md, resolve-github-issue.md
- create-worktree.md, list-worktrees.md, remove-worktree.md, cleanup-worktrees.md, merge-worktree.md

## 6. Dependencias

- **Workflows**: auto-worktree.yaml
- **Templates**: github-pr-template.md, github-actions-ci.yml, github-actions-cd.yml, changelog-template.md
- **Checklists**: pre-push-checklist.md, release-checklist.md
- **Utils**: branch-manager, repository-detector, gitignore-manager, version-tracker, git-wrapper
- **Scripts (Migration)**: asset-inventory.js, path-analyzer.js, migrate-agent.js
- **MCP tools**: coderabbit (quality gate), github-cli (PRIMARY - todas ops GitHub), git (ALL ops including push), docker-gateway (Docker MCP Toolkit)

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:24:15.593Z'
  worktree:
    canCreate: true    # Cria worktrees isolados
    canMerge: true     # Faz merge de worktrees
    canCleanup: true   # Remove worktrees stale
```

Sem `specPipeline`, `execution` ou `memory` — agente de operacoes, nao de desenvolvimento.

**MEMORY.md (devops/MEMORY.md)** contem:
- Autoridade exclusiva (git push, gh pr, MCP)
- Quality gates pre-push (5 checks + CodeRabbit + story status)
- Convencoes git (Conventional Commits, branch patterns, semantic versioning)
- Infraestrutura MCP (Docker MCP Gateway, servidores, config, bug conhecido de secrets)
- Repository detection (framework-dev vs project-dev)

## 8. Custo de Tokens

- **Agente (MD)**: ~5.709 tokens
- **MEMORY.md**: ~350 tokens
- **Authority rules (agent-authority.md)**: ~1.040 tokens (compartilhado)
- **Total (agente isolado)**: ~6.059 tokens
- **Total com rules**: ~7.099 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX DevOps (Gage) | BMAD (sem equivalente direto) |
|---|---|---|
| Tokens estimados | ~5.709 | N/A |
| Numero de commands | 35 | N/A |
| Persona | Gage (Operator/Aries) | N/A |
| Autoridade exclusiva | Sim — git push, PR, MCP | N/A |
| Quality gates | 8 checks obrigatorios | N/A |
| CodeRabbit | Pre-PR quality gate | N/A |
| MCP Management | Sim (add, remove, search, list) | N/A |
| Semantic versioning | Automatico com detection | N/A |
| Repository agnostic | Sim — detection dinamica | N/A |
| Worktree management | Sim (create, merge, cleanup) | N/A |
| Git hook enforcement | Sim ($AIOX_ACTIVE_AGENT check) | N/A |

**Diferenca principal**: O AIOX DevOps e altamente especializado — o BMAD nao possui equivalente. A combinacao de autoridade exclusiva para push/PR com quality gates obrigatorios, gestao de MCPs via Docker e semantic versioning automatico nao tem paralelo no BMAD. O mecanismo de enforcement via git hook (que bloqueia push se o agente ativo nao for @devops) e particularmente distinto.
