# COMPARATIVE-05 — Scorecard Final e Estratégia de Coexistência

> Fase 4 — Análise Comparativa Técnica
> Data: 2026-03-13
> Base: COMPARATIVE-00 a 04 + todos os reports das fases anteriores

---

## 1. Metodologia de Pontuação

### Critérios (7) e Pesos

| # | Critério | Peso | Justificativa |
|---|----------|:----:|---------------|
| 1 | Token Efficiency / Economia de Contexto | 15% | Impacto direto em custo e qualidade por chamada de API |
| 2 | Autonomia Real (programática) | 20% | Diferencial primário entre frameworks; maior peso por ser o eixo central de diferenciação |
| 3 | Cobertura do Ciclo SDLC | 15% | Breadth do framework — quão completo é o suporte ao desenvolvimento |
| 4 | Guardrails / Resiliência a Falhas | 15% | Confiabilidade em produção; capacidade de sobreviver a erros |
| 5 | Qualidade dos Agentes Especializados | 15% | Profundidade do suporte por papel/domínio |
| 6 | Manutenibilidade / Extensibilidade | 10% | Custo de longo prazo de manter e adaptar o framework |
| 7 | Resiliência Técnica (independência de API) | 10% | Risco de lock-in e impacto de mudanças em APIs externas |

### Escala de Pontuação

| Nota | Significado |
|------|-------------|
| 9–10 | Excelente — feature completamente implementada, sem limitações significativas |
| 7–8 | Bom — implementado com limitações menores ou um gap aceitável |
| 5–6 | Adequado — funcional mas com gaps relevantes |
| 3–4 | Limitado — funciona parcialmente ou com stubs críticos |
| 1–2 | Deficiente — ausente ou fundamentalmente quebrado |

**Regra:** Toda nota abaixo de 7 requer evidência específica de limitação. Toda nota acima de 7 requer evidência específica de qualidade.

---

## 2. Scorecard Ponderado — 7 Critérios

### Critério 1: Token Efficiency / Economia de Contexto (Peso: 15%)

**Dimensões avaliadas:** custo fixo por prompt, acumulação de contexto, mecanismos de compressão.

| Framework | Nota | Justificativa | Evidência |
|-----------|:----:|---------------|-----------|
| **BMAD v6.1** | **9** | Just-in-time loading: 1 step (~900-1.200 tokens) por vez. Zero overhead fixo por prompt. Config ~200t, command 7-16t. Workflow de 12 steps distribui ~10.800 tokens em 12 chamadas separadas — ~900t/chamada. | `BMAD-05-arquitetura-completa.md` — "Token budget por sessão: workflow.md (~400) + step (~1.000)" |
| **AIOX V5** | **4** | 800–2.500 tokens de overhead fixo (synapse XML) em CADA prompt. Agente ativo adiciona L2 (~agent rules por prompt). Contexto degrada conforme uso: FRESH→CRITICAL. Agent @dev carrega 6.121 tokens na ativação (1× mas grande). | `aiox-01-context-injection.md` — token budget FRESH=800, CRITICAL=2.500; dev agent 558 linhas |
| **GSD2 v2.10.6** | **9** | `cmdCtx.newSession()` antes de cada unidade = contexto zerado. Carry-forward summaries comprimem histórico. Sem overhead de framework por prompt. Task prompt concentrado mas sem acumulação. | `GSD2-02-auto-mode.md` — "Fresh session por unidade (cmdCtx.newSession()) = zero context bloat" |

**Resultado Critério 1:** BMAD = GSD2 (9) >> AIOX (4)

---

### Critério 2: Autonomia Real — Programática (Peso: 20%)

**Dimensões avaliadas:** loop autônomo, planejamento, git, recovery, budget, sessão fresca.

| Framework | Nota | Justificativa | Evidência |
|-----------|:----:|---------------|-----------|
| **BMAD v6.1** | **1** | 0/8 dimensões de autonomia implementadas. HALT gates obrigatórios em todos os workflows. Party Mode é roleplay, não paralelismo. Git é manual. Sem crash recovery. | `BMAD-05-arquitetura-completa.md` — "⏸️ ALWAYS halt at menus and wait for user input" (regra crítica universal) |
| **AIOX V5** | **4** | 1/8 REAL (paralelismo: wave-executor real). 2/8 PARCIAL (loop ADE, recovery). 2/8 STUB (planejamento: generatePlan regex; self-critique: 4 arrays vazios). Git autônomo ausente. | `aiox-02-autonomous-engine.md` — "`generatePlan()`: 'For now, return a basic plan structure'"; "`performSelfCritique()` retorna 4 arrays vazios" |
| **GSD2 v2.10.6** | **9** | 5/8 REAL: loop completo (auto.ts 2.959 linhas), planejamento (research+plan milestones), git (git-service.ts 770 linhas), recovery (JSONL forensics), budget ceiling. 0 stubs. | `GSD2-02-auto-mode.md` — "auto.ts é um motor de autonomia maduro e funcional"; `GSD2-03-git-automation.md` — git programático via execSync |

**Resultado Critério 2:** GSD2 (9) >> AIOX (4) >> BMAD (1)

---

### Critério 3: Cobertura do Ciclo SDLC (Peso: 15%)

**Dimensões avaliadas:** discovery, planejamento, arquitetura, implementação, QA, facilitação, meta-tooling.

| Framework | Nota | Justificativa | Evidência |
|-----------|:----:|---------------|-----------|
| **BMAD v6.1** | **9** | Cobertura completa: brief → PRD → arquitetura → epics → stories → dev → QA. Módulos especializados: TEA (9 workflows de test architecture), CIS (6 agentes de facilitation), BMB (meta-criação de agentes). 10 agentes BMM + módulos externos. | `BMAD-00-inventario.md` — 17 SKILL.md, 14+ workflows BMM; `BMAD-05-arquitetura-completa.md` — mapa de delegação entre agentes |
| **AIOX V5** | **8** | 12 agentes cobrem todas as fases. Ausência de facilitation workflows (CIS equivalente) é o gap principal. Planning do ADE é stub. Squad system permite extensão. 5 IDE replications ampliam alcance. | `reports/aiox5/agents/INDICE.md` — 12 agentes; ausência de CIS/facilitation equivalente confirmada |
| **GSD2 v2.10.6** | **5** | Cobre implementação + QA + planejamento técnico de slices. Não cobre: discovery de produto, PRD, arquitetura, facilitation. Começa assumindo que o plano já existe em `.gsd/`. | `GSD2-00-inventario.md` — "piConfig.name = 'gsd'" — focado em coding; `COMPARATIVE-00` — "GSD2 impossibilita: agentes especializados, facilitation, CIS" |

**Resultado Critério 3:** BMAD (9) > AIOX (8) >> GSD2 (5)

---

### Critério 4: Guardrails / Resiliência a Falhas (Peso: 15%)

**Dimensões avaliadas:** tipo de enforcement (texto vs. código), recovery, proteção a crash, idempotência.

| Framework | Nota | Justificativa | Evidência |
|-----------|:----:|---------------|-----------|
| **BMAD v6.1** | **2** | 0 guardrails programáticos. Todos os guardrails são texto de instrução — o LLM pode ignorar qualquer um. Recovery = HALT + orientação humana. Sem proteção a crash. Sem idempotência. | `BMAD-05-arquitetura-completa.md` — "Não há código que executa independentemente do LLM. Se o LLM não seguir as instruções, não há enforcement programático." |
| **AIOX V5** | **5** | ~4–5 guardrails programáticos (ESLint Art.VI, token budget formatter, circuit-breaker, operation-guard, governor). Recovery handler parcial. Mas QA self-critique stub reduz confiabilidade do loop QA. Sem crash recovery forense. | `aiox-03-constitution.md` — "Art.VI (real via ESLint)"; `aiox-02-autonomous-engine.md` — recovery-handler.js; performSelfCritique stub |
| **GSD2 v2.10.6** | **9** | 9 guardrails programáticos independentes do LLM: timeout (3 níveis), stuck detection, doctor, budget ceiling, durability, idempotência, crash recovery (JSONL forense 500 linhas), git safety (smartStage), conflict resolution. | `GSD2-02-auto-mode.md` — timeout supervisor, MAX_UNIT_DISPATCHES; `GSD2-03-git-automation.md` — smartStage; `GSD2-00-inventario.md` — session-forensics.ts 500 linhas |

**Resultado Critério 4:** GSD2 (9) >> AIOX (5) > BMAD (2)

---

### Critério 5: Qualidade dos Agentes Especializados (Peso: 15%)

**Dimensões avaliadas:** número de agentes, profundidade de persona, cobertura de comandos, recovery por agente, knowledge base.

| Framework | Nota | Justificativa | Evidência |
|-----------|:----:|---------------|-----------|
| **BMAD v6.1** | **8** | 10 agentes BMM eficientes (2.500–8.000 tokens cada). TEA com ~151K tokens de knowledge base curada. CIS com 6 agentes de facilitation. Compilation pipeline para qualidade consistente. Token efficiency preservada por agente. Gap: sem recovery systems por agente. | `BMAD-INDEX.md` — 10 agentes; `reports/bmad61/agents/BMAD-dev.md` — 7 critical_actions; TEA knowledge base ~151K tokens |
| **AIOX V5** | **9** | 12 agentes com personas ricas (dev: 558 linhas / ~6.121 tokens, 35 comandos). Recovery systems por agente: recovery-tracker + stuck-detector + approach-manager + rollback-manager. CodeRabbit integrado (dev=Light 2iter, qa=Full 3iter). Authority rules. MEMORY.md por agente. | `reports/aiox5/agents/aiox-dev.md` — 558 linhas; `INDICE.md` — 12 agentes, authority table, CodeRabbit; MEMORY.md 622 tokens |
| **GSD2 v2.10.6** | **2** | 1 agente genérico "GSD" sem persona especializada. Prompt construído por TypeScript, não por arquivo de agente. Sem especialização por papel (dev vs. QA vs. architect). Sem knowledge base específica de domínio. | `GSD2-00-inventario.md` — "piConfig.name = 'gsd'"; `COMPARATIVE-00` — "GSD2: Um agente genérico 'GSD'" |

**Resultado Critério 5:** AIOX (9) > BMAD (8) >> GSD2 (2)

---

### Critério 6: Manutenibilidade / Extensibilidade (Peso: 10%)

**Dimensões avaliadas:** barreira de entrada para extensão, tooling de criação, meta-extensibilidade.

| Framework | Nota | Justificativa | Evidência |
|-----------|:----:|---------------|-----------|
| **BMAD v6.1** | **8** | Extensão via Markdown/YAML — baixa barreira. BMB (meta-ferramenta de criação de agentes) é auto-extensível por design. Compilation pipeline garante qualidade. Sem runtime hooks = menos pontos de falha. Gap: sem squad system para distribuição. | `BMAD-05-arquitetura-completa.md` — "O BMAD é auto-extensível por design, com validators e templates para criar novos agentes conforme o padrão" |
| **AIOX V5** | **7** | Squad system para extensão via marketplace. 5 IDE replications ampliam distribuição. Hooks (PreToolUse, PostToolUse, PreCompact) habilitam extensão programática. Gap: 191K linhas de complexidade aumenta custo de manutenção. | `reports/aiox5/agents/INDICE.md` — squad-creator + marketplace; 5 IDE replications; `aiox-00-inventario.md` — 191K linhas JS |
| **GSD2 v2.10.6** | **5** | Extension system em TypeScript (18 extensões). Barreira técnica: TypeScript obrigatório. Sem meta-ferramenta de criação. `npm publish` para distribuição. Gap: curva de aprendizado para contribuir. | `GSD2-00-inventario.md` — "src/resources/extensions/ (56.3k): 18 extensões incluindo gsd (o produto)" |

**Resultado Critério 6:** BMAD (8) > AIOX (7) > GSD2 (5)

---

### Critério 7: Resiliência Técnica / Independência de API (Peso: 10%)

**Dimensões avaliadas:** dependências externas, lock-in de plataforma, risco de quebra por mudança de API.

| Framework | Nota | Justificativa | Evidência |
|-----------|:----:|---------------|-----------|
| **BMAD v6.1** | **9** | Zero dependências técnicas externas além da IDE. Tudo é texto (MD, XML, YAML). Mudança no formato de slash commands = risco moderado; mudança no modelo Claude = sem impacto. Mais resiliente do comparativo. | `COMPARATIVE-00-modelos-controle.md` — "BMAD tem zero dependências técnicas externas além da IDE"; "Mais resiliente: BMAD (tudo é texto)" |
| **AIOX V5** | **3** | Dupla dependência crítica: (1) hooks UserPromptSubmit/PreToolUse são API do Claude Code; (2) ADE usa `echo '...' \| claude --print --dangerously-skip-permissions`. Mudança em qualquer uma = ADE para de funcionar. Hooks são API exclusiva do Claude Code. | `COMPARATIVE-00-modelos-controle.md` — "Mais frágil: AIOX (hooks + ADE via --print são dupla dependência)"; `aiox-02-autonomous-engine.md` — execution command |
| **GSD2 v2.10.6** | **7** | Depende do `--print` flag do Claude CLI (risco compartilhado com AIOX). Mas `@gsd/pi-ai` abstrai 8+ providers — pode migrar para outro LLM se necessário. Também depende de Rust bindings (`@gsd/native`) por plataforma. | `GSD2-00-inventario.md` — "@gsd/pi-ai: Multi-provider LLM (8+ providers)"; `COMPARATIVE-00` — "Mais flexível a troca de provider: GSD2" |

**Resultado Critério 7:** BMAD (9) > GSD2 (7) >> AIOX (3)

---

## 3. Tabela Final Ponderada

| Critério | Peso | BMAD v6.1 | Contrib. | AIOX V5 | Contrib. | GSD2 v2.10.6 | Contrib. |
|----------|:----:|:---------:|:--------:|:-------:|:--------:|:------------:|:--------:|
| Token Efficiency | 15% | 9 | **1,35** | 4 | **0,60** | 9 | **1,35** |
| Autonomia Real | 20% | 1 | **0,20** | 4 | **0,80** | 9 | **1,80** |
| Cobertura SDLC | 15% | 9 | **1,35** | 8 | **1,20** | 5 | **0,75** |
| Guardrails/Resiliência | 15% | 2 | **0,30** | 5 | **0,75** | 9 | **1,35** |
| Qualidade Agentes | 15% | 8 | **1,20** | 9 | **1,35** | 2 | **0,30** |
| Manutenibilidade | 10% | 8 | **0,80** | 7 | **0,70** | 5 | **0,50** |
| Resiliência Técnica | 10% | 9 | **0,90** | 3 | **0,30** | 7 | **0,70** |
| **TOTAL PONDERADO** | **100%** | | **6,10** | | **5,70** | | **6,75** |
| **Ranking** | | | **2º** | | **3º** | | **1º** |

---

## 4. Scorecard por Cenário de Uso

| Cenário de Uso | BMAD | AIOX | GSD2 | Vencedor |
|----------------|:----:|:----:|:----:|---------|
| **A — Greenfield (concept → backlog)** | ★★★★★ | ★★★ | ★ | BMAD |
| **B — Implementação autônoma de backlog definido** | ★★ | ★★★ | ★★★★★ | GSD2 |
| **C — Sprint paralelo com agentes especializados** | ★ | ★★★★★ | ★★ | AIOX |
| **D — Refatoração crítica com controle granular** | ★★★★ | ★★★ | ★★★ | BMAD |
| **E — Developer solo, produtividade máxima** | ★★★ | ★★★★ | ★★★★ | AIOX = GSD2 |
| **F — CI/CD rígido, git history limpo** | ★★ | ★★★ | ★★★★★ | GSD2 |
| **G — Times grandes com múltiplos papéis** | ★★★ | ★★★★★ | ★★ | AIOX |
| **H — Prova de conceito rápida sem setup complexo** | ★★★★★ | ★★★ | ★★ | BMAD |

**Vitórias por cenário:**
- BMAD: 2/8 (Greenfield, refatoração crítica, POC rápida: empate em H)
- AIOX: 3/8 (sprint paralelo, times grandes, dev solo compartilhado)
- GSD2: 3/8 (implementação autônoma, CI/CD rígido, dev solo compartilhado)

---

## 5. Mapa de Forças e Fraquezas

```
                    BMAD v6.1
                 Token Efficiency ●────────────── 9
              Resiliência Técnica ●─────────────  9
                Cobertura SDLC   ●─────────────  9
          Qualidade dos Agentes  ●────────────   8
              Manutenibilidade   ●────────────   8
              Guardrails/Resil.  ●─            2
               Autonomia Real    ●             1
                                 └──────────────────►

                    AIOX V5
          Qualidade dos Agentes  ●─────────────  9
                Cobertura SDLC   ●────────────   8
              Manutenibilidade   ●───────────    7
              Guardrails/Resil.  ●───────        5
               Autonomia Real    ●────           4
             Token Efficiency    ●────           4
              Resiliência Técnica ●─             3
                                 └──────────────────►

                 GSD2 v2.10.6
               Autonomia Real    ●─────────────  9
              Guardrails/Resil.  ●─────────────  9
             Token Efficiency    ●─────────────  9
              Resiliência Técnica ●──────────    7
                Cobertura SDLC   ●──────         5
              Manutenibilidade   ●──────         5
          Qualidade dos Agentes  ●─              2
                                 └──────────────────►
```

---

## 6. Estratégia de Coexistência

Os três frameworks são mais complementares do que concorrentes quando usados no momento certo do ciclo de desenvolvimento.

### 6.1 Pipeline BMAD → GSD2

**Cenário ideal:** Projeto com fase de produto + implementação

```
Fase 1 (BMAD):    Brief → PRD → Arquitetura → Epics → Stories
                  ↓ Artefatos: {planning_artifacts}/ completo
                  ↓ Sprint-status.yaml com stories aprovadas

Fase 2 (GSD2):    Converte stories BMAD para .gsd/ format
                  gsd auto → executa autonomamente
                  ↓ Resultado: implementação + git history limpo

Vantagem:
- BMAD garante qualidade dos artefatos de planejamento
- GSD2 garante execução autônoma sem HALT gates de implementação
- Handoff claro: stories aprovadas por humano → implementação sem supervisão
```

**Ponto de atenção:** Conversão BMAD → GSD2 format requer trabalho manual ou script de transformação. As estruturas de story são diferentes.

### 6.2 Pipeline BMAD → AIOX

**Cenário ideal:** Equipe com múltiplos papéis trabalhando em paralelo

```
Fase 1 (BMAD):    Brief → PRD → Arquitetura → Epics → Stories
                  ↓ Artefatos bem estruturados para o AIOX consumir

Fase 2 (AIOX):    Ativa agentes especializados por fase:
                  @dev executa stories | @qa revisa | @architect monitora
                  wave-executor: paralelismo real
                  Recovery systems: @dev não fica preso em loops

Vantagem:
- BMAD para product e architecture (onde AIOX é fraco: generatePlan stub)
- AIOX para execução paralela com especialização de papéis
```

### 6.3 Uso Paralelo Independente (sem pipeline)

**Cenário:** Equipe grande com times especializados por domínio

```
Time de Produto:      BMAD — PRD, roadmap, facilitation, Party Mode
Time de Engineering:  GSD2 — implementação autônoma de histórias bem-definidas
Time de Qualidade:    AIOX @qa — review de código, validação de arquitetura
```

### 6.4 Framework Único por Maturidade do Projeto

| Fase do Projeto | Recomendação | Motivo |
|----------------|:------------:|--------|
| Ideação / Discovery | BMAD | CIS, facilitation, PRD — AIOX/GSD2 não cobrem |
| Arquitetura / Design | BMAD | TEA para test architecture; progressive disclosure evita prematuridade |
| Sprint inicial (stories novas) | AIOX | Agentes especializados; contexto persistente útil nas primeiras histórias |
| Sprint avançado (backlog definido) | GSD2 | Autonomia completa; stories já sabem o que precisam |
| Manutenção / Refatoração | BMAD ou AIOX | BMAD para refatoração crítica (controle); AIOX para refatoração paralela |
| CI/CD automation | GSD2 | Git programático; budget control; crash recovery |

---

## 7. Veredito Final

### 7.1 Síntese dos Resultados

**Pontuação geral:** GSD2 (6,75) > BMAD (6,10) > AIOX (5,70)

Mas pontuação agregada é enganosa para frameworks fundamentalmente diferentes em propósito. A interpretação correta é:

---

**BMAD v6.1 — 6,10 pontos**
> **"O melhor framework de prompt engineering estruturado para colaboração humano-LLM em todo o ciclo de software."**

BMAD vence quando: o humano precisa estar no loop, os outputs importam muito (PRD, arquitetura), ou o projeto está no início (discovery, planejamento). É o framework mais simples de instalar (zero dependências), mais resistente a mudanças de API, e com melhor cobertura de SDLC. Sua limitação fundamental — zero autonomia — é também seu diferencial: garante controle humano real em cada decisão.

Nota: BMAD não compete com GSD2 em implementação autônoma e não tenta. É um protocolo de colaboração, não uma máquina de execução.

---

**AIOX V5 — 5,70 pontos**
> **"O framework com a melhor arquitetura de agentes especializados, mas com stubs críticos que limitam o potencial autônomo declarado."**

AIOX vence quando: equipes maiores precisam de agentes com papéis distintos trabalhando em paralelo. A especialização dos 12 agentes (dev, qa, architect, devops, analyst, etc.) com authority rules e recovery systems é genuinamente superior. O wave-executor para paralelismo real é exclusivo no comparativo.

A principal limitação não é de design, é de implementação: `generatePlan()` como stub e `performSelfCritique()` retornando arrays vazios são gaps de implementação (não de arquitetura) que, quando corrigidos, elevariam o AIOX significativamente. O potencial da arquitetura é mais alto do que a implementação atual entrega.

---

**GSD2 v2.10.6 — 6,75 pontos**
> **"A única máquina de execução autônoma real dos três frameworks. Para implementação de software sem supervisão constante, é o mais maduro e confiável."**

GSD2 vence quando: o plano está definido e a execução pode ser delegada por horas. A state machine (`auto.ts`, 2.959 linhas) é o único componente no comparativo que implementa autonomia real, com guardrails programáticos independentes do LLM, git programático, e crash recovery forense. Para equipes que precisam de "commit e durma" — GSD2 é a única opção.

A limitação fundamental — 1 agente genérico — é deliberada por design (simplicidade > especialização). Para equipes que precisam de papéis distintos, GSD2 precisa ser complementado.

---

### 7.2 Matriz de Decisão Final

```
Você precisa de...                                    Use...

Autonomia completa (rodar por horas sem supervisão) → GSD2
Git automático com histórico limpo                  → GSD2
Crash recovery programático                         → GSD2
Controle de budget ($)                              → GSD2

Múltiplos agentes em paralelo                       → AIOX
Agentes especializados com personas ricas           → AIOX
Contexto persistente entre sessões                  → AIOX

Discovery de produto, PRD, arquitetura              → BMAD
Facilitation, brainstorming multi-perspectiva       → BMAD
Controle granular por step com aprovação humana     → BMAD
Setup simples sem dependências externas             → BMAD
Resiliência a mudanças de API                       → BMAD

Tudo ao mesmo tempo →                               → Arquitetura Híbrida
                                                       (COMPARATIVE-04)
```

### 7.3 Observação sobre GSD2 como "Vencedor"

A vitória do GSD2 no scorecard ponderado reflete a **maior autonomia real** e os **guardrails mais fortes** — duas dimensões com pesos totalizando 35%. No entanto:

1. GSD2 pontuou apenas **5/10 em cobertura SDLC** — para projetos que precisam de discovery e planning, GSD2 não substitui BMAD
2. GSD2 pontuou **2/10 em agentes especializados** — para execução que precisa de papéis distintos, AIOX é mais adequado
3. Os pontos fortes do GSD2 (autonomia, guardrails) são **irrelevantes** para o caso de uso do BMAD (colaboração humano-LLM estruturada)

**Conclusão:** Não há vencedor universal. Há o framework certo para cada fase e contexto de projeto.
