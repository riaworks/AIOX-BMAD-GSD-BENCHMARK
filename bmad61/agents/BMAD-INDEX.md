# Índice de Agentes BMM — BMAD v6.1

**Data da análise:** 2026-03-13
**Versão:** BMAD Method v6.1.0
**Módulo:** BMM (BMAD Method Module) + Core

---

## Agentes Analisados

| Agente | Nome | Módulo | Linhas Source | Linhas Compilado | Tokens Ativação | Sidecar | Report |
|--------|------|--------|---------------|-----------------|-----------------|---------|--------|
| bmad-master | BMad Master | core | 30 | 56 | ~800 | não | [BMAD-bmad-master.md](./BMAD-bmad-master.md) |
| analyst | Mary | bmm | 43 | 78 | ~1.000 | não | [BMAD-analyst.md](./BMAD-analyst.md) |
| architect | Winston | bmm | 29 | 58 | ~750 | não | [BMAD-architect.md](./BMAD-architect.md) |
| dev | Amelia | bmm | 38 | 69 | ~950 | não | [BMAD-dev.md](./BMAD-dev.md) |
| pm | John | bmm | 44 | 72 | ~1.000 | não | [BMAD-pm.md](./BMAD-pm.md) |
| qa | Quinn | bmm | 58 | 92 | ~1.200 | não | [BMAD-qa.md](./BMAD-qa.md) |
| sm | Bob | bmm | 37 | 70 | ~950 | não | [BMAD-sm.md](./BMAD-sm.md) |
| tech-writer | Paige | bmm | 46 | 70 | ~1.500 | SIM | [BMAD-tech-writer.md](./BMAD-tech-writer.md) |
| ux-designer | Sally | bmm | 27 | 57 | ~750 | não | [BMAD-ux-designer.md](./BMAD-ux-designer.md) |
| quick-flow-solo-dev | Barry | bmm | 36 | 69 | ~900 | não | [BMAD-quick-flow-solo-dev.md](./BMAD-quick-flow-solo-dev.md) |

**Totais:**
- Source: 388 linhas / 10 agentes
- Compilado: 691 linhas / 10 agentes
- Expansão média por compilação: **78%** (source → compiled)

---

## Mapa de Comandos por Agente

| Cmd | Ação | analyst | architect | dev | pm | qa | sm | tech-writer | ux-designer | quick-flow | bmad-master |
|-----|------|---------|-----------|-----|----|----|-----|------------|-------------|------------|-------------|
| MH | Menu Help | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| CH | Chat | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| PM | Party Mode | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| DA | Dismiss | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| BP | Brainstorm | ✓ | | | | | | | | | |
| MR | Market Research | ✓ | | | | | | | | | |
| DR | Domain Research | ✓ | | | | | | | | | |
| TR | Technical Research | ✓ | | | | | | | | | |
| CB | Create Brief | ✓ | | | | | | | | | |
| DP | Document Project | ✓ | | | | | | ✓ | | | |
| CA | Create Architecture | | ✓ | | | | | | | | |
| IR | Impl. Readiness | | ✓ | | ✓ | | | | | | |
| DS | Dev Story | | | ✓ | | | | | | | |
| CR | Code Review | | | ✓ | | | | | | ✓ | |
| CP | Create PRD | | | | ✓ | | | | | | |
| VP | Validate PRD | | | | ✓ | | | | | | |
| EP | Edit PRD | | | | ✓ | | | | | | |
| CE | Create Epics/Stories | | | | ✓ | | | | | | |
| CC | Course Correction | | | | ✓ | | ✓ | | | | |
| QA | QA Automate | | | | | ✓ | | | | | |
| SP | Sprint Planning | | | | | | ✓ | | | | |
| CS | Create Story | | | | | | ✓ | | | | |
| ER | Epic Retrospective | | | | | | ✓ | | | | |
| WD | Write Document | | | | | | | ✓ | | | |
| US | Update Standards | | | | | | | ✓ | | | |
| MG | Mermaid Generate | | | | | | | ✓ | | | |
| VD | Validate Doc | | | | | | | ✓ | | | |
| EC | Explain Concept | | | | | | | ✓ | | | |
| CU | Create UX | | | | | | | | ✓ | | |
| QS | Quick Spec | | | | | | | | | ✓ | |
| QD | Quick Dev | | | | | | | | | ✓ | |
| QQ | Quick Dev New | | | | | | | | | ✓ | |
| LT | List Tasks | | | | | | | | | | ✓ |
| LW | List Workflows | | | | | | | | | | ✓ |

---

## Tipos de Handler por Agente

| Agente | exec | workflow | action | data | Observação |
|--------|------|----------|--------|------|-----------|
| analyst | ✓ | ✓ | | ✓ | Data para brainstorming template |
| architect | ✓ | | | | Apenas exec |
| dev | | ✓ | | | Apenas workflow |
| pm | ✓ | ✓ | | | Mix exec+workflow |
| qa | | ✓ | | | Apenas workflow |
| sm | | ✓ | | ✓ | Data para agent-manifest.csv |
| tech-writer | | ✓ | ✓ | | Action inline para 5 comandos |
| ux-designer | ✓ | | | | Apenas exec |
| quick-flow-solo-dev | ✓ | ✓ | | | Mix exec+workflow |
| bmad-master | | | ✓ | | Action inline para LT e LW |

---

## Agentes com Critical Actions

| Agente | Qtd Critical Actions | Impacto na Ativação |
|--------|---------------------|-------------------|
| dev | 7 (mais críticas) | Steps 4-11 antes do greeting |
| qa | 4 | Steps 4-7 antes do greeting |
| bmad-master | 1 | Step 4 (duplica hint de /bmad-help) |
| analyst | 0 | Ativação padrão de 8 steps |
| architect | 0 | Ativação padrão de 8 steps |
| pm | 0 | Ativação padrão de 8 steps |
| sm | 0 | Ativação padrão de 8 steps |
| tech-writer | 0 | Ativação padrão de 8 steps |
| ux-designer | 0 | Ativação padrão de 8 steps |
| quick-flow-solo-dev | 0 | Ativação padrão de 8 steps |

---

## Sidecars

| Agente | Sidecar | Path | Conteúdo |
|--------|---------|------|----------|
| tech-writer | documentation-standards.md | `_bmad/_memory/tech-writer-sidecar/` | Padrões CommonMark + regras customizáveis pelo usuário |
| (storyteller — módulo CIS) | story-preferences.md + stories-told.md | `_bmad/_memory/storyteller-sidecar/` | Preferências de narrativa e log de histórias |

---

## Resumo de Classificação

Todos os 10 agentes analisados são classificados como **PROMPT ENGINEERING**:

- São arquivos Markdown com XML embutido em bloco de código
- Não executam código — são instruções para LLMs
- O "compilador" é um gerador de texto estruturado, não um compilador de código
- A lógica de execução reside no LLM que interpreta as instruções XML
- A "IA" está no design dos prompts, handlers, e na hierarquia de ativação
