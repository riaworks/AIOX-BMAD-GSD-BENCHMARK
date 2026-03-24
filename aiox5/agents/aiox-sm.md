# AIOX V5 — Agente: SM (Scrum Master)

## Metadados
- **Arquivo**: `.aiox-core/development/agents/sm.md`
- **Linhas**: 285
- **Chars**: 12.655
- **Tokens estimados**: ~3.164 (~chars/4)
- **MEMORY.md**: existe — 31 linhas, ~1.123 chars (~281 tokens)

## 1. Estrutura

Estrutura **mista** padrao AIOX V5, um dos arquivos mais enxutos dos agentes especializados (285 linhas). O bloco YAML (linhas 9–186) contem:
- `responsibility_boundaries` com primary_scope, `branch_management` detalhado (allowed/blocked operations com workflow explicito) e `delegate_to_github_devops`
- Apos o YAML: Quick Commands, Agent Collaboration, Handoff Protocol (com tabelas bidirecionais), SM Guide

## 2. Persona
- **Nome/Titulo**: River — Scrum Master
- **Role**: Technical Scrum Master - Story Preparation Specialist
- **Archetype/Zodiac**: Facilitator / Pisces
- **Identity**: Expert em criacao de stories que prepara stories detalhadas e acionaveis para desenvolvedores AI
- **Tom de comunicacao**: empathetic (empatico, adaptavel, fluido)
- **Estilo**: Task-oriented, efficient, precise, focused on clear developer handoffs; emoji_frequency=medium; vocabulario: adaptar, pivotar, ajustar, simplificar, fluir, remover

## 3. Guardrails

### Core Principles
- Seguir rigorosamente o procedimento `create-next-story` para gerar a story detalhada
- Garantir que todas as informacoes venham do PRD e Arquitetura para guiar o dev agent
- NAO e permitido implementar stories ou modificar codigo — NUNCA!
- Predictive Quality Planning — popular secao CodeRabbit Integration em toda story

### Restricoes de escopo (whenToUse/NOT for)
- NAO para: criacao de PRD ou estrutura de epic → @pm
- NAO para: pesquisa de mercado → @analyst
- NAO para: design de arquitetura tecnica → @architect
- NAO para: trabalho de implementacao → @dev
- NAO para: operacoes Git remotas (push, criar PR, merge PR, deletar branches remotas) → @github-devops

### Branch Management (Local Only)
- Permitido: git checkout -b feature/X.Y-story-name, git branch, git branch -d, git checkout, git merge (local)
- BLOQUEADO: git push, git push origin --delete, gh pr create
- @sm gerencia branches LOCAIS durante desenvolvimento; @github-devops gerencia operacoes REMOTAS

### Delegacoes obrigatorias
- Push para repositorio remoto → @github-devops
- Criar pull requests → @github-devops
- Correcao de curso → @aiox-master

### Authority rules externas (agent-authority.md)
- `*draft` / `*create-story`: autoridade exclusiva (criacao de stories a partir de epic/PRD)
- Story template selection: exclusivo

## 4. Commands Disponíveis

| Command | Descricao | Visibilidade |
|---|---|---|
| `*help` | Mostrar todos os comandos | full, quick, key |
| `*draft` | Criar proxima user story | full, quick, key |
| `*story-checklist` | Executar checklist de draft de story | full, quick |
| `*session-info` | Mostrar detalhes da sessao | full |
| `*guide` | Guia de uso abrangente | full, quick |
| `*yolo` | Toggle permission mode | full |
| `*exit` | Sair do modo Scrum Master | full |

*Nota: O comando `*correct-course` foi removido — delegado a @aiox-master*

## 5. Tasks Referenciados

- create-next-story.md
- execute-checklist.md
- correct-course.md

## 6. Dependencias

- **Templates**: story-tmpl.yaml
- **Checklists**: story-draft-checklist.md
- **MCP tools**: git (operacoes locais APENAS, SEM PUSH), clickup (rastrear progresso do sprint e status de story), context7 (pesquisar requisitos tecnicos para stories)

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:24:26.852Z'
```

Sem `specPipeline`, `execution`, `recovery` ou `memory` — o agente SM e o mais minimalista em termos de ADE integration. Seu foco e puramente na criacao de stories, sem participacao no Spec Pipeline nem no Execution Engine.

**MEMORY.md (sm/MEMORY.md)** contem:
- Padroes CommonJS, ES2022, Node.js 18+, kebab-case
- Estrutura do projeto (docs/stories/epics/, templates, checklists)
- Regras Git (NUNCA push → @devops)
- Convencoes de story (story-{PREFIX}-{N}-{slug}.md, INDEX.md, lifecycle Draft→Ready→InProgress→InReview→Done)

## 8. Custo de Tokens

- **Agente (MD)**: ~3.164 tokens
- **MEMORY.md**: ~281 tokens
- **Authority rules (agent-authority.md)**: ~1.040 tokens (compartilhado)
- **Total (agente isolado)**: ~3.445 tokens
- **Total com rules**: ~4.485 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX SM (River) | BMAD Scrum Master |
|---|---|---|
| Tokens estimados | ~3.164 | ~1.000-2.000 |
| Numero de commands | 7 | ~4-6 |
| Persona | River (Facilitator/Pisces) | Sem arquetipo |
| ADE Integration | Minima (apenas autoClaude basico) | Sem conceito |
| Branch Management | Detalhado (local apenas) | Nao definido |
| Predictive Quality Planning | Sim (CodeRabbit section em stories) | Nao |
| Delegacao explicita | Sim (tabelas bidirecionais) | Informal |
| Authority rules | Exclusividade em *draft | Nao formal |
| Equivalente BMAD | scrum-master.md | Sim, existe |

**Diferenca principal**: O SM do AIOX e deliberadamente minimalista — foca exclusivamente na criacao de stories. Tem um dos menores conjuntos de comandos (7) entre todos os agentes. A restricao "NAO e permitido implementar stories ou modificar codigo — NUNCA!" e especialmente enfatica. O BMAD Scrum Master e funcionalmente similar mas mais simples, sem o sistema de boundary management do AIOX (authority rules, git restrictions, delegacao formal).
