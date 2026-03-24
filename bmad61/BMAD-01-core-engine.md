# BMAD-01: Core Engine — Análise Profunda

> Gerado em: 2026-03-13
> Fonte v6.1: `z_instalacoes/bmad6/src/core/`
> Fonte Legado: `docs_old/quicktask-bmad/_bmad/core/`

---

## CONTEXTO: Evolução Arquitetural v5→v6.1

### Antes (pre-v6.1): workflow.xml + XML Tasks

A arquitetura legada (versão 6.0.3, encontrada instalada em `docs_old/quicktask-bmad/_bmad/`) é baseada em **XML como linguagem de definição de prompts estruturados**. Os componentes centrais são:

- **Agentes** (`.md` com bloco XML embutido): O arquivo `bmad-master.md` contém frontmatter YAML + um bloco XML `<agent>` completo com tags `<activation>`, `<persona>`, `<menu>`, `<menu-handlers>`, `<rules>`. O LLM recebe todo esse conteúdo como instrução.
- **Tasks** (`.xml`): Arquivos como `editorial-review-prose.xml`, `shard-doc.xml`, `review-adversarial-general.xml` são estruturados com tags XML `<task>`, `<llm>`, `<inputs>`, `<flow>`, `<step>`, `<action>`, `<check>`, `<ask>`, `<halt-conditions>`. Cada tag serve como instrução direta ao LLM.
- **workflow.xml** (motor central): Um único arquivo de 234 linhas que funciona como **interpretador de workflows**. O LLM lê esse arquivo e o usa para executar qualquer `workflow.yaml` apontado. O workflow.xml define regras de execução, modos (normal/yolo), tags suportadas e protocolos reutilizáveis (como `discover_inputs`).
- **Workflows** (`.yaml` + `.md` de steps): Workflows como brainstorming usam `workflow.md` para inicialização e arquivos de step em Markdown para execução. O motor workflow.xml rege a execução dos steps.
- **Referência via slash commands**: No `help.md` legado, as referências são `command` prefixado com `/` — por exemplo, `/bmad-help`, `/bmad-brainstorming`. O agente registrado via Claude Code recebe slash commands diretos.

### Agora (v6.1): Skills-based + SKILL.md

A v6.1 (lançada 2026-03-12) aboliu o `workflow.xml` como motor central e substituiu por uma arquitetura baseada em **Skills**:

- **Cada task/workflow é uma Skill independente**: Uma Skill é composta por dois arquivos: `SKILL.md` (frontmatter YAML com `name` + `description` + ponteiro para `workflow.md`) e `workflow.md` (as instruções reais de execução). O `SKILL.md` é o ponto de entrada.
- **SKILL.md é um proxy trivial**: O conteúdo de todos os `SKILL.md` analisados é literalmente `Follow the instructions in [workflow.md](workflow.md).` — 6 linhas no total, incluindo frontmatter. A lógica real está no `workflow.md`.
- **Agentes passam de XML para YAML**: O `bmad-master.agent.yaml` é um arquivo YAML puro (sem XML embutido), mas os utility components de build ainda geram XML ao montar o agente final para o Claude Code. A distinção é no formato de **source** — o YAML é compilado/traduzido para o formato que o Claude Code entende.
- **Referência via skill name sem slash**: No `bmad-help/workflow.md` v6.1, as referências são skill names em backticks — por exemplo, `` `bmad-help` ``, `` `bmad-brainstorming` `` — sem `/` prefix. O mecanismo de invocação mudou de slash commands do Claude Code para invocação de skill por nome.
- **Remoção de workflow.xml**: O motor XML de execução foi eliminado. A lógica que antes estava codificada em `workflow.xml` (progressão de steps, modos, protocolos como `discover_inputs`) agora é distribuída nas instruções em Markdown dentro de cada `workflow.md`.
- **Utility components como blocos de construção**: Os snippets XML em `src/utility/agent-components/` (activation-steps, handlers, rules) são partes reutilizáveis que o sistema de build compõe para gerar os arquivos finais de agentes. Não são executados diretamente pelo LLM — são incluídos no artefato final compilado.

---

## Diagrama de Fluxo Completo

### Fluxo Legado (pre-v6.1)

```
humano digita `/bmad-master` no Claude Code
    ↓
Claude Code carrega o arquivo `_bmad/core/agents/bmad-master.md`
    ↓
LLM lê o arquivo completo:
  - frontmatter YAML (name, description)
  - bloco XML <agent> com <activation>, <persona>, <menu>, <rules>
    ↓
LLM executa <activation> step by step:
  step 1: "Load persona" (já em contexto)
  step 2: LE {project-root}/_bmad/core/config.yaml → armazena {user_name}, {communication_language}, {output_folder}
  step 3-9: greeting, menu display, espera input
    ↓
humano seleciona opção do menu (ex: PM = Party Mode)
    ↓
LLM extrai atributo exec="{project-root}/_bmad/core/workflows/party-mode/workflow.md"
  → handler type="exec": lê e segue o arquivo apontado
    OU
humano digita `/bmad-brainstorming` (slash command direto)
    ↓
Claude Code localiza skill registrada → carrega workflow.md
    ↓
workflow.md referencia `advancedElicitationTask` = `{project-root}/_bmad/core/workflows/advanced-elicitation/workflow.xml`
    ↓
LLM lê workflow.xml (motor de execução):
  - <flow> com steps numerados
  - tags <action>, <ask>, <check>, <invoke-workflow>, <template-output>
  - protocols: discover_inputs
    ↓
Para cada step: LLM executa as actions, pergunta ao usuário onde necessário
  - template-output → salva arquivo, oferece [a] Advanced Elicitation / [c] Continue / [p] Party-Mode / [y] YOLO
    ↓
output → arquivo salvo em {output_folder}
```

### Fluxo v6.1 (novo)

```
humano invoca skill `bmad-master` no Claude Code
    ↓
Claude Code carrega o arquivo final compilado do bmad-master
  (gerado a partir de bmad-master.agent.yaml + utility components)
    ↓
LLM recebe o conteúdo compilado (com XML de handlers e activation)
    ↓
LLM executa activation steps (mesmo padrão legado, mas gerado por composição YAML+snippets):
  step 2: lê config.yaml → armazena variáveis
  exibe menu → espera input
    ↓
humano invoca skill `bmad-brainstorming` (por nome, sem /)
    ↓
Claude Code localiza SKILL.md:
  "Follow the instructions in [workflow.md](workflow.md)."
    ↓
LLM lê workflow.md (inicialização):
  - frontmatter YAML com context_file, paths
  - instruções em Markdown puro (sem XML)
  - "Read fully and follow: steps/step-01-session-setup.md"
    ↓
LLM lê step-01-session-setup.md:
  - detecta sessão existente ou inicializa nova
  - coleta contexto do usuário
  - apresenta menu [1][2][3][4] de abordagem
    ↓
baseado na seleção, LLM lê o step-02x correspondente:
  step-02a (user-selected): carrega brain-methods.csv on-demand
  step-02b (ai-recommended): analisa contexto e recomenda
  step-02c (random): seleção aleatória do CSV
  step-02d (progressive): design de fluxo de 4 fases
    ↓
LLM lê step-03-technique-execution.md:
  facilita sessão interativa até 100+ ideias
  pode invocar skill:bmad-advanced-elicitation
    ↓
LLM lê step-04-idea-organization.md:
  organiza, prioriza e documenta
    ↓
output → arquivo salvo em {output_folder}/brainstorming/
```

---

## Core Agents

### bmad-master (Orquestrador)

**Arquivo v6.1:** `z_instalacoes/bmad6/src/core/agents/bmad-master.agent.yaml`
**Linhas:** 30 (source YAML)
**Tokens estimados:** ~400 (source). O artefato compilado final é maior (inclui snippets de utility components).

**Estrutura YAML (source v6.1):**
```yaml
agent:
  metadata: { id, name, title, icon, capabilities, hasSidecar }
  persona: { role, identity, communication_style, principles }
  critical_actions: [lista de ações mandatórias na ativação]
  menu: [lista de itens com trigger, action, description]
```

**Arquivo legado:** `docs_old/quicktask-bmad/_bmad/core/agents/bmad-master.md`
**Linhas legado:** 56 (Markdown + XML embutido completo)

**Estrutura XML legada:**
```xml
<agent id="..." name="..." title="..." icon="..." capabilities="...">
  <activation critical="MANDATORY">
    <step n="1">...</step> ... <step n="9">...</step>
    <menu-handlers><handlers><handler type="action">...</handler></handlers></menu-handlers>
    <rules><r>...</r></rules>
  </activation>
  <persona><role/><identity/><communication_style/><principles/></persona>
  <menu>
    <item cmd="..." action="...">...</item>
    <item cmd="..." exec="...">...</item>
  </menu>
</agent>
```

**Como roteia usuários:**
- Reconhece input por número (menu item[n]), substring case-insensitive (fuzzy match), ou código de 2 letras
- Múltiplos matches: pede clarificação
- Sem match: exibe "Not recognized"
- Extrai atributos do menu item selecionado: `action`, `exec`, `tmpl`, `data`, `multi`
- Executa o handler correspondente

**Menu de agentes (v6.1 source):**
- `[LT] List Available Tasks` — lista de `{project-root}/_bmad/_config/task-manifest.csv`
- `[LW] List Workflows` — lista de `{project-root}/_bmad/_config/workflow-manifest.csv`

**Menu legado (mais completo):**
- `[MH]` Redisplay Menu Help
- `[CH]` Chat with the Agent
- `[LT]` List Available Tasks
- `[LW]` List Workflows
- `[PM]` Start Party Mode (exec direto)
- `[DA]` Dismiss Agent

**Diferença crítica:** O source v6.1 do bmad-master tem apenas 2 itens de menu explícitos no YAML, enquanto o legado tinha 6 itens. Os itens restantes (PM, DA, etc.) são injetados pelo sistema de build a partir dos snippets de utility components ou de módulos instalados.

**Classificação:** PROMPT ENGINEERING (instruções em YAML/XML que o LLM interpreta como programa)

---

## Core Tasks

### bmad-help

**Arquivo v6.1:**
- `z_instalacoes/bmad6/src/core/tasks/bmad-help/SKILL.md` — 6 linhas
- `z_instalacoes/bmad6/src/core/tasks/bmad-help/workflow.md` — 88 linhas

**Arquivo legado:**
- `docs_old/quicktask-bmad/_bmad/core/tasks/help.md` — 86 linhas

**O que faz:** Carrega o CSV `{project-root}/_bmad/_config/bmad-help.csv`, detecta o módulo ativo e o que foi completado recentemente, e apresenta os próximos passos recomendados na sequência correta de fases/workflows. Lê configs de cada módulo para resolver variáveis de output e extrair `communication_language` e `project_knowledge`. Diferencia entre workflows com command (mostra skill name em backticks) e workflows baseados em agente (instrui a carregar o agente primeiro).

**Diferença v6.1 vs legado:** A lógica é idêntica em substância. A diferença é no DISPLAY RULES: no legado, commands são mostrados com `/` prefix; no v6.1, são mostrados como skill names em backticks sem `/`. O legado também não tem a seção "Skill-Referenced Workflows" que instrui a não tentar resolver `skill:` como file path.

**Tokens estimados (workflow.md):** ~1.400

**Classificação:** PROMPT ENGINEERING

---

### bmad-advanced-elicitation

**Arquivo v6.1:**
- `z_instalacoes/bmad6/src/core/tasks/bmad-advanced-elicitation/SKILL.md` — 6 linhas
- `z_instalacoes/bmad6/src/core/tasks/bmad-advanced-elicitation/workflow.md` — 136 linhas
- `z_instalacoes/bmad6/src/core/tasks/bmad-advanced-elicitation/methods.csv` — 51 linhas (50 métodos)

**Arquivo legado:**
- `docs_old/quicktask-bmad/_bmad/core/workflows/advanced-elicitation/workflow.xml` — 117 linhas (XML)
- `docs_old/quicktask-bmad/_bmad/core/workflows/advanced-elicitation/methods.csv` — 51 linhas (idêntico)

**O que faz:** Motor de elicitação iterativa. Analisa o contexto da conversa, seleciona 5 métodos do CSV de 50 métodos (categorias: collaboration, advanced, competitive, technical, creative, research, risk, core, learning, philosophical, retrospective), apresenta menu interativo e aplica o método selecionado ao conteúdo atual. Loop infinito até o usuário pressionar 'x'.

**Estrutura de operação:**
```
Step 1: Carrega methods.csv + agent-manifest CSV → analisa contexto → seleciona 5 métodos
Step 2: Apresenta opções [1-5], [r] Reshuffle, [a] List All, [x] Proceed
         → aguarda input → executa método selecionado → pergunta se aplica (y/n) → repete
Step 3: Guidelines de execução (adaptar, iterar, preservar conteúdo)
```

**Diferença v6.1 vs legado:**
- **Legado (XML):** Tags `<case>`, `<format>`, `<integration>`, `<smart-selection>` estruturam as instruções. A referência a `advanced-elicitation` é feita no workflow.xml do motor central.
- **v6.1 (Markdown):** Mesmas instruções em prosa Markdown estruturada. O menu mostra ligeiramente diferente: legado inclui "(If you launched Party Mode, they will participate randomly)" no header; v6.1 usa "_If party mode is active, agents will join in._".
- **methods.csv é idêntico** em ambas as versões (mesmo conteúdo, 50 métodos).

**Tokens estimados:** ~2.100 (workflow.md + methods.csv carregado on-demand = +~1.800)

**Classificação:** PROMPT ENGINEERING (métodos de elicitação são instruções para o LLM)

---

### bmad-editorial-review-prose

**Arquivo v6.1:**
- `z_instalacoes/bmad6/src/core/tasks/bmad-editorial-review-prose/SKILL.md` — 6 linhas
- `z_instalacoes/bmad6/src/core/tasks/bmad-editorial-review-prose/workflow.md` — 81 linhas

**Arquivo legado:**
- `docs_old/quicktask-bmad/_bmad/core/tasks/editorial-review-prose.xml` — 101 linhas

**O que faz:** Editor de texto clínico. Recebe `content` (obrigatório), `style_guide` (opcional), `reader_type` (opcional, default `humans`). Revisa prose em busca de problemas de comunicação que impeçam compreensão. Produz tabela Markdown de 3 colunas: Original Text | Revised Text | Changes. NUNCA questiona ideias — apenas como são expressas ("CONTENT IS SACROSANCT").

**Steps:**
1. Validate Input (conteúdo mínimo 3 palavras, reader_type válido)
2. Analyze Style (identifica escolhas intencionais para preservar)
3. Editorial Review (aplica fixes mínimos)
4. Output Results (tabela ou "No editorial issues identified")

**Diferença v6.1 vs legado:** O conteúdo é semanticamente idêntico. O legado usa XML (`<task>`, `<inputs>`, `<llm>`, `<flow>`, `<step>`, `<action>`, `<halt-conditions>`) para estruturar a mesma informação que o v6.1 expressa em Markdown puro. A lógica de `if/else` em XML (`<action if="reader_type='llm'">`) é traduzida para texto condicional em Markdown.

**Tokens estimados (workflow.md):** ~1.300

**Classificação:** PROMPT ENGINEERING

---

### bmad-editorial-review-structure

**Arquivo v6.1:**
- `z_instalacoes/bmad6/src/core/tasks/bmad-editorial-review-structure/SKILL.md` — 6 linhas
- `z_instalacoes/bmad6/src/core/tasks/bmad-editorial-review-structure/workflow.md` — 174 linhas

**Arquivo legado:**
- `docs_old/quicktask-bmad/_bmad/core/tasks/editorial-review-structure.xml` — 207 linhas

**O que faz:** Editor estrutural. Mais pesado que o prose — analisa a arquitetura do documento. Inputs: `content`, `style_guide`, `purpose`, `target_audience`, `reader_type`, `length_target`. Define 5 modelos estruturais (Tutorial/Guide Linear, Reference/Database, Explanation Conceptual, Prompt/Task Definition Functional, Strategic/Context Pyramid) e escolhe o modelo adequado. Produz recomendações categorizadas: CUT, MERGE, MOVE, CONDENSE, QUESTION, PRESERVE.

**Steps:**
1. Validate Input
2. Understand Purpose (infere audiência, goal, seleciona structural model)
3. Structural Analysis (mapeia seções por word count, avalia contra modelo)
4. Flow Analysis (avalia jornada do leitor, premature detail, anti-patterns)
5. Generate Recommendations (prioriza, categoriza, estima impacto em palavras)
6. Output Results (Document Summary + Recommendations list)

**Diferença v6.1 vs legado:** Essencialmente idênticos em lógica. O arquivo XML legado é 207 linhas porque XML é mais verboso. O Markdown v6.1 tem 174 linhas. A distinção de `reader_type='llm'` vs `'humans'` com seus princípios separados existe em ambas as versões.

**Tokens estimados (workflow.md):** ~2.800

**Classificação:** PROMPT ENGINEERING

---

### bmad-index-docs

**Arquivo v6.1:**
- `z_instalacoes/bmad6/src/core/tasks/bmad-index-docs/SKILL.md` — 6 linhas
- `z_instalacoes/bmad6/src/core/tasks/bmad-index-docs/workflow.md` — 61 linhas

**Arquivo legado:**
- `docs_old/quicktask-bmad/_bmad/core/tasks/index-docs.xml` — 64 linhas

**O que faz:** Task simples de 4 steps. Varre um diretório, agrupa arquivos por tipo/subdirectory, lê cada arquivo para gerar descrições de 3-10 palavras, cria/atualiza `index.md`. Produz um arquivo de índice com links relativos organizados.

**Tokens estimados (workflow.md):** ~900

**Classificação:** PROMPT ENGINEERING

---

### bmad-review-adversarial-general

**Arquivo v6.1:**
- `z_instalacoes/bmad6/src/core/tasks/bmad-review-adversarial-general/SKILL.md` — 6 linhas
- `z_instalacoes/bmad6/src/core/tasks/bmad-review-adversarial-general/workflow.md` — 32 linhas

**Arquivo legado:**
- `docs_old/quicktask-bmad/_bmad/core/tasks/review-adversarial-general.xml` — 48 linhas

**O que faz:** Reviewer cínico. Persona explícita: "jaded reviewer com zero paciência para trabalho desleixado" / "o conteúdo foi submetido por um weasel idiota". Encontra no mínimo 10 problemas. Não pode retornar zero findings (é suspeito — deve re-analisar). Inputs: `content`, `also_consider` (opcional).

**Tokens estimados (workflow.md):** ~500

**Classificação:** PROMPT ENGINEERING

---

### bmad-review-edge-case-hunter

**Arquivo v6.1:**
- `z_instalacoes/bmad6/src/core/tasks/bmad-review-edge-case-hunter/SKILL.md` — 6 linhas
- `z_instalacoes/bmad6/src/core/tasks/bmad-review-edge-case-hunter/workflow.md` — 62 linhas

**Sem equivalente direto no legado** (task nova ou renomeada).

**O que faz:** Path tracer puro. Diferente do adversarial review (atitude cínica), este usa método mecânico: enumera exaustivamente todos os caminhos de branching e condições de boundary, reporta APENAS os não tratados. Output em JSON array com 4 campos obrigatórios: `location`, `trigger_condition`, `guard_snippet`, `potential_consequence`. Retorna `[]` se tudo tratado.

**Tokens estimados (workflow.md):** ~900

**Classificação:** PROMPT ENGINEERING

---

### bmad-shard-doc

**Arquivo v6.1:**
- `z_instalacoes/bmad6/src/core/tasks/bmad-shard-doc/SKILL.md` — 6 linhas
- `z_instalacoes/bmad6/src/core/tasks/bmad-shard-doc/workflow.md` — 100 linhas

**Arquivo legado:**
- `docs_old/quicktask-bmad/_bmad/core/tasks/shard-doc.xml` — 107 linhas

**O que faz:** Divide documentos Markdown grandes em arquivos menores usando `npx @kayvan/markdown-tree-parser explode [source] [dest]`. Verifica existência do arquivo, confirma destino, executa o npx, verifica output, pergunta o que fazer com o original (delete/move/keep). Única task que invoca um comando real no shell via `npx`.

**Nota crítica:** Esta é a única task do core que gera execução de código real (`npx`). Todos os outros componentes são puramente instruções ao LLM. O `npx @kayvan/markdown-tree-parser` é o único "CÓDIGO REAL" executado — e ainda assim é invocado pelo LLM via Claude Code, não por código Python/JS de backend.

**Tokens estimados (workflow.md):** ~1.500

**Classificação:** PROMPT ENGINEERING (a task em si é instrução ao LLM) + CÓDIGO REAL (o `npx` que a task invoca é um npm package externo)

---

## Workflows Core

### Brainstorming (bmad-brainstorming)

**Arquivos v6.1:**

| Arquivo | Linhas | Papel |
|---|---|---|
| `SKILL.md` | 6 | Entry point (proxy trivial) |
| `workflow.md` | 57 | Inicialização e declaração de variáveis |
| `steps/step-01-session-setup.md` | 210 | Detecção de sessão e setup inicial |
| `steps/step-01b-continue.md` | 122 | Continuação de sessão existente |
| `steps/step-02a-user-selected.md` | 225 | Seleção manual de técnicas |
| `steps/step-02b-ai-recommended.md` | 237 | Recomendação por IA baseada no contexto |
| `steps/step-02c-random-selection.md` | 209 | Seleção aleatória de técnicas |
| `steps/step-02d-progressive-flow.md` | 264 | Fluxo progressivo de 4 fases |
| `steps/step-03-technique-execution.md` | 399 | Facilitação interativa das técnicas |
| `steps/step-04-idea-organization.md` | 303 | Organização e plano de ação |
| `brain-methods.csv` | 61 | Catálogo de 44 técnicas de brainstorming |
| `template.md` | 15 | Template inicial do documento de saída |
| **Total** | **2.108** | |

**Steps:** 6 steps principais (step-01 → step-01b → step-02[a/b/c/d] → step-03 → step-04), sendo step-02 um fork com 4 caminhos possíveis.

**É CSV-driven? Como funciona?**
O `brain-methods.csv` tem 44 técnicas em 9 categorias (collaborative, creative, deep, introspective_delight, structured, theatrical, wild, biomimetic, quantum, cultural) com campos: `category`, `technique_name`, `description`. O CSV é carregado **on-demand** — ou seja, o LLM só o lê quando está no step-02 e precisa apresentar técnicas. Não é pré-carregado. O step-03 instrui o LLM a usar as facilitation prompts implícitas nas descriptions para conduzir a sessão.

**Progressive disclosure:** Cada step instrui o LLM a carregar o próximo step só quando necessário. O frontmatter do documento de output rastreia `stepsCompleted: [1, 2, 3, 4]` para que sessões possam ser retomadas. O step-01 detecta sessões existentes lendo apenas filenames (não conteúdo), economizando tokens.

**Diferença legado vs v6.1:** O `workflow.md` legado referencia `advancedElicitationTask = {project-root}/_bmad/core/workflows/advanced-elicitation/workflow.xml` — o motor XML. O v6.1 referencia `advancedElicitationTask = skill:bmad-advanced-elicitation` — a skill. Fora isso, brainstorming e party-mode eram estruturalmente idênticos nas duas versões (arquitetura micro-file com Markdown steps foi mantida).

---

### Party Mode (bmad-party-mode)

**Arquivos v6.1:**

| Arquivo | Linhas | Papel |
|---|---|---|
| `SKILL.md` | 6 | Entry point (proxy trivial) |
| `workflow.md` | 190 | Inicialização, manifest processing, orchestration rules |
| `steps/step-01-agent-loading.md` | 138 | Carrega agent manifest, inicializa "party" |
| `steps/step-02-discussion-orchestration.md` | 187 | Orquestra discussão multi-agente por rodadas |
| `steps/step-03-graceful-exit.md` | 167 | Despedidas dos agentes, limpeza de estado |
| **Total** | **688** | |

**É simulação ou execução real multi-agent?**

Party Mode é **simulação de role-play por um único LLM**, não execução real multi-agente. O fluxo real é:

1. O LLM lê o `agent-manifest.csv` — um arquivo CSV com os dados de todos os agentes instalados (nome, persona, comunicação, princípios, etc.)
2. Para cada mensagem do usuário, o LLM analisa o tópico e seleciona 2-3 agentes "relevantes"
3. O LLM escreve respostas **na voz de cada agente selecionado**, fingindo ser cada um
4. Agents "conversam entre si" — mas é o mesmo LLM gerando todas as falas sequencialmente

**Evidência do código (step-02-discussion-orchestration.md, linhas 72-77):**
```
"[Icon Emoji] **[Agent Name]**: [Authentic in-character response]

[Bash: .claude/hooks/bmad-speak.sh \"[Agent Name]\" \"[Their response]\"]"
```

O `[Bash: .claude/hooks/bmad-speak.sh ...]` é uma instrução para Claude Code executar um hook de shell (possivelmente para Text-to-Speech ou log), mas a **resposta em si é gerada pelo único LLM** que está rodando. Não há múltiplos processos LLM em paralelo.

**Como funciona a discussão multi-agente:**
1. LLM analisa input do usuário → identifica domínio (técnico, criativo, estratégico, etc.)
2. Seleciona Primary Agent (melhor match) + Secondary Agent (perspectiva complementar) + Tertiary Agent (devil's advocate, se útil)
3. Gera resposta de cada agente mantendo o `communicationStyle` e `principles` do manifest
4. Permite "cross-talk": agentes se referenciam entre si ("Como [Agent X] mencionou...")
5. Se um agente faz pergunta direta ao usuário, encerra o round imediatamente
6. Após cada round, mostra `[E] Exit Party Mode`

**Trigger de saída:** Palavras-chave `*exit`, `goodbye`, `end party`, `quit` ou seleção de `[E]`.

---

## workflow.xml (Arquitetura Legada — removida em v6.1)

### Análise Completa

**Arquivo:** `docs_old/quicktask-bmad/_bmad/core/tasks/workflow.xml`
**Linhas:** 234
**Tokens estimados:** ~3.800

**O que é:** Um "interpretador de workflows" escrito como instrução XML ao LLM. Quando o LLM recebe esse arquivo em contexto, ele age como se estivesse executando um interpretador de linguagem de programação para processar qualquer `workflow.yaml` apontado.

**Formato e estrutura XML:**
```xml
<task id="..." name="Execute Workflow" internal="true">
  <objective>...</objective>
  <llm critical="true">   ← mandatos para o LLM
    <mandate>...</mandate>
  </llm>
  <WORKFLOW-RULES critical="true">  ← regras de execução numeradas
    <rule n="1">...</rule>
  </WORKFLOW-RULES>
  <flow>                   ← motor de execução principal
    <step n="1">...</step>
    <step n="2">...</step>
    <step n="3">...</step>
  </flow>
  <execution-modes>        ← modos normal / yolo
    <mode name="normal">...</mode>
    <mode name="yolo">...</mode>
  </execution-modes>
  <supported-tags>         ← documentação das tags disponíveis
    <structural>...</structural>
    <execution>...</execution>
    <output>...</output>
  </supported-tags>
  <protocols>              ← protocolos reutilizáveis
    <protocol name="discover_inputs">...</protocol>
  </protocols>
  <llm final="true">       ← regras críticas finais
    <critical-rules>...</critical-rules>
  </llm>
</task>
```

**Como implementa progressive disclosure:**
Não implementa progressive disclosure diretamente — essa é responsabilidade dos `workflow.yaml` individuais e dos arquivos de step em Markdown. O workflow.xml orquestra a execução mas não controla quando o LLM carrega arquivos adicionais. A diretiva `<substep n="1b">` instrui: "Data files (csv, json) → Store paths only, load on-demand when instructions reference them".

**Como parseia frontmatter:**
Na substep 1a, o workflow.xml instrui o LLM a:
1. Ler o arquivo `workflow.yaml` do path fornecido
2. Carregar o `config_source` (config.yaml) especificado no YAML
3. Resolver todas as referências `{config_source}:` com valores do config
4. Resolver variáveis de sistema (`{date}`, `{project-root}`, `{installed_path}`)
5. Perguntar ao usuário sobre variáveis ainda desconhecidas

O "parsing" é feito pelo próprio LLM — não há código que parse YAML. O LLM lê o texto YAML e extrai os valores usando sua capacidade de compreensão de linguagem.

**Como decide próximo step:**
- Steps são numerados (1, 2, 3...) e executados em ordem exata
- Atributo `optional="true"` → pergunta ao usuário (exceto em modo #yolo)
- Atributo `if="condition"` → LLM avalia a condição e pula ou executa
- Tag `<goto step="x">` → pula para step x
- Tag `<invoke-workflow>` → executa outro workflow com o mesmo motor
- Tag `<invoke-task>` → executa uma task específica
- Tag `<invoke-protocol name="discover_inputs">` → executa protocolo reutilizável

**Como lida com condições:**
Condições são strings em linguagem natural dentro do atributo `if=` ou `check if=`. O LLM avalia a condição como texto, não como código. Exemplo: `<check if="sharded pattern exists">` — o LLM verifica se o arquivo existe usando suas capacidades de file access.

**Fluxo input → processing → output:**
```
Input: path para workflow.yaml + inputs do usuário
Processing:
  Step 1: Carrega workflow.yaml → config.yaml → resolve variáveis
           Carrega template se template-workflow
           Cria arquivo de output se necessário
  Step 2: Para cada instruction step no workflow.yaml:
           Avalia condicionais (optional, if, for-each, repeat)
           Executa actions, responde asks, invoca sub-workflows
           Em template-output: salva arquivo, oferece [a/c/p/y]
  Step 3: Confirma que documento foi salvo, reporta conclusão
Output: Arquivo salvo em output path + relatório de conclusão
```

**Modos de execução:**
- **normal**: Confirmação do usuário em TODO template-output, sem exceções
- **yolo**: Pula confirmações, simula usuário especialista, produz documento automaticamente

**Protocolo discover_inputs:**
Um dos recursos mais sofisticados do workflow.xml — um protocolo reutilizável que implementa "smart file discovery":
- Tenta primeiro carregar versão "sharded" (diretório com múltiplos arquivos .md)
- Estratégias: FULL_LOAD (todos os arquivos), SELECTIVE_LOAD (arquivo específico via variável), INDEX_GUIDED (lê index.md e carrega apenas os relevantes)
- Fallback para arquivo "whole" (documento único)
- Reporta o que foi carregado com transparência

### O que o LLM VÊ quando executa um workflow (reconstrução)

Quando o usuário invoca um workflow no legado (ex: brainstorming via `/bmad-brainstorming`):

**Contexto que o LLM recebe:**
```
[1] O conteúdo de bmad-master.md (agente + XML de persona + menu)
    → já em contexto da sessão atual
[2] O conteúdo de config.yaml (carregado no activation step 2)
    user_name: Jmdri
    communication_language: Portuguese
    output_folder: {project-root}/_bmad-output
[3] O conteúdo de workflow.xml (motor de execução, 234 linhas)
    → carregado quando o workflow é invocado
[4] O conteúdo de _bmad/core/workflows/brainstorming/workflow.md
    → carregado como o workflow a ser executado
[5] O conteúdo dos steps (step-01, step-02x, etc.)
    → carregados on-demand conforme progresso
[6] O conteúdo de brain-methods.csv
    → carregado on-demand no step-02
```

**O LLM então "age como" um interpretador:**
1. Lê workflow.xml (as regras)
2. Lê workflow.md (o que executar)
3. Segue as regras do workflow.xml para processar os steps do workflow.md
4. Carrega arquivos adicionais conforme necessário

### O que mudou em v6.1

O motor workflow.xml foi **eliminado**. Em v6.1:
- Não há mais um "interpretador" centralizado
- Cada `workflow.md` contém suas próprias regras de execução (ex: "MANDATORY: Execute ALL steps IN EXACT ORDER")
- As regras que antes estavam no workflow.xml são repetidas dentro de cada skill
- O protocolo `discover_inputs` não tem equivalente central — cada workflow que precisa descobrir inputs tem sua própria lógica
- Isso resulta em mais duplicação de instrução, mas elimina a dependência de um motor central

---

## Utility Components (v6.1)

Esses arquivos são **snippets de construção** usados pelo sistema de build para compor os arquivos finais dos agentes. Não são lidos diretamente pelo LLM durante a execução — são incluídos nos artefatos compilados.

**Diretório:** `z_instalacoes/bmad6/src/utility/agent-components/`

| Arquivo | Linhas | O que é / O que injeta |
|---|---|---|
| `agent-command-header.md` | 1 | Header mandatório: "You must fully embody this agent's persona and follow all activation instructions, steps and rules exactly as specified. NEVER break character until given an exit command." Injetado no topo de cada agente compilado. |
| `activation-steps.txt` | 14 | Template de steps de ativação: steps 1-3 (load persona, load config.yaml, store user_name), placeholders `{AGENT_SPECIFIC_STEPS}`, steps de menu display, help notice, halt, input handling, execute. |
| `activation-rules.txt` | 5 | 4 regras XML dentro de `<rules>`: comunicar em {communication_language}, stay in character, display menu como ditado, load files ONLY quando necessário. |
| `handler-action.txt` | 3 | Handler XML type="action": resolve `action="#id"` (busca prompt por id no XML) ou `action="text"` (segue instrução inline). |
| `handler-data.txt` | 5 | Handler XML type="data": carrega arquivo JSON/YAML/CSV/XML, disponibiliza como `{data}` para operações subsequentes. |
| `handler-exec.txt` | 5 | Handler XML type="exec": lê e segue o arquivo apontado em `exec="path/to/file.md"`. Opcionalmente passa `data="..."` como contexto. |
| `handler-multi.txt` | 12 | Handler XML type="multi": menu item com múltiplos sub-handlers. Fuzzy matching ou exact match de código em brackets. |
| `handler-tmpl.txt` | 4 | Handler XML type="tmpl": carrega template Markdown com variáveis `{{mustache}}`, disponibiliza como `{template}`. |
| `menu-handlers.txt` | 6 | Wrapper XML `<menu-handlers>` com placeholders `{DYNAMIC_EXTRACT_LIST}` e `{DYNAMIC_HANDLERS}` para injeção dinâmica dos handlers específicos de cada agente. |
| `agent.customize.template.yaml` | 41 | Template YAML para customização de agentes: override de metadata, persona, critical_actions, memories, menu items, prompts. Permite extensão sem modificar o agente base. |

**Como funcionam juntos:** O sistema de build (não documentado no source disponível) provavelmente lê o `bmad-master.agent.yaml` (source YAML), determina quais handlers são necessários baseado nos menu items, e injeta os snippets relevantes para gerar o arquivo final `.md` do agente com XML completo — similar ao que o arquivo legado `bmad-master.md` contém manualmente.

---

## CLAUDE.md do projeto instalado

**Arquivo:** `docs_old/quicktask-bmad/CLAUDE.md`

**Conteúdo observado (via system-reminder durante leitura de outros arquivos):**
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
- ...
```

**O que instrui o LLM:** O CLAUDE.md deste projeto é o CLAUDE.md do **projeto host** (QuickTask REST API benchmark), não um CLAUDE.md específico do BMAD. Ele não referencia agentes BMAD nem ativa workflows. O BMAD é instalado como ferramenta auxiliar em `_bmad/`, mas o CLAUDE.md do projeto é sobre o próprio projeto de desenvolvimento.

**Como BMAD é ativado neste projeto:** Não via CLAUDE.md. Os agentes BMAD são registrados como slash commands do Claude Code via configuração separada (provavelmente `.claude/` directory com definitions de comandos). O CLAUDE.md do projeto não menciona BMAD.

**Nota importante:** A versão instalada neste projeto é a **6.0.3** (conforme `config.yaml`: `# Version: 6.0.3`), não a v6.1 que está em `z_instalacoes/bmad6/src/`. O projeto `docs_old/quicktask-bmad` usa a arquitetura XML legada.

---

## Classificação por Componente

| Componente | Tipo | Classificação | Notas |
|---|---|---|---|
| `workflow.xml` (legado) | Motor de workflows | PROMPT ENGINEERING | XML interpretado pelo LLM como instrução. Não é código compilado. |
| `bmad-master.agent.yaml` (v6.1 source) | Configuração de agente | CONFIGURAÇÃO | YAML puro, compilado em artefato final |
| `bmad-master.md` (legado, compilado) | Orquestrador | PROMPT ENGINEERING | XML+Markdown que o LLM interpreta |
| `SKILL.md` (todos) | Entry point | CONFIGURAÇÃO | 6 linhas: frontmatter + redirect para workflow.md |
| `bmad-help/workflow.md` | Roteador | PROMPT ENGINEERING | Instrução ao LLM para analisar e recomendar |
| `bmad-advanced-elicitation/workflow.md` | Motor de elicitação | PROMPT ENGINEERING | Loop interativo de métodos do CSV |
| `bmad-advanced-elicitation/methods.csv` | Dados | DADOS/CONFIGURAÇÃO | 50 métodos carregados on-demand pelo LLM |
| `bmad-editorial-review-prose/workflow.md` | Task de revisão | PROMPT ENGINEERING | Instrução clínica ao LLM |
| `bmad-editorial-review-structure/workflow.md` | Task de revisão | PROMPT ENGINEERING | Instrução estrutural ao LLM |
| `bmad-index-docs/workflow.md` | Task utilitária | PROMPT ENGINEERING | Instrução para gerar índice |
| `bmad-review-adversarial-general/workflow.md` | Task de revisão | PROMPT ENGINEERING | Persona + instrução ao LLM |
| `bmad-review-edge-case-hunter/workflow.md` | Task de revisão | PROMPT ENGINEERING | Instrução de path enumeration |
| `bmad-shard-doc/workflow.md` | Task utilitária | PROMPT ENGINEERING + npx | Instrução ao LLM que invoca `npx` real |
| `npx @kayvan/markdown-tree-parser` | Ferramenta externa | CÓDIGO REAL | npm package executado pelo Claude Code |
| `brain-methods.csv` | Dados | DADOS/CONFIGURAÇÃO | 44 técnicas carregadas on-demand |
| `bmad-brainstorming/workflow.md` + steps | Workflow interativo | PROMPT ENGINEERING | Micro-file architecture, steps em Markdown |
| `bmad-party-mode/workflow.md` + steps | Workflow de simulação | PROMPT ENGINEERING | Role-play multi-agente por único LLM |
| `utility/agent-components/*.txt` | Snippets de build | CONFIGURAÇÃO (build-time) | Não lidos pelo LLM em execução |
| `agent.customize.template.yaml` | Template de customização | CONFIGURAÇÃO | Extensão sem modificar base |
| `module.yaml` | Configuração do módulo | CONFIGURAÇÃO | Prompts de setup do instalador |
| `module-help.csv` | Catálogo de skills | DADOS | Referenciado pelo bmad-help |
| `config.yaml` (instalado) | Config do projeto | CONFIGURAÇÃO | Variáveis do usuário (nome, idioma, output) |

---

## Token Cost por Componente

Estimativas baseadas em ~4 chars/token para texto inglês, ajustadas para Markdown/XML.

| Componente | Linhas | Tokens Est. | Carregado quando... |
|---|---|---|---|
| `bmad-master.agent.yaml` (v6.1 source) | 30 | ~400 | Nunca diretamente (compilado em artefato) |
| `bmad-master.md` (legado compilado) | 56 | ~800 | Ao invocar o agente bmad-master |
| `workflow.xml` (legado) | 234 | ~3.800 | Ao executar qualquer workflow no legado |
| `config.yaml` (instalado) | 10 | ~150 | Activation step 2 de qualquer agente |
| `module-help.csv` / `bmad-help.csv` | 10-11 | ~800 | Ao invocar bmad-help |
| `SKILL.md` (qualquer) | 6 | ~80 | Ao invocar a skill |
| `bmad-help/workflow.md` | 88 | ~1.400 | Ao invocar bmad-help |
| `bmad-advanced-elicitation/workflow.md` | 136 | ~2.100 | Ao invocar bmad-advanced-elicitation |
| `bmad-advanced-elicitation/methods.csv` | 51 | ~1.800 | Step 1 da advanced-elicitation |
| `bmad-editorial-review-prose/workflow.md` | 81 | ~1.300 | Ao invocar bmad-editorial-review-prose |
| `bmad-editorial-review-structure/workflow.md` | 174 | ~2.800 | Ao invocar bmad-editorial-review-structure |
| `bmad-index-docs/workflow.md` | 61 | ~900 | Ao invocar bmad-index-docs |
| `bmad-review-adversarial-general/workflow.md` | 32 | ~500 | Ao invocar bmad-review-adversarial-general |
| `bmad-review-edge-case-hunter/workflow.md` | 62 | ~900 | Ao invocar bmad-review-edge-case-hunter |
| `bmad-shard-doc/workflow.md` | 100 | ~1.500 | Ao invocar bmad-shard-doc |
| `bmad-brainstorming/workflow.md` | 57 | ~900 | Ao iniciar brainstorming |
| `bmad-brainstorming/steps/step-01-session-setup.md` | 210 | ~3.300 | Imediatamente após workflow.md |
| `bmad-brainstorming/steps/step-01b-continue.md` | 122 | ~1.900 | Se sessão existente detectada |
| `bmad-brainstorming/steps/step-02a-user-selected.md` | 225 | ~3.500 | Se usuário escolhe [1] |
| `bmad-brainstorming/steps/step-02b-ai-recommended.md` | 237 | ~3.700 | Se usuário escolhe [2] |
| `bmad-brainstorming/steps/step-02c-random-selection.md` | 209 | ~3.200 | Se usuário escolhe [3] |
| `bmad-brainstorming/steps/step-02d-progressive-flow.md` | 264 | ~4.100 | Se usuário escolhe [4] |
| `brain-methods.csv` (brainstorming) | 61 | ~2.800 | Step 2x (on-demand) |
| `bmad-brainstorming/steps/step-03-technique-execution.md` | 399 | ~6.200 | Após confirmação de técnicas |
| `bmad-brainstorming/steps/step-04-idea-organization.md` | 303 | ~4.700 | Quando usuário seleciona [C] organizar |
| `bmad-party-mode/workflow.md` | 190 | ~3.000 | Ao iniciar party mode |
| `bmad-party-mode/steps/step-01-agent-loading.md` | 138 | ~2.100 | Imediatamente após workflow.md |
| `bmad-party-mode/steps/step-02-discussion-orchestration.md` | 187 | ~2.900 | Após [C] Continue |
| `bmad-party-mode/steps/step-03-graceful-exit.md` | 167 | ~2.600 | Ao sair do party mode |
| `agent-manifest.csv` (todos os agentes) | variável | ~3.000-15.000+ | Ao iniciar party mode (step-01) |

**Custo de uma sessão de brainstorming completa (estimativa):**
workflow.md (~900) + step-01 (~3.300) + step-02b (~3.700) + brain-methods.csv (~2.800) + step-03 (~6.200) + step-04 (~4.700) = **~21.600 tokens** de instruções, sem contar o conteúdo gerado na conversa.

---

## Observações Finais

### O que é "código real" vs "prompt engineering"

Todos os componentes do BMAD core — agents, tasks, workflows — são **instruções em linguagem natural/semi-estruturada que o LLM interpreta**. Não há código Python, JavaScript ou outro compilado que execute a lógica. O LLM age como interpretador de todos esses arquivos.

A única exceção é o `npx @kayvan/markdown-tree-parser` invocado pelo `bmad-shard-doc` — esse é um npm package real executado via Claude Code.

O `workflow.xml` do legado pode parecer "código", mas é XML que o LLM lê como instrução. Não há um parser XML de código que o processe — o LLM faz o parsing semanticamente.

### Mudança arquitetural real em v6.1

A mudança não é de "código real" para "prompt engineering" — ambas as versões são prompt engineering. A mudança é:

1. **Formato:** XML (legado) → Markdown (v6.1) para tasks e a maioria dos componentes
2. **Centralização:** Motor único `workflow.xml` (legado) → Lógica distribuída em cada `workflow.md` (v6.1)
3. **Invocação:** Slash commands `/command` (legado) → Skill names `` `skill-name` `` (v6.1)
4. **Source vs Compilado:** Os agentes v6.1 têm arquivos YAML source separados dos artefatos compilados, permitindo build modular com utility components
5. **Granularidade:** Tasks que eram arquivos XML únicos (legado) são agora triplas `SKILL.md + workflow.md + bmad-skill-manifest.yaml` (v6.1)

### Consistência do conteúdo entre versões

O **conteúdo lógico** das tasks é praticamente idêntico entre v6.0.3 e v6.1. O `editorial-review-prose`, `shard-doc`, `adversarial-review`, `help`, `brainstorming`, `party-mode` e `advanced-elicitation` têm a mesma lógica. O que mudou é:
- O formato do arquivo (XML → Markdown)
- O motor de execução (workflow.xml → lógica embutida em cada workflow.md)
- O `methods.csv` da advanced-elicitation é **byte-a-byte idêntico** nas duas versões
