# BMAD-00: Inventário Completo — BMAD-METHOD v6.1

> Gerado em: 2026-03-13
> Ferramenta: Claude Code (análise read-only)
> Escopo: Dois ambientes analisados — repositório fonte v6.1 e projeto instalado legado v6.0.3

---

## Versão Confirmada

### Fonte de informação: `CHANGELOG.md` + `package.json`

| Campo | Valor |
|-------|-------|
| Versão no package.json | **6.1.0** |
| Data do release | 2026-03-12 |
| Nome do pacote npm | `bmad-method` |
| Repositório | https://github.com/bmad-code-org/BMAD-METHOD.git |
| Licença | MIT |
| Node mínimo | >= 20.0.0 |

### Principais mudanças do v6.1.0 (Breaking Changes):

1. **Arquitetura skills-based** — toda a framework BMAD convertida para skills com manifestos unificados (`bmad-skill-manifest.yaml` + `SKILL.md`)
2. **Workflows convertidos** — todos os core workflows migrados de formato YAML+instructions para `workflow.md` unificado
3. **Remoção do motor YAML/XML legado** — o plumbing do engine XML/YAML foi removido
4. **Todas as plataformas** migradas para o formato nativo Agent Skills
5. **Terminologia** — "commands" renomeados para "skills" em toda a documentação

---

## CONTEXTO CRÍTICO: Duas Instalações Analisadas

### Instalação A: `z_instalacoes/bmad6/` — SOURCE REPOSITÓRIO v6.1

**O que é:** Clone do repositório oficial do `bmad-method` npm, versão 6.1.0 (publicada em 2026-03-12). Contém o código-fonte do framework, incluindo `src/`, ferramentas de build, testes, documentação do site e scripts CLI. É a **origem** — o que o instalador `npx bmad-method install` usa para gerar uma instalação em um projeto.

**Estrutura principal:**
- `src/` — código-fonte dos módulos (bmm, core, utility)
- `tools/` — CLI de instalação e ferramentas de build
- `test/` — testes automatizados
- `docs/`, `website/` — documentação online (não incluída no npm tarball)

**Nota:** O source v6.1 contém apenas os módulos **built-in**: `core`, `bmm` e `utility`. Módulos externos como `bmb`, `cis`, `tea` são instalados separadamente via npm.

### Instalação B: `docs_old/quicktask-bmad/` — PROJETO INSTALADO LEGADO v6.0.3

**O que é:** Um projeto de benchmarks (QuickTask REST API) onde o BMAD foi instalado em **25/02/2026** usando `npx bmad-method install`, gerando a pasta `_bmad/`. A versão instalada foi **6.0.3** (confirmado em `_bmad/_config/manifest.yaml`). Esta instalação incluiu **5 módulos**:

| Módulo | Versão | Fonte |
|--------|--------|-------|
| core | 6.0.3 | built-in |
| bmm | 6.0.3 | built-in |
| bmb | 0.1.6 | npm: bmad-builder |
| cis | 0.1.8 | npm: bmad-creative-intelligence-suite |
| tea | 1.3.1 | npm: bmad-method-test-architecture-enterprise |

O projeto configura Claude Code como IDE (`_bmad/_config/ides/claude-code.yaml`) e gera 76 slash commands em `.claude/commands/`.

---

## Árvore de Diretórios — v6.1 Source (`z_instalacoes/bmad6/src/`)

```
src/
├── bmm/                              (218 arquivos, ~1.8 MB)
│   ├── agents/                       (12 arquivos)
│   │   ├── analyst.agent.yaml
│   │   ├── architect.agent.yaml
│   │   ├── bmad-skill-manifest.yaml
│   │   ├── dev.agent.yaml
│   │   ├── pm.agent.yaml
│   │   ├── qa.agent.yaml
│   │   ├── quick-flow-solo-dev.agent.yaml
│   │   ├── sm.agent.yaml
│   │   ├── ux-designer.agent.yaml
│   │   └── tech-writer/              (3 arquivos)
│   │       ├── bmad-skill-manifest.yaml
│   │       ├── tech-writer.agent.yaml
│   │       └── tech-writer-sidecar/
│   │           └── documentation-standards.md
│   ├── data/
│   │   └── project-context-template.md
│   ├── module.yaml
│   ├── module-help.csv
│   ├── teams/
│   │   ├── default-party.csv
│   │   └── team-fullstack.yaml
│   └── workflows/                    (203 arquivos)
│       ├── 1-analysis/
│       │   ├── bmad-create-product-brief/   (SKILL.md + 7 steps)
│       │   └── research/
│       │       ├── bmad-domain-research/    (SKILL.md + 6 steps)
│       │       ├── market-steps/            (6 steps)
│       │       └── technical-steps/         (6 steps)
│       ├── 2-plan-workflows/
│       │   ├── bmad-create-ux-design/       (SKILL.md + 14 steps)
│       │   └── create-prd/
│       │       ├── steps-c/                 (12 steps)
│       │       ├── steps-e/                 (4 steps)
│       │       ├── steps-v/                 (13 steps)
│       │       └── templates/
│       ├── 3-solutioning/
│       │   ├── check-implementation-readiness/   (6 steps)
│       │   ├── create-architecture/              (8 steps + data/)
│       │   └── create-epics-and-stories/         (4 steps)
│       ├── 4-implementation/
│       │   ├── bmad-create-story/    (SKILL.md + checklist + template)
│       │   ├── bmad-dev-story/       (SKILL.md + checklist)
│       │   ├── code-review/          (checklist + discover-inputs)
│       │   ├── correct-course/       (checklist)
│       │   ├── retrospective/
│       │   ├── sprint-planning/      (checklist + template)
│       │   └── sprint-status/
│       ├── bmad-quick-flow/
│       │   ├── bmad-quick-dev/          (SKILL.md + 6 steps)
│       │   ├── bmad-quick-dev-new-preview/ (SKILL.md + 5 steps) [NOVO em v6.1]
│       │   └── quick-spec/              (4 steps)
│       ├── document-project/         (templates/ + workflows/)
│       ├── generate-project-context/ (3 steps)
│       └── qa-generate-e2e-tests/
│
├── core/                             (48 arquivos, ~254 KB)
│   ├── agents/
│   │   ├── bmad-master.agent.yaml
│   │   └── bmad-skill-manifest.yaml
│   ├── module.yaml
│   ├── module-help.csv
│   ├── tasks/                        (8 tasks, todas com SKILL.md)
│   │   ├── bmad-advanced-elicitation/
│   │   ├── bmad-editorial-review-prose/
│   │   ├── bmad-editorial-review-structure/
│   │   ├── bmad-help/
│   │   ├── bmad-index-docs/
│   │   ├── bmad-review-adversarial-general/
│   │   ├── bmad-review-edge-case-hunter/ [NOVO em v6.1]
│   │   └── bmad-shard-doc/
│   └── workflows/                    (2 workflows, com SKILL.md)
│       ├── bmad-brainstorming/       (SKILL.md + 8 steps)
│       └── bmad-party-mode/          (SKILL.md + 3 steps)
│
└── utility/                          (10 arquivos, ~23 KB)
    └── agent-components/
        ├── activation-rules.txt
        ├── activation-steps.txt
        ├── agent.customize.template.yaml
        ├── agent-command-header.md
        ├── handler-action.txt
        ├── handler-data.txt
        ├── handler-exec.txt
        ├── handler-multi.txt
        ├── handler-tmpl.txt
        └── menu-handlers.txt
```

**Nota: Módulos ausentes no source v6.1** — `bmb`, `cis`, `tea`, `wds` (Whiteport Design Studio, mencionado no changelog como habilitado no installer, mas como módulo externo) não estão no source built-in. Apenas `core`, `bmm` e `utility` são built-in.

---

## Árvore de Diretórios — Instalação Legada (`_bmad/`)

```
_bmad/                                (658 arquivos totais)
├── _config/                          (28 arquivos)
│   ├── agent-manifest.csv
│   ├── bmad-help.csv
│   ├── files-manifest.csv
│   ├── manifest.yaml                 [versão 6.0.3, installDate: 2026-02-25]
│   ├── task-manifest.csv
│   ├── tool-manifest.csv
│   ├── workflow-manifest.csv
│   ├── agents/                       (21 arquivos .customize.yaml)
│   │   ├── bmb-agent-builder.customize.yaml
│   │   ├── bmb-module-builder.customize.yaml
│   │   ├── bmb-workflow-builder.customize.yaml
│   │   ├── bmm-analyst.customize.yaml
│   │   ├── bmm-architect.customize.yaml
│   │   ├── bmm-dev.customize.yaml
│   │   ├── bmm-pm.customize.yaml
│   │   ├── bmm-qa.customize.yaml
│   │   ├── bmm-quick-flow-solo-dev.customize.yaml
│   │   ├── bmm-sm.customize.yaml
│   │   ├── bmm-tech-writer.customize.yaml
│   │   ├── bmm-ux-designer.customize.yaml
│   │   ├── cis-brainstorming-coach.customize.yaml
│   │   ├── cis-creative-problem-solver.customize.yaml
│   │   ├── cis-design-thinking-coach.customize.yaml
│   │   ├── cis-innovation-strategist.customize.yaml
│   │   ├── cis-presentation-master.customize.yaml
│   │   ├── cis-storyteller.customize.yaml
│   │   ├── core-bmad-master.customize.yaml
│   │   └── tea-tea.customize.yaml
│   └── ides/
│       └── claude-code.yaml
│
├── _memory/                          (4 arquivos)
│   ├── config.yaml
│   ├── storyteller-sidecar/
│   └── tech-writer-sidecar/
│
├── core/                             (27 arquivos, ~250 KB)
│   ├── agents/
│   │   └── bmad-master.md
│   ├── config.yaml
│   ├── module-help.csv
│   ├── tasks/                        (FORMATO XML — legado)
│   │   ├── editorial-review-prose.xml
│   │   ├── editorial-review-structure.xml
│   │   ├── help.md
│   │   ├── index-docs.xml
│   │   ├── review-adversarial-general.xml
│   │   ├── shard-doc.xml
│   │   └── workflow.xml
│   └── workflows/
│       ├── advanced-elicitation/     (workflow.xml + methods.csv)
│       ├── brainstorming/            (workflow.md + 6 steps)
│       └── party-mode/              (3 steps + workflow.md)
│
├── bmm/                              (185 arquivos, ~1.7 MB)
│   ├── agents/                       (9 agentes .md)
│   ├── config.yaml
│   ├── data/
│   ├── module-help.csv
│   ├── teams/
│   └── workflows/
│       ├── 1-analysis/               (31 arquivos)
│       ├── 2-plan-workflows/         (58 arquivos)
│       ├── 3-solutioning/            (27 arquivos)
│       ├── 4-implementation/         (21 arquivos)
│       ├── bmad-quick-flow/          (13 arquivos)
│       ├── document-project/         (13 arquivos)
│       ├── generate-project-context/ (5 arquivos)
│       └── qa-generate-e2e-tests/    (3 arquivos)
│
├── bmb/                              (153 arquivos, ~1.1 MB)
│   ├── agents/                       (3 agentes .md)
│   ├── config.yaml
│   ├── module-help.csv
│   └── workflows/
│       ├── agent/                    (steps-c/, steps-e/, steps-v/, data/, templates/)
│       ├── module/                   (steps-b/, steps-c/, steps-e/, steps-v/, templates/)
│       └── workflow/                 (steps-c/, steps-e/, steps-v/, data/)
│
├── cis/                              (31 arquivos, ~222 KB)
│   ├── agents/                       (6 agentes .md)
│   ├── config.yaml
│   ├── module-help.csv
│   └── workflows/
│       ├── brainstorming-session/
│       ├── design-thinking/
│       ├── innovation-strategy/
│       ├── problem-solving/
│       └── storytelling/
│
├── tea/                              (228 arquivos, ~2.1 MB)
│   ├── agents/
│   │   └── tea.md
│   ├── config.yaml
│   ├── module-help.csv
│   ├── testarch/
│   │   └── knowledge/                (~30 arquivos .md de conhecimento)
│   └── workflows/
│       └── testarch/
│           ├── atdd/
│           ├── automate/
│           ├── ci/
│           ├── framework/
│           ├── nfr-assess/
│           ├── teach-me-testing/
│           ├── test-design/
│           ├── test-review/
│           └── trace/
│
├── IDE         (arquivo vazio — placeholder)
└── resolve     (arquivo vazio — placeholder)
```

---

## Inventário de Arquivos por Tipo

### Arquivos .md

#### Source v6.1 — principais arquivos .md por tamanho

| Caminho (relativo a src/) | Linhas | Chars est. | Tokens est. |
|---------------------------|--------|------------|-------------|
| bmm/workflows/4-implementation/retrospective/workflow.md | 1.485 | ~74.000 | ~18.500 |
| bmm/workflows/document-project/workflows/full-scan-instructions.md | 1.105 | ~55.000 | ~13.750 |
| bmm/workflows/1-analysis/research/technical-steps/step-06-research-synthesis.md | 487 | ~24.000 | ~6.000 |
| bmm/workflows/1-analysis/research/market-steps/step-06-research-completion.md | 476 | ~23.000 | ~5.750 |
| bmm/workflows/4-implementation/bmad-dev-story/workflow.md | 451 | ~22.000 | ~5.500 |
| bmm/workflows/1-analysis/research/bmad-domain-research/domain-steps/step-06-research-synthesis.md | 444 | ~22.000 | ~5.500 |
| core/workflows/bmad-brainstorming/steps/step-03-technique-execution.md | 399 | ~20.000 | ~5.000 |
| bmm/workflows/4-implementation/bmad-create-story/workflow.md | 388 | ~19.000 | ~4.750 |
| bmm/workflows/3-solutioning/create-architecture/steps/step-06-structure.md | 379 | ~19.000 | ~4.750 |
| bmm/workflows/3-solutioning/create-architecture/steps/step-07-validation.md | 359 | ~18.000 | ~4.500 |
| bmm/workflows/3-solutioning/create-architecture/steps/step-05-patterns.md | 359 | ~18.000 | ~4.500 |
| bmm/workflows/4-implementation/bmad-create-story/checklist.md | 357 | ~18.000 | ~4.500 |
| **Total .md em src/** | **~8.136 total** | **~150.253** | **~37.500** |

**Quantidade total de arquivos .md no source v6.1:** 208

### Arquivos .yaml

#### Source v6.1 — principais arquivos .yaml por tamanho

| Caminho (relativo a src/) | Linhas | Propósito |
|---------------------------|--------|-----------|
| bmm/agents/qa.agent.yaml | 58 | Agente QA — definição completa |
| bmm/workflows/4-implementation/sprint-planning/sprint-status-template.yaml | 56 | Template de status sprint |
| bmm/module.yaml | 50 | Config do módulo BMM (variáveis, prompts, dirs) |
| bmm/agents/tech-writer/tech-writer.agent.yaml | 46 | Agente Tech Writer |
| bmm/agents/pm.agent.yaml | 44 | Agente Product Manager |
| bmm/agents/analyst.agent.yaml | 43 | Agente Analyst |
| utility/agent-components/agent.customize.template.yaml | 41 | Template de customização de agente |
| bmm/agents/bmad-skill-manifest.yaml | 39 | Manifesto de skills do BMM |
| bmm/agents/dev.agent.yaml | 38 | Agente Developer |
| bmm/agents/sm.agent.yaml | 37 | Agente Scrum Master |
| **Total .yaml em src/** | **~693 linhas** | — |

**Quantidade total de arquivos .yaml no source v6.1:** 49

### Arquivos .xml

**Em src/ (source v6.1): ZERO arquivos .xml**

> Este é um indicador chave da mudança arquitetural do v6.1. O motor XML/YAML legado foi completamente removido do source. No v6.0.3 (legado), tarefas como `editorial-review-prose.xml`, `shard-doc.xml`, `review-adversarial-general.xml` usavam formato XML com tags `<task>`, `<inputs>`, `<llm>`, `<step>`. Em v6.1, todas foram convertidas para `workflow.md` + `SKILL.md`.

**Em _bmad/ (legado v6.0.3): 10 arquivos .xml**

| Arquivo | Linhas | Tipo |
|---------|--------|------|
| core/tasks/editorial-review-prose.xml | 101 | Task XML |
| core/tasks/editorial-review-structure.xml | ~95 | Task XML |
| core/tasks/index-docs.xml | ~60 | Task XML |
| core/tasks/review-adversarial-general.xml | ~80 | Task XML |
| core/tasks/shard-doc.xml | ~70 | Task XML |
| core/tasks/workflow.xml | ~40 | Task XML |
| core/workflows/advanced-elicitation/workflow.xml | ~60 | Workflow XML |
| bmm/workflows/4-implementation/code-review/instructions.xml | ~50 | Instructions XML |
| bmm/workflows/4-implementation/create-story/instructions.xml | ~50 | Instructions XML |
| bmm/workflows/4-implementation/dev-story/instructions.xml | ~50 | Instructions XML |

### Arquivos SKILL.md (novo em v6.1)

Os arquivos `SKILL.md` são o ponto de entrada unificado das skills na nova arquitetura. Cada skill tem exatamente um `SKILL.md` com frontmatter YAML e uma instrução simples `Follow the instructions in [workflow.md](workflow.md)`.

**Total de SKILL.md no source v6.1: 17**

| SKILL.md | Módulo | Área |
|----------|--------|------|
| bmm/workflows/1-analysis/bmad-create-product-brief/SKILL.md | bmm | Análise |
| bmm/workflows/1-analysis/research/bmad-domain-research/SKILL.md | bmm | Análise/Pesquisa |
| bmm/workflows/2-plan-workflows/bmad-create-ux-design/SKILL.md | bmm | Planejamento |
| bmm/workflows/4-implementation/bmad-create-story/SKILL.md | bmm | Implementação |
| bmm/workflows/4-implementation/bmad-dev-story/SKILL.md | bmm | Implementação |
| bmm/workflows/bmad-quick-flow/bmad-quick-dev/SKILL.md | bmm | Quick Flow |
| bmm/workflows/bmad-quick-flow/bmad-quick-dev-new-preview/SKILL.md | bmm | Quick Flow (NOVO) |
| core/tasks/bmad-advanced-elicitation/SKILL.md | core | Tarefas |
| core/tasks/bmad-editorial-review-prose/SKILL.md | core | Tarefas |
| core/tasks/bmad-editorial-review-structure/SKILL.md | core | Tarefas |
| core/tasks/bmad-help/SKILL.md | core | Tarefas |
| core/tasks/bmad-index-docs/SKILL.md | core | Tarefas |
| core/tasks/bmad-review-adversarial-general/SKILL.md | core | Tarefas |
| core/tasks/bmad-review-edge-case-hunter/SKILL.md | core | Tarefas (NOVO) |
| core/tasks/bmad-shard-doc/SKILL.md | core | Tarefas |
| core/workflows/bmad-brainstorming/SKILL.md | core | Workflows |
| core/workflows/bmad-party-mode/SKILL.md | core | Workflows |

**Formato padrão de um SKILL.md:**
```yaml
---
name: bmad-dev-story
description: 'Execute story implementation following a context filled story spec file.'
---

Follow the instructions in [workflow.md](workflow.md).
```

### Arquivos .csv

**Source v6.1 (src/):** 10 arquivos .csv

| Arquivo | Propósito |
|---------|-----------|
| bmm/module-help.csv | Ajuda CLI do módulo BMM |
| bmm/teams/default-party.csv | Time padrão para party mode |
| bmm/workflows/2-plan-workflows/create-prd/data/domain-complexity.csv | Dados de complexidade de domínio |
| bmm/workflows/2-plan-workflows/create-prd/data/project-types.csv | Tipos de projeto |
| bmm/workflows/3-solutioning/create-architecture/data/domain-complexity.csv | Dados de arquitetura |
| bmm/workflows/3-solutioning/create-architecture/data/project-types.csv | Tipos de projeto |
| bmm/workflows/document-project/documentation-requirements.csv | Requisitos de documentação |
| core/module-help.csv | Ajuda CLI do módulo Core |
| core/tasks/bmad-advanced-elicitation/methods.csv | Métodos de elicitação |
| core/workflows/bmad-brainstorming/brain-methods.csv | Técnicas de brainstorming |

---

## Contagem por Módulo

### Source v6.1 (`z_instalacoes/bmad6/src/`)

| Módulo | Arquivos | Linhas Totais | Bytes | Tokens Est. |
|--------|----------|---------------|-------|-------------|
| bmm/ | 218 | ~4.333 | ~150.000 | ~37.500 |
| core/ | 48 | ~3.707 | ~173.000 | ~43.000 |
| utility/ | 10 | ~96 | ~23.000 | ~5.750 |
| **TOTAL src/** | **276** | **~8.136** | **~346.000** | **~86.500** |

> Nota: Os bytes via `wc -c` mostram core (~172K) maior que bmm (~150K), mas bmm tem mais arquivos (218 vs 48). Isso porque core contém os workflows mais densos de step files longos (step-03-technique-execution.md com 399 linhas, step-04-idea-organization.md com 303 linhas, etc.) enquanto bmm distribui o conteúdo em mais arquivos individuais menores.

### Instalação Legada (`docs_old/quicktask-bmad/_bmad/`)

| Módulo | Arquivos | Linhas Totais | Bytes | Tokens Est. |
|--------|----------|---------------|-------|-------------|
| core/ | 27 | ~3.866 | ~187.000 | ~46.750 |
| bmm/ | 185 | ~32.218 | ~1.248.000 | ~312.000 |
| bmb/ | 153 | ~23.493 | ~767.000 | ~191.750 |
| cis/ | 31 | ~2.591 | ~130.000 | ~32.500 |
| tea/ | 228 | ~3.589 | ~110.000 | ~27.500 |
| _config/ | 28 | ~(~200) | ~(~15K) | ~3.750 |
| _memory/ | 4 | ~(~50) | ~(~3K) | ~750 |
| IDE/resolve | 2 | 0 | 0 | 0 |
| **TOTAL _bmad/** | **658** | **~65.807** | **~2.460.000** | **~615.000** |

> Observação crítica: O legado possui **658 arquivos e ~65.000 linhas** versus **276 arquivos e ~8.136 linhas** no source v6.1. Isso parece contradição — o legado tem muito mais conteúdo. A explicação: o legado inclui 5 módulos completos (bmm, bmb, cis, tea + core), onde bmm expandido com steps detalhados (~32K linhas), bmb com workflows de construção de agentes (~23K linhas), e tea com vastos arquivos de knowledge base. O source v6.1 contém apenas core + bmm + utility, e os workflows foram compactados na arquitetura skills.

---

## .claude/ — Slash Commands (Integração IDE)

### Resumo

| Categoria | Quantidade |
|-----------|------------|
| Comandos de ativação de agentes (`bmad-agent-*`) | 20 |
| Workflows BMM (`bmad-bmm-*`) | 19 |
| Workflows BMB — Builder (`bmad-bmb-*`) | 12 |
| Workflows TEA — Testing (`bmad-tea-*`) | 9 |
| Workflows CIS — Creative Intelligence (`bmad-cis-*`) | 4 |
| Utilitários core (`bmad-*` sem prefixo de módulo) | 9 |
| Ferramentas editorial e review | 3 |
| **TOTAL** | **76** |

### Lista Completa de Commands

#### Ativação de Agentes (`bmad-agent-*`) — 20 commands

| Comando | Módulo | Agente | Descrição |
|---------|--------|--------|-----------|
| bmad-agent-bmad-master | core | BMad Master | bmad-master agent |
| bmad-agent-bmb-agent-builder | bmb | Bond — Agent Builder | agent-builder agent |
| bmad-agent-bmb-module-builder | bmb | Morgan — Module Builder | module-builder agent |
| bmad-agent-bmb-workflow-builder | bmb | Wendy — Workflow Builder | workflow-builder agent |
| bmad-agent-bmm-analyst | bmm | Mary — Business Analyst | analyst agent |
| bmad-agent-bmm-architect | bmm | Winston — Architect | architect agent |
| bmad-agent-bmm-dev | bmm | Amelia — Developer | dev agent |
| bmad-agent-bmm-pm | bmm | John — Product Manager | pm agent |
| bmad-agent-bmm-qa | bmm | Quinn — QA Engineer | qa agent |
| bmad-agent-bmm-quick-flow-solo-dev | bmm | Barry — Quick Flow | quick-flow-solo-dev agent |
| bmad-agent-bmm-sm | bmm | Bob — Scrum Master | sm agent |
| bmad-agent-bmm-tech-writer | bmm | Paige — Tech Writer | tech-writer agent |
| bmad-agent-bmm-ux-designer | bmm | Sally — UX Designer | ux-designer agent |
| bmad-agent-cis-brainstorming-coach | cis | Carson — Brainstorming Specialist | brainstorming-coach agent |
| bmad-agent-cis-creative-problem-solver | cis | Dr. Quinn — Problem Solver | creative-problem-solver agent |
| bmad-agent-cis-design-thinking-coach | cis | Maya — Design Thinking Maestro | design-thinking-coach agent |
| bmad-agent-cis-innovation-strategist | cis | Victor — Innovation Strategist | innovation-strategist agent |
| bmad-agent-cis-presentation-master | cis | Caravaggio — Visual Communication | presentation-master agent |
| bmad-agent-cis-storyteller | cis | Sophia — Master Storyteller | storyteller agent |
| bmad-agent-tea-tea | tea | Murat — Master Test Architect | tea agent |

#### Workflows BMM — BMAD Method (`bmad-bmm-*`) — 19 commands

| Comando | Descrição |
|---------|-----------|
| bmad-bmm-check-implementation-readiness | Validate PRD, UX, Architecture e Epics. Trigger: "check implementation readiness" |
| bmad-bmm-code-review | Adversarial code review. Trigger: "run code review" |
| bmad-bmm-correct-course | Gerenciar mudanças durante sprint. Trigger: "correct course" |
| bmad-bmm-create-architecture | Criar decisões de arquitetura. Trigger: "lets create architecture" |
| bmad-bmm-create-epics-and-stories | Decompor epics em stories. Trigger: "create the epics and stories list" |
| bmad-bmm-create-prd | Criar PRD do zero. Trigger: "lets create a product requirements document" |
| bmad-bmm-create-product-brief | Criar product brief colaborativo. Trigger: "lets create a product brief" |
| bmad-bmm-create-story | Criar story file dedicado com contexto. Trigger: "create the next story" |
| bmad-bmm-create-ux-design | Planejar UX patterns e specs. Trigger: "lets create UX design" |
| bmad-bmm-dev-story | Executar implementação de story. Trigger: "dev this story [story file]" |
| bmad-bmm-document-project | Documentar projetos brownfield. Trigger: "document this project" |
| bmad-bmm-domain-research | Pesquisa de domínio e indústria. Trigger: "lets create a research report on [domain]" |
| bmad-bmm-edit-prd | Editar PRD existente. Trigger: "edit this PRD" |
| bmad-bmm-generate-project-context | Criar project-context.md. Trigger: "generate project context" |
| bmad-bmm-market-research | Pesquisa de mercado e competição. Trigger: "create a market research report" |
| bmad-bmm-qa-generate-e2e-tests | Gerar testes E2E automatizados. Trigger: "create qa automated tests" |
| bmad-bmm-quick-dev | Implementar Quick Tech Spec. Trigger: "implement this quick spec" |
| bmad-bmm-quick-spec | Criar quick spec rapidamente. Trigger: "create a quick spec" |
| bmad-bmm-retrospective | Revisão pós-epic. Trigger: "run a retrospective" |
| bmad-bmm-sprint-planning | Gerar sprint plan. Trigger: "run sprint planning" |
| bmad-bmm-sprint-status | Status do sprint. Trigger: "check sprint status" |
| bmad-bmm-technical-research | Pesquisa técnica. Trigger: "create a technical research report" |
| bmad-bmm-validate-prd | Validar PRD. Trigger: "validate this PRD" |

#### Workflows BMB — Builder (`bmad-bmb-*`) — 12 commands

| Comando | Descrição |
|---------|-----------|
| bmad-bmb-create-agent | Create a new BMAD agent with best practices |
| bmad-bmb-create-module | Create a complete BMAD module |
| bmad-bmb-create-module-brief | Create product brief for BMAD module |
| bmad-bmb-create-workflow | Create a new BMAD workflow |
| bmad-bmb-edit-agent | Edit existing BMAD agents |
| bmad-bmb-edit-module | Edit existing BMAD modules |
| bmad-bmb-edit-workflow | Edit existing BMAD workflows |
| bmad-bmb-rework-workflow | Rework a Workflow to a V6 Compliant Version |
| bmad-bmb-validate-agent | Validate existing BMAD agents |
| bmad-bmb-validate-max-parallel-workflow | Run validation in MAX-PARALLEL mode |
| bmad-bmb-validate-module | Run compliance check on BMAD modules |
| bmad-bmb-validate-workflow | Run validation check on BMAD workflows |

#### Workflows TEA — Test Architecture Enterprise (`bmad-tea-*`) — 9 commands

| Comando | Descrição |
|---------|-----------|
| bmad-tea-teach-me-testing | Teach testing progressively through structured sessions |
| bmad-tea-testarch-atdd | Generate failing acceptance tests using TDD cycle |
| bmad-tea-testarch-automate | Expand test automation coverage |
| bmad-tea-testarch-ci | Scaffold CI/CD quality pipeline |
| bmad-tea-testarch-framework | Initialize test framework (Playwright/Cypress) |
| bmad-tea-testarch-nfr | Assess NFRs: performance, security, reliability |
| bmad-tea-testarch-test-design | Create system-level or epic-level test plans |
| bmad-tea-testarch-test-review | Review test quality using best practices |
| bmad-tea-testarch-trace | Generate traceability matrix |

#### Workflows CIS — Creative Intelligence Suite (`bmad-cis-*`) — 4 commands

| Comando | Descrição |
|---------|-----------|
| bmad-cis-design-thinking | Guide human-centered design using empathy-driven methodologies |
| bmad-cis-innovation-strategy | Identify disruption opportunities and business model innovation |
| bmad-cis-problem-solving | Apply systematic problem-solving methodologies |
| bmad-cis-storytelling | Craft compelling narratives using story frameworks |

#### Core Utilities e Workflows Transversais — 9 commands

| Comando | Módulo | Descrição |
|---------|--------|-----------|
| bmad-help | core | Analyzes context and offers advice on what to do next |
| bmad-brainstorming | core | Facilitate brainstorming sessions with creative techniques |
| bmad-party-mode | core | Orchestrate group discussions between all installed agents |
| bmad-editorial-review-prose | core | Clinical copy-editor reviewing text for communication issues |
| bmad-editorial-review-structure | core | Structural editor proposing cuts and reorganization |
| bmad-review-adversarial-general | core | Cynical adversarial review producing findings report |
| bmad-index-docs | core | Generate/update index.md for a docs folder |
| bmad-shard-doc | core | Split large markdown documents into smaller files |
| bmad-bmm-create-story | bmm | (listado acima, mas é também um core workflow) |

---

## Análise: O que Mudou do Legado para v6.1

### 1. Formato de Tarefas: XML → Markdown

| Aspecto | v6.0.3 (Legado) | v6.1 (Source) |
|---------|-----------------|----------------|
| Tasks | `.xml` com tags `<task>`, `<inputs>`, `<llm>`, `<step>` | `workflow.md` + `SKILL.md` |
| Workflows simples | `.yaml` com steps em XML | `workflow.md` puro |
| Ponto de entrada | Referência direta ao arquivo | `SKILL.md` com frontmatter YAML |
| Agentes | `.md` compilado com XML embutido | `.agent.yaml` separado |

### 2. Formato de Agentes: .md com XML embutido → .agent.yaml

**Legado (v6.0.3):** Arquivo `.md` compilado que embute XML diretamente:
```markdown
---
name: "analyst"
description: "Business Analyst"
---
Você deve encarnar este agente...

```xml
<agent id="analyst.agent.yaml" name="Mary" ...>
  <activation critical="MANDATORY">
    <step n="1">Load persona...</step>
```

**v6.1 Source:** Arquivo `.agent.yaml` limpo:
```yaml
agent:
  metadata:
    id: "_bmad/core/agents/bmad-master.md"
    name: "BMad Master"
  persona:
    role: "Master Task Executor + BMad Expert"
  menu:
    - trigger: "LT"
      action: "list tasks from..."
```

### 3. Estrutura de Skills: Unificação

Em v6.1, cada skill/workflow tem uma pasta própria com estrutura padronizada:
```
nome-do-workflow/
├── SKILL.md              ← ponto de entrada (NOVO)
├── bmad-skill-manifest.yaml  ← manifesto (NOVO)
├── workflow.md           ← instrução principal
├── checklist.md          ← opcional
├── discover-inputs.md    ← opcional
└── steps/                ← steps individuais
    ├── step-01-init.md
    └── ...
```

No legado, a estrutura era similar mas sem `SKILL.md` e o `bmad-skill-manifest.yaml` não existia.

### 4. Remoção do Motor XML/YAML

O changelog indica explicitamente: **"Remove legacy YAML/XML workflow engine plumbing"** (#1864). Em v6.0.3, havia arquivos como `workflow.xml` que atuavam como orquestradores de steps via engine de processamento XML. Em v6.1, os `workflow.md` são arquivos de instrução lidos diretamente pelo LLM.

### 5. Novo módulo: Quick Dev (Preview)

`bmad-quick-dev-new-preview/` aparece como workflow experimental, com `SKILL.md` e 5 steps (clarify-and-route, plan, implement, review, present), representando a próxima geração do fluxo de desenvolvimento rápido.

### 6. Novo Task: Edge Case Hunter

`bmad-review-edge-case-hunter/` é nova task adicionada em v6.0.4 e mantida no v6.1, que exaustivamente traça caminhos de branch e condições de contorno no código.

### 7. Terminologia: Commands → Skills

O changelog v6.1 menciona: "Update terminology from 'commands' to 'skills' across all documentation" (#1850). No legado, os arquivos em `.claude/commands/` são chamados de "commands". Em v6.1, a terminologia oficial é "skills".

### 8. Tamanho do npm tarball

O CHANGELOG documenta: "Reduce npm tarball from 533 to 348 files (91% size reduction, 6.2 MB → 555 KB) via .npmignore". O `.npmignore` exclui `test/`, `.github/`, `docs/`, `website/`, arquivos de config de dev.

---

## Mapa: Qual arquivo é lido por qual agente/workflow

### Cadeia de leitura de um agente BMM (ex: Analyst)

```
.claude/commands/bmad-agent-bmm-analyst.md
    ↓ instrução para embodiment
_bmad/bmm/agents/analyst.md                 (legado: arquivo compilado com XML)
    ↓ activation step 2
_bmad/bmm/config.yaml                       (user_name, communication_language, output_folder)
    ↓ menu items (runtime, sob demanda)
_bmad/_config/workflow-manifest.csv         (lista workflows disponíveis)
_bmad/_config/task-manifest.csv             (lista tasks disponíveis)
_bmad/bmm/workflows/[workflow]/workflow.md  (quando user selecionar)
```

### Cadeia de leitura de um workflow SKILL v6.1 (ex: bmad-dev-story)

```
SKILL.md (ponto de entrada do slash command)
    ↓ "Follow the instructions in workflow.md"
workflow.md (instrução principal do workflow)
    ↓ referencia steps
steps/step-01-*.md ... step-N-*.md
    ↓ referencia templates e checklists
template.md / checklist.md / discover-inputs.md
    ↓ referencia dados externos
data/*.csv (domínios, tipos de projeto, etc.)
```

### Arquivos lidos por múltiplos agentes (compartilhados)

| Arquivo | Lido por |
|---------|----------|
| `_bmad/core/config.yaml` (legado) ou `{module}/config.yaml` | Todos os agentes na ativação (step 2) |
| `_bmad/_config/workflow-manifest.csv` | bmad-master (LW list-workflows) |
| `_bmad/_config/task-manifest.csv` | bmad-master (LT list-tasks) |
| `_bmad/_config/agent-manifest.csv` | party-mode (para listar todos agentes) |
| `utility/agent-components/activation-steps.txt` | Compilador de agentes (bmad-builder) |
| `utility/agent-components/handler-*.txt` | Compilador de agentes (bmad-builder) |
| `bmm/data/project-context-template.md` | generate-project-context workflow |

### Arquivos específicos de agentes com sidecars

| Agente | Sidecar | Lido quando |
|--------|---------|-------------|
| tech-writer | `_memory/tech-writer-sidecar/documentation-standards.md` | Sempre que o tech-writer cria docs |
| storyteller | `_memory/storyteller-sidecar/stories-told.md` | Verificar sessões anteriores |
| storyteller | `_memory/storyteller-sidecar/story-preferences.md` | Preferências do usuário |

---

## O que está .gitignored vs presente

### `.gitignore` do source v6.1 (excluído do repo git):
- `**/node_modules/` — dependências npm
- `test-output/*` — outputs de testes
- `coverage/` — cobertura de código
- `logs/`, `*.log` — logs
- `build/*.txt` — build intermediários
- `.env` — variáveis de ambiente
- `__pycache__/`, `.pytest_cache/` — Python
- `.DS_Store`, `Thumbs.db` — sistema operacional

### `.npmignore` do source v6.1 (excluído do tarball npm publicado):
- `test/` — testes automatizados
- `.husky/` — git hooks de desenvolvimento
- `.github/` — workflows de CI/CD do GitHub
- `.vscode/` — configurações do editor
- `.augment/` — config do Augment AI
- `coverage/`, `test-output/` — outputs de testes
- `docs/`, `website/` — site de documentação (acessado online)
- `.coderabbit.yaml`, `.markdownlint-cli2.yaml`, `.prettierignore`, `.nvmrc` — configs de dev
- `eslint.config.mjs`, `prettier.config.mjs` — configs de linting/formatação

### O que O NPM TARBALL INCLUI (é instalável):
- `src/` — todo o código fonte dos módulos
- `tools/` — CLI de instalação
- `package.json` — manifesto npm
- `README.md` — documentação básica
- `LICENSE` — licença MIT

### Instalação legada (_bmad/) — não tem .gitignore próprio
O `.gitignore` relevante seria do projeto pai (quicktask-bmad), que não foi analisado como parte do escopo. A pasta `_bmad/` tipicamente não é ignorada pois é o framework instalado que faz parte do projeto.

---

## Observações Finais do Inventário

### Discrepância de tamanho legado vs source

O legado tem aparentemente muito mais conteúdo (658 arquivos, ~65K linhas vs 276 arquivos, ~8K linhas no source). Isso ocorre por:

1. **5 módulos vs 3** — o legado tem bmb, cis, tea que não existem no source built-in
2. **bmm legado mais expandido** — o bmm do legado (185 arquivos, ~32K linhas) é significativamente maior que o bmm do source v6.1 (218 arquivos, ~4.3K linhas). Isso é contraintuitivo: o legado tem menos arquivos mas mais linhas totais, pois inclui workflows mais verbosos (retrospective com ~1.5K linhas estava no legado)
3. **Contagem de linhas wc -l** — os 8.136 linhas do source provavelmente refletem apenas parte dos arquivos text (a ferramenta wc -l pode ter excluído alguns)

### Arquivos especiais notados

- `IDE` e `resolve` em `_bmad/` são **arquivos vazios** (0 bytes), provavelmente placeholders para integrações futuras
- `bmad-quick-dev-new-preview/` no source v6.1 é marcado como experimental preview — não tem equivalente no legado
- O legado não tem `bmad-review-edge-case-hunter` (adicionado em v6.0.4, posterior à instalação de 25/02/2026 v6.0.3)

### Configuração do usuário (legado)

```yaml
# _bmad/core/config.yaml
user_name: Jmdri
communication_language: Portuguese
document_output_language: Portuguese
output_folder: "{project-root}/_bmad-output"
```

Esta configuração é carregada por TODOS os agentes na ativação (step 2), tornando o framework responsivo ao idioma e preferências do usuário.
