# BMAD-04: Integração IDE — .claude/ Commands

> Fonte primária: `docs_old/quicktask-bmad/.claude/`
> Análise baseada em leitura direta de todos os 68 command files.

---

## Estrutura do .claude/

```
.claude/
├── commands/                    (68 arquivos .md)
│   ├── Módulo Core/Utility     (10 commands)
│   ├── Módulo BMM — Agents     (11 commands)
│   ├── Módulo BMM — Workflows  (22 commands)
│   ├── Módulo TEA              (10 commands)
│   ├── Módulo CIS              (7 commands)
│   └── Módulo BMB              (8 commands)
└── settings.local.json
```

Nota: não existe `CLAUDE.md` dentro de `.claude/`. O `CLAUDE.md` fica na raiz do projeto. Para o projeto QuickTask (benchmark), o CLAUDE.md é extremamente simples — apenas configuração do projeto de benchmark, sem referência ao BMAD.

---

## CLAUDE.md — Contexto Global

**Localização:** `docs_old/quicktask-bmad/CLAUDE.md`
**Conteúdo completo:**

```markdown
# CLAUDE.md

## Allowed Commands
All npm, npx, and bash commands are pre-authorized for this project.
Run them without asking for confirmation.

## Project
- QuickTask REST API benchmark project
- Express 5, Prisma 7, TypeScript, Vitest, Zod 4
- SQLite database (dev.db + test.db)
- Layered architecture: routes → controllers → services → repositories

## Key Commands
- `npx vitest run` — run all tests
- `npx tsc --noEmit` — type check
- `npx eslint src/ tests/` — lint
- `npx prisma generate` — regenerate Prisma client after schema changes
- `npx prisma migrate dev` — run migrations
```

**Análise:** O CLAUDE.md deste projeto de benchmark é apenas o CLAUDE.md do projeto QuickTask em si. Não é o CLAUDE.md de um projeto BMAD típico. Em um projeto real usando BMAD, o CLAUDE.md seria gerado pelo processo de setup do BMAD e conteria referências aos agentes e à estrutura `_bmad/`. Para este benchmark, o BMAD foi instalado como módulo no diretório `_bmad/` e os slash commands registrados via `.claude/commands/`, mas o CLAUDE.md continuou sendo o do projeto host.

**Papel do CLAUDE.md na ativação BMAD:** Em um projeto BMAD típico (não este benchmark), o CLAUDE.md normalmente conteria instruções sobre como o Claude deve se comportar ao iniciar o projeto, possivelmente carregando o BMAD Master ou referenciando os agentes principais. Neste caso específico, a ativação do BMAD ocorre EXCLUSIVAMENTE via slash commands — o CLAUDE.md não tem papel na ativação do BMAD aqui.

---

## Settings

**Arquivo:** `.claude/settings.local.json`

```json
{
  "permissions": {
    "allow": [
      "WebSearch",
      "WebFetch(domain:www.npmjs.com)",
      "Bash(npm init:*)",
      "Bash(npm install:*)",
      "WebFetch(domain:www.prisma.io)",
      "Bash(npx prisma generate:*)",
      "Bash(npx tsc:*)",
      "Bash(npx eslint:*)",
      "Bash(npx vitest run)",
      "Bash(npm run build:*)",
      "Bash(timeout 5 npx tsx:*)",
      "Bash(npx prisma migrate dev:*)",
      "Bash(DATABASE_URL=\"file:./test.db\" npx prisma migrate:*)",
      "Bash(npx vitest:*)",
      "Bash(npx prisma migrate deploy:*)",
      "Bash(curl:*)",
      "Bash(node smoketest.mjs:*)"
    ]
  }
}
```

**Análise:** São permissões específicas do projeto de benchmark — npm/npx, prisma, vitest, tsc. Permissões granulares (não `Bash(*)`), limitando exatamente quais comandos bash o Claude pode executar sem aprovação. `WebSearch` e `WebFetch` para npmjs.com e prisma.io são permitidos — necessários para que o BMAD faça web research nos steps de research.

---

## Padrões de Command Files

Existem 3 padrões distintos de command files no BMAD:

### Padrão 1: Agent Activation
Usado por todos os `bmad-agent-*` commands:
```markdown
---
name: 'dev'
description: 'dev agent'
---

You must fully embody this agent's persona...

<agent-activation CRITICAL="TRUE">
1. LOAD the FULL agent file from {project-root}/_bmad/bmm/agents/dev.md
2. READ its entire contents
3. FOLLOW every step in the <activation> section precisely
4. DISPLAY the welcome/greeting as instructed
5. PRESENT the numbered menu
6. WAIT for user input before proceeding
</agent-activation>
```

### Padrão 2: Workflow Direct Load
Usado pela maioria dos `bmad-bmm-*` commands:
```markdown
---
name: 'create-prd'
description: '...'
---

IT IS CRITICAL THAT YOU FOLLOW THIS COMMAND:
LOAD the FULL @{project-root}/_bmad/bmm/workflows/.../workflow-create-prd.md,
READ its entire contents and follow its directions exactly!
```

### Padrão 3: Workflow via workflow.xml OS
Usado pelos commands que invocam XML workflows:
```markdown
---
name: 'dev-story'
description: '...'
---

IT IS CRITICAL THAT YOU FOLLOW THESE STEPS:

<steps CRITICAL="TRUE">
1. Always LOAD the FULL @{project-root}/_bmad/core/tasks/workflow.xml
2. READ its entire contents - this is the CORE OS for EXECUTING
   the specific workflow-config @{project-root}/_bmad/bmm/workflows/.../workflow.yaml
3. Pass the yaml path as 'workflow-config' parameter to the workflow.xml instructions
4. Follow workflow.xml instructions EXACTLY as written
5. Save outputs after EACH section when generating any documents
</steps>
```

**Distinção crítica:** Padrão 2 carrega o workflow.md diretamente (workflows markdown). Padrão 3 carrega `workflow.xml` como "Core OS" e passa um `workflow.yaml` como configuração — os XML workflows (Fase 4, TEA) usam esse mecanismo de "OS + config".

---

## Commands Disponíveis — Lista Completa

### Módulo BMM — Ativação de Agentes

| Comando (arquivo .md) | Slash Command | Linhas | O que faz | Workflow/Agent invocado |
|-----------------------|---------------|--------|-----------|------------------------|
| bmad-agent-bmad-master.md | /bmad:agent:bmad-master | 16 | Ativa o agente master do BMAD | core/agents/bmad-master.md |
| bmad-agent-bmm-analyst.md | /bmad:agent:bmm:analyst | 16 | Ativa o Business Analyst | bmm/agents/analyst.md |
| bmad-agent-bmm-architect.md | /bmad:agent:bmm:architect | 16 | Ativa o Architect | bmm/agents/architect.md |
| bmad-agent-bmm-dev.md | /bmad:agent:bmm:dev | 16 | Ativa o Dev agent | bmm/agents/dev.md |
| bmad-agent-bmm-pm.md | /bmad:agent:bmm:pm | 16 | Ativa o Product Manager | bmm/agents/pm.md |
| bmad-agent-bmm-qa.md | /bmad:agent:bmm:qa | 16 | Ativa o QA agent | bmm/agents/qa.md |
| bmad-agent-bmm-quick-flow-solo-dev.md | /bmad:agent:bmm:quick-flow-solo-dev | 16 | Ativa Solo Dev para quick flow | bmm/agents/quick-flow-solo-dev.md |
| bmad-agent-bmm-sm.md | /bmad:agent:bmm:sm | 16 | Ativa o Scrum Master | bmm/agents/sm.md |
| bmad-agent-bmm-tech-writer.md | /bmad:agent:bmm:tech-writer | 16 | Ativa o Tech Writer | bmm/agents/tech-writer.md |
| bmad-agent-bmm-ux-designer.md | /bmad:agent:bmm:ux-designer | 16 | Ativa o UX Designer | bmm/agents/ux-designer.md |
| bmad-agent-tea-tea.md | /bmad:agent:tea:tea | 16 | Ativa o TEA (Test Architect) | tea/agents/tea.md |

---

### Módulo BMM — Workflows (Fases 1-4)

| Comando (arquivo .md) | Slash Command | Linhas | O que faz | Workflow invocado |
|-----------------------|---------------|--------|-----------|------------------|
| bmad-bmm-create-product-brief.md | /bmad:bmm:create-product-brief | 7 | Inicia criação de product brief | bmm/workflows/1-analysis/create-product-brief/workflow.md |
| bmad-bmm-domain-research.md | /bmad:bmm:domain-research | 7 | Pesquisa de domínio/indústria | bmm/workflows/1-analysis/research/workflow-domain-research.md |
| bmad-bmm-market-research.md | /bmad:bmm:market-research | 7 | Pesquisa de mercado | bmm/workflows/1-analysis/research/workflow-market-research.md |
| bmad-bmm-technical-research.md | /bmad:bmm:technical-research | 7 | Pesquisa técnica | bmm/workflows/1-analysis/research/workflow-technical-research.md |
| bmad-bmm-create-prd.md | /bmad:bmm:create-prd | 7 | Cria PRD do zero | bmm/workflows/2-plan-workflows/create-prd/workflow-create-prd.md |
| bmad-bmm-edit-prd.md | /bmad:bmm:edit-prd | 7 | Edita PRD existente | bmm/workflows/2-plan-workflows/create-prd/workflow-edit-prd.md |
| bmad-bmm-validate-prd.md | /bmad:bmm:validate-prd | 7 | Valida PRD | bmm/workflows/2-plan-workflows/create-prd/workflow-validate-prd.md |
| bmad-bmm-create-ux-design.md | /bmad:bmm:create-ux-design | 7 | Cria UX design spec | bmm/workflows/2-plan-workflows/create-ux-design/workflow.md |
| bmad-bmm-create-architecture.md | /bmad:bmm:create-architecture | 7 | Cria architecture doc | bmm/workflows/3-solutioning/create-architecture/workflow.md |
| bmad-bmm-create-epics-and-stories.md | /bmad:bmm:create-epics-and-stories | 7 | Cria epics e stories | bmm/workflows/3-solutioning/create-epics-and-stories/workflow.md |
| bmad-bmm-check-implementation-readiness.md | /bmad:bmm:check-implementation-readiness | 7 | Verifica prontidão | bmm/workflows/3-solutioning/check-implementation-readiness/workflow.md |
| bmad-bmm-create-story.md | /bmad:bmm:create-story | 15 | Cria story file (via workflow.xml OS) | core/tasks/workflow.xml + bmm/workflows/4-implementation/create-story/workflow.yaml |
| bmad-bmm-dev-story.md | /bmad:bmm:dev-story | 15 | Implementa story (via workflow.xml OS) | core/tasks/workflow.xml + bmm/workflows/4-implementation/dev-story/workflow.yaml |
| bmad-bmm-code-review.md | /bmad:bmm:code-review | 15 | Code review adversarial (via workflow.xml OS) | core/tasks/workflow.xml + bmm/workflows/4-implementation/code-review/workflow.yaml |
| bmad-bmm-correct-course.md | /bmad:bmm:correct-course | 15 | Correção de curso (via workflow.xml OS) | core/tasks/workflow.xml + bmm/workflows/4-implementation/correct-course/workflow.yaml |
| bmad-bmm-retrospective.md | /bmad:bmm:retrospective | 15 | Retrospectiva de epic (via workflow.xml OS) | core/tasks/workflow.xml + bmm/workflows/4-implementation/retrospective/workflow.yaml |
| bmad-bmm-sprint-planning.md | /bmad:bmm:sprint-planning | 15 | Gera sprint-status.yaml (via workflow.xml OS) | core/tasks/workflow.xml + bmm/workflows/4-implementation/sprint-planning/workflow.yaml |
| bmad-bmm-sprint-status.md | /bmad:bmm:sprint-status | 15 | Mostra status do sprint (via workflow.xml OS) | core/tasks/workflow.xml + bmm/workflows/4-implementation/sprint-status/workflow.yaml |
| bmad-bmm-quick-dev.md | /bmad:bmm:quick-dev | 7 | Quick dev para features pequenas | bmm/workflows/bmad-quick-flow/quick-dev/workflow.md |
| bmad-bmm-quick-spec.md | /bmad:bmm:quick-spec | 7 | Cria tech spec leve | bmm/workflows/bmad-quick-flow/quick-spec/workflow.md |
| bmad-bmm-document-project.md | /bmad:bmm:document-project | 7 | Documenta projeto existente | bmm/workflows/document-project/workflow.yaml |
| bmad-bmm-generate-project-context.md | /bmad:bmm:generate-project-context | 7 | Gera project-context.md | bmm/workflows/generate-project-context/workflow.md |
| bmad-bmm-qa-generate-e2e-tests.md | /bmad:bmm:qa-generate-e2e-tests | 7 | Gera testes E2E | bmm/workflows/qa-generate-e2e-tests/workflow.yaml |

---

### Módulo TEA (Test Execution Architecture)

| Comando (arquivo .md) | Slash Command | Linhas | O que faz |
|-----------------------|---------------|--------|-----------|
| bmad-agent-tea-tea.md | /bmad:agent:tea:tea | 16 | Ativa agente TEA com persona completa |
| bmad-tea-teach-me-testing.md | /bmad:tea:teach-me-testing | 7 | Sessões progressivas de ensino de testing |
| bmad-tea-testarch-atdd.md | /bmad:tea:testarch:atdd | 15 | Gera testes de aceitação falhando (TDD cycle) |
| bmad-tea-testarch-automate.md | /bmad:tea:testarch:automate | 15 | Automação de testes |
| bmad-tea-testarch-ci.md | /bmad:tea:testarch:ci | 15 | CI/CD test configuration |
| bmad-tea-testarch-framework.md | /bmad:tea:testarch:framework | 15 | Test framework setup |
| bmad-tea-testarch-nfr.md | /bmad:tea:testarch:nfr | 15 | Non-functional requirements testing |
| bmad-tea-testarch-test-design.md | /bmad:tea:testarch:test-design | 15 | Test design strategy |
| bmad-tea-testarch-test-review.md | /bmad:tea:testarch:test-review | 15 | Revisão de testes existentes |
| bmad-tea-testarch-trace.md | /bmad:tea:testarch:trace | 15 | Traceability de testes para requisitos |

---

### Módulo CIS (Creative & Innovation Studio)

| Comando (arquivo .md) | Slash Command | O que faz |
|-----------------------|---------------|-----------|
| bmad-agent-cis-brainstorming-coach.md | /bmad:agent:cis:brainstorming-coach | Ativa coach de brainstorming |
| bmad-agent-cis-creative-problem-solver.md | /bmad:agent:cis:creative-problem-solver | Ativa solucionador criativo |
| bmad-agent-cis-design-thinking-coach.md | /bmad:agent:cis:design-thinking-coach | Ativa coach de design thinking |
| bmad-agent-cis-innovation-strategist.md | /bmad:agent:cis:innovation-strategist | Ativa estrategista de inovação |
| bmad-agent-cis-presentation-master.md | /bmad:agent:cis:presentation-master | Ativa master de apresentações |
| bmad-agent-cis-storyteller.md | /bmad:agent:cis:storyteller | Ativa storyteller |
| bmad-brainstorming.md | /bmad:brainstorming | Inicia sessão de brainstorming |
| bmad-cis-design-thinking.md | /bmad:cis:design-thinking | Workflow de design thinking |
| bmad-cis-innovation-strategy.md | /bmad:cis:innovation-strategy | Workflow de inovação |
| bmad-cis-problem-solving.md | /bmad:cis:problem-solving | Problem solving criativo |
| bmad-cis-storytelling.md | /bmad:cis:storytelling | Storytelling para produto |

---

### Módulo BMB (BMAD Method Builder)

| Comando (arquivo .md) | Slash Command | O que faz |
|-----------------------|---------------|-----------|
| bmad-agent-bmb-agent-builder.md | /bmad:agent:bmb:agent-builder | Ativa agente builder de agentes |
| bmad-agent-bmb-module-builder.md | /bmad:agent:bmb:module-builder | Ativa builder de módulos |
| bmad-agent-bmb-workflow-builder.md | /bmad:agent:bmb:workflow-builder | Ativa builder de workflows |
| bmad-bmb-create-agent.md | /bmad:bmb:create-agent | Cria novo agente BMAD |
| bmad-bmb-create-module.md | /bmad:bmb:create-module | Cria novo módulo |
| bmad-bmb-create-module-brief.md | /bmad:bmb:create-module-brief | Cria brief de módulo |
| bmad-bmb-create-workflow.md | /bmad:bmb:create-workflow | Cria novo workflow |
| bmad-bmb-edit-agent.md | /bmad:bmb:edit-agent | Edita agente existente |
| bmad-bmb-edit-module.md | /bmad:bmb:edit-module | Edita módulo existente |
| bmad-bmb-edit-workflow.md | /bmad:bmb:edit-workflow | Edita workflow existente |
| bmad-bmb-rework-workflow.md | /bmad:bmb:rework-workflow | Refatora workflow |
| bmad-bmb-validate-agent.md | /bmad:bmb:validate-agent | Valida conformidade de agente |
| bmad-bmb-validate-max-parallel-workflow.md | /bmad:bmb:validate-max-parallel-workflow | Valida workflow paralelo |
| bmad-bmb-validate-module.md | /bmad:bmb:validate-module | Valida módulo |
| bmad-bmb-validate-workflow.md | /bmad:bmb:validate-workflow | Valida workflow |

---

### Core / Utility

| Comando (arquivo .md) | Slash Command | O que faz |
|-----------------------|---------------|-----------|
| bmad-help.md | /bmad:help | Analisa estado do projeto e sugere próximos passos |
| bmad-party-mode.md | /bmad:party-mode | Inicia discussão multi-agente simulada |
| bmad-shard-doc.md | /bmad:shard-doc | Divide documento grande em múltiplos arquivos |
| bmad-index-docs.md | /bmad:index-docs | Indexa documentação do projeto |
| bmad-editorial-review-prose.md | /bmad:editorial-review-prose | Review de prosa/texto |
| bmad-editorial-review-structure.md | /bmad:editorial-review-structure | Review de estrutura de documento |
| bmad-review-adversarial-general.md | /bmad:review-adversarial-general | Review adversarial genérico |

---

## Mapeamento Command → Workflow (Fluxo Completo)

### /bmad:bmm:dev-story

```
Slash command: bmad-bmm-dev-story.md (15 linhas)
  ↓ instrui LLM a:
1. Carregar: _bmad/core/tasks/workflow.xml (Core OS)
2. workflow.xml instrui: carregar _bmad/bmm/workflows/4-implementation/dev-story/workflow.yaml
3. workflow.yaml resolve variáveis:
   - config_source → _bmad/bmm/config.yaml
   - instructions → _bmad/bmm/workflows/4-implementation/dev-story/instructions.xml
   - validation → _bmad/bmm/workflows/4-implementation/dev-story/checklist.md
4. workflow.xml executa instructions.xml (10 steps XML)
5. Step 1: descobre story no sprint-status.yaml
6. Steps 2-9: implementa, testa, valida
7. Step 10: comunica conclusão ao usuário
```

### /bmad:bmm:create-prd

```
Slash command: bmad-bmm-create-prd.md (7 linhas)
  ↓ instrui LLM a:
1. Carregar: _bmad/bmm/workflows/2-plan-workflows/create-prd/workflow-create-prd.md
2. workflow-create-prd.md carrega: _bmad/bmm/config.yaml (variáveis do projeto)
3. Instrui: carregar steps-c/step-01-init.md
4. step-01 detecta estado → carrega step-02
5. step-02 carrega data/project-types.csv e data/domain-complexity.csv
6. Cada step ao completar (menu C): carrega próximo step da lista
7. step-12: finaliza, carrega _bmad/core/tasks/help.md
```

### /bmad:agent:bmm:dev

```
Slash command: bmad-agent-bmm-dev.md (16 linhas)
  ↓ instrui LLM a:
1. Carregar: _bmad/bmm/agents/dev.md (arquivo de persona completo)
2. Ler seção <activation> do agente
3. Exibir saudação/greeting
4. Apresentar menu numerado de capacidades
5. Aguardar input do usuário
6. Usuário escolhe workflow → agente invoca o workflow correspondente
```

### /bmad:party-mode

```
Slash command: bmad-party-mode.md (7 linhas)
  ↓ instrui LLM a:
1. Carregar: _bmad/core/workflows/party-mode/workflow.md
2. workflow.md instrui: identificar todos os agentes BMAD instalados
3. Simula "discussão em grupo" com o LLM interpretando múltiplos agentes
4. Todos os diálogos no formato: "AgentName (Role): dialogue"
5. É SIMULADO no mesmo contexto — não são threads paralelas
```

---

## Análise: Experiência do Desenvolvedor

### Como o dev usa esses commands no dia-a-dia

#### Ciclo típico de desenvolvimento com BMAD:

**Dia 1 (Análise):**
```
/bmad:bmm:create-product-brief    → conversa colaborativa, gera brief
/bmad:bmm:domain-research         → pesquisa web, gera research doc
```

**Dia 2 (Planejamento):**
```
/bmad:bmm:create-prd              → 12 steps colaborativos, gera prd.md
/bmad:bmm:create-ux-design        → 14 steps, gera ux-design.md
```

**Dia 3 (Solutioning):**
```
/bmad:bmm:create-architecture     → 8 steps, gera architecture.md
/bmad:bmm:create-epics-and-stories → 4 steps, gera epics.md
/bmad:bmm:sprint-planning         → gera sprint-status.yaml
```

**Dia 4+ (Implementação — ciclo repetido por story):**
```
/bmad:bmm:create-story            → gera story file rico em contexto
/bmad:bmm:dev-story               → implementa story completa
/bmad:bmm:code-review             → revisão adversarial
/bmad:bmm:sprint-status           → verifica progresso
```

**Fim de epic:**
```
/bmad:bmm:retrospective           → retrospectiva simulada em party mode
```

#### Experiência de UX dos commands

Os commands têm nomenclatura hierárquica: `bmad:{módulo}:{subcomando}`. Isso permite autocomplete no IDE e agrupa commands por função. A descrição no frontmatter `description: '...'` é usada para ajudar o usuário a entender quando usar cada command.

Cada command file é intencionalmente minimalista (7-16 linhas). A "inteligência" está nos arquivos que são carregados, não no command em si. O command é apenas o ponto de entrada.

#### Quick Flow vs BMM

O BMAD oferece duas velocidades:
- **Quick Flow** (`/bmad:bmm:quick-dev`, `/bmad:bmm:quick-spec`): Para features pequenas e bem definidas, sem ciclo completo de PRD
- **BMM completo**: Para projetos novos ou grandes mudanças que precisam de planejamento estruturado

O quick-dev tem lógica de escalation automática: se detectar que o pedido é complexo demais, instrui o usuário a usar o fluxo completo.

#### Limitações IDE Integration

1. Os commands dependem de `{project-root}` sendo resolvido corretamente pelo IDE. No Claude Code, isso é resolvido automaticamente para o diretório do projeto.

2. Não há verificação automática de que os arquivos referenciados existem antes de tentar carregá-los. Se `_bmad/` não foi instalado, o slash command vai falhar silenciosamente ou com erro de "file not found".

3. Não há mecanismo de "lock" de sessão — se o usuário abre duas sessões paralelas com o mesmo projeto, ambas podem modificar o mesmo `sprint-status.yaml` simultaneamente.

4. O `settings.local.json` controla permissões de bash, mas não há mecanismo de permissões BMAD-específico (diferente do AIOX que tem camadas de guardrails programáticos).
