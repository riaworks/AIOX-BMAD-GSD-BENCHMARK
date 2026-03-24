# BMAD-05: Arquitetura Completa — Topologia e Fluxos

> Síntese baseada em BMAD-01 (estrutura), BMAD-02 (agentes), BMAD-03 (workflows), BMAD-04 (IDE integration).
> Todos os diagramas e fluxos derivados de leitura direta dos arquivos fonte.

---

## Topologia do Sistema (Visão Completa)

```
┌─────────────────────────────────────────────────────────────────────┐
│                    IDE (Claude Code / Cursor)                        │
│              slash commands → .claude/commands/*.md                  │
│         (68 commands, 7-16 linhas cada, zero lógica própria)        │
└──────────────────────────────┬──────────────────────────────────────┘
                               │ 1. Carrega arquivo
                               ▼
┌─────────────────────────────────────────────────────────────────────┐
│                   ENTRY POINT (3 padrões):                           │
│                                                                      │
│  [A] Agent File: _bmad/{módulo}/agents/{agent}.md                   │
│      → lê persona + menu + activation                                │
│                                                                      │
│  [B] Workflow MD: _bmad/{módulo}/workflows/.../workflow.md           │
│      → lê config.yaml → carrega step-01.md                          │
│                                                                      │
│  [C] workflow.xml (Core OS) + workflow.yaml (config)                 │
│      → XML engine executa instructions.xml                           │
└──────────┬────────────────────┬────────────────────────────────────┘
           │                    │
           ▼ [A]                ▼ [B] ou [C]
┌──────────────────┐   ┌──────────────────────────────────────────────┐
│   AGENT LAYER    │   │              WORKFLOW ENGINE                   │
│                  │   │                                                │
│  bmad-master     │   │  TIPO B — Step-File Architecture:             │
│  pm, analyst,    │   │  ┌──────────────────────────────────────┐     │
│  architect, dev  │   │  │ step-01-init.md (em memória)         │     │
│  sm, qa, ux      │   │  │   ↓ (usuário seleciona [C])          │     │
│  tea, bmb-agents │   │  │ step-02-*.md (substitui step-01)     │     │
│  cis-agents      │   │  │   ↓ (usuário seleciona [C])          │     │
│                  │   │  │ step-03-*.md ...                      │     │
│  Cada agente     │   │  │   [A] → advanced-elicitation/        │     │
│  carrega:        │   │  │   [P] → party-mode/workflow.md        │     │
│  - persona       │   │  │   [C] → próximo step                  │     │
│  - custom menu   │   │  └──────────────────────────────────────┘     │
│  - linked tasks  │   │                                                │
│  - sidecar files │   │  TIPO C — XML Engine:                         │
│  - knowledge     │   │  ┌──────────────────────────────────────┐     │
│    (TEA only)    │   │  │ workflow.xml (Core OS)               │     │
│                  │   │  │   ↓ carrega workflow.yaml            │     │
│  Agent invoca    │   │  │   ↓ carrega instructions.xml         │     │
│  workflows via   │   │  │ <step n="1"> ... </step>             │     │
│  seus menus      │   │  │ <step n="2"> ...                      │     │
│                  │   │  │   <check if="condition">             │     │
└──────────────────┘   │  │     <action>...</action>             │     │
                       │  │   </check>                           │     │
                       │  │   <goto anchor="..." />              │     │
                       │  │ </step>                              │     │
                       │  └──────────────────────────────────────┘     │
                       └──────────────────────────────────────────────┘
                                        │
                                        ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    SHARED INFRASTRUCTURE                             │
│                                                                      │
│  _bmad/bmm/config.yaml           (variáveis do projeto)             │
│  _bmad/core/tasks/workflow.xml   (Core OS para XML workflows)       │
│  _bmad/core/tasks/help.md        (task de ajuda — endpoint comum)   │
│  _bmad/core/workflows/           (party-mode, advanced-elicitation) │
│                                                                      │
│  INPUT DISCOVERY PROTOCOL (presente em todos os workflows):         │
│  - {planning_artifacts}/**                                           │
│  - {output_folder}/**                                               │
│  - {product_knowledge}/**                                            │
│  - docs/**                                                           │
│  Sharding: se *foo*.md não existe, busca *foo*/index.md             │
└─────────────────────────────────────────────────────────────────────┘
                                        │
                                        ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    ARTIFACT LAYER                                    │
│                                                                      │
│  {planning_artifacts}/           (documentos de planejamento)        │
│    ├── product-brief-*.md                                           │
│    ├── research/*.md                                                 │
│    ├── prd.md                                                        │
│    ├── ux-design.md                                                  │
│    ├── architecture.md                                               │
│    └── epics.md                                                      │
│                                                                      │
│  {implementation_artifacts}/     (documentos de implementação)      │
│    ├── sprint-status.yaml        (ÚNICO ESTADO PERSISTENTE)         │
│    ├── stories/*.md              (story files ricos em contexto)     │
│    └── tech-spec-*.md            (quick-flow specs)                 │
│                                                                      │
│  project-context.md              (projeto-level knowledge)          │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Fluxo 1: Prompt simples do usuário (sem agente ativo)

**Cenário:** Usuário digita `/bmad:help` em uma nova sessão.

```
1. Claude Code reconhece o slash command "/bmad:help"
2. Lê .claude/commands/bmad-help.md (7 linhas):
   "Read the entire task file at: {project-root}/_bmad/core/tasks/help.md"
3. LLM carrega _bmad/core/tasks/help.md COMPLETO
4. help.md instrui o LLM a:
   a. Descobrir o estado atual do projeto (quais artifacts existem)
   b. Buscar: brief, prd, architecture, epics, sprint-status
   c. Analisar o que está completo e o que está faltando
   d. Sugerir próximos passos baseado no estado detectado
5. LLM apresenta análise do estado do projeto e recomendações
6. Sessão termina (sem estado persistido além dos arquivos existentes)
```

**Tokens carregados:** help.md (~300 tokens) + conteúdo dos artifacts existentes (variável)

---

## Fluxo 2: Ativação de agente via slash command

**Cenário:** Usuário digita `/bmad:agent:bmm:pm` para ativar o PM.

```
1. Claude Code reconhece "/bmad:agent:bmm:pm"
2. Lê .claude/commands/bmad-agent-bmm-pm.md (16 linhas):
   <agent-activation CRITICAL="TRUE">
   1. LOAD the FULL agent file from {project-root}/_bmad/bmm/agents/pm.md
   ...
   </agent-activation>
3. LLM carrega _bmad/bmm/agents/pm.md COMPLETO
4. pm.md contém (estrutura típica de agente BMAD):
   - Frontmatter YAML: nome, descrição, módulo, persona, configuração
   - Seção <persona>: características, estilo de comunicação, expertise
   - Seção <activation>: sequência de inicialização (greeting, menu)
   - Seção [linked-tasks]: lista de workflows que o PM pode invocar
   - Sidecar opcional: arquivos de configuração adicionais
5. LLM segue <activation>:
   a. Exibe greeting personalizado: "Hey, I'm [Name], your PM..."
   b. Apresenta menu numerado de capacidades disponíveis
   c. HALT — aguarda input do usuário
6. Usuário escolhe uma opção (ex: "create PRD")
7. PM invoca o workflow correspondente:
   "Loading the PRD creation workflow now..."
   → Efetivamente: carrega workflow-create-prd.md e segue suas instruções
```

**Tokens carregados:** command (16) + agent.md (~3.000-6.000 tokens típicos)

---

## Fluxo 3: Execução de workflow com progressive disclosure

**Cenário:** `/bmad:bmm:create-product-brief` em um projeto sem brief existente.

```
1. Command file (7 linhas) instrui: carregar create-product-brief/workflow.md
2. workflow.md é carregado (~400 tokens):
   - Define arquitetura do workflow
   - Carrega _bmad/bmm/config.yaml (resolve variáveis)
   - Instrui: carregar step-01-init.md
3. step-01-init.md é carregado (~900 tokens):
   - Detecta: não há product-brief existente → fresh workflow
   - Busca docs de input: brainstorming, research, project-context
   - Cria product-brief-{date}.md a partir do template
   - Frontmatter YAML do output: { stepsCompleted: [], inputDocuments: [] }
   - Reporta ao usuário o que foi encontrado
   - Auto-proceed: carrega step-02-vision.md
4. step-01 É DESCARTADO DA MEMÓRIA (step-file architecture)
5. step-02-vision.md é carregado (~1.100 tokens):
   - LLM nunca viu step-02 antes — contexto fresh
   - Inicia descoberta colaborativa de visão
   - Gera conteúdo: Executive Summary, Core Vision, Problem Statement
   - Appends ao product-brief.md (não reescreve)
   - Atualiza frontmatter: { stepsCompleted: [1, 2] }
   - Apresenta menu [A] Advanced Elicitation [P] Party Mode [C] Continue
   - HALT — aguarda input
6. Usuário escolhe [C]:
   - Salva seção ao documento de output
   - step-02 é DESCARTADO DA MEMÓRIA
   - step-03-users.md é carregado (~1.000 tokens)
7. [Repete até step-06-complete]
8. step-06: carrega help.md → apresenta próximos passos

Invariante fundamental: Em qualquer momento, apenas 1 step está em memória.
O "estado" do workflow vive no frontmatter YAML do documento de output.
```

**Token budget por sessão de step:** workflow.md (~400) + step (~1.000) + conteúdo acumulado + contexto do LLM

---

## Fluxo 4: Party Mode multi-agent

**Cenário:** Usuário seleciona [P] Party Mode durante create-product-brief/step-02-vision.

```
1. Step-02 instrui: carregar _bmad/core/workflows/party-mode/workflow.md
2. party-mode workflow é carregado
3. party-mode instrui o LLM a:
   a. Identificar TODOS os agentes BMAD instalados (_bmad/*/agents/*.md)
   b. Para cada agente: ler sua persona para simular perspectiva
   c. Apresentar "discussão em grupo" sobre o conteúdo atual (vision)
4. O LLM simula MÚLTIPLOS AGENTES na MESMA sessão de contexto:
   "Bob (PM): I see the problem differently..."
   "Alice (Architect): From a technical standpoint..."
   "User participates"
5. Após discussion: LLM sintetiza insights
6. Retorna para step-02 menu [A/P/C] com novo conteúdo proposto

CRÍTICO: Não são threads/sessões paralelas. É UM LLM interpretando
múltiplos papéis. "Party Mode" é roleplay estruturado, não multi-agent real.

Diferença do AIOX: AIOX V5 usa subagents REAIS (cada um com contexto
independente). BMAD usa simulação em único contexto.
```

---

## Fluxo 5: TEA knowledge loading seletivo

**Cenário:** `/bmad:agent:tea:tea` → usuário escolhe "ATDD"

```
1. Slash command carrega: _bmad/tea/agents/tea.md (arquivo de agente)
2. tea.md (TEA = Test Execution Architecture) contém:
   - Persona: especialista em testing
   - Menu: lista de sub-workflows (ATDD, Automate, CI, Framework, etc.)
   - Knowledge loading: TEA carrega conhecimento de testing SELETIVAMENTE
     baseado no que o usuário escolhe
3. Usuário escolhe "ATDD"
4. TEA instrui: carregar /bmad:tea:testarch:atdd
5. testarch/atdd workflow carrega:
   - workflow.yaml (config)
   - Através de workflow.xml (Core OS): carrega atdd/instructions.xml
6. TEA agent tem "sidecar" de conhecimento técnico específico:
   - frameworks de teste por linguagem
   - padrões BDD
   - exemplos de test scenarios
7. Seletividade: TEA NÃO carrega todo seu conhecimento de uma vez.
   Carrega o knowledge set específico do sub-workflow escolhido.

Isso é diferente de LLM genérico: TEA tem conhecimento curado e
estruturado que vai além do training data puro.
```

---

## Fluxo 6: BMB criação de novo agente

**Cenário:** `/bmad:bmb:create-agent` para criar um agente customizado.

```
1. Command carrega: _bmad/bmb/workflows/agent/workflow-create-agent.md
2. workflow instrui: ativar Agent Builder persona
3. Agent Builder faz perguntas sobre o novo agente:
   - Qual módulo? (BMM, TEA, CIS, custom)
   - Qual persona? Expertise? Communication style?
   - Quais workflows o agente deve conhecer?
   - Quais sidecar files? Knowledge base?
4. Agent Builder GERA o arquivo do novo agente seguindo o template padrão
5. Gera também: command file para slash command
6. BMB tem validators: validate-agent.md → verifica conformidade do agente
   gerado com as especificações do BMAD

Isso é o BMAD sendo meta-extensível: um agente que cria outros agentes,
seguindo os mesmos padrões dos agentes existentes.
```

---

## Mapa de Delegação Entre Agentes

```
bmad-master
├── Pode invocar QUALQUER workflow de qualquer módulo
├── Papel: orquestrador e facilitador geral
└── Ponto de entrada recomendado para novos usuários

pm (Product Manager)
├── create-product-brief
├── create-prd (create + edit + validate)
├── correct-course
└── Fase 1 + Fase 2 principal

analyst
├── domain-research
├── market-research
├── technical-research
└── Fase 1 research principal

architect
├── create-architecture
└── check-implementation-readiness (parcial)

sm (Scrum Master)
├── create-epics-and-stories
├── check-implementation-readiness
├── sprint-planning
├── sprint-status
├── correct-course
├── retrospective
└── Fase 3 + Fase 4 orchestration

dev
├── create-story
├── dev-story
├── code-review
├── quick-dev
└── Fase 4 implementation principal

qa
└── qa-generate-e2e-tests

ux-designer
└── create-ux-design

tea (Test Architect)
├── testarch-atdd
├── testarch-automate
├── testarch-ci
├── testarch-framework
├── testarch-nfr
├── testarch-test-design
├── testarch-test-review
├── testarch-trace
└── teach-me-testing

bmad-master / qualquer agente
├── party-mode (pode ser invocado de dentro de qualquer workflow)
├── advanced-elicitation (pode ser invocado de dentro de qualquer workflow)
└── help (endpoint comum de todos os workflows)
```

---

## Token Cost: Visão Completa

### Overhead Fixo (sempre carregado por invocação)

| Componente | Tokens estimados | Quando carregado |
|------------|-----------------|-----------------|
| Slash command file | 7-16 | Toda invocação |
| config.yaml | ~200 | Por workflow |
| workflow.md (entry point) | ~300-600 | Por workflow |
| workflow.xml (Core OS) | ~500-800 | XML workflows only |
| help.md (ao final) | ~300 | Ao completar workflows |

### Overhead por Agente (tokens do arquivo do agente)

| Agente | Tokens estimados | Componentes |
|--------|-----------------|-------------|
| bmad-master | ~3.000-5.000 | persona + todos os workflows |
| pm | ~3.000-4.000 | persona + menu + linked tasks |
| analyst | ~2.500-3.500 | persona + research knowledge |
| architect | ~3.000-4.000 | persona + architectural patterns |
| dev | ~2.500-3.500 | persona + dev patterns |
| sm | ~2.500-3.500 | persona + sprint workflows |
| tea | ~5.000-8.000 | persona + testing knowledge base |
| ux-designer | ~3.000-4.000 | persona + UX frameworks |
| bmb agents | ~2.000-3.000 | persona + template creation |
| cis agents | ~2.000-3.000 | persona + creative frameworks |

**Nota:** Esses são os tokens dos ARQUIVOS DOS AGENTES apenas. O contexto de conversa e os documentos de input carregados se somam a isso.

### Overhead por Workflow (tokens de instruções por step)

| Workflow | Steps | Tokens/step (médio) | Total instruções |
|----------|-------|---------------------|-----------------|
| create-product-brief | 6 | ~1.000 | ~6.000 |
| domain-research | 6 | ~1.200 | ~7.200 |
| create-prd (create) | 12 | ~900 | ~10.800 |
| create-prd (validate) | 13 | ~700 | ~9.100 |
| create-ux-design | 14 | ~800 | ~11.200 |
| create-architecture | 8 | ~900 | ~7.200 |
| create-epics-stories | 4 | ~1.100 | ~4.400 |
| check-impl-readiness | 6 | ~900 | ~5.400 |
| create-story | 6 | ~1.500 | ~9.000 |
| dev-story | 10 | ~1.200 | ~12.000 |
| code-review | 5 | ~1.000 | ~5.000 |
| sprint-planning | 5 | ~900 | ~4.500 |
| quick-dev | 6 | ~700 | ~4.200 |
| quick-spec | 4 | ~900 | ~3.600 |

**Eficiência chave:** Apenas UM step é carregado por vez. Um workflow de 12 steps não carrega todos os 10.800 tokens simultaneamente — carrega ~900 tokens por etapa. O custo total é distribuído ao longo de múltiplas chamadas de API.

### Input Documents (variável)

| Documento | Tokens típicos |
|-----------|---------------|
| product-brief.md | ~2.000-5.000 |
| prd.md | ~5.000-15.000 |
| architecture.md | ~3.000-8.000 |
| epics.md | ~4.000-10.000 |
| project-context.md | ~1.000-3.000 |
| story file (com Dev Notes) | ~2.000-5.000 |
| sprint-status.yaml | ~500-2.000 |

---

## O que torna o BMAD eficiente

### 1. Just-In-Time Context Loading (Evidência direta)

De todo workflow.md do BMAD:
```
Just-In-Time Loading: Only the current step file is in memory —
never load future step files until told to do so
```

O LLM não carrega o workflow inteiro de uma vez. Carrega step-a-step. Um workflow de 14 steps (create-ux-design) nunca custa 14 × (tokens do step) em uma única chamada de API. Custa 1 × (tokens do step) por chamada.

### 2. Progressive Disclosure Verdadeira (Evidência direta)

O step-02 do create-prd instrui explicitamente:
```
🎯 Focus on classification and understanding - no content generation yet
🚫 FORBIDDEN to generate executive summary or vision statements (that's next steps)
```

Cada step tem escopo exatamente delimitado. O LLM não pode "adiantar" trabalho de steps futuros. Isso é importante porque reduz o risco de o LLM gerar conteúdo prematuro baseado em suposições.

### 3. Append-Only Building (Evidência direta)

De workflow.md:
```
Append-Only Building: Build documents by appending content as directed
to the output file. NEVER rewrite completed sections.
```

O documento de output nunca é reprocessado por completo. Cada chamada de API só precisa ter o step atual + o diff a ser adicionado no contexto.

### 4. State Persistence via YAML Frontmatter (Evidência direta)

O frontmatter YAML do documento de output serve como estado persistido entre sessões:
```yaml
stepsCompleted: [1, 2, 3]
lastStep: 3
inputDocuments: [brief.md, research.md]
status: in-progress
```

Um usuário pode sair e retornar dias depois. O step-01b detecta automaticamente o estado e retoma exatamente onde parou. Não há dependência de histórico de conversa.

### 5. Anti-Hallucination como Arquitetura (Evidência direta)

Do dev-story instructions.xml:
```xml
<critical>NEVER mark a task complete unless ALL conditions are met
— NO LYING OR CHEATING</critical>
<critical>Execute continuously without pausing until all tasks/subtasks
are complete or explicit HALT condition</critical>
```

Do code-review instructions.xml:
```xml
<check if="total_issues_found lt 3">
  <critical>NOT LOOKING HARD ENOUGH - Find more problems!</critical>
```

Esses são guardrails comportamentais escritos diretamente nas instruções do workflow, não em código externo.

### 6. Estrutura XML para Lógica Complexa (Evidência direta)

Os workflows da Fase 4 usam XML com `<check if>`, `<goto anchor>`, `<invoke-protocol>` — construções que expressam lógica condicional complexa de forma mais precisa do que markdown. Exemplo do create-story:
```xml
<check if="user chooses '1'">
  <action>HALT - Run create-story to create next story</action>
</check>
<check if="user provides story file path">
  <action>Store user-provided story path as {{story_path}}</action>
  <goto anchor="task_check" />
</check>
```

---

## O que FALTA no BMAD comparado ao AIOX V5

### 1. Autonomia Verdadeira

O AIOX V5 tem `autonomous-build-loop.js`, `build-orchestrator.js`, `parallel-executor.js` — código JavaScript real que executa autonomamente por horas sem intervenção humana.

O BMAD requer HALT gates em cada step. O usuário deve pressionar [C] para avançar. O `dev-story` é o único workflow que executa continuamente (sem menu por task), mas ainda exige interação ao iniciar e encerrar.

**Evidência BMAD:** `⏸️ ALWAYS halt at menus and wait for user input` — regra crítica em todos os workflows.

**Evidência AIOX:** `autonomous-build-loop.js` — executa histórias em loop sem intervenção.

### 2. Recovery Programático

O AIOX tem `recovery-handler.js` — código que detecta e recupera falhas automaticamente. Se uma wave de execução falha, o sistema tenta estratégias alternativas programaticamente.

O BMAD tem HALT conditions (`HALT and request guidance`) — ao encontrar um problema, para e pede orientação humana. A "recuperação" é manual.

### 3. Hooks JavaScript Executados pelo Sistema

O AIOX usa hooks Node.js reais: `agent-exit-hooks.js`, scripts que rodam antes/depois de operações. São side effects programáticos que executam fora do contexto do LLM.

O BMAD não tem runtime JavaScript. Tudo são instruções de texto. O `workflow.xml` não é executado por um parser XML — é lido pelo LLM como texto estruturado que guia seu comportamento.

### 4. Guardrails Multi-Camada Programáticos

O AIOX tem: `permission-mode.js`, `operation-guard.js`, `circuit-breaker.js`, `framework-governor.js` — múltiplas camadas de guardrails implementadas em código, executadas pelo runtime, independentes do LLM.

O BMAD tem: guardrails apenas como texto de instrução dentro dos próprios workflows. Se o LLM não seguir as instruções, não há enforcement programático.

### 5. Execução Paralela Real

O AIOX tem `parallel-executor.js` e `wave-executor.js` — execução real de múltiplos subagentes em paralelo.

O BMAD tem "Party Mode" — simulação de múltiplos agentes dentro de um único contexto de LLM. Não é paralelo.

---

## O que o BMAD FAZ MELHOR que o AIOX V5

### 1. Token Efficiency na Instrução

Os command files do BMAD têm 7-16 linhas. Os step files têm ~100-200 linhas cada. As instruções são densas e precisas.

O AIOX tem scripts JS gigantescos (`autonomous-build-loop.js`, `build-orchestrator.js`) que são carregados completos. O overhead de instruções por operação é muito maior.

**Diferença prática:** No BMAD, criar um PRD usa ~10.800 tokens de instruções distribuídos em 12 chamadas de API (~900/step). No AIOX, o overhead de infraestrutura por execução inclui múltiplos arquivos JS, múltiplos agents configs, etc.

### 2. Progressive Disclosure como Mecanismo de Qualidade

O BMAD força o LLM a fazer UMA coisa de cada vez. Step-02 é proibido de gerar executive summary (step-03 territory). Isso previne que o LLM antecipe e gere conteúdo prematuro.

O AIOX não tem esse mecanismo — um agente pode gerar tudo de uma vez se quiser.

### 3. TEA como Módulo Especializado

O AIOX V5 não tem um módulo dedicado de Test Architecture. O BMAD-TEA é um módulo completo com 10+ sub-workflows, conhecimento curado de testing, e integração com o ciclo de desenvolvimento.

### 4. XML Structure para Lógica Complexa

O XML dos workflows da Fase 4 é mais expressivo do que qualquer estrutura markdown para representar lógica condicional:
```xml
<check if="story_num > 1">
  <action>Find previous story and extract learnings</action>
</check>
<check if="git repository detected">
  <action>Get last 5 commit titles for patterns</action>
</check>
```

Isso é mais legível e menos ambíguo do que markdown equivalente.

### 5. Compilation Pipeline para Agentes

O BMAD v6.1 tem um pipeline de compilação (pasta `src/` + `dist/`) onde os agentes são compilados de templates. O AIOX V5 não tem compilação — os arquivos são editados diretamente.

### 6. BMB (BMAD Method Builder)

O AIOX não tem um módulo equivalente ao BMB para criar novos agentes e workflows. O BMAD é auto-extensível por design, com validators e templates para criar novos agentes conforme o padrão.

---

## O que FALTA no BMAD comparado ao GSD2

O GSD2 (Generic Software Development 2) é um framework diferente. Comparação honesta baseada no contexto disponível:

### 1. Controle Programático de Sessões

O GSD2 tem mecanismo de sessões frescas — garante que cada tarefa seja executada em um contexto limpo, sem contaminação de conversas anteriores.

O BMAD roda tudo na mesma sessão do IDE. O estado é gerenciado via frontmatter YAML, mas o contexto de conversa pode acumular.

### 2. Git Automation

O GSD2 tem integração direta com git — commits automáticos, branch management, etc.

O BMAD usa git apenas de forma read-only (para detectar mudanças no code-review). Não commita automaticamente.

### 3. Controle de Ambiente de Execução

O GSD2 pode especificar como e onde os comandos são executados.

O BMAD delega execução de bash ao settings.local.json + permissões do Claude Code — sem controle próprio sobre o ambiente.

---

## Conclusão: Classificação Final do BMAD

### O que o BMAD É

O BMAD-METHOD é um **sistema de prompt engineering estruturado de alta sofisticação**, com os seguintes componentes:

1. **Prompt Engineering:** ~95% do sistema são arquivos de texto (MD, XML, YAML) que instruem LLMs como se comportar. Não há código que "executa" independentemente do LLM.

2. **Arquitetura de Contexto:** A inovação real está em COMO o contexto é gerenciado — just-in-time loading, state persistence via YAML, append-only building. Essas são soluções arquiteturais para os limitações de contexto dos LLMs.

3. **Protocolo de Colaboração:** O BMAD define um protocolo de trabalho entre humano e LLM — com gates, menus, checkpoints. É um ritual de trabalho codificado em arquivos de instrução.

4. **Organização de Conhecimento:** O TEA module e os agents files são bases de conhecimento curadas e estruturadas para domínios específicos (testing, architecture, product management).

### O que o BMAD NÃO É

- Não é um sistema de agentes autônomos (não há agentes executando em paralelo de verdade)
- Não é um framework com código de runtime próprio (tudo roda dentro do LLM)
- Não é um sistema de automação (requer interação humana em cada step)

### Valor Real vs. Hype de Marketing

**Valor real documentado:**
1. O mecanismo de just-in-time loading genuinamente reduz o overhead de contexto por sessão
2. O append-only building genuinamente previne regressões ao gerar documentos longos
3. O step-file architecture genuinamente reduz alucinações ao focar o LLM em um scope pequeno
4. O state tracking via frontmatter genuinamente permite resumir workflows entre sessões
5. O create-story "context engine" genuinamente melhora a qualidade de implementação ao dar ao dev-agent guardrails extraídos do codebase real (git commits, arquivos anteriores, arquitetura)

**Marketing exagerado:**
- "Multi-agent" — não é multi-agent real, é roleplay estruturado
- "Autonomous" — requer aprovação humana em cada step da maioria dos workflows
- "AI-native development methodology" — é fundamentalmente um conjunto de templates de prompt muito bem organizados

**Veredito:** O BMAD é a **melhor implementação disponível publicamente de engenharia de prompt estruturada para desenvolvimento de software**. Seu valor está na organização, cobertura completa do ciclo de desenvolvimento (ideação → produção), e nos mecanismos anti-hallucination. Não é um sistema de código real, mas é muito mais do que "apenas prompts".

A comparação honesta é: BMAD está para desenvolvimento de software como um metodologia ágil está para gestão de projetos — fornece estrutura, rituais e disciplina que produzem resultados melhores, mesmo que a "execução" ainda dependa das pessoas (ou LLMs) envolvidos.
