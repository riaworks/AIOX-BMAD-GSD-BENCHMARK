# COMPARATIVE-04 — Proposta de Arquitetura Híbrida

> Fase 4 — Análise Comparativa Técnica
> Data: 2026-03-13
> Base: Síntese de COMPARATIVE-00, 01, 02, 03

---

## Premissa

Esta proposta não é um "melhor dos mundos" teórico — é uma arquitetura tecnicamente viável derivada das **lacunas identificadas** em cada framework:

- **BMAD** tem a melhor cobertura de SDLC e token efficiency, mas zero autonomia programática
- **AIOX** tem a melhor especialização de agentes e paralelismo real, mas stubs críticos e alto overhead por prompt
- **GSD2** tem a melhor autonomia programática e guardrails, mas agente genérico e sem cobertura de product planning

**Hipótese central:** Um controlador externo (TypeScript, inspirado no GSD2) que despacha agentes especializados (inspirados no AIOX) usando progressive disclosure nas unidades de planejamento (inspirado no BMAD), com sessões frescas e git programático (GSD2) para todas as unidades.

---

## 1. O Que Cada Framework Contribui

| Componente | Origem | Justificativa |
|-----------|--------|---------------|
| State machine programática | GSD2 (`auto.ts`) | Única arquitetura com autonomia real e crash recovery |
| Sessão fresca por unidade | GSD2 (`cmdCtx.newSession()`) | Elimina context bloat sem sacrificar continuidade |
| Git programático | GSD2 (`git-service.ts`) | Único com autoCommit/squash-merge real |
| Budget ceiling | GSD2 (preferences.md) | Único com controle de custo programático |
| Stuck detection + timeout | GSD2 (MAX_UNIT_DISPATCHES, supervisor) | Única proteção contra loops infinitos |
| Agentes especializados | AIOX (12 agents) | Personas ricas com knowledge domain específico |
| Injeção de contexto no spawn | AIOX (Synapse Engine adaptado) | Injeta persona + regras no prompt inicial da sessão |
| Authority rules por papel | AIOX (agent authority table) | Separação de responsabilidades entre agentes |
| Progressive disclosure | BMAD (step-file architecture) | Única arquitetura que previne geração prematura |
| Token efficiency (1 step/vez) | BMAD (just-in-time loading) | Reduz overhead de instruções por chamada |
| Conhecimento curado (TEA, CIS) | BMAD (sidecar knowledge) | Bases de conhecimento especializadas de alta qualidade |
| Multi-LLM | GSD2 (`@gsd/pi-ai`) | Abstração de 8+ providers |

---

## 2. Diagrama de Componentes

```
┌─────────────────────────────────────────────────────────────────────┐
│                    HYBRID CONTROLLER (TypeScript)                    │
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                   STATE MACHINE LAYER                        │    │
│  │  (GSD2-inspired: deriveState() + dispatchUnit() + loop)     │    │
│  │                                                              │    │
│  │  Fase:  discovery → planning → executing → qa → completing  │    │
│  │  Crash: JSONL forensics + auto.lock                         │    │
│  │  Budget: ceiling + spend tracking                           │    │
│  │  Stuck: MAX_DISPATCHES=3 per unit                           │    │
│  └──────────────────────────────┬──────────────────────────────┘    │
│                                 │                                    │
│  ┌──────────────────────────────▼──────────────────────────────┐    │
│  │                  AGENT DISPATCHER LAYER                      │    │
│  │  (Novo: escolhe persona + contexto por tipo de unidade)     │    │
│  │                                                              │    │
│  │  PLANNING   → PM persona   + step-file architecture         │    │
│  │  ARCHITECTURE → Architect  + knowledge base sidecar         │    │
│  │  CODING     → Dev persona  + task plan inline               │    │
│  │  QA         → QA persona   + full QA loop (não-stub)        │    │
│  │  RESEARCH   → Analyst      + domain knowledge               │    │
│  └──────────────────────────────┬──────────────────────────────┘    │
│                                 │                                    │
│  ┌──────────────────────────────▼──────────────────────────────┐    │
│  │                 CONTEXT INJECTION LAYER                      │    │
│  │  (AIOX Synapse adaptado para injeção no SPAWN da sessão)    │    │
│  │                                                              │    │
│  │  buildAgentPrompt(agentRole, unit, context):                │    │
│  │    = agentPersona (AIOX-style rules)                        │    │
│  │    + constitution (Art. I-VI simplificada)                  │    │
│  │    + taskContext (GSD2-style inline)                        │    │
│  │    + progressiveStep (BMAD-style, apenas para PLANNING)     │    │
│  │    + knowledgeBase (selecionado por domínio)                │    │
│  └──────────────────────────────┬──────────────────────────────┘    │
│                                 │                                    │
│  ┌──────────────────────────────▼──────────────────────────────┐    │
│  │                    EXECUTION LAYER                           │    │
│  │  (GSD2: fresh session + pi.sendMessage())                   │    │
│  │                                                              │    │
│  │  cmdCtx.newSession() ← sessão FRESCA por unidade            │    │
│  │  pi.sendMessage(builtPrompt) ← LLM executa                  │    │
│  │  handleUnitEnd():                                           │    │
│  │    → autoCommit (GSD2)                                      │    │
│  │    → runDoctor (GSD2)                                       │    │
│  │    → rebuildState (GSD2)                                    │    │
│  └──────────────────────────────┬──────────────────────────────┘    │
│                                 │                                    │
│  ┌──────────────────────────────▼──────────────────────────────┐    │
│  │                    GIT LAYER                                 │    │
│  │  (GSD2: git-service.ts)                                     │    │
│  │                                                              │    │
│  │  autoCommit() → branch hybrid/M001/S01                     │    │
│  │  squashMerge() → histórico limpo por slice                  │    │
│  │  smartStage() → exclui runtime files                        │    │
│  └─────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   pi-ai PROVIDER LAYER   │
                    │  (GSD2: @gsd/pi-ai)     │
                    │  Anthropic/OpenAI/Google │
                    │  Azure/Bedrock/Mistral   │
                    └─────────────────────────┘
```

---

## 3. Fluxos de Execução por Tipo de Unidade

### 3.1 Unidade PLANNING (com Progressive Disclosure)

**Problema resolvido:** GSD2 carrega o plano inteiro de uma vez. BMAD usa step-files mas perde autonomia. O híbrido usa step-files **dentro** de uma unidade autônoma.

```
state machine → dispatchUnit(type: "plan-milestone")
    │
    ▼ agentDispatcher.build("pm", unit)
    │   agentPersona: "You are a Product Manager with expertise in..."
    │   constitution: ["CLI First", "Story-Driven", ...]
    │   progressiveDisclosure:
    │     step: 1
    │     instruction: carregado de planning/step-01-init.md
    │     forbidden: "DO NOT generate PRD content — analysis only"
    │
    ▼ cmdCtx.newSession() ← sessão fresca
    │
    ▼ pi.sendMessage(builtPrompt) → LLM executa step-01
    │   Output: análise do estado atual, artefatos encontrados
    │   Append ao planning-document.md com frontmatter YAML
    │
    ▼ [SE modo interativo]:
    │   HALT → humano aprova step-01 output
    │   On approval → dispatchUnit(step: 2, "plan-milestone")
    │
    ▼ [SE modo autônomo]:
    │   handleUnitEnd() → autoCommit step-01
    │   dispatchUnit(step: 2) ← nova sessão fresca
    │
    ▼ [Repete para N steps do planning]
    │
    ▼ mergeSlice() quando planning completo
```

**Vantagem sobre GSD2 puro:** Contexto por passo é ~900 tokens (BMAD-style), não 10K+ (GSD2 carrega documento inteiro).
**Vantagem sobre BMAD puro:** Pode rodar autônomo (sem HALT obrigatório).

---

### 3.2 Unidade CODING (com Agente Especializado)

**Problema resolvido:** GSD2 usa prompt genérico sem persona especializada. AIOX tem persona rica mas sem sessão fresca.

```
state machine → dispatchUnit(type: "execute-task", role: "dev")
    │
    ▼ agentDispatcher.build("dev", unit)
    │   agentPersona:
    │     "You are a senior developer. NEVER mark task complete unless..."
    │     "Do not write tests unless explicitly required"
    │     authority: "read/write code, read tests, NO git push"
    │   constitution: Article VI enforced (absolute imports)
    │   taskContext:
    │     taskPlan: unit.plan (inline, GSD2-style)
    │     sliceExcerpt: unit.slice.summary
    │     carryForward: unit.previousSummaries
    │   knowledgeBase: detected by tech-stack (TypeScript? → TS patterns)
    │
    ▼ cmdCtx.newSession() ← sessão fresca
    │
    ▼ pi.sendMessage(builtPrompt) → LLM implementa task
    │
    ▼ handleUnitEnd():
    │   autoCommit() → "implement: {task.title}"
    │   runDoctor() → valida artefatos
    │   rebuildState()
    │
    ▼ dispatchNextUnit()
```

**Vantagem sobre GSD2 puro:** Persona especializada reduz probabilidade de desvios. Authority rules previnem operações indevidas.
**Vantagem sobre AIOX puro:** Sessão fresca elimina context bloat. Git automático sem dependência de permissões.

---

### 3.3 Unidade QA (com Loop Real)

**Problema resolvido:** AIOX tem `performSelfCritique()` stub. GSD2 tem `run-uat` mas sem agent especializado. O híbrido implementa o loop de QA com self-critique funcional.

```
state machine → dispatchUnit(type: "qa-review", role: "qa")
    │
    ▼ agentDispatcher.build("qa", unit)
    │   agentPersona:
    │     "You are a QA Engineer. Your role: find REAL bugs."
    │     "CodeRabbit integration available"
    │     "Report: PASS / CONCERNS / FAIL / WAIVED"
    │     authority: "read code, run tests, write test files"
    │   qaLoopConfig:
    │     maxIterations: 5
    │     selfCritiquePrompt: [IMPLEMENTADO — não stub]
    │     thresholds: {critical: 0, high: 2, medium: 5}
    │
    ▼ QA loop real:
    │   Iteration 1: analyse code → find issues
    │   Iteration 2: self-critique (verifica se issues são reais)
    │   Iteration N: submit fixes → re-verify
    │
    ▼ Resultado: PASS/FAIL persiste em state
    │   SE FAIL: unit volta ao estado "execute-task"
    │   SE PASS: handleUnitEnd() → autoCommit → nextUnit
```

---

### 3.4 Parallelismo Controlado (AIOX-inspired)

**Problema resolvido:** GSD2 é sequencial. O híbrido adiciona paralelismo opcional para unidades independentes.

```
state machine detecta unidades independentes (sem deps entre si)
    │
    ▼ [SE parallelMode=true]:
    │   waveExecutor.buildWave(independentUnits)
    │   Para cada unidade na wave:
    │     fresh session (GSD2)
    │     agent context injection (AIOX-style)
    │     executa em paralelo
    │   aggregateResults() → valida todos concluíram
    │   autoCommit wave (GSD2)
    │
    ▼ [SE parallelMode=false ou deps existem]:
    │   sequencial padrão (GSD2)
```

---

## 4. Componentes Novos vs. Adaptados

### 4.1 Componentes Novos (não existem em nenhum framework)

| Componente | Descrição | Complexidade |
|-----------|-----------|--------------|
| **AgentDispatcher** | Mapeia tipo de unidade → persona + regras + knowledge base | Média |
| **ProgressiveDisclosureEngine** | Gerencia step-files dentro de unidades autônomas | Alta |
| **QACritiqueEngine** | Self-critique real (substitui o stub do AIOX) | Alta |
| **KnowledgeBaseSelector** | Detecta tech-stack e carrega knowledge base seletivo | Média |

### 4.2 Componentes Adaptados do GSD2

| Componente Original | Adaptação |
|--------------------|-----------|
| `auto.ts` | Adiciona: agentRole no dispatchNextUnit(); parallelMode |
| `buildXxxPrompt()` | Adiciona: persona injection + progressive step |
| `session-forensics.ts` | Sem mudança — reutiliza diretamente |
| `git-service.ts` | Sem mudança — reutiliza diretamente |

### 4.3 Componentes Adaptados do AIOX

| Componente Original | Adaptação |
|--------------------|-----------|
| Agent personas (12 agents) | Simplificadas: persona + authority rules (remove ADE integration, remove stubs) |
| Constitution | Mantém Art.VI (ESLint) como único enforçado programaticamente |
| wave-executor / parallel-executor | Adaptados para usar fresh session por agente |

### 4.4 Componentes Adaptados do BMAD

| Componente Original | Adaptação |
|--------------------|-----------|
| Step-file architecture | Usado apenas em unidades PLANNING; step files são YAML/MD |
| Just-in-time loading | Mantém: carrega 1 step por sessão |
| HALT gates | Torna-os configuráveis: mandatory (interativo) ou skip (autônomo) |
| TEA knowledge base | Injetada como sidecar em unidades de arquitetura de testes |

---

## 5. Comparação: Híbrido vs. Frameworks Originais

| Dimensão | BMAD | AIOX | GSD2 | **Híbrido** |
|----------|:----:|:----:|:----:|:-----------:|
| Token efficiency | ★★★★★ | ★★★ | ★★★★★ | **★★★★★** |
| Autonomia real | ★★ | ★★★ | ★★★★★ | **★★★★★** |
| Agentes especializados | ★★★★ | ★★★★★ | ★★ | **★★★★★** |
| Guardrails programáticos | ★ | ★★★ | ★★★★★ | **★★★★★** |
| Cobertura SDLC | ★★★★★ | ★★★★ | ★★★ | **★★★★★** |
| Progressive disclosure | ★★★★★ | ★ | ★★ | **★★★★** |
| Git autônomo | ★ | ★★ | ★★★★★ | **★★★★★** |
| Self-critique funcional | ★ | ★ (stub) | ★ | **★★★★** |
| Paralelismo | ★ | ★★★★★ | ★ | **★★★★** |
| Multi-LLM | ★ | ★ | ★★★★★ | **★★★★★** |

---

## 6. Trade-offs e Limitações da Proposta

### 6.1 O Que o Híbrido Resolve

- **Context bloat**: fresh sessions (GSD2) + just-in-time steps (BMAD) → zero acumulação sem sacrificar contexto estruturado
- **Agente genérico**: persona injection (AIOX-style) antes de cada sessão → especialização sem overhead por prompt
- **Stubs críticos**: QA self-critique e planning são implementados (não stub)
- **HALT gates obrigatórios**: configuráveis (modo interativo vs. autônomo)
- **Sem git automático**: git-service.ts (GSD2) resolve completamente

### 6.2 O Que o Híbrido NÃO Resolve (limitações inerentes)

| Limitação | Motivo |
|-----------|--------|
| **Party Mode / CIS** | Facilitation multi-perspectiva do BMAD é difícil de preservar num loop autônomo |
| **Complexidade de implementação** | Combinar 3 arquiteturas requer código novo significativo; não é "plug-and-play" |
| **TEA knowledge base completa** | ~151K tokens de knowledge de testing — requer estratégia de carregamento seletivo |
| **Maturidade** | Nenhum dos stubs que estamos "resolvendo" tem implementação de referência pública |
| **Debugging cross-layer** | Problemas que cruzam state machine + agent dispatcher + git layer são difíceis de diagnosticar |

### 6.3 Riscos Técnicos

| Risco | Probabilidade | Mitigação |
|-------|:------------:|-----------|
| Progressive disclosure + loop autônomo: LLM pode "vazar" conteúdo de steps futuros | Média | Manter `🚫 FORBIDDEN` instructions no prompt de cada step |
| Fresh session por step em PLANNING = muito overhead (N sessões para 1 planning) | Alta | Agrupar steps relacionados em 1 sessão quando contexto permite |
| QA self-critique funcional: LLM pode ser excessivamente condescendente | Média | Instruções específicas: "NOT LOOKING HARD ENOUGH if <3 issues found" (BMAD pattern) |
| Agent dispatcher adiciona latência antes de cada sessão | Baixa | Pré-computar prompts em paralelo com execução da unidade anterior |

---

## 7. Diagrama de Fluxo Completo — Cenário: Story de Implementação

```
gsd-hybrid auto
    │
    ▼ deriveState() → fase: "executing", next: execute-task T001
    │
    ▼ agentDispatcher("dev", T001):
    │   persona: Senior Dev, authority: no-push
    │   constitution: Art.VI (ESLint enforced)
    │   taskContext: T001.plan inline
    │   knowledgeBase: detectTechStack() → TypeScript → ts-patterns.md
    │
    ▼ cmdCtx.newSession() ← FRESH
    │
    ▼ pi.sendMessage(combined_prompt) → LLM implementa T001
    │   Output: arquivos modificados/criados
    │
    ▼ handleUnitEnd():
    │   autoCommit("implement: T001 - user authentication")
    │   runDoctor()
    │   rebuildState() → next: qa-review T001
    │
    ▼ agentDispatcher("qa", T001):
    │   persona: QA Engineer, authority: read+test-write
    │   qaLoop: maxIter=5, selfCritique=REAL
    │
    ▼ cmdCtx.newSession() ← FRESH
    │
    ▼ pi.sendMessage() → LLM revisa T001
    │   QA Loop iterações até PASS ou FAIL
    │
    ▼ [QA PASS]:
    │   autoCommit("qa: T001 passed - 2 issues resolved")
    │   rebuildState() → next: execute-task T002
    │
    ▼ [QA FAIL]:
    │   rebuildState() → next: execute-task T001 (retry)
    │   stuck detection: se 3 fails → pausa + report
    │
    ▼ [fim do slice]:
    │   mergeSlice("hybrid/M001/S01") → squash-merge para main
    │   → próximo slice
```

---

## 8. Requisitos de Implementação

### Fase 1: Fundação (GSD2 como base)
- Fork do GSD2 (ou reimplementação dos componentes core)
- `deriveState()`, `dispatchNextUnit()`, `auto.ts` loop
- `git-service.ts` (sem modificação)
- `session-forensics.ts` (sem modificação)

### Fase 2: Agent Dispatcher
- `AgentDispatcher.ts`: mapeia unit.type → persona + rules
- Agent personas em YAML/MD (baseadas nos agents do AIOX, simplificadas)
- `KnowledgeBaseSelector.ts`: detecta tech-stack, carrega sidecar

### Fase 3: Progressive Disclosure Engine
- `ProgressiveDisclosureEngine.ts`: carrega step-N para unidades PLANNING
- Integração com state machine: step number persistido no filesystem
- HALT gate configurável: `mode: interactive | autonomous`

### Fase 4: QA Loop Real
- `QACritiqueEngine.ts`: self-critique funcional
- Integração com CodeRabbit (opcional, como no AIOX)
- Threshold configurável por projeto

### Fase 5: Paralelismo Opcional
- `WaveExecutor.ts`: adaptado do AIOX, usando fresh sessions
- Opcional via config: `parallelism: enabled | disabled`

**Stack mínimo necessário:** TypeScript (Node.js 20+), `claude-code` CLI (para execução), biblioteca de abstração LLM (adaptar `@gsd/pi-ai` ou equivalente).

**Estimativa de complexidade:** Fases 1-2 são straightforward (reimplementação com extensão). Fase 3 é a mais crítica (garante a diferença vs. GSD2). Fase 4 resolve o stub mais relevante do AIOX. Fase 5 é opcional (adiciona valor em sprints com paralelismo).
