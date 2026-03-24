# GSD2 — Relatório 04: Context Injection

**Versão analisada:** gsd-pi v2.10.6
**Arquivos fonte:**
- `src/resources/extensions/gsd/prompt-loader.ts`
- `src/resources/extensions/gsd/files.ts`
- `src/resources/extensions/gsd/workspace-index.ts`
- `src/resources/extensions/gsd/skill-discovery.ts`
- `src/resources/extensions/gsd/native-parser-bridge.ts`
- `src/resources/extensions/gsd/observability-validator.ts`
- `src/resources/extensions/gsd/auto.ts` (funções `build*Prompt`)
- `src/resources/extensions/gsd/prompts/execute-task.md`
- `src/resources/extensions/gsd/prompts/system.md`

---

## 1. Visão Geral da Estratégia de Injeção

O GSD2 injeta contexto **antes de spawnar cada sessão**. O padrão é:

```
[auto.ts dispatchNextUnit]
  ↓
[buildXxxPrompt() — lê arquivos do disco e os serializa]
  ↓
[prompt = texto completo com arquivos inlineados]
  ↓
[pi.newSession() — nova sessão fresh]
  ↓
[pi.sendMessage({ content: prompt, triggerTurn: true })]
  ↓
[Claude recebe tudo no primeiro turno — contexto pré-carregado]
```

**Não há injeção em tempo de execução** (sem hooks por-prompt durante a sessão). Todo o contexto é carregado uma única vez no início de cada sessão (unidade de trabalho).

**Classificação: REAL** — implementação completa e funcional.

---

## 2. `prompt-loader.ts` — Carregador de Templates

```typescript
// prompt-loader.ts, linha 23
export function loadPrompt(name: string, vars: Record<string, string> = {}): string {
  const path = join(promptsDir, `${name}.md`);
  let content = readFileSync(path, "utf-8");

  // Validação pré-substituição: verifica se todas as variáveis declaradas têm valor
  const declared = content.match(/\{\{[a-zA-Z][a-zA-Z0-9_]*\}\}/g);
  if (declared) {
    const missing = [...new Set(declared)]
      .map(m => m.slice(2, -2))
      .filter(key => !(key in vars));
    if (missing.length > 0) {
      throw new Error(`loadPrompt("${name}"): template declares {{...}} but no value was provided.`);
    }
  }

  for (const [key, value] of Object.entries(vars)) {
    content = content.replaceAll(`{{${key}}}`, value);
  }
  return content.trim();
}
```

**Mecanismo:** Templates Markdown com `{{variableName}}` substituídos por valores em tempo de dispatch. A validação acontece **antes** da substituição para evitar falsos positivos de `{{...}}` em conteúdo inlineado.

**Templates disponíveis:**
- `system.md` — contrato permanente do agente (system prompt)
- `execute-task.md` — prompt de execução de task
- `plan-slice.md`, `plan-milestone.md` — planejamento
- `research-slice.md`, `research-milestone.md` — pesquisa
- `complete-slice.md`, `complete-milestone.md` — encerramento
- `discuss.md` — fase de discussão
- `worktree-merge.md` — merge guiado por LLM
- `run-uat.md`, `replan-slice.md`, `reassess-roadmap.md` — outros fluxos

---

## 3. `files.ts` — Parsers e Serializadores

Este arquivo contém os parsers TypeScript dos artefatos GSD. Sua função primária é **leitura estruturada** dos arquivos `.gsd/`, não serialização direta para o Claude.

### Funções de I/O

```typescript
// files.ts, linha 560
export async function loadFile(path: string): Promise<string | null> {
  try {
    return await fs.readFile(path, 'utf-8');
  } catch (err) {
    if (err.code === 'ENOENT') return null;
    throw err;
  }
}

export async function saveFile(path: string, content: string): Promise<void> {
  // Escrita atômica: writeFile para .tmp + rename
  const tmpPath = path + '.tmp';
  await fs.writeFile(tmpPath, content, 'utf-8');
  await fs.rename(tmpPath, path);
}
```

### Parsers Principais

| Parser | O que parseia | Campos extraídos |
|--------|--------------|-----------------|
| `parseRoadmap` | `ROADMAP.md` | title, vision, successCriteria, slices, boundaryMap |
| `parsePlan` | `S0x-PLAN.md` / `T0x-PLAN.md` | id, title, goal, demo, mustHaves, tasks, filesLikelyTouched |
| `parseSummary` | `*-SUMMARY.md` | frontmatter (provides, requires, key_files, key_decisions), title, whatHappened, filesModified |
| `parseContinue` | `*-CONTINUE.md` | milestone, slice, task, step, completedWork, remainingWork |
| `parseSecretsManifest` | `*-SECRETS.md` | entries com key, service, guidance, status |
| `splitFrontmatter` | qualquer `.md` | [frontmatterLines, body] |

### `inlinePriorMilestoneSummary`

```typescript
// files.ts, linha 761
export async function inlinePriorMilestoneSummary(mid: string, base: string): Promise<string | null> {
  // Encontra o milestone anterior ao atual
  // Lê seu SUMMARY.md
  // Retorna: "### Prior Milestone Summary\nSource: `...`\n\n<content>"
}
```

Usado em `buildPlanMilestonePrompt` para dar contexto histórico de milestones anteriores.

---

## 4. Como o Contexto é Construído por Tipo de Unidade

### 4.1 Execute-Task (unidade mais granular)

```typescript
// auto.ts, linha 1913
async function buildExecuteTaskPrompt(mid, sid, sTitle, tid, tTitle, base): Promise<string> {
  // 1. Task plan completo inlineado
  const taskPlanContent = await loadFile(taskPlanPath);
  const taskPlanInline = "## Inlined Task Plan (authoritative local execution contract)\n" +
    `Source: \`${taskPlanRelPath}\`\n\n${taskPlanContent}`;

  // 2. Excerpt do slice plan (seções relevantes para execução)
  const slicePlanContent = await loadFile(slicePlanPath);
  const slicePlanExcerpt = extractSliceExecutionExcerpt(slicePlanContent, relPath);

  // 3. Continue file (se existir — para resumir trabalho parado)
  const continueContent = await loadFile(continueFile);
  const resumeSection = buildResumeSection(continueContent, ...);

  // 4. Carry-forward: resumos das tasks anteriores do mesmo slice
  const carryForwardSection = await buildCarryForwardSection(priorSummaries, base);

  // Substitui no template execute-task.md:
  return loadPrompt("execute-task", {
    milestoneId, sliceId, sliceTitle, taskId, taskTitle,
    planPath,           // caminho do slice plan
    taskPlanPath,       // caminho do task plan
    taskPlanInline,     // CONTEÚDO COMPLETO do task plan inlineado
    slicePlanExcerpt,   // EXCERPT do slice plan
    carryForwardSection, // resumos das tasks anteriores
    resumeSection,      // estado do continue file
    priorTaskLines,     // lista de paths dos summaries anteriores
    taskSummaryPath,    // onde escrever o summary desta task
  });
}
```

**Conteúdo injetado no prompt de execute-task:**
- Task plan completo (conteúdo literal)
- Excerpt do slice plan (seções de execução)
- Summaries das tasks anteriores (carry-forward)
- Continue file (se retomando tarefa interrompida)
- Caminhos de referência para os arquivos de backing

### 4.2 Plan Slice

```typescript
// auto.ts, linha 1880
async function buildPlanSlicePrompt(mid, sid, sTitle, base): Promise<string> {
  const inlined = [];
  inlined.push(await inlineFile(roadmapPath, roadmapRel, "Milestone Roadmap"));
  inlined.push(await inlineFileOptional(researchPath, researchRel, "Slice Research"));
  inlined.push(await inlineGsdRootFile(base, "decisions.md", "Decisions"));
  inlined.push(await inlineGsdRootFile(base, "requirements.md", "Requirements"));

  // Dependências: summaries das slices que este slice depende
  const depContent = await inlineDependencySummaries(mid, sid, base);

  const inlinedContext = "## Inlined Context (preloaded — do not re-read these files)\n\n" +
    inlined.join("\n\n---\n\n");
}
```

**Conteúdo injetado:**
- Roadmap do milestone (completo)
- Research da slice (se existe)
- DECISIONS.md do projeto
- REQUIREMENTS.md do projeto
- Summaries das slices das quais esta depende

### 4.3 Plan Milestone

```typescript
async function buildPlanMilestonePrompt(mid, midTitle, base): Promise<string> {
  const inlined = [];
  inlined.push(await inlineFile(contextPath, contextRel, "Milestone Context"));
  inlined.push(await inlineFileOptional(researchPath, researchRel, "Milestone Research"));
  inlined.push(await inlinePriorMilestoneSummary(mid, base));  // summary do milestone anterior
  inlined.push(await inlineGsdRootFile(base, "project.md", "Project"));
  inlined.push(await inlineGsdRootFile(base, "requirements.md", "Requirements"));
  inlined.push(await inlineGsdRootFile(base, "decisions.md", "Decisions"));
}
```

### 4.4 Complete Slice (maior volume de contexto)

```typescript
async function buildCompleteSlicePrompt(mid, sid, sTitle, base): Promise<string> {
  const inlined = [];
  inlined.push(await inlineFile(roadmapPath, ...));
  inlined.push(await inlineFile(slicePlanPath, ...));
  inlined.push(await inlineGsdRootFile(base, "requirements.md", ...));

  // TODOS os task summaries da slice inlineados
  const summaryFiles = resolveTaskFiles(tDir, "SUMMARY").sort();
  for (const file of summaryFiles) {
    inlined.push(`### Task Summary: ${taskId}\n...\n${content}`);
  }
}
```

### 4.5 Complete Milestone (contexto máximo)

```typescript
async function buildCompleteMilestonePrompt(mid, midTitle, base): Promise<string> {
  // Roadmap
  // TODOS os slice summaries
  // REQUIREMENTS.md
  // DECISIONS.md
  // PROJECT.md
  // CONTEXT.md do milestone
}
```

---

## 5. Tabela de Injeção por Tipo de Unidade

| Unidade | Arquivos Inlineados |
|---------|-------------------|
| `research-milestone` | CONTEXT, PROJECT, REQUIREMENTS, DECISIONS |
| `plan-milestone` | CONTEXT, RESEARCH, prior milestone SUMMARY, PROJECT, REQUIREMENTS, DECISIONS |
| `research-slice` | ROADMAP, CONTEXT, milestone RESEARCH, DECISIONS, REQUIREMENTS, dependency SLICEs |
| `plan-slice` | ROADMAP, slice RESEARCH, DECISIONS, REQUIREMENTS, dependency SLICEs |
| `execute-task` | task PLAN (inline), slice PLAN (excerpt), prior task SUMMARYs, CONTINUE file |
| `complete-slice` | ROADMAP, slice PLAN, REQUIREMENTS, todos task SUMMARYs |
| `complete-milestone` | ROADMAP, todos slice SUMMARYs, REQUIREMENTS, DECISIONS, PROJECT, CONTEXT |
| `replan-slice` | ROADMAP, slice PLAN, slice RESEARCH, blocker info, DECISIONS |
| `reassess-roadmap` | ROADMAP, slice SUMMARY do slice recém-completado |
| `run-uat` | UAT file |

---

## 6. Token Management

### 6.1 Não há limite explícito de tokens no código de injeção

Nenhum truncamento ou limite de tokens é aplicado na construção dos prompts. Os arquivos são inlineados por completo:

```typescript
async function inlineFile(path: string | null, relPath: string, label: string): Promise<string> {
  const content = path ? await loadFile(path) : null;
  if (!content) return `### ${label}\n_(file not found: \`${relPath}\`)_`;
  return `### ${label}\nSource: \`${relPath}\`\n\n${content.trim()}`;
}
```

### 6.2 Estratégia de Priorização por Design

A priorização é **implícita pelo design do sistema**:

1. **Sessão fresh por unidade** — cada task executa em contexto zero, sem acúmulo de histórico de tool calls da sessão anterior
2. **Granularidade de unidade** — tasks individuais têm contexto pequeno (1 task plan + excerpt do slice plan). O contexto cresce apenas para units de alto nível (complete-milestone = todos summaries)
3. **Summaries como compressão** — em vez de reler todos os arquivos de task anteriores, usa summaries pré-escritos (SUMMARY.md) que são versões comprimidas do trabalho realizado
4. **Carry-forward seletivo** — em `buildCarryForwardSection`, apenas summaries de tasks já completadas são incluídos (não o histórico de conversação)

### 6.3 Context Window Monitoring (runtime, não design)

O GSD2 monitora o uso de contexto no widget de progresso:

```typescript
// auto.ts, linha 877
const cxUsage = cmdCtx?.getContextUsage?.();
const cxPctVal = cxUsage?.percent ?? 0;

// Alertas visuais no widget:
if (cxPctVal > 90) {
  sp.push(theme.fg("error", cxDisplay));    // vermelho acima de 90%
} else if (cxPctVal > 70) {
  sp.push(theme.fg("warning", cxDisplay));  // amarelo acima de 70%
}
```

E o template `execute-task.md` tem instrução explícita de context budget:

```
**Context budget:** If you've used most of your context and haven't finished all steps, stop
implementing and prioritize writing the task summary with clear notes on what's done and what
remains. A partial summary that enables clean resumption is more valuable than one more
half-finished step with no documentation.
```

---

## 7. `workspace-index.ts` — Índice do Projeto

```typescript
// workspace-index.ts, linha 120
export async function indexWorkspace(basePath: string): Promise<GSDWorkspaceIndex> {
  const milestoneIds = findMilestoneIds(basePath);  // readdirSync(.gsd/milestones/)
  const milestones = [];
  const validationIssues = [];

  for (const milestoneId of milestoneIds) {
    const roadmapContent = await loadFile(roadmapPath);
    const roadmap = parseRoadmap(roadmapContent);
    // Indexa cada slice, lê seus plans e tasks
    for (const slice of roadmap.slices) {
      const indexedSlice = await indexSlice(basePath, milestoneId, slice.id, ...);
      validationIssues.push(...await validatePlanBoundary(...));
      validationIssues.push(...await validateCompleteBoundary(...));
    }
  }

  // Deriva estado ativo (milestone ativo, slice ativa, task ativa, fase)
  const state = await deriveState(basePath);

  return {
    milestones,
    active: { milestoneId, sliceId, taskId, phase },
    scopes,        // lista plana de todos os escopos navegáveis
    validationIssues,
  };
}
```

**Uso primário do `workspace-index`:** Não é usado na injeção de contexto diretamente. É usado por:
- `/gsd doctor` — para validação de artefatos
- Autocompletions de comandos
- `getSuggestedNextCommands` — sugestões contextuais de próximos comandos
- Dashboard overlay

**Classificação: REAL** — indexação completa, não usada para injection mas para navegação e diagnóstico.

---

## 8. `skill-discovery.ts` — Detecção de Skills

```typescript
// skill-discovery.ts, linha 15
const SKILLS_DIR = join(getAgentDir(), "skills");
// Localização: ~/.gsd/agent/skills/

export function snapshotSkills(): void {
  baselineSkills = new Set(listSkillDirs());  // snapshot no início do auto-mode
}

export function detectNewSkills(): DiscoveredSkill[] {
  // Compara diretório atual vs snapshot
  // Lê SKILL.md de novos diretórios (frontmatter: name, description)
  // Retorna lista de skills instaladas durante esta sessão de auto-mode
}

export function formatSkillsXml(skills: DiscoveredSkill[]): string {
  return `\n<newly_discovered_skills>
The following skills were installed during this auto-mode session.
Use the read tool to load a skill's file when the task matches its description.

  <skill>
    <name>${skill.name}</name>
    <description>${skill.description}</description>
    <location>${skill.location}</location>
  </skill>
</newly_discovered_skills>`;
}
```

**O que são "skills" no GSD2:**
Skills são arquivos Markdown em `~/.gsd/agent/skills/<nome>/SKILL.md` que contêm instruções especializadas. Exemplos incluídos:
- `frontend-design/SKILL.md` — UI/web (React, CSS)
- `swiftui/SKILL.md` — macOS/iOS
- `debug-like-expert/SKILL.md` — debugging avançado

O `system.md` lista as skills disponíveis e quando carregá-las com o tool `read`:

```markdown
## Skills
| Trigger | Skill to load |
|---|---|
| Frontend UI - web components... | `~/.gsd/agent/skills/frontend-design/SKILL.md` |
| macOS or iOS apps... | `~/.gsd/agent/skills/swiftui/SKILL.md` |
| Debugging... | `~/.gsd/agent/skills/debug-like-expert/SKILL.md` |
```

**Fluxo de skill discovery:**
1. `snapshotSkills()` no início do auto-mode — registra skills existentes
2. Durante research, o agente pode instalar novas skills
3. `detectNewSkills()` detecta as novas
4. `formatSkillsXml(newSkills)` formata em XML
5. Injetado no system prompt via `before_agent_start` (hook da API do pi)

**Classificação: REAL** — detecção baseada em filesystem diff, não heurística de prompt.

---

## 9. `native-parser-bridge.ts` — Parser Nativo (Rust)

```typescript
// native-parser-bridge.ts, linha 9
// Tenta carregar módulo @gsd/native (Rust/NAPI)
const mod = require('@gsd/native');
// Se falhar: todas as funções retornam null/NATIVE_UNAVAILABLE → fallback JS
```

**Funções nativas disponíveis:**
- `parseFrontmatter(content)` — parse YAML frontmatter
- `extractSection(content, heading, level)` — extração de seção markdown
- `extractAllSections(content, level)` — todas as seções
- `batchParseGsdFiles(directory)` — parse em lote de todos `.md` do `.gsd/`
- `parseRoadmapFile(content)` — parse de roadmap completo

**Uso:**
- `files.ts:extractSection` tenta native primeiro: `const nativeResult = nativeExtractSection(body, heading, level); if (nativeResult !== NATIVE_UNAVAILABLE) return nativeResult;`
- `files.ts:parseRoadmap` tenta native primeiro: `const nativeResult = nativeParseRoadmap(content); if (nativeResult) return nativeResult;`

**Classificação: REAL (opcional)** — módulo Rust para performance em projetos grandes. Graceful fallback para JS se não disponível.

---

## 10. `observability-validator.ts` — Validação de Artefatos

Não é parte da injeção de contexto, mas valida os artefatos **indexados** pelo `workspace-index`. Regras verificadas:

| Regra | Escopo | Condição |
|-------|--------|----------|
| `empty_task_entry` | slice-plan | Task sem descrição no ## Tasks |
| `missing_observability_section` | slice-plan | Slice não trivial sem ## Observability / Diagnostics |
| `empty_steps_section` | task-plan | ## Steps vazio ou placeholder |
| `scope_estimate_steps_high` | task-plan | `estimated_steps >= 10` |
| `scope_estimate_files_high` | task-plan | `estimated_files >= 12` |
| `missing_observability_impact` | task-plan | Task runtime-relevante sem ## Observability Impact |
| `missing_observability_frontmatter` | task-summary | Summary sem `observability_surfaces` no frontmatter |
| `missing_diagnostics_section` | task-summary | Summary sem ## Diagnostics |
| `missing_observability_frontmatter` | slice-summary | Summary sem `observability_surfaces` |
| `missing_authoritative_diagnostics` | slice-summary | Sem ### Authoritative diagnostics |

Os issues são incluídos em `GSDWorkspaceIndex.validationIssues` e exibidos em `/gsd doctor`.

**Classificação: REAL** — validação estrutural real com regras concretas.

---

## 11. System Prompt (`system.md`)

O system prompt é **carregado uma vez** na inicialização da extensão e injetado em todas as sessões pelo framework `pi`. Não é construído dinamicamente — é um arquivo estático que define:

1. **Persona** — "GSD - Get Shit Done", craftsman-engineer
2. **Skills** — tabela trigger → caminho do arquivo skill
3. **Hard Rules** — 7 regras invioláveis (nunca pedir ao usuário para fazer o que o agente pode fazer, nunca commitar manualmente, etc.)
4. **Naming Convention** — estrutura de diretórios/arquivos `.gsd/`
5. **Directory Structure** — template da árvore `.gsd/`
6. **Conventions** — semântica de milestones, slices, tasks
7. **Execution Heuristics** — routing de tools, ask vs infer, debugging discipline
8. **Situational Playbooks** — processos em background, web, libraries

**Atualização dinâmica do system prompt:**
Após detectar novas skills via `detectNewSkills()`, o GSD2 injeta um bloco `<newly_discovered_skills>` no system prompt via `pi.updateSystemPrompt()` ou `before_agent_start` hook.

---

## 12. `discuss.md` — Template de Discussão

O prompt de discussão usa `{{preamble}}` como placeholder. Este preamble é construído com o contexto atual do projeto (estado de milestones, branch, etc.) quando o usuário inicia `/gsd`.

O template codifica um processo de elicitação estruturado:
1. Reflexão (prove que entendeu antes de perguntar)
2. Mapeamento de visão
3. Investigação obrigatória (scouting + docs + web search)
4. Questionamento filosófico (depth checklist interno)
5. Verificação de profundidade
6. Gate de saída (confirmação antes de planejar)

**Classificação: REAL** — template completo com lógica de elicitação, não apenas um placeholder.

---

## 13. Comparação: GSD2 vs AIOX Synapse vs BMAD

### Estratégia de Injeção de Contexto

| Aspecto | GSD2 | AIOX Synapse | BMAD |
|---------|------|-------------|------|
| **Quando injeta** | Antes de spawnar cada sessão (por unidade) | Via hooks per-prompt durante a sessão | Não injeta — apenas slash commands |
| **Mecanismo** | TypeScript lê arquivos e serializa como string | Hook `PreToolUse`/system prompt update via Synapse engine | Claude Code `/command` carrega arquivos manualmente |
| **Conteúdo injetado** | Artefatos específicos da unidade atual (task plan, slice plan, summaries) | Contexto do projeto (layers L0-L7: constitution, global, agent, workflow, task, squad, keyword, star-command) | CLAUDE.md + arquivos que o dev coloca lá |
| **Granularidade** | Por unidade de trabalho (diferente para cada task/slice/milestone) | Por prompt (recalculado a cada interação) | Estático (CLAUDE.md não muda por prompt) |
| **Token management** | Implícito (sessão fresh por unidade, summaries como compressão) | Layers com prioridade (L0=constitution sempre, L7=star-command=raro), token budget por layer | Nenhum |
| **Arquivos de plano inlineados** | Sim — task plan completo no primeiro turno | Não — apenas metadados de contexto | Via slash command lê manualmente |
| **Skill injection** | XML `<newly_discovered_skills>` via `before_agent_start` | AIOX registry + `skill-dispatcher.ts` | `/skill` commands manuais |
| **Parser dedicado** | Sim — `files.ts` + native Rust bridge | Sim — `synapse/layers/` | Não — LLM lê arquivos diretamente |
| **Validação de artefatos** | Sim — `observability-validator.ts` | Parcial — `manifest-validator.ts` | Não |

### Detalhes Técnicos por Sistema

**GSD2 — Inject antes de spawnar:**
```
Nova sessão fresh → buildXxxPrompt() carrega tudo do disco →
prompt com arquivos inlineados → pi.sendMessage triggerTurn
```
Vantagem: o Claude recebe contexto cirúrgico e focalizado para aquela unidade específica. Sem ruído de conversação anterior.
Desvantagem: se a construção do prompt falhar, a sessão começa sem contexto.

**AIOX Synapse — Inject via hook per-prompt:**
```
PreToolUse hook → synapse engine rodando → carrega layers relevantes →
injeta no system prompt em tempo real
```
O Synapse tem 8 layers (L0-L7) com prioridade. L0 (constitution) está sempre presente. L6 (keyword) é carregado baseado em keywords detectadas na mensagem do usuário. L7 (star-command) é raro.

```typescript
// aiox/core/synapse/layers/l6-keyword.js
// Detecta keywords no input e carrega contexto relevante
```

Vantagem: contexto pode ser ajustado durante a conversa conforme o assunto muda.
Desvantagem: overhead por prompt, potencial de incoerência se layers conflitarem.

**BMAD — Sem injeção automática:**
O BMAD não injeta contexto automaticamente. O CLAUDE.md do projeto contém instruções gerais, e o desenvolvedor usa slash commands manuais (`/doc`, `/create-story`, etc.) para carregar contexto específico.

---

## 14. Classificação Final por Componente

| Componente | Classificação | Evidência |
|-----------|--------------|-----------|
| `loadPrompt` (template engine) | REAL | Substituição literal de `{{vars}}`, validação pré-substituição |
| `buildExecuteTaskPrompt` | REAL | Carrega e inline task plan + slice excerpt + carry-forward |
| `buildPlanSlicePrompt` | REAL | Inline ROADMAP + RESEARCH + DECISIONS + REQUIREMENTS + deps |
| `buildPlanMilestonePrompt` | REAL | Inline CONTEXT + RESEARCH + prior milestone SUMMARY |
| `buildCompleteSlicePrompt` | REAL | Inline todos task SUMMARYs + ROADMAP + slice PLAN |
| `buildCompleteMilestonePrompt` | REAL | Inline todos slice SUMMARYs + arquivos raiz |
| `files.ts` parsers | REAL | Parsers estruturados com frontmatter YAML e extração de seções |
| `workspace-index.ts` | REAL | Indexação hierárquica completa do projeto |
| `skill-discovery.ts` | REAL | Detecção baseada em filesystem diff, formatação XML |
| `native-parser-bridge.ts` | REAL (opcional) | Módulo Rust com graceful fallback para JS |
| `observability-validator.ts` | REAL | Regras concretas com severity, ruleId, suggestion |
| Token management | IMPLÍCITA | Sem truncamento explícito — gerenciada por design de sessão fresh |
| System prompt | REAL (estático) | `system.md` completo com persona, skills, rules, heuristics |
| Skill injection dinâmica | REAL | `detectNewSkills()` + `formatSkillsXml()` + `before_agent_start` |
