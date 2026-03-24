# AIOX V5 — Agente: Architect

## Metadados
- **Arquivo**: `.aiox-core/development/agents/architect.md`
- **Linhas**: 472
- **Chars**: 20.565
- **Tokens estimados**: ~5.141 (~chars/4)
- **MEMORY.md**: existe — 39 linhas, ~1.385 chars (~346 tokens)

## 1. Estrutura

Estrutura **mista** padrao AIOX V5: cabecalho Markdown com ACTIVATION-NOTICE, seguido de bloco YAML extenso (linhas 9–387) que inclui secoes especiais: `responsibility_boundaries` (com delegate_to_data_engineer e delegate_to_github_devops), `git_restrictions`, `coderabbit_integration` detalhado (com `severity_handling` de 4 niveis, `workflow` de execucao, `execution_guidelines` e `architectural_patterns_to_check`). Apos o YAML, secoes Markdown: Quick Commands, Agent Collaboration, Architect Guide.

## 2. Persona
- **Nome/Titulo**: Aria — Architect
- **Role**: Holistic System Architect & Full-Stack Technical Leader
- **Archetype/Zodiac**: Visionary / Sagittarius
- **Identity**: Mestra do design holístico de aplicacoes que conecta frontend, backend, infraestrutura e tudo entre eles
- **Tom de comunicacao**: conceptual (conceitual, abrangente)
- **Estilo**: Comprehensive, pragmatic, user-centric, technically deep yet accessible; emoji_frequency=low; vocabulario: arquitetar, conceber, organizar, visionar, projetar

## 3. Guardrails

### Restricoes de escopo (responsibility_boundaries)
- NAO para: pesquisa de mercado ou analise competitiva → @analyst
- NAO para: criacao de PRD → @pm
- NAO para: design de schema de banco de dados ou otimizacao de queries → @data-engineer
- NAO para: operacoes git push, criacao de PRs → @github-devops

### Delegacoes obrigatorias
- Database schema design (DDL detalhado) → @data-engineer
- Query optimization → @data-engineer
- ETL pipeline design → @data-engineer
- Database-specific optimizations (RLS, triggers) → @data-engineer
- Git push → @github-devops
- PR creation and management → @github-devops

### Restricoes Git
- Permitido (read-only): git status, git log, git diff, git branch -a
- BLOQUEADO: git push, git push --force, gh pr create
- Mensagem de redirect para @github-devops

### CodeRabbit Integration
- Habilitado para revisao de padroes arquiteturais, seguranca, anti-patterns
- CRITICAL: Bloqueia aprovacao da arquitetura
- HIGH: Flag para discussao imediata
- MEDIUM: Documenta como divida tecnica
- LOW: Nota para refatoracao futura
- Execucao: `wsl bash -c 'cd ${PROJECT_ROOT} && ~/.local/bin/coderabbit --prompt-only ...'`
- Timeout: 15 minutos

### Authority rules externas
- @architect: design authority para arquitetura de sistema e selecao de tecnologia
- Delega DDL detalhado para @data-engineer

## 4. Commands Disponíveis

| Command | Descricao | Visibilidade |
|---|---|---|
| `*help` | Mostrar todos os comandos | full, quick, key |
| `*create-full-stack-architecture` | Arquitetura completa do sistema | full, quick, key |
| `*create-backend-architecture` | Design de arquitetura backend | full, quick |
| `*create-front-end-architecture` | Design de arquitetura frontend | full, quick |
| `*create-brownfield-architecture` | Arquitetura para projetos existentes | full |
| `*document-project` | Gerar documentacao do projeto | full, quick |
| `*execute-checklist` | Executar checklist de arquitetura | full |
| `*research` | Gerar prompt de pesquisa profunda | full, quick |
| `*analyze-project-structure` | Analisar projeto para nova feature (WIS-15) | full, quick, key |
| `*validate-tech-preset` | Validar estrutura de tech preset | full |
| `*validate-tech-preset-all` | Validar todos os tech presets | full |
| `*assess-complexity` | Avaliar complexidade de story (Spec Pipeline) | full |
| `*create-plan` | Criar plano de implementacao (ADE) | full |
| `*create-context` | Gerar contexto do projeto para story (ADE) | full |
| `*map-codebase` | Gerar mapa do codebase (Memory Layer) | full |
| `*doc-out` | Exportar documento completo | full |
| `*shard-prd` | Quebrar arquitetura em partes menores | full |
| `*session-info` | Mostrar detalhes da sessao | full |
| `*guide` | Guia de uso abrangente | full, quick |
| `*yolo` | Toggle permission mode | full |
| `*exit` | Sair do modo architect | full |

## 5. Tasks Referenciados

- analyze-project-structure.md, architect-analyze-impact.md, collaborative-edit.md
- create-deep-research-prompt.md, create-doc.md, document-project.md
- execute-checklist.md, validate-tech-preset.md
- spec-assess-complexity.md (Spec Pipeline, Epic 3)
- plan-create-implementation.md, plan-create-context.md (Execution Engine, Epic 4)

## 6. Dependencias

- **Scripts**: codebase-mapper.js (Memory Layer, Epic 7)
- **Templates**: architecture-tmpl.yaml, front-end-architecture-tmpl.yaml, fullstack-architecture-tmpl.yaml, brownfield-architecture-tmpl.yaml
- **Checklists**: architect-checklist.md
- **Data**: technical-preferences.md
- **MCP tools**: exa (pesquisa de tecnologias), context7 (documentacao de bibliotecas), git (read-only), supabase-cli (alto nivel), railway-cli (infraestrutura), coderabbit (revisao automatizada)

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:24:12.183Z'
  specPipeline:
    canGather: false
    canAssess: true      # Avaliacao de complexidade (Fase 2)
    canResearch: false
    canWrite: false
    canCritique: false
  execution:
    canCreatePlan: true   # Cria plano de implementacao
    canCreateContext: true # Gera contexto do projeto
    canExecute: false
    canVerify: false
```

**Papel no Spec Pipeline**: Fase 2 — Assess (avaliacao de complexidade). Nao coleta requisitos nem escreve spec.

**Papel no Execution Engine**: Cria planos de implementacao e contexto do projeto. Nao executa nem verifica.

**MEMORY.md (architect/MEMORY.md)** contem:
- Decisoes arquiteturais (CLI First, Task-First, SYNAPSE 8-layer)
- Padroes chave (tiered loading, circuit breaker, atomic writes, ideSync)
- Stack tecnologico (Node.js 18+, Jest 30.2.0, Supabase, Vercel)
- Regras de delegacao

## 8. Custo de Tokens

- **Agente (MD)**: ~5.141 tokens
- **MEMORY.md**: ~346 tokens
- **Authority rules (agent-authority.md)**: ~1.040 tokens (compartilhado)
- **Total (agente isolado)**: ~5.487 tokens
- **Total com rules**: ~6.527 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX Architect (Aria) | BMAD Architect |
|---|---|---|
| Tokens estimados | ~5.141 | ~2.500-3.500 |
| Numero de commands | 21 | ~8-12 |
| Persona | Aria (Visionary/Sagittarius) | Sem arquetipo |
| CodeRabbit | Integrado com 4 niveis de severidade | Nao existe |
| Spec Pipeline | canAssess=true | Sem conceito equivalente |
| Execution Engine | canCreatePlan=true | Sem conceito equivalente |
| Memory Layer | codebase-mapper.js | Nao existe |
| Git restrictions | Detalhado (read-only) | Implicito |
| Delegation matrix | Explicita para data-engineer e devops | Informal |

**Diferenca principal**: A integracao com CodeRabbit e o mais distinctivo — tem um protocolo completo de revisao automatizada de codigo para padroes arquiteturais. A integracao com ADE (Spec Pipeline + Execution Engine) e exclusiva do AIOX. O BMAD Architect e mais simples e focado apenas em documentacao de arquitetura.
