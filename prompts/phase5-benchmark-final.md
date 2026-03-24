# FASE 5: Benchmark Report Final — 3 Frameworks Enterprise

## CONTEXTO
Voce esta na pasta `BENCHMARKS/`. Toda a documentacao de engenharia reversa e analise comparativa ja esta pronta em:
- `reports/bmad61/` — analise completa do BMAD-METHOD v6.1
- `reports/aiox5/` — analise completa do AIOX V5 (Synkra aiox-Core)
- `reports/gsd2/` — analise completa do GSD2 (gsd-pi) v2.10.6
- `reports/comparative/` — analise comparativa e scorecard

## TAREFA
Leia TODOS os docs acima. Depois gere o relatorio benchmark consolidado.

## REGRAS
- Base TODAS as conclusoes EXCLUSIVAMENTE nos docs de engenharia reversa das fases 1, 2 e 3 — NAO em marketing, README, ou opiniao.
- Para cada afirmacao, cite a evidencia (doc + secao).
- Scores devem ser JUSTIFICADOS com evidencia especifica.
- Analise TECNICA PURA — sem julgamentos de etica, modelo de negocio, ou comunidade.
- Use portugues BR.
- **GSD2 e categoricamente diferente**: compare onde faz sentido, e explique onde nao e comparavel.

---

## Output: `reports/benchmark-final.md`

---

## Estrutura do Relatorio

### 1. Ficha Tecnica

Tabela com dados FACTUAIS verificaveis:

| Metrica | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|---------|-----------|---------|--------------|
| Versao | 6.1 | v5 | 2.10.6 |
| Licenca | ? | ? | MIT |
| Linguagem principal | Markdown/YAML/XML | JS/Markdown/YAML | TypeScript |
| Total de arquivos | ? | ? | ~402 TS |
| Linhas de codigo executavel | 0 (zero — sao prompts) | ~70.284 linhas JS | ~57.867 linhas TS |
| Linhas de prompt engineering | ~X linhas MD | ~Y linhas MD | ~Z linhas MD |
| Numero de agentes especializados | 9+ | 12 | 1 (generico) |
| Instalacao | Local no projeto | Local no projeto | Global npm |
| Dependencias externas | Zero | Node.js runtime | TypeScript + Pi SDK |

**FONTE**: reports/*/inventario.md (validar todos os numeros)

---

### 2. Arquiteturas Comparadas

Diagrama texto das 3 arquiteturas lado a lado:

```
BMAD v6.1                    AIOX V5                      GSD2 v2.10.6
─────────────────            ──────────────────           ──────────────────
Usuario                      Usuario                      Usuario
    ↓ slash command              ↓ @mention + prompt          ↓ gsd auto
Claude Code                  Claude Code                  GSD CLI (TypeScript)
    ↓ loads agent.md             ↓ hook intercepts            ↓ Pi SDK
workflow.xml engine          synapse-engine.cjs           Agent Loop
    ↓ step 1 only                ↓ 8 layers inject            ↓ spawn subprocess
LLM executa step             rules + agent.md             Claude Code (fresh)
    ↓ aguarda humano             ↓ agent executa              ↓ executa slice
proxmo step                  ADE pipeline (partial)       auto-advance
    ↓                            ↓                            ↓
Output                       Output                       git commit + merge
```

**FONTE**: BMAD-05-arquitetura-completa.md, aiox-10-topologia-fluxos.md, GSD2-08-topologia-fluxos.md

---

### 3. Agentes — Comparacao Direta (BMAD vs AIOX V5)

Tabela consolidada de TODOS os agentes:

| Agente | BMAD existe | AIOX V5 existe | Tokens BMAD | Tokens AIOX | Commands BMAD | Commands AIOX | Vencedor |
|--------|-------------|----------------|-------------|-------------|---------------|---------------|---------|
| Dev | Sim | Sim | ? | ? | ? | ? | ? |
| PM | Sim | Sim | ? | ? | ? | ? | ? |
| QA | Sim | Sim | ? | ? | ? | ? | ? |
| Architect | Sim | Sim | ? | ? | ? | ? | ? |
| SM | Sim | Sim | ? | ? | ? | ? | ? |
| Analyst | Sim | Sim | ? | ? | ? | ? | ? |
| UX | Sim | Sim | ? | ? | ? | ? | ? |
| Tech Writer | Sim | Nao | ? | N/A | ? | N/A | BMAD |
| Data Engineer | Nao | Sim | N/A | ? | N/A | ? | AIOX |
| DevOps | Nao | Sim | N/A | ? | N/A | ? | AIOX |
| PO | Nao | Sim | N/A | ? | N/A | ? | AIOX |
| Squad Creator | Nao | Sim | N/A | ? | N/A | ? | AIOX |
| **GSD2** | N/A | N/A | N/A | N/A | N/A | N/A | *1 coding agent generico* |

**FONTE**: reports/*/agents/*.md

---

### 4. Inovacoes Tecnicas Exclusivas

#### BMAD Exclusivo:
- Progressive disclosure via workflow.xml (LLM nunca ve steps futuros)
- Compilation pipeline com schema validation (YAML -> XML-enriched MD)
- TEA: knowledge base com CSV index (loading seletivo de fragments)
- CIS: suite criativa (brainstorming, design thinking, innovation)
- BMB: meta-module builder (cria agentes, modulos, workflows)
- XML formatting no prompt (melhor parsing por Claude)
- Party Mode: simulacao de multi-agent discussion

Para CADA inovacao: status (REAL/PROMPT/ASPIRACIONAL) e impacto pratico.
**FONTE**: reports/bmad61/BMAD-01,02,05.md + modules/

#### AIOX V5 Exclusivo:
- Synapse Engine: UserPromptSubmit hook JS com 8 layers dinâmicos
- Context brackets (FRESH/MODERATE/DEPLETED/CRITICAL): ativa layers por nivel
- ADE: build pipeline autonomo de 8 fases (parcialmente funcional)
- TerminalSpawner: orquestracao multi-terminal (codigo real)
- Recovery system: estrategias multiplas (5+)
- Multi-provider: Claude + Gemini routing
- Constitution: governance multi-artigo com enforcement via L0

Para CADA inovacao: status e impacto pratico.
**FONTE**: reports/aiox5/aiox-07,08,09.md

#### GSD2 Exclusivo:
- Pi SDK: controle programatico total do Claude como subprocess
- Auto mode: state machine TypeScript para execucao sem intervencao humana
- Sessoes frescas por slice: ZERO acumulacao de contexto entre tarefas
- Git automation real: branch, commit, squash-merge programatico (nao prompt-based)
- Cost tracking: metricas de tokens e custo por unidade de trabalho
- Crash recovery: session forensics + resume de onde parou
- Stuck detection: timeout programatico + retry com context redirect
- Skill discovery: deteccao automatica de skills relevantes para o projeto

Para CADA inovacao: status e impacto pratico.
**FONTE**: reports/gsd2/GSD2-01,02,03,05.md

---

### 5. Token Economy (com numeros reais)

| Metrica | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|---------|-----------|---------|--------------|
| Overhead fixo (sempre no contexto) | X tokens | Y tokens | 0 (fresh) |
| Custo medio por agente ativado | X tokens | Y tokens | N/A |
| Custo por tarefa / workflow step | X tokens | Y tokens | Z tokens (injetado) |
| Context disponivel para trabalho (de 200K) | X tokens | Y tokens | ~200K (fresh) |
| Razao AIOX/BMAD overhead | - | Nx maior | - |
| Como GSD2 compara ao BMAD em token economy | - | - | ? |

Analise: qual framework usa o context window de forma mais eficiente?
**FONTE**: reports/comparative/COMPARATIVE-02-architecture-comparison.md

---

### 6. Autonomia Deconstructed

| Componente | Framework | Tipo | Status | Impacto para autonomia |
|-----------|-----------|------|--------|----------------------|
| workflow.xml | BMAD | XML engine | Real | Progressive disclosure (facilitation) |
| tea-index.csv | BMAD | CSV | Real | Knowledge seletivo |
| synapse-engine.cjs | AIOX V5 | JS | Real | Context injection dinamico |
| build-orchestrator.js | AIOX V5 | JS | Real/Stub | Pipeline 8 fases |
| autonomous-build-loop.js | AIOX V5 | JS | Parcial | Loop com retry |
| auto.ts (state machine) | GSD2 | TS | Real | Autonomia total |
| crash-recovery.ts | GSD2 | TS | Real | Recovery programatico |
| git-service.ts | GSD2 | TS | Real | Git real sem prompt |
| agent autoClaude flags | AIOX V5 | YAML | Prompt eng. | Declara capabilities |
| constitution articles | AIOX V5 | MD | Prompt eng. | Restricoes comportamentais |

**FONTE**: reports/comparative/COMPARATIVE-03-autonomia-deconstructed.md

---

### 7. Score Card Final (3-way)

#### Metodologia:
- Cada criterio tem peso definido
- Cada score e justificado com 1 frase de evidencia citando doc fonte
- GSD2 avaliado por fit-for-purpose, nao comparacao direta onde nao e aplicavel
- NAO usar scores de relatorios anteriores — gerar do zero

| Criterio (peso) | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|-----------------|-----------|---------|--------------|
| Qualidade de agentes especializados (20%) | X/10 — evidencia | Y/10 — evidencia | Z/10 — evidencia |
| Autonomia e resiliencia (20%) | X/10 — evidencia | Y/10 — evidencia | Z/10 — evidencia |
| Token efficiency (15%) | X/10 — evidencia | Y/10 — evidencia | Z/10 — evidencia |
| Escopo e cobertura de workflows (15%) | X/10 — evidencia | Y/10 — evidencia | Z/10 — evidencia |
| Context engineering (15%) | X/10 — evidencia | Y/10 — evidencia | Z/10 — evidencia |
| Customizacao e manutencao (10%) | X/10 — evidencia | Y/10 — evidencia | Z/10 — evidencia |
| Integracao IDE / DX (5%) | X/10 — evidencia | Y/10 — evidencia | Z/10 — evidencia |
| **TOTAL PONDERADO** | **X/10** | **Y/10** | **Z/10** |

---

### 8. Recomendacoes por Cenario

| Cenario | 1o lugar | 2o lugar | 3o lugar | Razao tecnica |
|---------|---------|---------|---------|--------------|
| Projeto enterprise com governanca e compliance | | | | |
| Solo dev que quer implementacao autonoma | | | | |
| Time que precisa de QA profundo (test architecture) | | | | |
| Discovery e planning criativo | | | | |
| DevOps e infra complexa | | | | |
| Criar custom agents/squads | | | | |
| Maximo controle sem surpresas | | | | |
| "Walk away, come back to a built project" | | | | |
| Usando os 3 em conjunto | | | | Estrategia de coexistencia |

---

### 9. Estrategia de Coexistencia (Como Usar os 3 Juntos)

Se um time quer usar os 3 frameworks na mesma stack:

- **GSD2** para: execucao autonoma de milestones definidos, git automation, sessoes limpas
- **AIOX V5** para: context injection inteligente, agentes especializados com guardrails, memoria cross-session
- **BMAD** para: planning e discovery (TEA, CIS, Party Mode), quality gates com progressive disclosure

Como integrar:
1. BMAD gera o ROADMAP.md (via planning workflows)
2. GSD2 executa o ROADMAP.md (auto mode)
3. AIOX V5 enriquece o contexto durante execucao (se roda no mesmo Claude Code)

Conflitos a resolver: o que acontece quando os 3 estao ativos ao mesmo tempo?

---

### 10. Limitacoes desta Analise

- O que NAO foi testado (end-to-end execution, performance real, qualidade dos outputs)
- O que pode mudar (versoes futuras de cada framework)
- O que depende de contexto (tamanho do time, tipo de projeto, modelo de LLM usado)
- Bias potencial: BMAD e AIOX sao bem documentados, GSD2 e TypeScript puro (mais facil de verificar)
- Contagens de linha nao equivalem a qualidade de codigo

---

### 11. Veredicto em 5 Frases

[Uma conclusao direta e justificada tecnicamente para cada dimensao principal:
autonomia, agentes, tokens, customizacao, e recomendacao de uso conjunto]
