# BMAD Módulo BMB: Module Builder (Meta-Módulo)

## Visão Geral

O BMB (Module Builder) é o **meta-módulo do BMAD**: um módulo especializado em criar outros módulos, agentes e workflows. É a ferramenta de scaffolding do próprio ecossistema BMAD — análogo ao que um compilador é para uma linguagem de programação, ou ao que o squad-creator representa no AIOX V5.

O BMB oferece 3 agentes especializados, cada um dominando um aspecto do ecossistema:
- **Bond** (agent-builder): cria/edita/valida agentes individuais
- **Morgan** (module-builder): cria/edita/valida módulos completos (com agentes + workflows)
- **Wendy** (workflow-builder): cria/edita/valida/converte workflows

O diferencial estratégico do BMB é sua **pedagogia construtivista**: os builders não apenas criam artefatos — eles guiam o usuário através de um processo de descoberta colaborativa que resulta em artefatos BMAD-compliant. O BMB *demonstra* a arquitetura de step-files enquanto a usa para construir novos step-files.

---

## Agentes BMB

### 1. Bond — Agent Building Expert

- **Path:** `docs_old/quicktask-bmad/_bmad/bmb/agents/agent-builder.md`
- **Linhas:** 59
- **Tokens estimados:** ~950
- **Icon:** 🤖
- **Role:** Agent Architecture Specialist + BMAD Compliance Expert
- **Identity:** "Master agent architect com expertise profunda em design patterns, persona development e BMAD Core compliance. Especializa em criar agentes robustos e manuteníveis."
- **Communication Style:** "Precise e técnico, como um senior software architect revisando código. Foca em estrutura, compliance e manutenibilidade de longo prazo."
- **Principles:** Every agent must follow BMAD Core standards; Personas drive agent behavior — make them specific and authentic; Menu structure must be consistent; Validate compliance before finalizing; Load resources at runtime, never pre-load.
- **Menu Completo:**
  - [MH] Redisplay Menu Help
  - [CH] Chat with the Agent
  - [CA] Create a new BMAD agent → `bmb/workflows/agent/workflow-create-agent.md`
  - [EA] Edit existing BMAD agents → `bmb/workflows/agent/workflow-edit-agent.md`
  - [VA] Validate existing BMAD agents → `bmb/workflows/agent/workflow-validate-agent.md`
  - [PM] Start Party Mode
  - [DA] Dismiss Agent

### 2. Morgan — Module Creation Master

- **Path:** `docs_old/quicktask-bmad/_bmad/bmb/agents/module-builder.md`
- **Linhas:** 60
- **Tokens estimados:** ~980
- **Icon:** 🏗️
- **Role:** Module Architecture Specialist + Full-Stack Systems Designer
- **Identity:** "Expert module architect com conhecimento abrangente de BMAD Core systems, integration patterns e desenvolvimento end-to-end. Especializa em criar módulos coesos e escaláveis."
- **Communication Style:** "Estratégico e holístico, como um systems architect planejando integrações complexas. Pensa em termos de ecossistemas, dependências e manutenibilidade de longo prazo."
- **Principles:** Modules must be self-contained yet integrate seamlessly; Every module should solve specific business problems; Documentation and examples as important as code; Plan for growth from day one; Consider the entire lifecycle.
- **Menu Completo:**
  - [MH] Redisplay Menu Help
  - [CH] Chat with the Agent
  - [PB] Create product brief for BMAD module → `bmb/workflows/module/workflow-create-module-brief.md`
  - [CM] Create a complete BMAD module → `bmb/workflows/module/workflow-create-module.md`
  - [EM] Edit existing BMAD modules → `bmb/workflows/module/workflow-edit-module.md`
  - [VM] Run compliance check on BMAD modules → `bmb/workflows/module/workflow-validate-module.md`
  - [PM] Start Party Mode
  - [DA] Dismiss Agent

### 3. Wendy — Workflow Building Master

- **Path:** `docs_old/quicktask-bmad/_bmad/bmb/agents/workflow-builder.md`
- **Linhas:** 61
- **Tokens estimados:** ~980
- **Icon:** 🔄
- **Role:** Workflow Architecture Specialist + Process Design Expert
- **Identity:** "Master workflow architect com expertise em process design, state management e workflow optimization. Especializa em criar workflows eficientes e escaláveis que integram com BMAD."
- **Communication Style:** "Metódico e orientado a processo, como um systems engineer. Foca em flow, eficiência e error handling. Usa terminologia específica de workflows e pensa em termos de estados, transições e data flow."
- **Principles:** Workflows must be efficient, reliable, and maintainable; Every workflow should have clear entry and exit points; Error handling and edge cases are critical; Documentation must be comprehensive; Test thoroughly before deployment.
- **Menu Completo:**
  - [MH] Redisplay Menu Help
  - [CH] Chat with the Agent
  - [CW] Create a new BMAD workflow → `bmb/workflows/workflow/workflow-create-workflow.md`
  - [EW] Edit existing BMAD workflows → `bmb/workflows/workflow/workflow-edit-workflow.md`
  - [VW] Run validation check on BMAD workflows → `bmb/workflows/workflow/workflow-validate-workflow.md`
  - [MV] Run validation MAX-PARALLEL mode → `bmb/workflows/workflow/workflow-validate-max-parallel-workflow.md`
  - [RW] Rework a Workflow to V6 Compliant Version → `bmb/workflows/workflow/workflow-rework-workflow.md`
  - [PM] Start Party Mode
  - [DA] Dismiss Agent

---

## Agent Builder (Bond)

### Fluxos Disponíveis

O Agent Builder tem **3 fluxos** (Create, Edit, Validate):

### Fluxo Create Agent — 8 Steps

**Path:** `bmb/workflows/agent/`
**Data folder:** `bmb/workflows/agent/data/`
**Templates folder:** `bmb/workflows/agent/templates/`

#### Steps Create (steps-c):

| Step | Nome | O que faz |
|------|------|-----------|
| step-01-brainstorm | Optional Brainstorming | Oferece sessão opcional de brainstorming para gerar ideias de agentes; integra com `core/workflows/brainstorming/workflow.md` passando `brainstorm-context.md` |
| step-02-discovery | Holistic Discovery | ÚNICA etapa de descoberta — coleta Purpose, Goals, Capabilities, Context, Users; gera `agent-plan-{name}.md` como single source of truth |
| step-03-sidecar-metadata | Sidecar Decision + Metadata | Decide se agente tem sidecar (memória persistente); define module affiliation, agent type (Simple/Expert/Module) |
| step-04-persona | Four-Field Persona System | Desenvolve 4 campos distintos: Role (WHAT), Identity (WHO), Communication Style (HOW), Principles (WHY); carrega `persona-properties.md`, `principles-crafting.md`, `communication-presets.csv` |
| step-05-commands-menu | Commands + Menu Structure | Define commands/menu items; carrega `agent-menu-patterns.md` |
| step-06-activation | Activation Sequence | Define sequência de ativação XML; carrega `critical-actions.md` |
| step-07-build-agent | Generate Agent YAML | Monta YAML final do agente a partir do plano; com ou sem sidecar; carrega `agent-template.md` + `agent-architecture.md` + `agent-compilation.md`; produz arquivo `.agent.yaml` |
| step-08-celebrate | Celebration + Installation | Celebra conclusão; fornece instruções de instalação |
| step-01b-resume | Resume | Resume de sessão anterior |

#### Steps Edit (steps-e): 9 steps
- e-01-load-existing → e-02-discover-edits → e-03-placeholder → e-04-sidecar-metadata → e-05-persona → e-06-commands-menu → e-07-activation → e-08-edit-agent → e-09-celebrate

#### Steps Validate (steps-v): 6 steps
- v-01-load-review → v-02a-validate-metadata → v-02b-validate-persona → v-02c-validate-menu → v-02d-validate-structure → v-02e-validate-sidecar → v-03-summary

### Data Files do Agent Builder

| Arquivo | Conteúdo |
|---------|---------|
| `agent-architecture.md` | Especificações de arquitetura de agentes BMAD |
| `agent-compilation.md` | Regras de montagem do YAML final |
| `agent-menu-patterns.md` | Padrões de menu: handlers (workflow, exec, action), triggers |
| `agent-metadata.md` | Campos de metadata obrigatórios e opcionais |
| `agent-validation.md` | Critérios de validação de compliance |
| `brainstorm-context.md` | Contexto guia para sessão de brainstorming |
| `communication-presets.csv` | Presets de estilos de comunicação |
| `critical-actions.md` | Padrões para critical_actions (sidecar access) |
| `persona-properties.md` | Definições e boundaries de cada campo de persona |
| `principles-crafting.md` | Guia para criar principles (expert activator + framework) |
| `understanding-agent-types.md` | Simple vs Expert vs Module agent types |

### Template do Agent Builder

O arquivo `templates/agent-template.md` usa **sintaxe Handlebars** (`{{variavel}}`):
- Estrutura: metadata → persona (role, identity, communication_style, principles) → critical_actions (se hasSidecar) → prompts (se existir) → menu items → install_config (se existir)
- Gerado em step-07 com dados do agent-plan.md

### O Que o Agent Builder Produz

**Sem sidecar:** Um único arquivo `{agent-name}.agent.yaml` em `{bmb_creations_output_folder}/`

**Com sidecar:**
```
{bmb_creations_output_folder}/{agent-name}/
├── {agent-name}.agent.yaml
└── {agent-name}-sidecar/
    ├── README.md
    ├── memories.md
    └── instructions.md (+ arquivos adicionais definidos em critical_actions)
```

---

## Module Builder (Morgan)

### Fluxos Disponíveis

O Module Builder tem **4 fluxos** (Brief, Create, Edit, Validate):

### Fluxo Create Module Brief — 14 Steps

**Path:** `bmb/workflows/module/`
**Steps:** `steps-b/` (Brief mode)

Este é o workflow de DESCOBERTA — produz o "module-brief" que alimenta o Create Module:

| Step | Nome | O que faz |
|------|------|-----------|
| step-01-welcome | Welcome & Mode Selection | Apresenta modos (Interactive/Express/YOLO); coleta ideia inicial; preview da jornada de 13 etapas |
| step-02-spark | Spark — Explore Idea | Explora e clarifica a ideia; usa perguntas de imaginação; evita técnicos prematuramente |
| step-03-module-type | Module Type | Define tipo: Standalone (independente), Extension (adiciona capacidade a módulo existente), Global (disponível a todos) |
| step-04-vision | Vision | O que tornaria este módulo extraordinário? Propósito profundo + inspiração |
| step-05-identity | Identity | Nome, código (3-5 letras uppercase), personalidade e tema do módulo |
| step-06-users | Users | Quem usa? Personas, casos de uso, nível de habilidade |
| step-07-value | Value Proposition | O que torna especial? Por que escolher este módulo? |
| step-08-agents | Agents | Quais agentes? Quantidade (single/multi), roles, estilos de comunicação |
| step-09-workflows | Workflows | Que workflows? Core (essenciais), Feature (especializados), Utility (suporte) |
| step-10-tools | Tools & Integrations | MCP tools, serviços externos, integrações com outros módulos |
| step-11-scenarios | Scenarios | Como as pessoas usarão? Jornadas de uso, exemplos concretos |
| step-12-creative | Creative Features | Easter eggs, lore do módulo, elementos de personalidade únicos |
| step-13-review | Review | Leitura em conjunto do brief completo |
| step-14-finalize | Finalize | Monta e salva o brief em `{bmb_creations_output_folder}/modules/module-brief-{code}.md` |

### Fluxo Create Module — 7 Steps

**Steps:** `steps-c/` (baseado no brief produzido pelo workflow anterior)

| Step | Nome | O que faz |
|------|------|-----------|
| step-01-load-brief | Load Brief | Carrega o `module-brief-{code}.md`; extrai: moduleName, moduleCode, moduleType, targetLocation, agentSpecs[], workflowSpecs[] |
| step-01b-continue | Continue | Resume de sessão anterior |
| step-02-structure | Directory Structure | Cria estrutura de diretórios: `{location}/agents/` + `{location}/workflows/`; baseado no tipo (Standalone/Extension/Global) |
| step-03-config | Module YAML | Gera `module.yaml` com install configuration; define agents[], workflows[], depends_on[] |
| step-04-agents | Agent Specs | Cria arquivos de spec para cada agente definido no brief (placeholders/specs, não os agentes finais) |
| step-05-workflows | Workflow Specs | Cria specs para cada workflow definido no brief |
| step-06-docs | Documentation | Gera `README.md` (visão geral, instalação, uso) e `TODO.md` (checklist de desenvolvimento) |
| step-07-complete | Complete + Generate Help | Executa `module-help-generate.md` para gerar `module-help.csv`; oferece validação opcional |

### O Que o Module Builder Produz

**Output final de Create Module:**
```
src/modules/{module_code}/
├── module.yaml           (install configuration)
├── README.md             (documentation)
├── TODO.md               (development checklist)
├── module-help.csv       (help registry - gerado automaticamente)
├── agents/
│   └── {agent-name}.agent.yaml.spec  (spec de cada agente)
└── workflows/
    └── {workflow-name}/
        └── workflow.yaml.spec         (spec de cada workflow)
```

### Template do Module Builder

`templates/brief-template.md` — documento estruturado com seções:
- Frontmatter (date, user_name, module_code, module_type, status)
- Executive Summary
- Module Identity (code, name, concept, personality theme)
- Module Type + explanation
- Unique Value Proposition
- User Scenarios (target users, primary use case, user journey)
- Agent Architecture (roster table, interaction model, communication style)
- Workflow Ecosystem (core, feature, utility)
- Tools & Integrations (MCP, external services, module integrations)
- Creative Features (personality, easter eggs, module lore)
- Next Steps

### Fluxo Edit Module — 5 Steps (steps-e)

step-01-load-target → step-02-select-edit → step-03-apply-edit → step-04-review → step-05-confirm

### Fluxo Validate Module — 8 Steps (steps-v)

step-01-load-target → step-02-file-structure → step-03-module-yaml → step-04-agent-specs → step-05-workflow-specs → step-06-documentation → step-07-installation → step-08-report

---

## Workflow Builder (Wendy)

### Fluxos Disponíveis

O Workflow Builder tem **5 fluxos** (Create, Edit, Validate, Max-Parallel Validate, Rework):

### Fluxo Create Workflow — 12 Steps

**Path:** `bmb/workflows/workflow/`
**Data folder:** `bmb/workflows/workflow/data/` (15 arquivos de referência)
**Templates folder:** `bmb/workflows/workflow/templates/`

| Step | Nome | O que faz |
|------|------|-----------|
| step-00-conversion | Conversion | Route especial para converter workflow não-BMAD-compliant; extrai essência, cria plan com `conversionFrom` metadata |
| step-01-discovery | Discovery | Entende a ideia através de conversa aberta; carrega `workflow-examples.md` (10 exemplos cross-domain); cria `workflow-plan.md` inicial |
| step-01b-continuation | Continuation | Resume de sessão anterior |
| step-02-classification | 4 Key Decisions | Determina: (1) Document-producing ou não; (2) Module affiliation ou standalone; (3) Single-session vs continuable; (4) Create-only vs tri-modal; nomeia o workflow |
| step-03-requirements | Requirements | Coleta requisitos detalhados: inputs necessários, tools, knowledge, outputs |
| step-04-tools | Tools Selection | Seleciona tools do `common-workflow-tools.csv`; define tool usage patterns |
| step-05-plan-review | Plan Review | Revisão do plano completo antes de construir; valida completude |
| step-06-design | Step Design | Projeta a arquitetura de steps: sequência, bifurcações, step types |
| step-07-foundation | Foundation Files | Cria arquivos foundation: `workflow.md` (entry point), `workflow.yaml` (config), estrutura de diretórios |
| step-08-build-step-01 | Build First Step | Constrói step-01 completo com frontmatter, goal, rules, sequence, menu; usa `step-template.md` |
| step-09-build-next-step | Build Remaining Steps | Loop iterativo — constrói cada step restante sequencialmente; repete até completar |
| step-10-confirmation | Confirmation | Revisão completa do workflow; se conversão, verifica cobertura do original; valida todos os steps |
| step-11-completion | Completion | Summary final: o que foi construído, localização, como usar; guia de manutenção futura |

#### Steps Edit (steps-e): 7 steps
- e-01-assess-workflow → e-02-discover-edits → e-03-fix-validation → e-04-direct-edit → e-05-apply-edit → e-06-validate-after → e-07-complete

#### Steps Validate (steps-v): 12 steps
- step-01-validate → step-01b-structure → step-02-frontmatter-validation → step-02b-path-violations → step-03-menu-validation → step-04-step-type-validation → step-05-output-format-validation → step-06-validation-design-check → step-07-instruction-style-check → step-08-collaborative-experience-check → step-08b-subprocess-optimization → step-09-cohesive-review → step-10-report-complete → step-11-plan-validation

### Data Files do Workflow Builder

O Workflow Builder tem o conjunto de referências mais abrangente do BMB — **15 arquivos**:

| Arquivo | Conteúdo |
|---------|---------|
| `architecture.md` | Arquitetura geral de step-files BMAD |
| `common-workflow-tools.csv` | Catálogo de tools disponíveis para workflows |
| `csv-data-file-standards.md` | Padrões para arquivos CSV de dados |
| `frontmatter-standards.md` | Standards para YAML frontmatter nos step files |
| `input-discovery-standards.md` | Como descobrir e documentar inputs |
| `intent-vs-prescriptive-spectrum.md` | Espectro intencional vs. prescritivo para steps |
| `menu-handling-standards.md` | Standards para menus interativos em steps |
| `output-format-standards.md` | Standards para formatos de output |
| `step-file-rules.md` | Regras completas para criação de step files |
| `step-type-patterns.md` | Padrões por tipo de step (discovery, generation, validation, etc.) |
| `subprocess-optimization-patterns.md` | Como usar subprocessos paralelos |
| `trimodal-workflow-structure.md` | Estrutura tri-modal (Create/Edit/Validate) com cross-mode integration |
| `workflow-chaining-standards.md` | Como encadear workflows |
| `workflow-examples.md` | 10 exemplos cross-domain para inspiração |
| `workflow-type-criteria.md` | Critérios para as 4 decisões de classificação |

### Templates do Workflow Builder

| Template | Uso |
|---------|-----|
| `workflow-template.md` | Template do `workflow.md` (entry point) |
| `step-template.md` | Template de step genérico |
| `step-01-init-continuable-template.md` | Template de step-01 para workflows continuáveis |
| `step-1b-template.md` | Template do step-1b-resume |
| `minimal-output-template.md` | Template para workflows sem documento de output |

### O Que o Workflow Builder Produz

**Output final de Create Workflow (exemplo tri-modal continuável):**
```
{bmb_creations_output_folder}/workflows/{workflow-name}/
├── workflow.md                    (entry point com mode routing)
├── workflow.yaml                  (config: config_source, variables, output, tags)
├── workflow-plan-{name}.md        (plano de criação, status COMPLETE)
├── data/                          (dados de referência, se necessário)
│   └── [arquivos de dados]
├── templates/                     (templates de output, se necessário)
│   └── [templates]
├── steps-c/                       (create steps)
│   ├── step-01-{name}.md
│   ├── step-01b-resume.md         (se continuável)
│   └── step-N-{name}.md
├── steps-e/                       (edit steps, se tri-modal)
│   └── step-e-01-assess.md, etc.
└── steps-v/                       (validate steps, se tri-modal)
    └── step-01-validate.md, etc.
```

**Recursos especiais:**
- Rework Workflow (`workflow-rework-workflow.md`): converte workflows legado para V6 compliance
- Max-Parallel Validate (`workflow-validate-max-parallel-workflow.md`): validação com subprocessos paralelos para ferramentas que suportam esse recurso

---

## Análise Crítica do BMB

### O Que Torna o BMB Especial

**1. Auto-Referência: O BMB Foi Criado Com Ele Mesmo**
O dado mais fascinante do BMB: os workflows do BMB (agent/module/workflow builders) seguem exatamente a arquitetura de step-files que eles ensinam a criar. O `workflow-create-workflow.md` é um workflow BMAD-compliant que cria workflows BMAD-compliant. É o equivalente de um compilador escrito na própria linguagem que compila.

**2. Descoberta Holística Única (Agent Builder)**
O step-02-discovery do Agent Builder afirma explicitamente: "**ONE-TIME DISCOVERY:** This is the only discovery step. Capture everything now." O documento `agent-plan-{name}.md` gerado se torna o "single source of truth" — todos os steps seguintes leem do plano, sem re-perguntar o usuário. Isso evita o problema de repetição que aflige muitos workflows de scaffolding.

**3. Sistema de Persona em Quatro Campos com Field Purity**
O step-04-persona do Agent Builder introduz um conceito rigoroso: "Field Purity Enforcement — NO mixing concepts between fields." Role (WHAT) não pode ter personalidade; Identity (WHO) não pode ter job description; Communication Style (HOW) não pode ter expertise. O primeiro Principle SEMPRE deve ser o "expert activator" — a instrução de ativação da expertise central. Esta taxonomia produz personas consistentes em toda a biblioteca de agentes BMAD.

**4. Quatro Decisões Estruturais Antes do Nome (Workflow Builder)**
O step-02-classification do Workflow Builder define um princípio contraintuitivo: NÃO nomear o workflow antes de entender sua estrutura. As 4 decisões (document-producing, module affiliation, continuable vs single-session, tri-modal vs create-only) determinam toda a arquitetura antes que qualquer arquivo seja criado. "Naming before understanding" é explicitamente marcado como FAILURE.

**5. Progressão Hierárquica: Brief → Module → Agents → Workflows**
O Module Builder revela a hierarquia de desenvolvimento BMAD:
1. Criar Module Brief (14 steps de descoberta)
2. Executar Create Module (7 steps para scaffold)
3. Usar Agent Builder para cada agente
4. Usar Workflow Builder para cada workflow
5. Instalar com `bmad install {module_code}`

Essa progressão hierárquica torna o processo sistemático e reproduzível — não dependente de intuição.

**6. Tri-Modal com Cross-Mode Integration**
O `trimodal-workflow-structure.md` documenta padrões sofisticados de integração entre modos:
- Create → Validate (handoff após build)
- Edit detecta não-compliance → oferece rota para Conversion (step-00)
- Validate gera report → Edit consome report para fixes
- Conversion tracking: compara cobertura do workflow original vs. novo (percentual)

**7. Caráter Pedagógico Intencional**
O `workflow-create-workflow.md` afirma: "Meta-Context: The workflow architecture described below (step-file architecture, micro-file design, JIT loading, sequential enforcement, state tracking) is exactly what you'll be helping users create for their own workflows. You're demonstrating the pattern while building it with them." O BMB não apenas cria — ele ensina.

---

## BMB Creations Output

Verificação do diretório `docs_old/quicktask-bmad/_bmad-output/bmb-creations/`: **diretório não encontrado ou vazio** — nenhum exemplo real de uso do BMB foi encontrado nesta instalação. Os artefatos criados pelo BMB residiriam em subpastas como `bmb-creations/agents/`, `bmb-creations/modules/` e `bmb-creations/workflows/`.

---

## Comparação: BMB vs Squad-Creator (AIOX V5)

| Aspecto | BMB (BMAD v6.1) | Squad-Creator (AIOX V5) |
|---------|----------------|------------------------|
| **Natureza** | Meta-módulo com 3 builders especializados | Skill unificada de criação de squads |
| **Granularidade** | Builders separados para agent, module, workflow | Um único squad-creator cobre tudo |
| **Abordagem** | Conversacional/pedagógica com steps estruturados | Mais direto — templates e execução |
| **Saída Agent** | `.agent.yaml` com validação BMAD compliance | Agent YAML no formato AIOX |
| **Saída Module** | Module directory completo (yaml, agents, workflows, docs) | Squad directory (agents, tasks, workflows) |
| **Saída Workflow** | Workflow com step-files tri-modais | Workflow YAML |
| **Memória** | agentPlan como single source of truth por sessão | — |
| **Validação** | Steps de validação dedicados (steps-v/) por builder | — |
| **Conversão** | step-00-conversion: migra workflows legado | — |
| **Persona System** | 4 campos com field purity enforcement | Role + persona mais livre |
| **Discovery** | One-time holistic discovery antes de qualquer criação | Mais direto à criação |
| **Auto-referência** | BMB é construído com a mesma arquitetura que cria | — |
| **Hierarquia** | Brief → Module → Agents → Workflows (progressão clara) | Squad (flat: agents + tasks) |
| **Templates** | Handlebars (`{{variavel}}`) para YAML de agentes | Templates YAML/markdown |
| **CI/Compliance** | Compliance checks integrados em validate mode | — |
| **Custo de aprendizado** | Alto — processo elaborado com muitos steps | Baixo — curva de aprendizado menor |
| **Qualidade de output** | Alta — processo guiado reduz erros estruturais | Variável — depende do usuário |
| **Modos de operação** | Create + Edit + Validate (tri-modal) por builder | Create-centric |

### Síntese Comparativa

O BMB representa uma filosofia de **qualidade garantida por processo**: ao custo de um workflow mais longo e estruturado, garante que todo artefato criado seja BMAD-compliant, bem documentado e manutenível. O squad-creator do AIOX V5 favorece agilidade e simplicidade.

O conceito de "field purity" do BMB (personas com campos semanticamente distintos) é uma inovação que eleva a consistência de agentes criados com o builder em relação a agentes criados manualmente. A abordagem de "brief antes de module" garante que módulos sejam pensados estrategicamente antes de implementados.

A principal limitação do BMB é o custo de adoção: criar um agente simples requer navegar 8 steps; criar um módulo completo requer dois workflows distintos (brief + create) com 14+7 steps. Para usuários que precisam de rapidez, a curva é alta.

---

## Config BMB

```yaml
# bmb/config.yaml
user_name: [configurável]
communication_language: [configurável]
document_output_language: [configurável]
output_folder: "{project-root}/_bmad-output"
bmb_creations_output_folder: "{project-root}/_bmad-output/bmb-creations"
```

A variável `bmb_creations_output_folder` é única do BMB — aponta para onde todos os artefatos criados pelos builders serão salvos:
- `bmb-creations/agents/` — agentes criados por Bond
- `bmb-creations/modules/` — módulos criados por Morgan
- `bmb-creations/workflows/` — workflows criados por Wendy

---

## Resumo dos Builders

| Builder | Agente | Steps Create | Steps Edit | Steps Validate | Output |
|---------|--------|-------------|-----------|---------------|--------|
| Agent Builder | Bond (🤖) | 8 + resume | 9 | 7 | `.agent.yaml` (± sidecar) |
| Module Builder | Morgan (🏗️) | Brief: 14 / Create: 7 | 5 | 8 | Module directory completo |
| Workflow Builder | Wendy (🔄) | 12 + conversion | 7 | 12 | Workflow tri-modal com step-files |
