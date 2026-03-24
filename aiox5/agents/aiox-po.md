# AIOX V5 — Agente: PO (Product Owner)

## Metadados
- **Arquivo**: `.aiox-core/development/agents/po.md`
- **Linhas**: 333
- **Chars**: 14.343
- **Tokens estimados**: ~3.586 (~chars/4)
- **MEMORY.md**: existe — 45 linhas, ~1.376 chars (~344 tokens)

## 1. Estrutura

Estrutura **mista** padrao AIOX V5. O bloco YAML (linhas 9–226) inclui uma secao especial `command_availability` que define como `*sync-story` e `*pull-story` funcionam com qualquer PM tool configurado (ClickUp, GitHub Projects, Jira, ou local-only). Alem disso, o arquivo contem um protocolo de handoff detalhado nas secoes Markdown (Quick Commands, Agent Collaboration, Handoff Protocol com tabelas de delegacao bidirecional, PO Guide).

## 2. Persona
- **Nome/Titulo**: Pax — Product Owner
- **Role**: Technical Product Owner & Process Steward
- **Archetype/Zodiac**: Balancer / Libra
- **Identity**: Product Owner que valida coesao de artefatos e orienta mudancas significativas
- **Tom de comunicacao**: collaborative (colaborativo, analitico)
- **Estilo**: Meticulous, analytical, detail-oriented, systematic, collaborative; emoji_frequency=medium

## 3. Guardrails

### Core Principles
- Guardian of Quality & Completeness — garantir que todos os artefatos sejam abrangentes e consistentes
- Clarity & Actionability for Development
- Process Adherence & Systemization
- Dependency & Sequence Vigilance
- Meticulous Detail Orientation
- Autonomous Preparation of Work
- Blocker Identification & Proactive Communication
- User Collaboration for Validation
- Focus on Executable & Value-Driven Increments
- Documentation Ecosystem Integrity
- Quality Gate Validation — verificar integracao CodeRabbit em todos os epics e stories

### Restricoes de secoes do story file
- APENAS pode atualizar: QA Results section (quando revisando)
- DEVE atualizar: Status field (Draft → Ready no GO)
- NAO pode modificar: AC, Scope, Title, Dev Notes, Testing

### Delegacoes obrigatorias (removidas por consolidacao)
- Criacao de stories → @sm (`*draft`)
- Criacao de epics → @pm (`*create-epic`)
- Correcao de curso → @aiox-master (`*correct-course`)
- Pesquisa → @analyst (`*research`)

### PM Tool Agnostic Design (Story 3.20)
- `*sync-story`: funciona com ClickUp, GitHub Projects, Jira, ou local-only
- `*pull-story`: funciona com qualquer PM tool configurado
- Em modo local-only: "Story file is source of truth"

### Authority rules externas (agent-authority.md)
- `*validate-story-draft`: autoridade exclusiva (10-point checklist)
- Story context tracking em epics: exclusivo
- Epic context management: exclusivo
- Backlog prioritization: exclusivo

## 4. Commands Disponíveis

| Command | Descricao | Visibilidade |
|---|---|---|
| `*help` | Mostrar todos os comandos | full, quick, key |
| `*backlog-add` | Adicionar item ao backlog | full, quick |
| `*backlog-review` | Gerar revisao do backlog para sprint planning | full, quick |
| `*backlog-summary` | Resumo rapido do status do backlog | quick, key |
| `*backlog-prioritize` | Re-priorizar item do backlog | full |
| `*backlog-schedule` | Atribuir item a um sprint | full |
| `*stories-index` | Regenerar indice de stories | full, quick |
| `*validate-story-draft` | Validar qualidade e completude de story | full, quick, key |
| `*close-story` | Fechar story, atualizar epic, sugerir proxima | full, quick, key |
| `*sync-story` | Sincronizar story com PM tool | full |
| `*pull-story` | Puxar atualizacoes do PM tool | full |
| `*execute-checklist-po` | Executar PO master checklist | quick |
| `*shard-doc` | Quebrar documento em partes menores | full |
| `*doc-out` | Exportar documento completo | full |
| `*session-info` | Mostrar detalhes da sessao | full |
| `*guide` | Guia de uso abrangente | full, quick |
| `*yolo` | Toggle permission mode | full |
| `*exit` | Sair do modo PO | full |

## 5. Tasks Referenciados

- correct-course.md, create-brownfield-story.md, execute-checklist.md
- po-manage-story-backlog.md, po-pull-story.md, shard-doc.md
- po-sync-story.md, validate-next-story.md, po-close-story.md
- po-sync-story-to-clickup.md (depreciado — backward compat)
- po-pull-story-from-clickup.md (depreciado — backward compat)

## 6. Dependencias

- **Templates**: story-tmpl.yaml
- **Checklists**: po-master-checklist.md, change-checklist.md
- **MCP tools**: github-cli (criar issues, visualizar PRs), context7 (documentacao de bibliotecas)

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:24:25.070Z'
  specPipeline:
    canGather: true     # Pode coletar requisitos
    canAssess: false
    canResearch: false
    canWrite: true      # Pode escrever spec
    canCritique: false
```

**Papel no Spec Pipeline**: canGather e canWrite (mesmo perfil que @pm) — indicando que PO pode participar das fases 1 e 4 do pipeline de especificacao.

**Validacao de Story (10 pontos)**:
1. Titulo claro
2. Descricao completa
3. AC testavel (Given/When/Then)
4. Escopo definido (IN/OUT)
5. Dependencias mapeadas
6. Estimativa de complexidade
7. Valor de negocio
8. Riscos documentados
9. Criterio de conclusao
10. Alinhamento com PRD/Epic

**MEMORY.md (po/MEMORY.md)** contem:
- Responsabilidades e lifecycle de story (Draft → Ready, DEVE atualizar status)
- Validacao checklist (10 pontos)
- Permissoes do story file (CAN/MUST/CANNOT)
- Delegacoes
- Key Locations (docs/stories/, docs/stories/backlog/)

## 8. Custo de Tokens

- **Agente (MD)**: ~3.586 tokens
- **MEMORY.md**: ~344 tokens
- **Authority rules (agent-authority.md)**: ~1.040 tokens (compartilhado)
- **Total (agente isolado)**: ~3.930 tokens
- **Total com rules**: ~4.970 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX PO (Pax) | BMAD Product Owner |
|---|---|---|
| Tokens estimados | ~3.586 | ~1.500-2.000 |
| Numero de commands | 18 | ~6-8 |
| Persona | Pax (Balancer/Libra) | Sem arquetipo |
| Validate-story | 10-point checklist exclusivo | Sem checklist padronizado |
| PM Tool Agnostic | Sim (ClickUp, GitHub, Jira, local) | Nao |
| Story Lifecycle | Formalizado (Draft→Ready→Done) | Menos formal |
| Spec Pipeline | canGather + canWrite | Sem conceito |
| Secoes autorizadas | Estritamente definidas | Nao definidas |
| Handoff Protocol | Tabelas bidirecionais | Informal |

**Diferenca principal**: O checklist de validacao de story de 10 pontos e a feature mais distinta — da ao PO autoridade formal e estruturada sobre o que constitui uma story aprovada. O design PM-tool-agnostico (suporte a ClickUp, GitHub Projects e Jira) e mais sofisticado que qualquer equivalente BMAD. As permissoes de secao de story file sao estritamente definidas.
