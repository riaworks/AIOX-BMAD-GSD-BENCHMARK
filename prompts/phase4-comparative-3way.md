# FASE 4: Analise Comparativa Tecnica — 3 Frameworks

## CONTEXTO
Voce esta na pasta `BENCHMARKS/`. As analises de engenharia reversa ja estao em:
- `reports/bmad61/` — analise BMAD-METHOD v6.1
- `reports/aiox5/` — analise AIOX V5 (Synkra aiox-Core)
- `reports/gsd2/` — analise GSD2 (gsd-pi) v2.10.6

Leia TODOS esses documentos PRIMEIRO, incluindo os docs de agentes individuais em `reports/bmad61/agents/` e `reports/aiox5/agents/`. Depois leia fontes conforme necessario para validar.

## REGRAS
- Base TODAS as conclusoes nos docs das fases anteriores + leitura direta dos fontes quando necessario.
- Esta e uma analise TECNICA PURA — sem julgamentos sobre etica, marketing, ou modelo de negocio.
- Outputs vao em `reports/comparative/`
- Use portugues BR.
- Quando atribuir scores, JUSTIFIQUE com evidencia especifica dos fontes (cite arquivo e linhas).
- NUNCA use dados de relatorios pre-existentes de docs_old/ — gere todas conclusoes dos docs de engenharia reversa das fases 1, 2 e 3.
- **GSD2 e categoricamente diferente**: nao tem "agentes" como AIOX/BMAD. Nas comparacoes, deixe claro quando GSD2 nao e comparavel diretamente.

---

## PASSO 1: Modelos de Controle — A Diferenca Fundamental

Antes de qualquer comparacao, documente as 3 arquiteturas de controle.

Gere: `reports/comparative/COMPARATIVE-00-modelos-controle.md`

### Para cada framework, responda:

| Pergunta | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|---------|-----------|---------|--------------|
| Onde vive o runtime? | Dentro do Claude Code | Dentro do Claude Code | Fora (CLI externo) |
| Quem controla o fluxo? | LLM (lendo workflow.xml) | JS hooks + LLM | TypeScript (Pi SDK) |
| Como injeta contexto? | Slash commands + rules | UserPromptSubmit hook | Inline no spawn do subprocess |
| Sessao limpa entre tarefas? | Nao (manual) | Nao (manual) | Sim (programatico) |
| Git automation? | Prompt-based | Prompt-based | Programatico (real) |
| Pode rodar sem humano? | Limitado | Parcial (ADE) | Sim (auto mode) |
| Precisa de Claude Code IDE? | Sim | Sim | Sim (controla como subprocess) |
| Funciona com outros LLMs? | Teoricamente | Nao (hooks Claude-specific) | ? |

### Implicacoes desta diferenca:
- O que cada modelo permite que os outros nao permitem?
- O que cada modelo impossibilita que os outros fazem bem?
- Qual e mais resiliente a mudancas na API do Claude?

---

## PASSO 2: Comparativo Agent-by-Agent (BMAD vs AIOX V5)

**NOTA**: GSD2 nao tem "agentes especializados" — ele tem uma CLI com um agente de coding generico. Esta comparacao e apenas entre BMAD e AIOX V5.

Leia os docs de ambos frameworks:
- `reports/bmad61/agents/BMAD-*.md` (todos)
- `reports/aiox5/agents/aiox-*.md` (todos)

Gere: `reports/comparative/COMPARATIVE-01-agents-comparison.md`

### Para cada par equivalente (Dev, PM, QA, Architect, SM, Analyst, UX):

**Tabela comparativa:**
| Dimensao | BMAD v6.1 (score 1-10 + justificativa com evidencia) | AIOX V5 (score 1-10 + justificativa com evidencia) | Vencedor |

**Dimensoes a avaliar (com criterios claros):**

1. **Persona Effectiveness** (1-10)
   - A persona muda o COMPORTAMENTO REAL do LLM? (nao decoracao)
   - Criterio: instrucoes vividas e especificas > adjetivos genericos

2. **Guardrails Strength** (1-10)
   - Quantas camadas? Sao efetivas?
   - Criterio: enforcement real > instrucoes no prompt > nada

3. **Command Coverage** (1-10)
   - Quantos commands? Cobrem o dominio do agente?

4. **Execution Model** (1-10)
   - O agente pode executar autonomamente?

5. **Token Efficiency** (1-10)
   - Tokens por agente vs funcionalidade entregue

6. **Context Engineering** (1-10)
   - Source of truth declarado? Knowledge loading seletivo?

7. **Recovery/Resilience** (1-10)
   - Tem retry? Rollback? Stuck detection?

### Para agentes SEM equivalente:
- AIOX exclusivos: data-engineer, devops, po, squad-creator
- BMAD exclusivos: tech-writer, quick-flow-solo-dev, TEA (Murat), CIS agents
- GSD2: sem agentes especializados — um coding agent generico
- Documente o que cada um ADICIONA ao framework

### Tabela Resumo Final:
| Agente | BMAD Total | AIOX Total | GSD2 | Vencedor | Margem |

---

## PASSO 3: Comparativo Arquitetural (3 Frameworks)

Gere: `reports/comparative/COMPARATIVE-02-architecture-comparison.md`

### Token Economy (com numeros reais dos docs)

| Metrica | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|---------|-----------|---------|--------------|
| Overhead fixo (sempre no contexto) | X tokens | Y tokens | 0* (fresh session) |
| Custo por agente ativado | X tokens | Y tokens | N/A (1 agente generico) |
| Custo por tarefa | X tokens (progressive) | Y tokens (task file inteiro) | Z tokens (injetado no spawn) |
| Context disponivel para trabalho | X de 200K | Y de 200K | 200K (cada sessao) |

*GSD2 inicia sessao fresca por slice — overhead acumulativo e zero.

**FONTE**: reports/*/inventario.md + reports/*/context-injection.md

### Mecanismo de Ativacao (3-way)
- BMAD: slash command -> workflow.xml engine -> agent.md -> progressive disclosure per-step
- AIOX V5: @mention -> hooks/synapse-engine.cjs -> L0-L7 layers -> rules -> agent.md -> task
- GSD2: `gsd auto` -> Pi SDK -> spawn Claude subprocess -> injecao inline -> execucao -> resultado
- Qual carrega MENOS contexto desnecessario?
- Qual e mais DINAMICO?
- Qual tem MENOR latencia de inicio?

### Guardrails Architecture (3-way)
- BMAD: 1 camada (rules no agente XML) + standard rules
- AIOX V5: 3 camadas (agente YAML + .claude/rules/authority + constitution L0)
- GSD2: guardrails programaticos (dispatch-guard.ts + write-gate.ts) + sem prompt guardrails
- Qual previne mais problemas em producao?

### Persistencia e Memoria
- BMAD: sidecar system (SHA-256 hash, update-safe merge, per-agent)
- AIOX V5: MEMORY.md (per-agent) + synapse sessions + gotchas
- GSD2: state files em `.gsd/` + activity log + lock files
- Qual sobrevive melhor entre sessoes?
- Qual e mais util na pratica?

### Autonomia Progressiva
- BMAD: sem autonomia (facilitation-first, humano conduz)
- AIOX V5: autonomia parcial (ADE pipeline, mas dentro do Claude)
- GSD2: autonomia total (auto mode, CLI externa, sessoes frescas)
- Escala de autonomia: nao-autonomo -> semi-autonomo -> autonomo
- Trade-offs de cada nivel

### Customizacao e Extensao
- BMAD: customize.yaml + compilation pipeline (BMB para criar novos agentes)
- AIOX V5: editar .md direto + config-resolver.js (squad-creator para novos agentes)
- GSD2: extensoes TypeScript (src/resources/extensions/) + sem agentes customizaveis

---

## PASSO 4: Analise de Autonomia — Deconstructed (3-way)

Gere: `reports/comparative/COMPARATIVE-03-autonomia-deconstructed.md`

### 4.1 — Espectro de Autonomia

| Componente | Framework | Tipo | Status | Contribuicao |
|-----------|-----------|------|--------|-------------|
| workflow.xml | BMAD | XML engine | Real | Progressive disclosure (facilitation) |
| tea-index.csv | BMAD | CSV index | Real | Knowledge seletivo |
| synapse-engine.cjs | AIOX V5 | Codigo JS | Real | Injecao dinamica de contexto |
| build-orchestrator.js | AIOX V5 | Codigo JS | Real/Stubs | Pipeline 8 fases |
| autonomous-build-loop.js | AIOX V5 | Codigo JS | Parcial | Loop com retry |
| auto.ts | GSD2 | Codigo TS | Real | State machine autonomia total |
| crash-recovery.ts | GSD2 | Codigo TS | Real | Recovery programatico |
| git-service.ts | GSD2 | Codigo TS | Real | Git automation real |

### 4.2 — O que cada um sacrifica para ter autonomia?

| Trade-off | BMAD | AIOX V5 | GSD2 |
|-----------|------|---------|------|
| Token efficiency | Alta | Media | Alta (fresh sessions) |
| Controle humano | Total | Parcial | Minimo |
| Especializacao de agentes | Alta (9+ agentes) | Alta (12 agentes) | Baixa (1 generico) |
| Complexidade de setup | Baixa | Media | Baixa |
| Dependencias | Zero (so prompts) | JS runtime | TypeScript CLI |

### 4.3 — Cenarios onde cada um GANHA

Com evidencia dos fontes, documente:
- Quando BMAD e claramente superior (ex: planning criativo, TEA, multi-agent discussion)
- Quando AIOX V5 e claramente superior (ex: projeto complexo com governanca, autonomia com guardrails)
- Quando GSD2 e claramente superior (ex: implementacao repetitiva, solo dev, "walk away")

---

## PASSO 5: Proposta de Arquitetura Hibrida (3-way insights)

Gere: `reports/comparative/COMPARATIVE-04-hybrid-architecture.md`

Baseado na analise tecnica dos 3 frameworks, proponha uma arquitetura que combine o MELHOR de cada:

### 1. Controle Externo com Agentes Internos (GSD2 + AIOX/BMAD)
- Usar Pi SDK (ou similar) para controle programatico externo
- Manter agentes especializados (BMAD/AIOX style) dentro do Claude
- Como reconciliar sessoes frescas com memoria de agentes?

### 2. Progressive Disclosure no Auto Mode (BMAD + GSD2)
- workflow.xml style de progressive disclosure dentro do GSD2 auto mode
- Prevenir que o Claude "pule steps" mesmo em modo autonomo

### 3. Synapse-like Injection no Spawn (AIOX + GSD2)
- Injetar contexto dinamico (como Synapse Engine) mas no momento do spawn da sessao
- Context brackets por milestone em vez de por prompt

### 4. Token Economy Otimizada
- Fresh sessions (GSD2) + progressive disclosure (BMAD) + agent specialization (AIOX)
- Como projetar para 200K context window de forma eficiente?

### 5. Diagrama de Implementacao
- Estrutura de pastas proposta
- O que copiar de cada framework
- O que escrever do zero
- Estimativa de esforco

---

## PASSO 6: Score Card 3-Way

Gere: `reports/comparative/COMPARATIVE-05-scorecard.md`

| Criterio (peso) | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|-----------------|-----------|---------|--------------|
| Qualidade de agentes especializados (20%) | X/10 + evidencia | Y/10 + evidencia | Z/10 + evidencia |
| Autonomia e resiliencia (20%) | X/10 | Y/10 | Z/10 |
| Token efficiency (15%) | X/10 | Y/10 | Z/10 |
| Escopo e cobertura de workflows (15%) | X/10 | Y/10 | Z/10 |
| Context engineering (15%) | X/10 | Y/10 | Z/10 |
| Customizacao e manutencao (10%) | X/10 | Y/10 | Z/10 |
| Integracao IDE (5%) | X/10 | Y/10 | Z/10 |
| **TOTAL PONDERADO** | **X/10** | **Y/10** | **Z/10** |

**Nota metodologica**: GSD2 nao deve ser penalizado por nao ter agentes especializados — e um produto com proposito diferente. O scorecard deve refletir FIT-FOR-PURPOSE, nao apenas features.

### Scorecard alternativo: por cenario de uso

| Cenario | BMAD | AIOX V5 | GSD2 | Recomendacao |
|---------|------|---------|------|-------------|
| Enterprise com governanca | X/10 | X/10 | X/10 | ? |
| Solo dev, velocidade maxima | X/10 | X/10 | X/10 | ? |
| QA profundo / test architecture | X/10 | X/10 | X/10 | ? |
| Implementacao autonoma repetitiva | X/10 | X/10 | X/10 | ? |
| DevOps complexo | X/10 | X/10 | X/10 | ? |
| Custom agent creation | X/10 | X/10 | X/10 | ? |
| Projeto que usa os 3 juntos | | | | Estrategia de coexistencia |
