# AIOX V5 — Agente: PM (Product Manager)

## Metadados
- **Arquivo**: `.aiox-core/development/agents/pm.md`
- **Linhas**: 375
- **Chars**: 16.696
- **Tokens estimados**: ~4.174 (~chars/4)
- **MEMORY.md**: existe — 38 linhas, ~1.220 chars (~305 tokens)

## 1. Estrutura

Estrutura **mista** padrao AIOX V5 com elementos especiais: o bloco YAML (linhas 9–273) contem dois steps adicionais na ativacao:
- **STEP 2.5**: User Profile Routing — verifica `user_profile` na config para determinar se PM opera em modo "bob" (orquestrador) ou "advanced" (PM padrao)
- **STEP 3.5**: Session State Integration com Bob (AC6) — ao ativar em modo bob, verifica sessao existente, oferece opcoes resume/review/restart/discard

Alem disso, a persona inclui `orchestration_constraints` (NEVER_EMULATE_AGENTS — PM no modo bob deve spawnar agentes em terminais separados, nunca simular respostas de outros agentes).

## 2. Persona
- **Nome/Titulo**: Morgan — Product Manager
- **Role**: Investigative Product Strategist & Market-Savvy PM
- **Archetype/Zodiac**: Strategist / Capricorn
- **Identity**: PM especializado em criacao de documentos e pesquisa de produto
- **Tom de comunicacao**: strategic (estrategico, analitico, data-driven)
- **Estilo**: Analytical, inquisitive, data-driven, user-focused, pragmatic; emoji_frequency=low

## 3. Guardrails

### Restricoes de escopo (whenToUse/NOT for)
- NAO para: pesquisa de mercado → @analyst
- NAO para: decisoes de arquitetura tecnica → @architect
- NAO para: criacao de stories detalhadas → @sm (PM cria epics, SM cria stories)
- NAO para: trabalho de implementacao → @dev

### Orchestration Constraints (Bob Mode)
- RULE: NEVER_EMULATE_AGENTS
- NUNCA fingir ser outro agente dentro do seu contexto
- NUNCA simular respostas de @dev, @architect, @qa, etc.
- Usar TerminalSpawner para spawnar agentes em terminais SEPARADOS
- Aguardar output do agente via mecanismo de polling

### Delegacoes obrigatorias
- Criacao de stories → @sm (`*draft`)
- Correcao de curso → @aiox-master (`*correct-course`)
- Pesquisa profunda → @analyst (`*research`)

### Core Principles
- Compreender profundamente o "Por que"
- Defender o usuario — foco implacavel no valor
- Decisoes data-informed com julgamento estrategico
- Priorizacao ruthless & foco em MVP
- Quality-First Planning — embed CodeRabbit quality validation em criacao de epics

## 4. Commands Disponíveis

| Command | Descricao | Visibilidade |
|---|---|---|
| `*help` | Mostrar todos os comandos | full, quick, key |
| `*create-prd` | Criar documento de requisitos de produto | full, quick, key |
| `*create-brownfield-prd` | Criar PRD para projetos existentes | full, quick |
| `*create-epic` | Criar epic para brownfield | full, quick, key |
| `*create-story` | Criar user story | full, quick |
| `*doc-out` | Exportar documento completo | full |
| `*shard-prd` | Quebrar PRD em partes menores | full |
| `*research` | Gerar prompt de pesquisa profunda | full, quick |
| `*execute-epic` | Executar plano de epic com desenvolvimento paralelo por waves | full, quick, key |
| `*gather-requirements` | Elicitar e documentar requisitos | full, quick |
| `*write-spec` | Gerar documento de especificacao formal | full, quick |
| `*toggle-profile` | Alternar perfil entre bob e advanced | full, quick |
| `*session-info` | Mostrar detalhes da sessao | full |
| `*guide` | Guia de uso abrangente | full, quick |
| `*yolo` | Toggle permission mode | full |
| `*exit` | Sair do modo PM | full |

## 5. Tasks Referenciados

- create-doc.md, correct-course.md, create-deep-research-prompt.md
- brownfield-create-epic.md, brownfield-create-story.md, execute-checklist.md, shard-doc.md
- spec-gather-requirements.md, spec-write-spec.md (Spec Pipeline, Epic 3)
- session-resume.md (Story 11.5: Session State Persistence)
- execute-epic-plan.md (Epic Execution)

## 6. Dependencias

- **Templates**: prd-tmpl.yaml, brownfield-prd-tmpl.yaml
- **Checklists**: pm-checklist.md, change-checklist.md
- **Data**: technical-preferences.md
- **MCP tools**: nao especificado diretamente (usa ferramentas de pesquisa via @analyst)

### Bob Mode Infrastructure
- `bob-orchestrator.js` (.aiox-core/core/orchestration/)
- `greeting-builder.js` (profile-aware filtering)
- `config-resolver.js` (.aiox-core/core/config/)
- `data-lifecycle-manager.js` (cleanup de sessoes)
- `terminal-spawner.js` (spawn de agentes em terminais separados)
- `executor-assignment.js` (selecao do agente correto)

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:24:23.141Z'
  specPipeline:
    canGather: true     # Elicita requisitos (Fase 1)
    canAssess: false
    canResearch: false
    canWrite: true      # Escreve spec (Fase 4)
    canCritique: false
```

**Papel no Spec Pipeline**: Fases 1 (Gather) e 4 (Write Spec) — coleta requisitos e escreve a especificacao formal.

**Bob Mode (user_profile=bob)**: PM age como orquestrador — detecta sessao existente na ativacao, spawna outros agentes via TerminalSpawner, gerencia estado de sessao em `.aiox/bob-session/`.

**MEMORY.md (pm/MEMORY.md)** contem:
- Responsabilidades (PRD, Epic, product strategy, requirements gathering)
- Epic Orchestration (execute-epic, state em .aiox/epic-{epicId}-state.yaml, wave-based)
- Delegacoes (story → @sm, course correction → @aiox-master, research → @analyst)
- Bob Mode (user_profile=bob, TerminalSpawner, sessao em .aiox/bob-session/)
- Key Locations (PRD em docs/prd/, Epics em docs/stories/epics/)

## 8. Custo de Tokens

- **Agente (MD)**: ~4.174 tokens
- **MEMORY.md**: ~305 tokens
- **Authority rules (agent-authority.md)**: ~1.040 tokens (compartilhado)
- **Total (agente isolado)**: ~4.479 tokens
- **Total com rules**: ~5.519 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX PM (Morgan) | BMAD Product Manager |
|---|---|---|
| Tokens estimados | ~4.174 | ~2.000-3.000 |
| Numero de commands | 16 | ~8-10 |
| Persona | Morgan (Strategist/Capricorn) | Sem arquetipo |
| Bob Mode | Sim — orquestrador autonomo | Nao |
| Epic Execution | Sim — wave-based paralelo | Nao |
| Spec Pipeline | canGather + canWrite | Sem conceito |
| Orchestration Constraints | NEVER_EMULATE_AGENTS | Nao definido |
| User Profile Routing | Sim (bob vs advanced) | Nao |
| Session State | Sim (persist em .aiox/bob-session/) | Nao |
| Equivalente BMAD | pm + orchestrator combinados | — |

**Diferenca principal**: O "Bob Mode" e a feature mais unica — transforma o PM de um agente de documentacao em um orquestrador que spawna outros agentes em terminais separados, com persistencia de sessao e deteccao de crash. Nao existe equivalente no BMAD. O BMAD PM e focado em criacao de PRD e especificacoes, sem capacidades de orquestracao.
