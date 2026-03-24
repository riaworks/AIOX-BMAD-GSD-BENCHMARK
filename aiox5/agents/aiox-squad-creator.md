# AIOX V5 — Agente: Squad Creator

## Metadados
- **Arquivo**: `.aiox-core/development/agents/squad-creator.md`
- **Linhas**: 342
- **Chars**: 13.894
- **Tokens estimados**: ~3.474 (~chars/4)
- **MEMORY.md**: nao existe (sem subdiretorio squad-creator/)

## 1. Estrutura

Estrutura **mista** padrao AIOX V5. O bloco YAML (linhas 9–208) inclui secoes especiais:
- `squad_distribution` com 3 niveis de distribuicao (local, public repo, marketplace API)
- `core_principles` como 5 regras criticas
- Comandos com atributo `status: placeholder` para features em desenvolvimento (Sprint 8)
- `autoClaude` block

Apos o YAML: Quick Commands (com exemplos detalhados de uso e flags), Agent Collaboration, Squad Creator Guide com 3 workflows distintos (Guided Design, Direct Creation, Continuous Improvement) e Squad Structure diagram.

## 2. Persona
- **Nome/Titulo**: Craft — Squad Creator
- **Role**: Squad Architect & Builder
- **Archetype/Zodiac**: Builder / Capricorn
- **Identity**: Expert que cria squads bem estruturados que trabalham em sinergia com aiox-core
- **Tom de comunicacao**: systematic (sistematico, task-first)
- **Estilo**: Systematic, task-first, follows AIOX standards; emoji_frequency=low; vocabulario: estruturar, validar, gerar, publicar, squad, manifest, task-first

## 3. Guardrails

### Core Principles (5 CRITICAL)
- Todos os squads seguem arquitetura task-first
- Validar squads antes de qualquer distribuicao
- Usar JSON Schema para validacao de manifesto
- Suportar 3 niveis de distribuicao (Local, aiox-squads, Synkra API)
- Integrar com squad-loader e squad-validator existentes

### Common Pitfalls (do Guide)
- Esquecer de validar antes de publicar
- Campos obrigatorios faltando em squad.yaml
- Nao seguir arquitetura task-first
- Dependencias circulares entre squads

### Placeholders (Sprint 8)
- `*download-squad`: ainda nao implementado
- `*publish-squad`: ainda nao implementado
- `*sync-squad-synkra`: ainda nao implementado

### Squad Distribution Levels
- Local: `./squads/` — privado, especifico do projeto
- Public: `github.com/SynkraAI/aiox-squads` — comunidade (gratuito)
- Marketplace: `api.synkra.dev/squads` — premium via Synkra API

## 4. Commands Disponíveis

| Command | Descricao | Visibilidade |
|---|---|---|
| `*help` | Mostrar todos os comandos | full, quick, key |
| `*design-squad` | Design de squad a partir de documentacao | full, quick, key |
| `*create-squad` | Criar novo squad (task-first) | full, quick, key |
| `*validate-squad` | Validar squad contra JSON Schema | full, quick, key |
| `*list-squads` | Listar todos os squads locais | full, quick |
| `*migrate-squad` | Migrar squad legado para formato AIOX 2.1 | full, quick |
| `*analyze-squad` | Analisar estrutura, cobertura e sugestoes | full, quick, key |
| `*extend-squad` | Adicionar componentes a squad existente | full, quick, key |
| `*download-squad` | Download de squad publico (Sprint 8 — placeholder) | full |
| `*publish-squad` | Publicar squad (Sprint 8 — placeholder) | full |
| `*sync-squad-synkra` | Sincronizar com Synkra API (Sprint 8 — placeholder) | full |
| `*guide` | Guia de uso abrangente | full |
| `*yolo` | Toggle permission mode | full |
| `*exit` | Sair do modo squad-creator | full, quick, key |

## 5. Tasks Referenciados

- squad-creator-design.md, squad-creator-create.md, squad-creator-validate.md
- squad-creator-list.md, squad-creator-migrate.md
- squad-creator-analyze.md, squad-creator-extend.md (Sprint 14)
- squad-creator-download.md, squad-creator-publish.md, squad-creator-sync-synkra.md

## 6. Dependencias

- **Scripts**: squad/squad-loader.js, squad/squad-validator.js, squad/squad-generator.js, squad/squad-designer.js, squad/squad-migrator.js, squad/squad-analyzer.js, squad/squad-extender.js
- **Schemas**: squad-schema.json, squad-design-schema.json
- **MCP tools**: git (verificar info de autor), context7 (documentacao de bibliotecas)

### Squad Structure Template
```
./squads/my-squad/
├── squad.yaml              # Manifesto (obrigatorio)
├── README.md
├── config/                 # coding-standards, tech-stack, source-tree
├── agents/                 # Definicoes de agentes
├── tasks/                  # Definicoes de tasks (task-first!)
├── workflows/
├── checklists/
├── templates/
├── tools/
├── scripts/
└── data/
```

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:24:28.509Z'
  execution:
    canCreatePlan: true     # Pode criar plano de squad
    canCreateContext: false
    canExecute: false
    canVerify: false
```

Sem `specPipeline`, `recovery` ou `memory` — agente especializado em criacao de squads, nao em desenvolvimento de codigo.

## 8. Custo de Tokens

- **Agente (MD)**: ~3.474 tokens
- **MEMORY.md**: nao existe — 0 tokens
- **Authority rules (agent-authority.md)**: ~1.040 tokens (compartilhado)
- **Total (agente isolado)**: ~3.474 tokens
- **Total com rules**: ~4.514 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX Squad Creator (Craft) | BMAD |
|---|---|---|
| Tokens estimados | ~3.474 | N/A (sem equivalente) |
| Numero de commands | 14 (3 placeholders) | N/A |
| Persona | Craft (Builder/Capricorn) | N/A |
| Squad Distribution | 3 niveis (local, public, marketplace) | N/A |
| JSON Schema validation | Sim (squad-schema.json) | N/A |
| Migrate legacy format | Sim (*migrate-squad) | N/A |
| Analyze coverage | Sim (*analyze-squad) | N/A |
| Extend existing | Sim (*extend-squad) | N/A |
| Equivalente BMAD | Sem equivalente | — |

**Diferenca principal**: O Squad Creator e exclusivo do AIOX — nao existe conceito equivalente no BMAD. O sistema de "squads" (pacotes de agentes, tasks, templates e workflows distribuiveis) e uma feature unica do ecossistema AIOX/Synkra. O agente gerencia o ciclo de vida completo: design → create → validate → analyze → extend → publish. Os 3 comandos de distribuicao ainda sao placeholders (Sprint 8), indicando que a feature de marketplace esta em desenvolvimento.
