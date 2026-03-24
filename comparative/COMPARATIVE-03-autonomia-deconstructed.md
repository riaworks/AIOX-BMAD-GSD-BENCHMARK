# COMPARATIVE-03 — Autonomia Desconstruída

> Fase 4 — Análise Comparativa Técnica
> Data: 2026-03-13
> Base: aiox-02 (ADE), GSD2-02 (auto mode), BMAD-05 + leitura direta de fonte

---

## Premissa

Os três frameworks usam a palavra "autonomia" ou implicam capacidade autônoma em seus materiais. Esta análise desconstrução o conceito em **8 dimensões operacionais**, classifica cada feature como **REAL / PARCIAL / STUB / AUSENTE**, e identifica o que "autônomo" genuinamente significa em cada contexto.

**Definição usada:** Uma feature é REAL quando existe código funcional que executa a ação sem intervenção humana. PARCIAL quando o código existe mas tem limitações significativas. STUB quando o código existe mas retorna valores fixos/vazios. AUSENTE quando a funcionalidade não existe.

---

## 1. Tabela de Classificação: Real / Stub / Ausente

### Dimensão 1: Loop de Execução Autônomo

*Capacidade de executar múltiplas tarefas sequencialmente sem aprovação humana entre elas.*

| Framework | Classificação | Evidência |
|-----------|:------------:|-----------|
| **BMAD v6.1** | AUSENTE | `⏸️ ALWAYS halt at menus and wait for user input` — regra crítica em todos os workflows. Nenhum workflow executa próximo step sem input do usuário. (`BMAD-05-arquitetura-completa.md`) |
| **AIOX V5** | PARCIAL | `autonomous-build-loop.js` é código real que itera histórias. Mas `generatePlan()` é stub — o planejamento das histórias depende de estrutura manual. (`aiox-02-autonomous-engine.md`) |
| **GSD2 v2.10.6** | REAL | `auto.ts` (2.959 linhas): `startAuto()` → `dispatchNextUnit()` em loop. Executa research → plan → execute → summarize → merge → próximo milestone sem intervenção. (`GSD2-02-auto-mode.md`) |

---

### Dimensão 2: Planejamento Autônomo

*Capacidade de decompor um objetivo em tarefas executáveis sem input humano.*

| Framework | Classificação | Evidência |
|-----------|:------------:|-----------|
| **BMAD v6.1** | AUSENTE | Planejamento (PRD, arquitetura, epics) requer colaboração humana em cada seção. `create-prd` tem 12 steps com HALT gates. Não existe mecanismo de planejamento sem humano. |
| **AIOX V5** | STUB | `generatePlan()` em `build-orchestrator.js`: `"// For now, return a basic plan structure"` + regex em acceptance criteria. Não usa AI para planejar. (`aiox-02-autonomous-engine.md`) |
| **GSD2 v2.10.6** | REAL | `research-milestone` (pesquisa autônoma) e `plan-milestone` (decomposição em slices) são unidades funcionais no loop. `buildResearchMilestonePrompt()` instrui LLM com contexto completo do `.gsd/`. (`GSD2-02-auto-mode.md`) |

---

### Dimensão 3: Git Autônomo

*Capacidade de criar branches, fazer commits, merges e gerenciar histórico sem intervenção humana.*

| Framework | Classificação | Evidência |
|-----------|:------------:|-----------|
| **BMAD v6.1** | AUSENTE | Git não é gerenciado pelo BMAD. `code-review` lê git diff para análise, mas não faz commit. Operações git são responsabilidade do usuário. (`BMAD-05-arquitetura-completa.md`) |
| **AIOX V5** | AUSENTE | Authority rules: `@devops` é o único agente autorizado para `git push` / criar PRs — mas isso é texto de instrução, não código. `build-orchestrator.js` fase WORKTREE usa `execSync` para criar worktree, mas commits são via prompt ao LLM. (`aiox-02-autonomous-engine.md`) |
| **GSD2 v2.10.6** | REAL | `git-service.ts` (770 linhas): `autoCommit()` chamado em 4 contextos via `execSync`. `mergeSliceToMain()` faz squash-merge + delete de branch + mensagem enriquecida. Branch naming: `gsd/M001/S01`. `smartStage()` exclui runtime paths automaticamente. (`GSD2-03-git-automation.md`) |

---

### Dimensão 4: Recuperação Autônoma de Falhas

*Capacidade de detectar, diagnosticar e recuperar de falhas sem intervenção humana.*

| Framework | Classificação | Evidência |
|-----------|:------------:|-----------|
| **BMAD v6.1** | AUSENTE | Em qualquer erro: `HALT and request guidance from the user`. Recovery é manual e depende do usuário. (`BMAD-05-arquitetura-completa.md`) |
| **AIOX V5** | PARCIAL | `recovery-handler.js` + `stuck-detector.js` + `approach-manager.js` + `rollback-manager.js` existem e são funcionais. `build-state.json` persiste estado do ADE. Mas `performSelfCritique()` retorna 4 arrays vazios (stub) — o self-assessment que alimenta recovery não funciona. (`aiox-02-autonomous-engine.md`) |
| **GSD2 v2.10.6** | REAL | `session-forensics.ts` (500 linhas): analisa JSONL de sessões para reconstruir estado pós-crash. `synthesizeCrashRecovery()` determina próxima ação após falha. `auto.lock` previne execuções concorrentes. `runGSDDoctor(fix: true)` valida e corrige artefatos após cada unidade. (`GSD2-02-auto-mode.md`) |

---

### Dimensão 5: Paralelismo Real

*Capacidade de executar múltiplas tarefas simultaneamente em contextos independentes.*

| Framework | Classificação | Evidência |
|-----------|:------------:|-----------|
| **BMAD v6.1** | AUSENTE (simulado) | Party Mode simula múltiplos agentes em roleplay, mas é 1 único LLM num único contexto. "Não são threads/sessões paralelas." Não há execução paralela real. (`BMAD-05-arquitetura-completa.md`) |
| **AIOX V5** | REAL | `parallel-executor.js` + `wave-executor.js` existem e orquestram múltiplos subagentes reais. Cada agente tem contexto independente. `echo '...' \| claude --print` spawna processos separados. (`aiox-02-autonomous-engine.md`) |
| **GSD2 v2.10.6** | AUSENTE | Execução sequencial por design. 1 unidade de cada vez. Não há paralelismo no GSD2. (`GSD2-02-auto-mode.md`) |

---

### Dimensão 6: Gerenciamento de Budget ($) Autônomo

*Capacidade de monitorar gastos e pausar execução ao atingir limites sem intervenção humana.*

| Framework | Classificação | Evidência |
|-----------|:------------:|-----------|
| **BMAD v6.1** | AUSENTE | Nenhum mecanismo de tracking de custo. Sem budget ceiling. |
| **AIOX V5** | AUSENTE | Nenhum mecanismo de budget ceiling encontrado no ADE ou no Synapse Engine. |
| **GSD2 v2.10.6** | REAL | `budget_ceiling` em `preferences.md` + verificação em `auto.ts`. Loop pausa automaticamente ao atingir o limite configurado. (`GSD2-02-auto-mode.md` — "Budget ceiling: pausa automática ao atingir limite $") |

---

### Dimensão 7: Auto-Avaliação / Self-Critique

*Capacidade de avaliar a qualidade do próprio output e iterar sem input humano.*

| Framework | Classificação | Evidência |
|-----------|:------------:|-----------|
| **BMAD v6.1** | AUSENTE | Nenhum mecanismo de self-critique automático. `code-review` workflow requer invocação manual. |
| **AIOX V5** | STUB | `performSelfCritique()` em `build-orchestrator.js`: retorna `{ issues: [], suggestions: [], riskLevel: 'LOW', approved: true }` — 4 arrays vazios hardcoded. QA Loop com CodeRabbit é real, mas o self-critique que deveria alimentá-lo não funciona. (`aiox-02-autonomous-engine.md`) |
| **GSD2 v2.10.6** | AUSENTE | Não existe mecanismo de self-critique. `runGSDDoctor()` valida artefatos (estrutura), não qualidade semântica do código gerado. |

---

### Dimensão 8: Sessão Fresca por Tarefa

*Capacidade de iniciar cada tarefa sem contaminação de contexto de tarefas anteriores.*

| Framework | Classificação | Evidência |
|-----------|:------------:|-----------|
| **BMAD v6.1** | AUSENTE | Sessão única no Claude Code. Step files descartados (just-in-time), mas histórico de conversa acumula na sessão IDE. |
| **AIOX V5** | AUSENTE | Sessão acumulativa. Synapse Engine rastreia `prompt_count` — contexto cresce ao longo do tempo (FRESH → MODERATE → DEPLETED → CRITICAL). Não há mecanismo de reset programático por tarefa. |
| **GSD2 v2.10.6** | REAL | `cmdCtx.newSession()` antes de cada unidade de trabalho. Context window zerado entre tasks. Carry-forward summaries permitem continuidade sem context bloat. (`GSD2-02-auto-mode.md` — "Fresh session por unidade") |

---

## 2. Tabela Consolidada Real/Stub/Ausente

| Dimensão de Autonomia | BMAD v6.1 | AIOX V5 | GSD2 v2.10.6 |
|-----------------------|:---------:|:-------:|:------------:|
| Loop de execução autônomo | ❌ AUSENTE | ⚠️ PARCIAL | ✅ REAL |
| Planejamento autônomo | ❌ AUSENTE | 🔴 STUB | ✅ REAL |
| Git autônomo | ❌ AUSENTE | ❌ AUSENTE | ✅ REAL |
| Recovery autônoma de falhas | ❌ AUSENTE | ⚠️ PARCIAL | ✅ REAL |
| Paralelismo real | ❌ AUSENTE (roleplay) | ✅ REAL | ❌ AUSENTE |
| Budget management autônomo | ❌ AUSENTE | ❌ AUSENTE | ✅ REAL |
| Self-critique / auto-avaliação | ❌ AUSENTE | 🔴 STUB | ❌ AUSENTE |
| Sessão fresca por tarefa | ❌ AUSENTE | ❌ AUSENTE | ✅ REAL |
| **Total features REAL** | **0/8** | **1/8** | **5/8** |
| **Total features PARCIAL** | **0/8** | **2/8** | **0/8** |
| **Total features STUB** | **0/8** | **2/8** | **0/8** |
| **Total features AUSENTE** | **8/8** | **3/8** | **3/8** |

---

## 3. Análise por Framework: O Que "Autônomo" Realmente Significa

### 3.1 BMAD v6.1 — "Autonomia" = Semi-automação do LLM

O BMAD não é autônomo em nenhuma das 8 dimensões. O que ele oferece é **semi-automação**: o LLM executa tarefas complexas de forma contínua dentro de um step, mas o humano sempre aprova a transição para o próximo step.

```
BMAD: Humano → [aprova] → LLM executa step N → HALT → Humano → [aprova] → LLM executa step N+1
```

A "autonomia" do BMAD é a capacidade do LLM de fazer trabalho intelectual complexo sem microgerenciamento — não autonomia de processo. O humano ainda controla o fluxo.

**Caso único de semi-autonomia:** `dev-story` (10 steps) instrui o LLM a "execute continuously without pausing" durante a implementação. Mas isso ainda requer aprovação no início (escolher a story) e no fim (aprovar o output). Entre esses dois pontos, é o workflow mais próximo de autonomia no BMAD.

---

### 3.2 AIOX V5 — "Autonomia" = ADE com Stubs Críticos

O AIOX tem **infraestrutura de autonomia real** mas com **stubs nos pontos mais críticos**. O código de orquestração é sofisticado — mas os dois pontos que tornam a autonomia significativa (planejamento e self-critique) não funcionam.

```
AIOX ADE:
  INIT          ← REAL (cria worktree, inicializa estado)
  WORKTREE      ← REAL (git worktree funcional)
  PLAN          ← STUB (regex em ACs, sem AI)
  EXECUTE       ← REAL (55% funcional por estimativa)
  QA            ← REAL mas com buracos (self-critique = arrays vazios)
  MERGE         ← PARCIAL (worktree merge funcional)
  CLEANUP       ← REAL
  REPORT        ← REAL
```

A consequência prática: o ADE pode executar código (EXECUTE phase é real), mas não pode gerar um plano adequado (PLAN é stub) nem avaliar se o que executou está correto (QA self-critique é stub). Isso limita severamente o valor prático da autonomia.

O paralelismo real (wave-executor, parallel-executor) é a única dimensão onde o AIOX supera o GSD2 — múltiplos agentes em paralelo é exclusivo do AIOX.

---

### 3.3 GSD2 v2.10.6 — "Autonomia" = State Machine Programática Real

O GSD2 implementa **5 de 8 dimensões de autonomia** com código real e funcional. O loop completo `gsd auto` é genuinamente autônomo:

```
GSD2 auto loop:
  deriveState()           ← lê disco, não depende de memória de processo
  dispatchNextUnit()      ← state machine determinística
  buildXxxPrompt()        ← contexto inline, fresh session
  pi.sendMessage()        ← LLM executa 1 unidade
  autoCommit()            ← git programático
  runGSDDoctor()          ← validação e correção automática
  rebuildState()          ← atualiza estado
  loop → dispatchNextUnit()
```

O que está ausente no GSD2 é intencional por design:
- **Sem paralelismo**: design sequencial deliberado (1 unidade por vez para controle preciso)
- **Sem self-critique semântico**: validação de artefatos (estrutura), não qualidade do código
- **Sem agentes especializados**: 1 agente genérico que sabe tudo (trade-off de simplicidade)

---

## 4. Trade-offs de Cada Modelo de Autonomia

### 4.1 Trade-offs do BMAD (Controle Humano Total)

| Benefício | Custo |
|-----------|-------|
| Humano aprova cada decisão importante | Não pode rodar sem humano monitorando |
| Qualidade controlada por gates humanos | Progresso limitado pela disponibilidade humana |
| Fácil de detectar e corrigir desvios | Horas gastas em aprovações repetitivas |
| Sem risco de loop autônomo descontrolado | Impossível usar para tarefas longas não assistidas |
| Context window pequena por step = LLM focado | Total de chamadas API maior (N steps × N usuários) |

**Quando o BMAD paga dividendos:** Tarefas de alta stakes onde cada output importa (PRD, arquitetura, story com impacto crítico). O custo de uma decisão errada supera o custo de aprovação manual.

### 4.2 Trade-offs do AIOX (Autonomia Parcial com Infraestrutura)

| Benefício | Custo |
|-----------|-------|
| Infraestrutura de autonomia presente (pode ser completada) | Stubs críticos: PLAN e self-critique não funcionam |
| Paralelismo real (único no comparativo) | 800–2.500 tokens overhead por prompt |
| Agentes especializados com recovery systems | ADE dependency: `--print --dangerously-skip-permissions` |
| Session JSON persiste estado entre prompts | Context window degrada com uso (CRITICAL bracket) |
| Squad system permite extensão sem código | Complexidade: 191K linhas JS com stubs |

**Quando o AIOX paga dividendos:** Projetos que precisam de múltiplos agentes especializados trabalhando em paralelo (wave execution), onde o humano está disponível para supervisionar e a infraestrutura parcial é suficiente.

### 4.3 Trade-offs do GSD2 (Autonomia Programática Total)

| Benefício | Custo |
|-----------|-------|
| Loop autônomo real — pode rodar por horas sem intervenção | Sem agentes especializados: 1 agente genérico para tudo |
| State machine determinística — comportamento previsível | Sem facilitation workflows, brainstorming, product planning |
| Crash recovery forense — sobrevive a falhas | Curva de aprendizado TypeScript para extensão |
| Fresh sessions — zero context bloat | Sequencial — sem paralelismo |
| Git programático — histórico limpo e automático | Requer setup: npm global, Rust bindings, configuração |
| Budget ceiling — sem surpresas de custo | Sem self-critique semântico — qualidade do output não verificada |

**Quando o GSD2 paga dividendos:** Projetos com stories bem definidas que precisam de implementação autônoma por horas, com controle preciso de custo e histórico git limpo.

---

## 5. Cenários: Quando Cada Framework É o Certo

### Cenário A: Greenfield — Novo Produto do Zero

**Tarefa:** Ir do conceito ao backlog (brief → PRD → arquitetura → epics/stories)

| Framework | Adequação | Motivo |
|-----------|:---------:|--------|
| **BMAD** | ★★★★★ | Progressive disclosure, elicitation socrática, Party Mode para validação, TEA para arquitetura de testes, CIS para brainstorming. Cada fase gera documento rico aprovado pelo humano. |
| **AIOX** | ★★★ | Agentes especializados cobrem as fases, mas sem progressive disclosure nem facilitation workflows equivalentes. `generatePlan()` stub limita quality no planejamento automático. |
| **GSD2** | ★ | Não cobre discovery/product planning. Começa assumindo que o plano já existe. |

**Vencedor: BMAD**

---

### Cenário B: Implementação Autônoma de Backlog Definido

**Tarefa:** 20 stories técnicas bem definidas, executadas sem supervisão humana constante

| Framework | Adequação | Motivo |
|-----------|:---------:|--------|
| **BMAD** | ★★ | `dev-story` funciona mas requer aprovação no início/fim de cada story. 20 stories = 40+ pontos de interação humana. |
| **AIOX** | ★★★ | ADE execute phase é real, wave executor pode paralelizar. Mas PLAN stub e self-critique vazio reduzem confiabilidade. |
| **GSD2** | ★★★★★ | `execute-task` em loop autônomo. Budget ceiling controla custo. Crash recovery garante continuidade. Git automático mantém histórico. Pode rodar por horas sem intervenção. |

**Vencedor: GSD2**

---

### Cenário C: Sprint Ativo com Equipe de Agentes Paralelos

**Tarefa:** 8 stories em paralelo, agentes especializados (dev, QA, arch review) trabalhando simultaneamente

| Framework | Adequação | Motivo |
|-----------|:---------:|--------|
| **BMAD** | ★ | Sem paralelismo real. Party Mode é simulação. Agentes são sequenciais. |
| **AIOX** | ★★★★★ | `wave-executor.js` + `parallel-executor.js` orquestram múltiplos agentes reais. @dev, @qa, @architect em contextos independentes. Authority rules garantem separação de responsabilidade. |
| **GSD2** | ★★ | Sequencial por design. Não há como rodar em paralelo. |

**Vencedor: AIOX**

---

### Cenário D: Refatoração de Codebase Legado com Risco Alto

**Tarefa:** Refatorar módulo crítico com testes e documentação, com checkpoint humano em cada etapa

| Framework | Adequação | Motivo |
|-----------|:---------:|--------|
| **BMAD** | ★★★★ | HALT gates garantem aprovação humana em cada step. Progressive disclosure previne geração prematura. `code-review` workflow para análise. TEA para strategy de testes. |
| **AIOX** | ★★★ | @architect + @dev + @qa cobrem as fases. Recovery systems ajudam. Mas sem HALT gates estruturados — menos controle do humano sobre o fluxo. |
| **GSD2** | ★★★ | Crash recovery e doctor check garantem integridade. Mas sem facilitation do humano no processo — é autônomo ou manual, sem meio-termo estruturado. |

**Vencedor: BMAD** (por controle humano granular)

---

### Cenário E: Projeto Solo, Developer Individual, Produtividade Máxima

**Tarefa:** Dev solo que quer maximizar velocidade com supervisão mínima

| Framework | Adequação | Motivo |
|-----------|:---------:|--------|
| **BMAD** | ★★★ | Bom para estrutura e qualidade. Mas HALT gates constantes interrompem o flow. Melhor quando o dev quer estar no loop. |
| **AIOX** | ★★★★ | Agentes especializados, contexto persistente entre sessões, 35 comandos no @dev. Boa produtividade com supervisão leve. |
| **GSD2** | ★★★★ | `gsd auto` roda sem interrupções. Excelente para tarefas de implementação pura. Mas sem facilitation para planning. |

**Vencedor: empate AIOX/GSD2** (depende se a tarefa é planning ou implementation)

---

### Cenário F: Repositório com Pipeline CI/CD Rígido

**Tarefa:** Cada commit deve passar em lint, testes, e seguir convenções; git history limpo

| Framework | Adequação | Motivo |
|-----------|:---------:|--------|
| **BMAD** | ★★ | Sem automação de git. Sem verificação de CI. Lint/testes são responsabilidade do usuário. |
| **AIOX** | ★★★ | Art.VI (ESLint) é enforçado. @devops controla git push. Mas commits ainda dependem de instrução ao LLM. |
| **GSD2** | ★★★★★ | `smartStage()` garante staging correto. Branch naming `gsd/M001/S01` segue convenção. `squash-merge` produz histórico limpo. `autoCommit()` com mensagem estruturada em cada unidade. |

**Vencedor: GSD2**

---

## 6. Síntese: Autonomia Como Espectro de Dimensões

```
                    BMAD        AIOX        GSD2
                      │           │           │
Loop autônomo         ●           ◑           ●●●
                      │           │           │
Planejamento          ●           ◐           ●●●
                      │           │           │
Git autônomo          ●           ●           ●●●
                      │           │           │
Recovery              ●           ◑           ●●●
                      │           │           │
Paralelismo           ●           ●●●         ●
                      │           │           │
Budget mgmt           ●           ●           ●●●
                      │           │           │
Self-critique         ●           ◐           ●
                      │           │           │
Sessão fresca         ●           ●           ●●●

● = AUSENTE/STUB    ◑ = PARCIAL    ●●● = REAL
```

**Conclusão:** "Autonomia" em cada framework significa coisas fundamentalmente diferentes:
- **BMAD**: Semi-automação do trabalho intelectual do LLM, com controle humano total do fluxo
- **AIOX**: Infraestrutura de autonomia com stubs críticos — potencial não realizado; único com paralelismo real
- **GSD2**: Autonomia programática real em 5/8 dimensões — o único framework genuinamente autônomo para implementação de software
