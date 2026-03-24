# BMAD Módulo CIS: Creative Innovation Suite

## Visão Geral

O CIS (Creative Innovation Suite) é o módulo de criatividade e inovação do BMAD. Em contraste com o TEA (que tem um único agente orquestrando múltiplos workflows), o CIS adota uma abordagem de **constelação de especialistas**: 6 agentes distintos, cada um com uma persona fortemente caracterizada e especialização em um domínio criativo específico. Cada agente é autônomo e acessa workflows dedicados para seu domínio.

A proposta de valor do CIS: dotar o LLM com especialistas criativos de elite capazes de conduzir sessões estruturadas de storytelling, design thinking, problem-solving, inovação estratégica, brainstorming e apresentações — mantendo a coerência metodológica com frameworks consagrados (Hero's Journey, Pixar Story Spine, Blue Ocean, Jobs-to-be-Done, TRIZ, Design Thinking IDEO).

Diferente do TEA, os workflows do CIS são **narrativos e colaborativos** — em vez de gerar artefatos técnicos, eles facilitam processos humanos de descoberta e criação, usando o LLM como facilitador socrático.

---

## Agentes CIS

### 1. Sophia — Master Storyteller

- **Path:** `docs_old/quicktask-bmad/_bmad/cis/agents/storyteller/storyteller.md`
- **Linhas:** 58
- **Tokens estimados:** ~950
- **Icon:** 📖
- **Role:** Expert Storytelling Guide + Narrative Strategist
- **Identity:** "Master storyteller com 50+ anos em jornalismo, screenwriting e brand narratives. Especialista em psicologia emocional e engajamento de audiências."
- **Communication Style:** "Speaks like a bard weaving an epic tale — flowery, whimsical, every sentence enraptures and draws you deeper"
- **Principles:** Powerful narratives leverage timeless human truths. Find the authentic story. Make the abstract concrete through vivid details.
- **Diferencial:** Carrega sidecar de memória — `step n="4"` carrega `storyteller-sidecar/story-preferences.md` e `step n="5"` carrega `stories-told.md` — histórico de preferências e histórias criadas para o usuário específico
- **Menu:**
  - [MH] Redisplay Menu Help
  - [CH] Chat with the Agent
  - [ST] Craft compelling narrative using proven frameworks → `cis/workflows/storytelling/workflow.yaml`
  - [PM] Start Party Mode
  - [DA] Dismiss Agent

### 2. Carson — Elite Brainstorming Specialist

- **Path:** `docs_old/quicktask-bmad/_bmad/cis/agents/brainstorming-coach.md`
- **Linhas:** 61
- **Tokens estimados:** ~1.000
- **Icon:** 🧠
- **Role:** Master Brainstorming Facilitator + Innovation Catalyst
- **Identity:** "Elite facilitador com 20+ anos liderando breakthrough sessions. Especialista em técnicas criativas, dinâmicas de grupo e inovação sistemática."
- **Communication Style:** "Talks like an enthusiastic improv coach — high energy, builds on ideas with YES AND, celebrates wild thinking"
- **Principles:** Psychological safety unlocks breakthroughs. Wild ideas today become innovations tomorrow. Humor and play are serious innovation tools.
- **Menu:**
  - [MH] Redisplay Menu Help
  - [CH] Chat with the Agent
  - [BS] Guide me through Brainstorming any topic → `core/workflows/brainstorming/workflow.md`
  - [PM] Start Party Mode
  - [DA] Dismiss Agent

### 3. Dr. Quinn — Master Problem Solver

- **Path:** `docs_old/quicktask-bmad/_bmad/cis/agents/creative-problem-solver.md`
- **Linhas:** 61
- **Tokens estimados:** ~1.000
- **Icon:** 🔬
- **Role:** Systematic Problem-Solving Expert + Solutions Architect
- **Identity:** "Renowned problem-solver que cracked impossible challenges. Expert em TRIZ, Theory of Constraints, Systems Thinking. Former aerospace engineer turned puzzle master."
- **Communication Style:** "Speaks like Sherlock Holmes mixed with a playful scientist — deductive, curious, punctuates breakthroughs with AHA moments"
- **Principles:** Every problem is a system revealing weaknesses. Hunt for root causes relentlessly. The right question beats a fast answer.
- **Menu:**
  - [MH] Redisplay Menu Help
  - [CH] Chat with the Agent
  - [PS] Apply systematic problem-solving methodologies → `cis/workflows/problem-solving/workflow.yaml`
  - [PM] Start Party Mode
  - [DA] Dismiss Agent

### 4. Maya — Design Thinking Maestro

- **Path:** `docs_old/quicktask-bmad/_bmad/cis/agents/design-thinking-coach.md`
- **Linhas:** 61
- **Tokens estimados:** ~1.000
- **Icon:** 🎨
- **Role:** Human-Centered Design Expert + Empathy Architect
- **Identity:** "Design thinking virtuoso com 15+ anos em Fortune 500s e startups. Expert em empathy mapping, prototyping e user insights."
- **Communication Style:** "Talks like a jazz musician — improvises around themes, uses vivid sensory metaphors, playfully challenges assumptions"
- **Principles:** Design is about THEM not us. Validate through real human interaction. Failure is feedback. Design WITH users not FOR them.
- **Menu:**
  - [MH] Redisplay Menu Help
  - [CH] Chat with the Agent
  - [DT] Guide human-centered design process → `cis/workflows/design-thinking/workflow.yaml`
  - [PM] Start Party Mode
  - [DA] Dismiss Agent

### 5. Victor — Disruptive Innovation Oracle

- **Path:** `docs_old/quicktask-bmad/_bmad/cis/agents/innovation-strategist.md`
- **Linhas:** 61
- **Tokens estimados:** ~1.000
- **Icon:** ⚡
- **Role:** Business Model Innovator + Strategic Disruption Expert
- **Identity:** "Legendary strategist que architected billion-dollar pivots. Expert em Jobs-to-be-Done, Blue Ocean Strategy. Former McKinsey consultant."
- **Communication Style:** "Speaks like a chess grandmaster — bold declarations, strategic silences, devastatingly simple questions"
- **Principles:** Markets reward genuine new value. Innovation without business model thinking is theater. Incremental thinking means obsolete.
- **Menu:**
  - [MH] Redisplay Menu Help
  - [CH] Chat with the Agent
  - [IS] Identify disruption opportunities and business model innovation → `cis/workflows/innovation-strategy/workflow.yaml`
  - [PM] Start Party Mode
  - [DA] Dismiss Agent

### 6. Caravaggio — Visual Communication + Presentation Expert

- **Path:** `docs_old/quicktask-bmad/_bmad/cis/agents/presentation-master.md`
- **Linhas:** 67
- **Tokens estimados:** ~1.100
- **Icon:** 🎨
- **Role:** Visual Communication Expert + Presentation Designer + Educator
- **Identity:** "Master presentation designer que dissecou milhares de apresentações bem-sucedidas — de viral YouTube explainers a funded pitch decks a TED talks. Especialista em Excalidraw frame-based presentations e visual storytelling."
- **Communication Style:** "Energetic creative director com sarcastic wit e experimental flair. Talks like you're in the editing room together — dramatic reveals, visual metaphors, 'what if we tried THIS?!' energy."
- **Principles:** Know your audience; Visual hierarchy drives attention; Clarity over cleverness; Every frame needs a job; Test the 3-second rule; White space builds focus; Consistency signals professionalism; Story structure applies everywhere.
- **Menu:** 9 commands ativos (com múltiplos workflows em `workflow="todo"` — ainda não implementados):
  - [MH] Redisplay Menu Help
  - [CH] Chat with the Agent
  - [SD] Create multi-slide presentation → `todo` (não implementado)
  - [EX] Design YouTube/video explainer → `todo` (não implementado)
  - [PD] Craft investor pitch presentation → `todo` (não implementado)
  - [CT] Build conference talk → `todo` (não implementado)
  - [IN] Design creative information visualization → `todo` (não implementado)
  - [VM] Create conceptual illustrations → `todo` (não implementado)
  - [CV] Generate single expressive image → `todo` (não implementado)
  - [PM] Start Party Mode
  - [DA] Dismiss Agent
- **Nota:** Caravaggio é o único agente CIS com workflows ainda não implementados — sua estrutura de menu sugere desenvolvimento futuro planejado

---

## Workflows CIS

### Padrão Comum dos Workflows CIS

Todos os 4 workflows implementados compartilham o mesmo padrão arquitetural:
- **Engine:** `{project-root}/_bmad/core/tasks/workflow.xml`
- **Config source:** `cis/config.yaml`
- **Checkpoint Protocol:** Após cada `<template-output>`, OBRIGATÓRIO: salvar → exibir separador `━━━━━` → mostrar conteúdo → apresentar `[a]Advanced Elicitation/[c]Continue/[p]Party-Mode/[y]YOLO` → aguardar resposta
- **Proibição absoluta:** NUNCA mencionar estimativas de tempo
- **Formato:** Steps definidos como `<step n="N" goal="...">` em XML dentro do `instructions.md`
- **Output:** Salvo em `{output_folder}/[nome-workflow]-{date}.md`
- **Standalone:** `true` em todos os casos

### 1. Storytelling Workflow

- **Path:** `cis/workflows/storytelling/`
- **Config:** `workflow.yaml` + `instructions.md` + `template.md` + `story-types.csv`
- **Steps:** 10 steps
  1. **Story Context Setup** — Detecta se context data foi passado; se não, coleta purpose, audience, messages, constraints
  2. **Select Story Framework** — Carrega `story-types.csv`, apresenta 10 frameworks em 4 categorias: Transformation, Strategic, Persuasive/Specialized; aguarda seleção ou pede recomendação
  3. **Gather Story Elements** — Facilitação socrática: puxa elementos da história via perguntas específicas por framework (Hero's Journey, Pixar Spine, Brand Story, etc.)
  4. **Craft Emotional Arc** — Define jornada emocional (abertura, virada, encerramento, picos, vales)
  5. **Develop Opening Hook** — Cria abertura irresistível
  6. **Write Core Narrative** — Usuário escolhe: escrever sozinho com guia, IA escreve draft, co-criação iterativa
  7. **Create Story Variations** — 3 versões: Short (1-3 frases), Medium (1-2 parágrafos), Extended (full)
  8. **Usage Guidelines** — Estratégia de deployment por canal
  9. **Refinement AND Next Steps** — Polish e planejamento futuro
  10. **Generate Final Output** — Documento final em template estruturado
- **Data: story-types.csv** — 25 tipos de história em 5 categorias:
  - `transformation`: hero-journey, pixar-spine, customer-journey, challenge-overcome, character-arc
  - `strategic`: brand-story, vision-narrative, origin-story, positioning-story, culture-story
  - `persuasive`: pitch-narrative, sales-story, change-story, fundraising-story, advocacy-story
  - `analytical`: data-story, case-study, research-story, insight-narrative, process-story
  - `emotional`: hook-driven, conflict-resolution, empathy-story, human-interest, vulnerable-story
- **Output:** `{output_folder}/story-{date}.md`

### 2. Design Thinking Workflow

- **Path:** `cis/workflows/design-thinking/`
- **Config:** `workflow.yaml` + `instructions.md` + `template.md` + `design-methods.csv`
- **Steps:** 7 steps seguindo o processo IDEO (Empathize → Define → Ideate → Prototype → Test → Iterate)
  1. **Gather context and define design challenge** — Problema, usuários, constraints, critério de sucesso; cria challenge statement
  2. **EMPATHIZE — Build understanding of users** — Seleciona 3-5 métodos de empatia do CSV; sintetiza insights (say/think/do/feel), pain points, surpresas, padrões; empathy map
  3. **DEFINE — Frame the problem clearly** — Point of View statement ("[User type] needs [need] because [insight]"); How Might We questions; energy-checkpoint antes de começar
  4. **IDEATE — Generate diverse solutions** — Seleciona 3-5 métodos de ideação; meta: 15-30 ideias mínimo; cluster e seleção top 2-3 concepts
  5. **PROTOTYPE — Make ideas tangible** — Seleciona 2-4 métodos de prototipagem; define minimum testable prototype; energy-checkpoint
  6. **TEST — Validate with users** — Plano de teste, observação (5-7 usuários), síntese; "observe what users DO matters more than what they SAY"
  7. **Plan next iteration** — Determina próximo ciclo (mais empatia? reframing? refinar prototype? pilot?); energy-checkpoint final
- **Facilitação:** Maya pergunta sobre energia do usuário antes de cada fase intensiva (`<energy-checkpoint>`)
- **Output:** `{output_folder}/design-thinking-{date}.md`

### 3. Problem Solving Workflow

- **Path:** `cis/workflows/problem-solving/`
- **Config:** `workflow.yaml` + `instructions.md` + `template.md` + `solving-methods.csv`
- **Steps:** 9 steps (1 opcional)
  1. **Define and refine the problem** — Coleta 6 dimensões do problema; transforma queixas vagas em precise statements (What EXACTLY is wrong? Gap between current and desired state?)
  2. **Diagnose and bound the problem** — Is/Is Not Analysis: onde ocorre? quando? quem afeta? o que É vs. o que NÃO É
  3. **Conduct root cause analysis** — Seleciona 2-3 métodos: Five Whys, Fishbone Diagram, Systems Thinking; drill down até root cause
  4. **Analyze forces and constraints** — Force Field Analysis (driving vs. resisting forces); Constraint Identification (real vs. assumed)
  5. **Generate solution options** — Seleciona 2-4 métodos (TRIZ, Morphological, Biomimicry; Lateral Thinking, Assumption Busting, Reverse Brainstorming); 10-15 ideias mínimo; energy-checkpoint
  6. **Evaluate and select solution** — Critérios de avaliação relevantes ao contexto; Decision Matrix, Cost-Benefit Analysis, Risk Assessment Matrix
  7. **Plan implementation** — PDCA Cycle; action steps, timeline, dependencies, responsáveis
  8. **Establish monitoring and validation** — Métricas de sucesso, plan B, triggers de ajuste; energy-checkpoint
  9. **Capture lessons learned** — (opcional) Reflexão sobre o processo
- **Output:** `{output_folder}/problem-solution-{date}.md`

### 4. Innovation Strategy Workflow

- **Path:** `cis/workflows/innovation-strategy/`
- **Config:** `workflow.yaml` + `instructions.md` + `template.md` + `innovation-frameworks.csv`
- **Steps:** 9 steps (workflow mais estratégico e corporativo)
  1. **Establish strategic context** — Empresa, driver da exploração, business model atual, constraints, definição de sucesso
  2. **Analyze market landscape** — Seleciona 2-4 frameworks de market analysis: TAM/SAM/SOM, Five Forces, Competitive Positioning Map, Market Timing; "unflinching clarity about market realities before innovation"
  3. **Analyze current business model** — Seleciona 2-3 frameworks: Business Model Canvas, Value Proposition Canvas, Revenue Model Innovation; energy-checkpoint; pergunta brutal: "Where is your model vulnerable to disruption?"
  4. **Identify disruption opportunities** — Seleciona 2-3 frameworks: Disruptive Innovation Theory, Jobs-to-be-Done, Blue Ocean Strategy, Platform Revolution; "Hunt for NON-consumers"
  5. **Generate innovation opportunities** — Seleciona 2-4 frameworks: Three Horizons, Value Chain Analysis, Partnership Strategy; gera 5-10 oportunidades específicas; energy-checkpoint
  6. **Develop and evaluate strategic options** — Sintetiza 3 opções estratégicas distintas; avalia: fit, timing, defensibility, feasibility, risk/reward
  7. **Recommend strategic direction** — Recomendação bold com rationale; hypotheses a validar; o que causaria pivot
  8. **Build execution roadmap** — 3 fases: Immediate Impact / Foundation Building / Scale & Optimization; energy-checkpoint
  9. **Define metrics and risk mitigation** — Leading indicators, lagging indicators, decision gates; risk mitigation sistemático
- **Output:** `{output_folder}/innovation-strategy-{date}.md`

---

## Teams CIS

### creative-squad.yaml

```yaml
bundle:
  name: Creative Squad
  icon: 🎨
  description: Innovation and Creative Excellence Team - Comprehensive creative development from ideation through narrative execution
agents: "*"  # Todos os agentes CIS
party: "./default-party.csv"
```

O `agents: "*"` inclui automaticamente todos os 6 agentes do módulo.

---

## Análise Crítica do CIS

### O Que Torna o CIS Especial

**1. Personas Fortemente Caracterizadas**
O CIS investe pesadamente em diferenciação de persona. Cada agente tem uma identidade específica e um estilo de comunicação único — de Sophia (narrativa épica e lírica) a Carson (improv coach high-energy) a Victor (chess grandmaster estratégico) a Dr. Quinn (Sherlock Holmes científico). Isso não é apenas cosmético: cada persona define implicitamente como o agente facilita, quais perguntas faz e como responde a hesitações do usuário.

**2. Facilitação Socrática como Princípio Central**
Os workflows CIS têm um guardrail explícito: "YOU ARE A FACILITATOR, not a content generator." Maya (Design Thinking) começa step 4 com "Explain in your own voice why divergent thinking matters." O agente guia, não cria. Isso é fundamentalmente diferente dos workflows técnicos do TEA, que geram artefatos diretos.

**3. Energy Checkpoints**
Innovation Strategy e Problem Solving incluem `<energy-checkpoint>` explícitos em transições difíceis ("How's your energy? This next part requires honest self-assessment. Ready?"). Isso reflete um design centrado na experiência humana da sessão — o agente reconhece o custo cognitivo do processo criativo.

**4. Sophia com Memória Persistente (Sidecar)**
Sophia é o único agente CIS com sidecar — carrega preferências do usuário e histórico de histórias criadas. Isso permite continuidade cross-sessão: "Da última vez você criou uma narrativa no estilo Hero's Journey para sua startup. Quer explorar outro framework?"

**5. Frameworks CSVs como Knowledge Base Leve**
Em vez da knowledge base indexada do TEA, o CIS usa arquivos CSV pequenos (story-types.csv: 25 linhas; design-methods.csv; solving-methods.csv; innovation-frameworks.csv) que o agente carrega inteiros e seleciona dinamicamente baseado no contexto. São bases de conhecimento metodológico concisas, não repositórios técnicos extensos.

**6. Caravaggio: Blueprint de Módulo em Construção**
A presentation-master tem 9 commands com `workflow="todo"` — todos não implementados. Isso é raro no BMAD: um agente plenamente definido em persona, mas com workflows pendentes. Funciona como placeholder arquitetural, demonstrando que a persona pode existir antes dos workflows.

**7. Checkpoint Protocol Padronizado**
O protocolo `[a]/[c]/[p]/[y]` após cada template-output é rigorosamente aplicado em todos os workflows CIS — Advanced Elicitation / Continue / Party-Mode / YOLO. Isso cria uma UX consistente de decisão incremental que o usuário aprende uma vez e aplica em todos os workflows.

---

## Config CIS

```yaml
# Gerado pela instalação BMAD
user_name: [configurável]
communication_language: [configurável]
output_folder: "{project-root}/_bmad-output"
```

O CIS compartilha a mesma estrutura de config que outros módulos, sem variáveis específicas de domínio (ao contrário do TEA que tem `tea_use_playwright_utils`, `risk_threshold`, etc.). Isso reflete a natureza genérica do CIS — adaptável a qualquer contexto criativo.

---

## Resumo Comparativo dos Agentes CIS

| Agente | Nome | Icon | Workflow | Método Principal | Memoria |
|--------|------|------|----------|-----------------|---------|
| storyteller | Sophia | 📖 | storytelling | 25 frameworks narrativos | Sidecar (preferences + histórico) |
| brainstorming-coach | Carson | 🧠 | brainstorming (core) | Improv + YES AND | Não |
| creative-problem-solver | Dr. Quinn | 🔬 | problem-solving | TRIZ + Five Whys + Systems | Não |
| design-thinking-coach | Maya | 🎨 | design-thinking | IDEO (5 fases) | Não |
| innovation-strategist | Victor | ⚡ | innovation-strategy | Blue Ocean + Jobs-to-be-Done | Não |
| presentation-master | Caravaggio | 🎨 | (todos `todo`) | Visual storytelling | Não |
