# GSD2-05 — Observabilidade: Métricas, Dashboard e Activity Log

**Versão analisada:** gsd-pi v2.10.6
**Arquivos fonte:** `src/resources/extensions/gsd/metrics.ts`, `activity-log.ts`, `dashboard-overlay.ts`, `doctor.ts`, `exit-command.ts`
**Data da análise:** 2026-03-13
**Classificação geral:** REAL (implementação funcional e completa)

---

## 1. Sistema de Métricas (`metrics.ts`)

### 1.1 Classificação: REAL

O sistema de métricas é completamente funcional. Não há stubs, mocks ou TODOs. A coleta ocorre via scanning de sessão antes do wipe de contexto, persistência em disco é síncrona (via `writeFileSync`), e os dados alimentam o dashboard em tempo real.

---

### 1.2 Schema Exato — `TokenCounts`

```typescript
interface TokenCounts {
  input: number;       // tokens de entrada enviados ao modelo
  output: number;      // tokens gerados pelo modelo
  cacheRead: number;   // tokens lidos do cache de prompt
  cacheWrite: number;  // tokens escritos no cache de prompt
  total: number;       // soma de todos os tipos
}
```

### 1.3 Schema Exato — `UnitMetrics` (registro por unidade de trabalho)

```typescript
interface UnitMetrics {
  type: string;              // tipo da unidade (ver seção 1.5)
  id: string;                // identificador hierárquico, ex: "M001/S01/T01"
  model: string;             // ID do modelo LLM usado (ex: "claude-sonnet-4-20250514")
  startedAt: number;         // timestamp Unix em milissegundos
  finishedAt: number;        // timestamp Unix em milissegundos
  tokens: TokenCounts;       // contagens detalhadas de tokens
  cost: number;              // custo total em USD (número de ponto flutuante)
  toolCalls: number;         // número de chamadas de ferramentas
  assistantMessages: number; // número de mensagens do assistente
  userMessages: number;      // número de mensagens do usuário
}
```

### 1.4 Schema Exato — `MetricsLedger` (persistido em `.gsd/metrics.json`)

```typescript
interface MetricsLedger {
  version: 1;              // versão do schema (sempre 1)
  projectStartedAt: number; // timestamp Unix em ms do início do projeto
  units: UnitMetrics[];    // array de todas as unidades processadas
}
```

**Localização do arquivo:** `.gsd/metrics.json` (no diretório raiz do projeto GSD)

---

### 1.5 Tipos de Unidade e Classificação por Fase

Cada `UnitMetrics` tem um campo `type` que mapeia para uma fase via `classifyUnitPhase()`:

| type | fase | descrição |
|------|------|-----------|
| `research-milestone` | `research` | Pesquisa no nível de milestone |
| `research-slice` | `research` | Pesquisa no nível de slice |
| `plan-milestone` | `planning` | Planejamento do milestone |
| `plan-slice` | `planning` | Planejamento do slice |
| `execute-task` | `execution` | Execução de uma tarefa |
| `complete-slice` | `completion` | Completar (summarize + merge) um slice |
| `reassess-roadmap` | `reassessment` | Reavaliação do roadmap após bloqueio |
| `(qualquer outro)` | `execution` | Default para tipos desconhecidos |

---

### 1.6 Como as Métricas são Coletadas

A função `snapshotUnitMetrics()` é chamada **antes** de cada `newSession()` (wipe de contexto no auto-mode). O fluxo:

1. Obtém todas as entradas da sessão via `ctx.sessionManager.getEntries()`
2. Filtra entradas do tipo `"message"`
3. Para cada mensagem do assistente:
   - Acumula `usage.input`, `usage.output`, `usage.cacheRead`, `usage.cacheWrite`, `usage.totalTokens`
   - Acumula `usage.cost` (suporta tanto `number` quanto `{ total: number }`)
   - Conta blocos `type === "tool_call"` no array de conteúdo
4. Conta mensagens do usuário separadamente
5. Constrói o `UnitMetrics` com `finishedAt: Date.now()`
6. Faz push no ledger em memória e persiste em disco via `saveLedger()`

**Tratamento de falhas:** Todo erro em `saveLedger()` é silenciado com `try/catch` vazio para não quebrar o auto-mode.

---

### 1.7 Fórmulas de Cálculo

#### Projeção de Custo Restante (`formatCostProjection`)

```
sliceLevel = completedSlices.filter(s => s.sliceId.includes("/"))
// Exige pelo menos 2 slices de nível slice para projetar

totalCost = soma(sliceLevel[i].cost)
avgCost   = totalCost / sliceLevel.length
projected = avgCost * remainingCount
```

- O `remainingCount` é `totalSlices - doneSlices` do milestone ativo
- A projeção só é exibida quando `sliceLevel.length >= 2` (sem dados suficientes = sem linha)
- Se `budgetCeiling` está configurado e `totalCost >= budgetCeiling`: adiciona linha de aviso

#### Custo por Fase (percentual)

```
pct = round((phase.cost / totals.cost) * 100)
```

#### Custo por Slice (percentual)

```
pct = round((slice.cost / totals.cost) * 100)
```

#### Média por Unidade

```
avg/unit (custo)  = totals.cost / totals.units
avg/unit (tokens) = round(totals.tokens.total / totals.units)
```

---

### 1.8 Helpers de Agregação

| Função | Agrupa por | Output |
|--------|------------|--------|
| `aggregateByPhase()` | `classifyUnitPhase(u.type)` | `PhaseAggregate[]` — ordena: research, planning, execution, completion, reassessment |
| `aggregateBySlice()` | `u.id.split("/")[0..1]` | `SliceAggregate[]` — ordena por sliceId lexicográfico |
| `aggregateByModel()` | `u.model` | `ModelAggregate[]` — ordena por custo decrescente |
| `getProjectTotals()` | todos os units | `ProjectTotals` — único registro acumulado |

---

### 1.9 Formatação de Valores

```typescript
formatCost(n):
  n < 0.01 => "$0.0000" (4 casas)
  n < 1    => "$0.000"  (3 casas)
  n >= 1   => "$0.00"   (2 casas)

formatTokenCount(n):
  n < 1000     => "N"       (ex: "500")
  n < 1_000_000 => "N.Nk"   (ex: "12.5k")
  n >= 1_000_000 => "N.NNM" (ex: "1.25M")
```

---

## 2. Activity Log (`activity-log.ts`)

### 2.1 Classificação: REAL (mas mínimo — dados brutos sem schema estruturado)

O activity log é um arquivo de depuração que despeja sessões completas como JSONL. Não há schema estruturado definido para os eventos individuais — o conteúdo é o que `ctx.sessionManager.getEntries()` retorna (entries do runtime do Pi).

---

### 2.2 Schema do Log

**Localização:** `.gsd/activity/NNN-{unitType}-{unitId}.jsonl`

**Convenção de nomenclatura:**
- `NNN` = número sequencial com zero-pad de 3 dígitos (001, 002, ...)
- `{unitType}` = tipo da unidade (ex: `execute-task`, `plan-slice`)
- `{unitId}` = ID da unidade com `/` substituído por `-` (ex: `M001-S01-T01`)

**Exemplo de nome:** `003-execute-task-M001-S01-T03.jsonl`

**Conteúdo:** Uma linha JSON por entry de sessão. Cada linha é `JSON.stringify(entry)` de um objeto de entry do `sessionManager` do Pi. O schema exato das entries depende do runtime do Pi e não é definido em `activity-log.ts`.

---

### 2.3 Quando é Salvo

- `saveActivityLog()` é chamada em `session_shutdown` (Ctrl+C / SIGTERM durante auto-mode ou estado pausado)
- **Não** é chamada no fluxo normal de conclusão de unidade — isso é intencional (é um arquivo de recuperação de crash/debug, não log de progresso)

---

### 2.4 Prune Strategy (Política de Retenção)

```typescript
pruneActivityLogs(activityDir, retentionDays):
  1. Lista todos os arquivos com padrão NNN-*.jsonl
  2. Extrai o número sequencial de cada arquivo
  3. Determina o maxSeq (maior número)
  4. Para cada arquivo com seq < maxSeq:
     - Verifica mtime (data de modificação)
     - Se mtime <= (Date.now() - retentionDays * 86_400_000): deleta
  5. O arquivo com maxSeq é SEMPRE preservado (independente da idade)
```

- O arquivo mais recente nunca é deletado
- Arquivos mais antigos que `retentionDays` são removidos
- Erros de `stat` ou `unlink` são silenciados

---

## 3. Dashboard Overlay (`dashboard-overlay.ts`)

### 3.1 Classificação: REAL (TUI interativa com atualização em tempo real)

O dashboard é uma overlay TUI completa usando `@gsd/pi-tui`. Renderiza em tempo real com polling de 2 segundos e suporta scroll, atalhos de teclado e layout responsivo.

---

### 3.2 Como Abrir o Dashboard

- **Atalho de teclado:** `Ctrl+Alt+G` (toggle)
- **Comando:** `/gsd status`
- **Tamanho:** 70% da largura do terminal, mínimo 60 colunas, máximo 90% da altura

---

### 3.3 Estrutura Visual do Dashboard

```
╭──────────────────────────────────────────────────────╮
│  GSD Dashboard   ● AUTO  ⎇ worktree-name      42m 5s │
│                                                       │
│  Now: Execute M001/S01/T03                   1m 22s  │
│                                                       │
│  M001: Feature X                                      │
│                                                       │
│  Tasks     ████████████░░░░░░░  75%    3/4            │
│  Slices    ████████████████░░░░  66%    2/3            │
│  Milestones ██░░░░░░░░░░░░░░░░░  33%    1/3            │
│                                                       │
│  ▸ S01: Auth System                        medium    │
│      ✓ T01: Setup DB                                 │
│      ✓ T02: Auth Routes                              │
│      ▸ T03: JWT middleware                           │
│    ○ S02: API Layer                                   │
│    ○ S03: Frontend                                    │
│                                                       │
│  ─────────────────────────────────────────────────── │
│  Completed                                            │
│  ✓ Research M001                              5m 12s  │
│  ✓ Plan M001                                  8m 40s  │
│  ✓ Execute M001/S01/T01                       3m 20s  │
│                                                       │
│  ─────────────────────────────────────────────────── │
│  Cost & Usage                                         │
│  $0.142 total · 245.6k tokens · 38 tools · 5 units   │
│  in: 180.2k  out: 65.4k  cache-r: 0  cache-w: 0     │
│                                                       │
│  By Phase                                             │
│    research       $0.028    20%  85.4k tok  2 units  │
│    planning       $0.045    32%  120.1k tok 1 units  │
│    execution      $0.069    49%  140.1k tok 2 units  │
│                                                       │
│  By Slice                                             │
│    M001/S01       $0.069    49%  140.1k tok  12m 0s  │
│                                                       │
│  Projected remaining: $0.138 ($0.069/slice avg × 2)  │
│                                                       │
│  avg/unit: $0.028  ·  49.1k tokens                   │
│                                                       │
│  ─────────────────────────────────────────────────── │
│           ↑↓ scroll · g/G top/end · esc close        │
╰──────────────────────────────────────────────────────╯
```

---

### 3.4 Informações em Tempo Real

| Seção | Dados exibidos | Atualização |
|-------|---------------|-------------|
| **Header** | Título "GSD Dashboard", status (AUTO/PAUSED/idle), nome do worktree, tempo total elapsed | A cada 2 segundos + blink do indicador `●/○` |
| **Now** | Tipo + ID da unidade atual, tempo elapsed da unidade | A cada 2 segundos |
| **Milestone** | ID + título, barras de progresso (Tasks/Slices/Milestones) com percentuais e contagens | A cada 2 segundos |
| **Slice list** | Lista de slices com ícones (`✓`/`▸`/`○`), título, nível de risco | A cada 2 segundos |
| **Task list** | Lista de tasks do slice ativo com ícones (`✓`/`▸`/`·`) | A cada 2 segundos |
| **Completed** | Últimas 10 unidades concluídas (tipo, ID, duração) | A cada 2 segundos |
| **Cost & Usage** | Total USD, total tokens, tool calls, unidades | A cada 2 segundos |
| **By Phase** | Custo por fase com percentual, tokens e contagem de unidades | A cada 2 segundos |
| **By Slice** | Custo por slice com percentual, tokens e duração | A cada 2 segundos |
| **Projection** | Custo projetado restante (avg/slice × restantes) | A cada 2 segundos |
| **By Model** | Só exibido quando >1 modelo usado: custo por modelo com percentual | A cada 2 segundos |
| **avg/unit** | Custo médio por unidade e tokens médios | A cada 2 segundos |

---

### 3.5 Indicadores de Estado

| Estado | Indicador visual |
|--------|-----------------|
| Auto ativo | `● AUTO` (verde, blink a cada 1s) |
| Pausado | `⏸ PAUSED` (amarelo) |
| Idle | `idle` (dim) |
| Slice ativo | `▸` (azul/accent) |
| Slice concluído | `✓` (verde) |
| Slice pendente | `○` (dim) |
| Task ativa | `▸` (amarelo/warning) |
| Task concluída | `✓` (verde) |
| Task pendente | `·` (dim) |
| Worktree ativo | `⎇ nome-worktree` (amarelo) |

---

### 3.6 Barra de Progresso

```
Tasks       ████████████░░░░░░  75%    3/4
Label       [█...filled...░...empty...]  PCT%  N/TOTAL
```

- `filled = round((done/total) * barWidth)`
- `barWidth = max(12, contentWidth - 12 - 14 - 4)`
- Cores: Tasks=accent(azul), Slices=success(verde), Milestones=warning(amarelo)

---

### 3.7 Atalhos de Teclado no Dashboard

| Tecla | Ação |
|-------|------|
| `Esc` | Fechar dashboard |
| `Ctrl+C` | Fechar dashboard |
| `Ctrl+Alt+G` | Fechar dashboard (toggle) |
| `↓` ou `j` | Scroll para baixo |
| `↑` ou `k` | Scroll para cima |
| `g` | Ir para o topo |
| `G` | Ir para o final |

---

## 4. Doctor (`doctor.ts`)

### 4.1 Classificação: REAL (verificação estrutural completa)

O doctor é um sistema de auditoria de integridade do projeto GSD. Não é observabilidade de performance — é validação estrutural de invariantes.

---

### 4.2 Códigos de Issue e Severidades

| Código | Severidade | Escopo | Fixável | Descrição |
|--------|-----------|--------|---------|-----------|
| `invalid_preferences` | warning | project | não | Preferências GSD com formato inválido |
| `missing_tasks_dir` | error | slice | sim | Diretório `tasks/` ausente no slice |
| `missing_slice_plan` | warning | slice | não | Slice sem arquivo PLAN.md |
| `task_done_missing_summary` | error | task | não | Task marcada como done mas sem SUMMARY.md |
| `task_summary_without_done_checkbox` | warning | task | sim | Task tem SUMMARY mas não está marcada done no PLAN |
| `all_tasks_done_missing_slice_summary` | error | slice | sim* | Todas tasks done, SUMMARY do slice ausente |
| `all_tasks_done_missing_slice_uat` | warning | slice | sim* | Todas tasks done, UAT do slice ausente |
| `all_tasks_done_roadmap_not_checked` | error | slice | sim* | Todas tasks done, slice não marcado no ROADMAP |
| `slice_checked_missing_summary` | error | slice | sim | Slice marcado no roadmap mas sem SUMMARY.md |
| `slice_checked_missing_uat` | warning | slice | sim | Slice marcado no roadmap mas sem UAT.md |
| `all_slices_done_missing_milestone_summary` | warning | milestone | não | Todos slices done, milestone sem SUMMARY.md |
| `task_done_must_haves_not_verified` | warning | task | não | Task done mas must-haves do plano não foram mencionados no SUMMARY |
| `active_requirement_missing_owner` | error | project | não | Requisito Active sem slice owner em REQUIREMENTS.md |
| `blocked_requirement_missing_reason` | warning | project | não | Requisito Blocked sem razão em Notes |
| `blocker_discovered_no_replan` | warning | slice | não | Task reportou blocker_discovered mas REPLAN.md ausente |

*Issues de transição de completion (summary, UAT, roadmap check) não são auto-corrigidos em `fixLevel: "task"` — somente em `fixLevel: "all"`.

---

### 4.3 Auto-Fixes Disponíveis

| Fix | O que faz |
|-----|-----------|
| Cria `tasks/` | `mkdirSync(join(slicePath, "tasks"), { recursive: true })` |
| Marca task done | Substitui `- [ ] **TXX:` por `- [x] **TXX:` no PLAN.md |
| Cria SUMMARY stub | Gera placeholder YAML + markdown com frontmatter válido |
| Cria UAT stub | Gera placeholder de UAT com seções Smoke Test e Test Cases |
| Marca slice done | Substitui `- [ ] **SXX:` por `- [x] **SXX:` no ROADMAP.md |
| Atualiza STATE.md | Recalcula e reescreve STATE.md via `deriveState()` |

---

## 5. Exit Command (`exit-command.ts`)

### 5.1 Classificação: REAL (simples e funcional)

Registra o comando `/exit` que:
1. Chama `stopAuto()` para limpar locks e estado do activity log
2. Chama `ctx.shutdown()` para encerrar o Pi graciosamente

Não tem observabilidade própria — apenas garante que o estado é limpo antes do shutdown.

---

## 6. Comparação: GSD2 vs AIOX vs BMAD

### 6.1 Tabela Comparativa de Métricas

| Dimensão | GSD2 (TypeScript) | AIOX (JavaScript/Hooks) | BMAD (sem métricas) |
|----------|-------------------|------------------------|---------------------|
| **Rastreamento de tokens** | REAL — input, output, cache_read, cache_write, total por unidade | Parcial — via hooks JS que podem capturar eventos do Claude Code | Ausente |
| **Rastreamento de custo** | REAL — USD por unidade, projetado por slice | Parcial — dependeria de parsing de output do Claude Code | Ausente |
| **Granularidade** | Por unidade de trabalho (tipo + ID hierárquico) | Por sessão/hook event | N/A |
| **Persistência** | `.gsd/metrics.json` (JSON estruturado com schema versionado) | `.aiox/` via hooks JS (quando configurado) | Nenhuma |
| **Projeção de custo** | REAL — fórmula documentada: `avg/slice × restantes` | Ausente | Ausente |
| **Dashboard visual** | REAL — TUI overlay interativa com barras de progresso | Dashboard via hooks (observabilidade via eventos) | Ausente |
| **Activity log** | REAL — JSONL por unidade em `.gsd/activity/` | Via `registry-update-log.jsonl` e hooks | Ausente |
| **Aggregação por modelo** | REAL — agrega quando múltiplos modelos são usados | Ausente | Ausente |
| **Orçamento/ceiling** | REAL — alerta quando custo >= budget_ceiling | Via `metrics/cleanup.js` e relacionados (configurável) | Ausente |
| **Auditoria estrutural** | REAL — doctor.ts com 15 códigos de issue e auto-fix | Ausente | Ausente |

### 6.2 Análise Qualitativa

**GSD2:** As métricas são implementadas diretamente no runtime TypeScript do próprio CLI. A extração ocorre do `sessionManager` (API interna do Pi) antes de cada wipe de contexto, garantindo captura de 100% das interações. O schema é versionado (`version: 1`) e tem fórmulas de projeção documentadas no código. A qualidade é de produção.

**AIOX:** Abordagem baseada em hooks JavaScript externos. Os hooks dependem do Claude Code expor eventos suficientes para captura. A cobertura é indeterminada sem analisar os hooks específicos — pode ser completa ou parcial dependendo do que o Claude Code expõe. A arquitetura é mais frágil (externa vs integrada).

**BMAD:** Sem sistema de métricas. O BMAD é puramente baseado em prompts/agentes e não instrumenta nenhuma coleta de dados de uso, custo ou progresso programático.

### 6.3 Classificação Final por Componente GSD2

| Componente | Classificação | Justificativa |
|------------|--------------|---------------|
| `metrics.ts` — coleta de tokens | REAL | Scan direto do sessionManager, sem stubs |
| `metrics.ts` — custo USD | REAL | Acumula `usage.cost` por mensagem |
| `metrics.ts` — projeção | REAL | Algoritmo documentado com guard de >= 2 amostras |
| `metrics.ts` — persistência | REAL | `writeFileSync` + `readFileSync` com tratamento de corrupção |
| `activity-log.ts` | REAL (debug-only) | Salvo apenas em crash/shutdown, não em conclusão normal |
| `dashboard-overlay.ts` | REAL | TUI completa com 2s de polling, layout responsivo |
| `doctor.ts` | REAL | 15 códigos de issue, auto-fix, integração com deriveState() |
| `exit-command.ts` | REAL | Simples mas completo — garante cleanup antes do shutdown |
