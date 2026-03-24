# AIOX V5 — Inventário Completo

**Data**: 2026-03-13
**Instalação**: `z_instalacoes/aiox5/`
**Produto**: AIOX V5 (aiox-Core)
**Publisher**: Synkra AI — `@aiox-fullstack/core`

---

## 1. Resumo Executivo

| Campo | Valor |
|---|---|
| Versão (version.json) | **5.0.3** |
| Versão (package.json) | **4.31.1** |
| Versão (core-config.yaml) | **2.1.0** |
| Data de Instalação | 2026-03-13T23:53:39.013Z |
| Modo | project-development |
| Node.js mínimo | >= 18.0.0 |
| npm mínimo | >= 9.0.0 |
| Total de arquivos (sem node_modules) | **1.108** |
| Arquivos JS | **531** |
| Arquivos MD | **354** |
| Arquivos YAML | **87** |
| Arquivos JSON | **31** |
| Pacotes em node_modules | **115** |
| Total de linhas JS (.aiox-core completo) | **~191.569** |
| Total de linhas JS em core/ apenas | **69.958** |

**NOTA IMPORTANTE sobre discrepância de versão**: O `version.json` registra `5.0.3` (versão do instalador AIOX V5), enquanto o `package.json` registra `4.31.1` (versão semântica do pacote npm `@aiox-fullstack/core`). O `core-config.yaml` registra `2.1.0` (versão do schema de configuração). São três versões distintas de três artefatos distintos — não são contraditórias.

---

## 2. Contagem Real de JS no `core/`

Os números abaixo são contagens reais extraídas diretamente do filesystem. Reports anteriores que mencionavam ~7.000 linhas de código estariam incorretos por fator de aproximadamente 10x.

| Subdiretório | Arquivos JS | Linhas |
|---|---|---|
| orchestration | 37 | 18.776 |
| execution | 11 | 8.683 |
| health-check | 50 | 8.267 |
| ids | 13 | 4.381 |
| quality-gates | 9 | 3.517 |
| code-intel | 14 | 3.086 |
| graph-dashboard | 12 | 2.832 |
| synapse | 35 | 5.845 |
| config | 7 | 1.717 |
| elicitation | 5 | 1.704 |
| memory | 2 | 1.405 |
| mcp | 5 | 1.344 |
| ideation | 1 | 832 |
| manifest | 2 | 815 |
| ui | 3 | 773 |
| doctor | 20 | 1.481 |
| permissions | 4 | 1.096 |
| registry | 3 | 1.122 |
| utils | 3 | 1.048 |
| session | 2 | 669 |
| events | 3 | 435 |
| **TOTAL core/** | **243** | **69.958** |

**JS fora de core/ (cli/, infrastructure/, scripts/, elicitation/, etc.)**: 288 arquivos, ~121.611 linhas

**TOTAL GERAL .aiox-core (sem node_modules)**: 531 arquivos JS, **~191.569 linhas**

---

## 3. Inventário `.claude/`

### 3.1 hooks/

Localização: `z_instalacoes/aiox5/.claude/hooks/`

| Arquivo | Tipo | Tamanho |
|---|---|---|
| `code-intel-pretool.cjs` | Hook PreTool — integração code intelligence | ~4KB |
| `precompact-session-digest.cjs` | Hook PreCompact — digest de sessão antes de compactação | ~4KB |
| `synapse-engine.cjs` | Hook principal — motor Synapse de injeção de contexto | ~4KB |
| `README.md` | Documentação dos hooks | — |

**Total**: 3 hooks CJS + 1 README

### 3.2 rules/

Localização: `z_instalacoes/aiox5/.claude/rules/`

| Arquivo | Descrição |
|---|---|
| `agent-authority.md` | Matriz de autoridade e operações exclusivas por agente |
| `agent-handoff.md` | Protocolo de handoff entre agentes (compactação de contexto) |
| `agent-memory-imports.md` | Ciclo de vida de memória dos agentes |
| `coderabbit-integration.md` | Regras de integração de code review automatizado |
| `ids-principles.md` | Princípios do Incremental Development System |
| `mcp-usage.md` | Regras de uso de MCP servers e prioridade de ferramentas |
| `story-lifecycle.md` | Transições de status de stories e quality gates |
| `tool-examples.md` | Exemplos de inputs para seleção de ferramentas |
| `tool-response-filtering.md` | Filtragem de respostas de ferramentas |
| `workflow-execution.md` | 4 workflows primários (SDC, QA Loop, Spec Pipeline, Brownfield) |

**Total**: 10 arquivos de regras

### 3.3 commands/

Localização: `z_instalacoes/aiox5/.claude/commands/`

Estrutura: `AIOX/agents/` com 12 comandos slash:

| Arquivo | Agente |
|---|---|
| `AIOX/agents/aiox-master.md` | Agente mestre (framework governance) |
| `AIOX/agents/analyst.md` | Analista (Alex) |
| `AIOX/agents/architect.md` | Arquiteto (Aria) |
| `AIOX/agents/data-engineer.md` | Engenheiro de Dados (Dara) |
| `AIOX/agents/dev.md` | Desenvolvedor (Dex) |
| `AIOX/agents/devops.md` | DevOps (Gage) |
| `AIOX/agents/pm.md` | Product Manager (Morgan) |
| `AIOX/agents/po.md` | Product Owner (Pax) |
| `AIOX/agents/qa.md` | QA Engineer (Quinn) |
| `AIOX/agents/sm.md` | Scrum Master (River) |
| `AIOX/agents/squad-creator.md` | Criador de Squads |
| `AIOX/agents/ux-design-expert.md` | UX Designer (Uma) |

**Total**: 12 comandos `/AIOX:agents:*`

### 3.4 settings.json

Localização: `z_instalacoes/aiox5/.claude/settings.json`

```json
{
  "language": "portuguese",
  "permissions": {
    "allow": [
      "Bash(*)", "Read(*)", "Write(*)", "Edit(*)", "Glob(*)", "Grep(*)",
      "WebFetch(*)", "WebSearch(*)", "Task(*)", "Skill(*)", "NotebookEdit(*)",
      "Agent(*)", "mcp__playwright__*", "mcp__ide__*", "mcp__exa__*", "mcp__context7__*"
    ],
    "deny": [
      "Bash(rm -rf /)", "Bash(rm -rf ~)", "Bash(rm -rf /*)",
      "Bash(sudo rm -rf:*)", "Bash(mkfs:*)", "Bash(dd if=/dev/zero:*)",
      "Bash(chmod -R 777 /)"
    ]
  }
}
```

**Observações**:
- Idioma: português
- Permissões: praticamente irrestrito para operações locais
- Deny rules: apenas destruição de filesystem, sem deny de escrita em `.aiox-core/core/`
- MCPs habilitados: playwright, ide, exa, context7

### 3.5 CLAUDE.md

Localização: `z_instalacoes/aiox5/.claude/CLAUDE.md`

O arquivo é gerenciado por blocos `<!-- AIOX-MANAGED-START/END -->` com 11 seções:

| Seção AIOX-MANAGED | Conteúdo |
|---|---|
| `core-framework` | Identificação do produto AIOX como meta-framework |
| `constitution` | 6 princípios fundamentais (Artigos I-VI) com tabela de severidade |
| `sistema-de-agentes` | Tabela de 10 agentes com persona e escopo |
| `agent-system` | Sintaxe de ativação (`@agent-name`, prefixo `*`) |
| `framework-structure` | Estrutura de diretórios aiox-core/ e docs/ |
| `framework-boundary` | Modelo 4 camadas (L1-L4) com tabela de mutabilidade |
| `rules-system` | Índice de 8 arquivos de rules com descrições |
| `code-intelligence` | Sistema de code intel com graceful fallback |
| `graph-dashboard` | Comandos `aiox graph` e formatos de saída |
| `aiox-patterns` | Padrões de código para templates, agents, stories |
| `common-commands` | Comandos master e de desenvolvimento |

**Tamanho estimado**: ~5KB, carregado automaticamente em cada sessão Claude Code.

---

## 4. Agentes Disponíveis

Localização fonte: `z_instalacoes/aiox5/.aiox-core/development/agents/`

| Agente | Arquivo | Persona | Papel Principal |
|---|---|---|---|
| aiox-master | `aiox-master.md` | — | Framework governance, override de fronteiras |
| analyst | `analyst.md` | Alex | Pesquisa e análise de dados |
| architect | `architect.md` | Aria | Arquitetura de sistema, decisões técnicas |
| data-engineer | `data-engineer.md` | Dara | Database, schema, RLS, migrações |
| dev | `dev.md` | Dex | Implementação de código |
| devops | `devops.md` | Gage | CI/CD, git push, MCP (EXCLUSIVO) |
| pm | `pm.md` | Morgan | Product Management, épicos, spec pipeline |
| po | `po.md` | Pax | Product Owner, stories, backlog |
| qa | `qa.md` | Quinn | Testes, quality gates, QA loop |
| sm | `sm.md` | River | Scrum Master, criação de stories |
| squad-creator | `squad-creator.md` | — | Criação e publicação de squads |
| ux-design-expert | `ux-design-expert.md` | Uma | UX/UI design |

**Total**: 12 agentes (11 personas definidas + aiox-master sem persona nomeada)

Cada agente possui:
- Definição principal em `development/agents/{agent}.md`
- Arquivo de memória em `development/agents/{agent}/MEMORY.md`
- Réplica sincronizada em `.claude/commands/AIOX/agents/{agent}.md`
- Réplicas adicionais em `.antigravity/`, `.codex/`, `.cursor/`, `.gemini/`

---

## 5. Tasks Disponíveis

Localização: `z_instalacoes/aiox5/.aiox-core/development/tasks/`

**Total**: 204 arquivos (incluindo subdiretório `blocks/`)

### Categorias por prefixo

| Categoria | Quantidade | Exemplos |
|---|---|---|
| `qa-*` | 16 | qa-gate, qa-loop, qa-fix-issues, qa-review-story |
| `dev-*` | 7 | dev-develop-story, dev-apply-qa-fixes, dev-improve-code-quality |
| `db-*` | 16 | db-bootstrap, db-apply-migration, db-rls-audit, db-schema-audit |
| `spec-*` | 5 | spec-gather-requirements, spec-write-spec, spec-critique |
| `po-*` | 7 | po-pull-story, po-close-story, po-manage-story-backlog |
| `squad-creator-*` | 11 | squad-creator-create, squad-creator-publish, squad-creator-validate |
| `setup-*` | 6 | setup-database, setup-mcp-docker, setup-github |
| `ux-*` | 3 | ux-create-wireframe, ux-user-research, ux-ds-scan-artifact |
| `github-devops-*` | 4 | github-devops-github-pr-automation, github-devops-version-management |
| `ids-*` | 3 | ids-governor, ids-health, ids-query |
| `orchestrate-*` | 4 | orchestrate, orchestrate-resume, orchestrate-status |
| `plan-*` | 3 | plan-create-context, plan-create-implementation, plan-execute-subtask |
| `brownfield-*` | 2 | brownfield-create-epic, brownfield-create-story |
| `sm-*` | 1 | sm-create-next-story |
| Outros | ~116 | build, analyze-*, create-*, update-*, validate-*, etc. |

**Arquivos de bloco reutilizáveis** (`tasks/blocks/`):
- `agent-prompt-template.md`
- `context-loading.md`
- `execution-pattern.md`
- `finalization.md`
- `README.md`

---

## 6. Workflows

Localização: `z_instalacoes/aiox5/.aiox-core/development/workflows/`

**Total**: 14 arquivos de workflow YAML + 1 README

| Arquivo | Descrição |
|---|---|
| `story-development-cycle.yaml` | SDC — workflow primário de desenvolvimento (4 fases) |
| `qa-loop.yaml` | Loop iterativo QA-fix (max 5 iterações) |
| `spec-pipeline.yaml` | Pipeline de especificação (3-6 fases por complexidade) |
| `brownfield-discovery.yaml` | Assessment de codebase existente (10 fases) |
| `development-cycle.yaml` | Ciclo de desenvolvimento geral |
| `epic-orchestration.yaml` | Orquestração de épicos |
| `greenfield-fullstack.yaml` | Projeto greenfield fullstack |
| `greenfield-service.yaml` | Projeto greenfield service |
| `greenfield-ui.yaml` | Projeto greenfield UI |
| `brownfield-fullstack.yaml` | Brownfield fullstack |
| `brownfield-service.yaml` | Brownfield service |
| `brownfield-ui.yaml` | Brownfield UI |
| `design-system-build-quality.yaml` | Pipeline de design system |
| `auto-worktree.yaml` | Automação de worktrees |
| `README.md` | Documentação dos workflows |

---

## 7. Diretórios Especiais

### 7.1 `.aiox-core/` — Framework Core

| Subdiretório | Descrição |
|---|---|
| `core/` | Motor do framework (243 JS / 69.958 linhas) — IMUTÁVEL |
| `cli/` | Interface de linha de comando |
| `development/` | Agentes, tasks, workflows, templates, checklists |
| `infrastructure/` | Schemas, scripts, integrações (pm-adapters, ai-providers) |
| `data/` | Registros, padrões aprendidos, KB, entity-registry |
| `elicitation/` | Engine de elicitação interativa |
| `schemas/` | JSON schemas de validação |
| `scripts/` | Scripts de manutenção e migração |
| `workflow-intelligence/` | Engine de aprendizado de workflows |
| `presets/` | Tech presets (csharp, go, java, nextjs, php, rust) |
| `product/` | Documentação de produto |
| `manifests/` | Manifests de instalação |
| `monitor/` | Monitoramento em tempo real |
| `docs/` | Standards e documentação interna |
| `node_modules/` | 115 dependências npm |

### 7.2 `.claude/` — Claude Code Config

| Item | Conteúdo |
|---|---|
| `CLAUDE.md` | Instruções master para Claude Code (~5KB, 11 seções gerenciadas) |
| `settings.json` | Permissões allow/deny, idioma pt-BR |
| `hooks/` | 3 hooks CJS (synapse, code-intel, precompact) |
| `rules/` | 10 arquivos de regras contextuais |
| `commands/AIOX/agents/` | 12 slash commands de agentes |

### 7.3 `.agent/` — Codex (OpenAI)

Contém 12 workflows de agentes em `.agent/workflows/` para integração com o ambiente Codex da OpenAI. Um workflow por agente AIOX.

### 7.4 `.antigravity/` — Antigravity IDE

| Path | Conteúdo |
|---|---|
| `antigravity.json` | Configuração do IDE Antigravity |
| `rules.md` | Regras gerais |
| `agents/` | 12 definições de agentes |
| `rules/agents/` | 12 arquivos de rules por agente |

### 7.5 `.codex/` — OpenAI Codex

Contém 12 arquivos em `.codex/agents/` — um por agente AIOX.

### 7.6 `.cursor/` — Cursor IDE

Contém 12 arquivos em `.cursor/rules/agents/` — um por agente AIOX.

### 7.7 `.gemini/` — Gemini CLI

| Path | Conteúdo |
|---|---|
| `commands/` | 13 arquivos TOML (12 agentes + aiox-menu.toml) |
| `rules/AIOX/agents/` | 12 arquivos de rules por agente |

### 7.8 `.github/` — GitHub Actions

Contém configuração de CI/CD GitHub Actions.

### 7.9 Arquivos raiz relevantes

| Arquivo | Descrição |
|---|---|
| `.env` | Variáveis de ambiente (~2.789 bytes) |
| `.env.example` | Exemplo de variáveis (~2.796 bytes) |
| `.gitignore` | Regras de ignore git |
| `AGENTS.md` | Descrição de agentes para o projeto |

---

## 8. Síntese Arquitetural

O AIOX V5 é um **meta-framework de orquestração de agentes de IA** com a seguinte estrutura de camadas:

```
CAMADA L1 — Core Imutável
  .aiox-core/core/          531 JS / ~69.958 linhas (somente core/)
  .aiox-core/constitution.md

CAMADA L2 — Templates do Framework
  .aiox-core/development/   363 arquivos (tasks, agents, workflows, templates)
  .aiox-core/infrastructure/

CAMADA L3 — Config do Projeto (mutável com exceções)
  .aiox-core/data/
  .aiox-core/core-config.yaml
  agents/*/MEMORY.md

CAMADA L4 — Runtime do Projeto (sempre mutável)
  docs/stories/
  packages/
  squads/
```

**Multiplicação cross-IDE**: Cada agente é sincronizado em 5 IDEs:
- Claude Code (`.claude/commands/`)
- Codex (`.codex/agents/`)
- Cursor (`.cursor/rules/agents/`)
- Gemini (`.gemini/rules/` + `.gemini/commands/`)
- Antigravity (`.antigravity/agents/` + `.antigravity/rules/agents/`)
- Codex/Agent (`.agent/workflows/`)

**Mecanismo de context injection**: Motor Synapse (`core/synapse/`) via hook `synapse-engine.cjs` que executa em cada interação com Claude Code, injetando contexto em 8 camadas (L0-L7).

---

## 9. Índice de Documentação Gerada

Links para os reports de engenharia reversa AIOX V5:

- [aiox-00-inventario.md](./aiox-00-inventario.md) ← **Este arquivo**
- [aiox-01-context-injection.md](./aiox-01-context-injection.md) — Motor Synapse e injeção de contexto
- [aiox-02-autonomous-engine.md](./aiox-02-autonomous-engine.md) — Motor de execução autônoma
- [aiox-03-constitution.md](./aiox-03-constitution.md) — Constitution e sistema de gates
- [aiox-05-tasks-templates.md](./aiox-05-tasks-templates.md) — Tasks, templates e workflows
- [aiox-06-como-funciona-autonomia.md](./aiox-06-como-funciona-autonomia.md) — Como funciona a autonomia
- [aiox-07-synapse-engine-deep.md](./aiox-07-synapse-engine-deep.md) — Synapse Engine em profundidade
- [aiox-08-execution-engine-deep.md](./aiox-08-execution-engine-deep.md) — Execution Engine em profundidade
- [aiox-09-orchestration-deep.md](./aiox-09-orchestration-deep.md) — Orchestration em profundidade
- [aiox-10-topologia-fluxos.md](./aiox-10-topologia-fluxos.md) — Topologia e fluxos do sistema
- [agents/](./agents/) — Análise individual por agente

---

## 10. Dependências npm (.aiox-core/node_modules)

**Total**: 115 pacotes

Dependências diretas declaradas no `package.json`:

| Pacote | Versão | Uso |
|---|---|---|
| `ajv` | ^8.17.1 | Validação de JSON schemas |
| `chalk` | ^4.1.2 | Colorização de terminal |
| `commander` | ^12.1.0 | Parser de CLI |
| `diff` | ^5.2.0 | Geração de diffs de texto |
| `execa` | ^5.1.1 | Execução de subprocessos |
| `fast-glob` | ^3.3.3 | Glob de alta performance |
| `fs-extra` | ^11.3.0 | Operações de filesystem estendidas |
| `glob` | ^10.4.4 | Pattern matching de paths |
| `highlight.js` | ^11.9.0 | Syntax highlighting |
| `inquirer` | ^8.2.6 | Prompts interativos CLI |
| `js-yaml` | ^4.1.0 | Parser/serializer YAML |
| `semver` | ^7.7.2 | Comparação de versões semânticas |
| `tar` | ^7.5.7 | Manipulação de archives tar |
| `validator` | ^13.15.15 | Validação de strings |

Peer dependencies (opcionais):
- `@aiox-fullstack/memory` ^4.31.0
- `@aiox-fullstack/security` ^4.31.0
- `@aiox-fullstack/performance` ^4.31.0
- `@aiox-fullstack/telemetry` ^4.31.0

---

*Inventário gerado por engenharia reversa em 2026-03-13. Números baseados em contagem real do filesystem.*
