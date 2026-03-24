# GSD2 — Relatório 03: Git Automation

**Versão analisada:** gsd-pi v2.10.6
**Arquivos fonte:**
- `src/resources/extensions/gsd/git-service.ts`
- `src/resources/extensions/gsd/worktree.ts`
- `src/resources/extensions/gsd/worktree-manager.ts`
- `src/resources/extensions/gsd/worktree-command.ts`
- `src/resources/extensions/gsd/gitignore.ts`

---

## 1. Visão Geral da Arquitetura Git

O GSD2 implementa automação git **programática e real** via TypeScript. Não há instruções em linguagem natural pedindo ao Claude para commitar — o CLI executa os comandos git diretamente via `execSync` do Node.js. O núcleo está na classe `GitServiceImpl` em `git-service.ts`, com uma camada fina de facade em `worktree.ts` e gerenciamento de worktrees em `worktree-manager.ts`.

**Classificação geral: REAL** — operações git completamente implementadas e executadas programaticamente.

---

## 2. Operações Git Executadas

### 2.1 Staging Inteligente (`smartStage`)

```typescript
// git-service.ts, linha 226
private smartStage(extraExclusions: readonly string[] = []): void {
  // Stage tudo
  this.git(["add", "-A"]);
  // Unstage arquivos de runtime do GSD (nunca commitados)
  for (const exclusion of allExclusions) {
    this.git(["reset", "HEAD", "--", exclusion], { allowFailure: true });
  }
}
```

Paths excluídos do staging (`RUNTIME_EXCLUSION_PATHS`):
- `.gsd/activity/`
- `.gsd/runtime/`
- `.gsd/worktrees/`
- `.gsd/auto.lock`
- `.gsd/metrics.json`
- `.gsd/completed-units.json`
- `.gsd/STATE.md`

### 2.2 Auto-Commit (`autoCommit`)

```typescript
// git-service.ts, linha 288
autoCommit(unitType: string, unitId: string, extraExclusions: readonly string[] = []): string | null {
  const status = this.git(["status", "--short"], { allowFailure: true });
  if (!status) return null;
  this.smartStage(extraExclusions);
  const staged = this.git(["diff", "--cached", "--stat"], { allowFailure: true });
  if (!staged) return null;
  const message = `chore(${unitId}): auto-commit after ${unitType}`;
  this.git(["commit", "-F", "-"], { input: message });
  return message;
}
```

O auto-commit é chamado em pelo menos 4 contextos:
1. **Antes de trocar de branch** (`ensureSliceBranch` → `autoCommit("pre-switch", current, [".gsd/"])`)
2. **Antes de voltar para main** (`switchToMain` → `autoCommit("pre-switch", current, [".gsd/"])`)
3. **Após o agente terminar** (`handleAgentEnd` em `auto.ts` → `autoCommitCurrentBranch`)
4. **Antes de criar/mudar worktree** (`handleCreate/handleSwitch` → `autoCommitCurrentBranch`)

### 2.3 Commit Manual (`commit`)

```typescript
// git-service.ts, linha 269
commit(opts: CommitOptions): string | null {
  this.smartStage();
  const staged = this.git(["diff", "--cached", "--stat"], { allowFailure: true });
  if (!staged && !opts.allowEmpty) return null;
  this.git(
    ["commit", "-F", "-", ...(opts.allowEmpty ? ["--allow-empty"] : [])],
    { input: opts.message },
  );
  return opts.message;
}
```

### 2.4 Squash-Merge de Slice (`mergeSliceToMain`)

```typescript
// git-service.ts, linha 601
mergeSliceToMain(milestoneId: string, sliceId: string, sliceTitle: string): MergeSliceResult {
  // 1. Valida que está na branch main
  // 2. Cria snapshot (ref) antes do merge
  this.createSnapshot(branch);
  // 3. Constrói mensagem rich com lista de tasks
  const message = this.buildRichCommitMessage(...);
  // 4. Pull --rebase antes do merge
  this.git(["pull", "--rebase", "origin", mainBranch], { allowFailure: true });
  // 5. Untrack runtime files de ambos os branches
  // 6. Merge (squash por padrão, --no-ff se configurado)
  this.git(["merge", "--squash", branch]);  // ou ["merge", "--no-ff", "-m", message, branch]
  // 7. Commit com mensagem rich
  this.git(["commit", "-F", "-"], { input: message });
  // 8. Deleta a branch
  this.git(["branch", "-D", branch]);
  // 9. Auto-push se habilitado
  if (this.prefs.auto_push === true) {
    this.git(["push", remote, mainBranch], { allowFailure: true });
  }
}
```

**Resolução de conflitos automática no merge:**
- Conflitos apenas em `.gsd/runtime/` → pega "theirs" e remove do índice
- Conflitos apenas em `.gsd/` (planejamento) → pega "theirs" (branch do slice tem autoridade)
- Conflitos em arquivos de código → reset hard + throw (requer intervenção manual)

---

## 3. Branch Strategy

### 3.1 Nomenclatura de Branches

```typescript
// worktree.ts, linha 90
export function getSliceBranchName(milestoneId: string, sliceId: string, worktreeName?: string | null): string {
  if (worktreeName) {
    return `gsd/${worktreeName}/${milestoneId}/${sliceId}`;
  }
  return `gsd/${milestoneId}/${sliceId}`;
}

// Regex de validação
export const SLICE_BRANCH_RE = /^gsd\/(?:([a-zA-Z0-9_-]+)\/)?(M\d+)\/(S\d+)$/;
```

Exemplos:
- Tree principal: `gsd/M001/S01`
- Dentro de worktree "feature": `gsd/feature/M001/S01`

### 3.2 Resolução de Branch Principal (`getMainBranch`)

Ordem de prioridade:
1. `prefs.main_branch` (configuração explícita do usuário)
2. Branch de integração do milestone (`readIntegrationBranch` — gravada no início do auto-mode)
3. Branch base da worktree (`worktree/<name>`)
4. `origin/HEAD` symbolic-ref
5. Fallback: `main` → `master` → branch atual

**Por que existe integrationBranch:** Se o usuário estava em `feature/minha-feature` quando iniciou o auto-mode, as branches de slice fazem merge de volta para `feature/minha-feature`, não para `main`.

### 3.3 Ciclo de Vida de uma Branch de Slice

```
1. ensureSliceBranch(mid, sid)
   ├── Detecta se já existe
   ├── Se não existe: git branch gsd/M001/S01 <base>
   │   └── base = current branch (se não é slice) OU main (se já está em slice)
   ├── autoCommit("pre-switch", current, [".gsd/"]) — commita dirty antes de trocar
   ├── git checkout -- .gsd/  — descarta mudanças runtime não commitadas
   └── git checkout gsd/M001/S01

2. [agente executa tasks na branch]

3. mergeSliceToMain(mid, sid, title)
   ├── switchToMain()  — volta para main com auto-commit
   └── squash merge + delete branch
```

---

## 4. Inferência de Tipo de Commit

```typescript
// git-service.ts, linha 180
const COMMIT_TYPE_RULES: [string[], string][] = [
  [["fix", "bug", "patch", "hotfix"], "fix"],
  [["refactor", "restructure", "reorganize"], "refactor"],
  [["doc", "docs", "documentation"], "docs"],
  [["test", "tests", "testing"], "test"],
  [["chore", "cleanup", "clean up", "archive", "remove", "delete"], "chore"],
];

export function inferCommitType(sliceTitle: string): string {
  // word-boundary matching case-insensitive
  // default: "feat"
}
```

Exemplo: slice "Implement user authentication" → `feat(M001/S01): Implement user authentication`

### Mensagem Rich de Squash-Commit

```
feat(M001/S01): Implement user authentication

Tasks:
- chore(M001/S01): auto-commit after execute-task
- chore(pre-switch): pre-switch auto-commit
- feat: add JWT validation middleware
... (máx 20 entries)

Branch: gsd/M001/S01
```

---

## 5. Worktree Management

### 5.1 Criação de Worktree

```typescript
// worktree-manager.ts, linha 94
export function createWorktree(basePath: string, name: string): WorktreeInfo {
  // Validação: apenas [a-zA-Z0-9_-]
  const wtPath = join(basePath, ".gsd", "worktrees", name);
  const branch = `worktree/${name}`;

  mkdirSync(join(basePath, ".gsd", "worktrees"), { recursive: true });
  runGit(basePath, ["worktree", "prune"], { allowFailure: true });  // limpa stale entries

  if (branchExists) {
    runGit(basePath, ["branch", "-f", branch, mainBranch]);   // reset para main atual
    runGit(basePath, ["worktree", "add", wtPath, branch]);
  } else {
    runGit(basePath, ["worktree", "add", "-b", branch, wtPath, mainBranch]);
  }
}
```

**Estrutura gerada:**
```
.gsd/worktrees/
  minha-feature/       ← diretório do worktree (full working copy)
    .git               ← arquivo (não dir) apontando para gitdir real
    <todos os arquivos do projeto>
```

**Branch criada:** `worktree/minha-feature`

### 5.2 Alternância de Contexto

O GSD2 usa `process.chdir()` para mudar o processo Node para dentro do worktree:

```typescript
// worktree-command.ts, linha 367
process.chdir(info.path);
nudgeGitBranchCache(prevCwd);  // toca .git/HEAD para atualizar UI
```

A variável `originalCwd` rastreia onde estava antes. `/worktree return` chama `process.chdir(returnTo)`.

### 5.3 Remoção de Worktree

```typescript
// worktree-manager.ts, linha 193
export function removeWorktree(basePath, name, opts = {}): void {
  // Se processo está dentro do worktree, sai primeiro
  if (resolvedCwd.startsWith(resolvedWtPath + "/")) {
    process.chdir(basePath);
  }
  runGit(basePath, ["worktree", "remove", "--force", wtPath]);
  runGit(basePath, ["worktree", "prune"]);
  if (deleteBranch) {
    runGit(basePath, ["branch", "-D", branch]);
  }
}
```

### 5.4 Merge de Worktree (`/worktree merge`)

O merge de worktree tem **dois caminhos**:

**Caminho determinístico (tentado primeiro):**
```typescript
// worktree-command.ts, linha 673
mergeWorktreeToMain(basePath, name, commitMessage);
// internamente: git merge --squash worktree/<name> + git commit
```

**Fallback LLM (apenas em conflitos):**
```typescript
if (isConflict) {
  execSync("git merge --abort", ...);
  // Coleta: gsdDiff, codeDiff, commitLog
  // Carrega template: worktree-merge.md
  pi.sendMessage({ content: prompt, triggerTurn: true });
}
```

### 5.5 Limpeza Automática

Não há limpeza automática de worktrees — é manual via `/worktree remove`. O `clearGSDPlans()` é chamado opcionalmente na criação se o usuário escolher "Start fresh":

```typescript
// worktree-command.ts, linha 331
function clearGSDPlans(wtPath: string): void {
  rmSync(milestonesDir, { recursive: true, force: true });
  // Remove: PROJECT.md, DECISIONS.md, QUEUE.md, REQUIREMENTS.md
}
```

---

## 6. Snapshots (feature opcional)

```typescript
// git-service.ts, linha 489
createSnapshot(label: string): void {
  if (this.prefs.snapshots !== true) return;  // opt-in
  const refPath = `refs/gsd/snapshots/${label}/${timestamp}`;
  this.git(["update-ref", refPath, "HEAD"]);
}
// Exemplo: refs/gsd/snapshots/gsd/M001/S01/20250313-143022
```

Captura HEAD antes de operações destrutivas (merge/squash). Desabilitado por padrão.

---

## 7. Pre-Merge Check (STUB)

```typescript
// git-service.ts, linha 511
runPreMergeCheck(): PreMergeCheckResult {
  // Comentário no código: "Stub: to be implemented in T03."
  if (this.prefs.pre_merge_check === false || this.prefs.pre_merge_check === undefined) {
    return { passed: true, skipped: true };
  }
  // Auto-detect: procura package.json com script "test"
  // Executa: npm test (ou comando configurado)
}
```

**Classificação: INCOMPLETA** — a auto-detecção existe, mas o comentário "Stub: to be implemented in T03" indica que não é totalmente implementada. O campo `pre_merge_check` está no schema mas não é integrado ao fluxo `mergeSliceToMain`.

---

## 8. .gitignore Bootstrap

```typescript
// gitignore.ts, linha 74
export function ensureGitignore(basePath: string): boolean {
  // Idempotente — adiciona apenas patterns ausentes
  // BASELINE_PATTERNS inclui .gsd/runtime/, .gsd/worktrees/, node_modules/, etc.
  const block = ["", "# ── GSD baseline (auto-generated) ──", ...missing, ""].join("\n");
  writeFileSync(gitignorePath, existing + prefix + block, "utf-8");
}

export function untrackRuntimeFiles(basePath: string): void {
  // Remove .gsd/runtime/, .gsd/activity/, etc. do git index (--cached)
  // Corrige repos que rastreavam esses arquivos antes do .gitignore
  execSync(`git rm -r --cached ${target}`, ...);
}
```

Chamado em `startAuto()` toda vez que o auto-mode inicia.

---

## 9. Funções Públicas — Resumo de Assinaturas

### `GitServiceImpl` (git-service.ts)

| Função | Assinatura | Descrição |
|--------|-----------|-----------|
| `setMilestoneId` | `(milestoneId: string \| null): void` | Define milestone ativo para resolução de integration branch |
| `commit` | `(opts: CommitOptions): string \| null` | Stage + commit com mensagem explícita |
| `autoCommit` | `(unitType: string, unitId: string, extraExclusions?: string[]): string \| null` | Auto-commit do dirty tree com mensagem chore |
| `getMainBranch` | `(): string` | Resolve branch principal com 4 níveis de fallback |
| `getCurrentBranch` | `(): string` | Branch atual |
| `isOnSliceBranch` | `(): boolean` | Verifica se está em branch GSD |
| `getActiveSliceBranch` | `(): string \| null` | Nome da slice branch ou null |
| `ensureSliceBranch` | `(milestoneId: string, sliceId: string): boolean` | Cria/checkout slice branch, retorna true se criada |
| `switchToMain` | `(): void` | Volta para main com auto-commit |
| `createSnapshot` | `(label: string): void` | Cria ref snapshot (opt-in) |
| `runPreMergeCheck` | `(): PreMergeCheckResult` | Executa verificação pré-merge (INCOMPLETA) |
| `mergeSliceToMain` | `(milestoneId, sliceId, sliceTitle): MergeSliceResult` | Squash-merge de slice + delete branch |

### Funções Standalone (worktree.ts — facade)

| Função | Descrição |
|--------|-----------|
| `detectWorktreeName(basePath)` | Detecta nome do worktree ativo pelo path |
| `getSliceBranchName(mid, sid, wtName?)` | Constrói nome da branch de slice |
| `parseSliceBranch(branchName)` | Parse de branch para {worktreeName, milestoneId, sliceId} |
| `captureIntegrationBranch(basePath, mid)` | Grava branch de integração no início do auto-mode |
| `setActiveMilestoneId(basePath, mid)` | Define milestone ativo no GitServiceImpl cacheado |
| `ensureSliceBranch(basePath, mid, sid)` | Delegate para GitServiceImpl |
| `autoCommitCurrentBranch(basePath, type, id)` | Delegate para GitServiceImpl |
| `switchToMain(basePath)` | Delegate para GitServiceImpl |
| `mergeSliceToMain(basePath, mid, sid, title)` | Delegate para GitServiceImpl |

### Funções de Worktree (worktree-manager.ts)

| Função | Descrição |
|--------|-----------|
| `createWorktree(basePath, name)` | Cria worktree em `.gsd/worktrees/<name>` com branch `worktree/<name>` |
| `listWorktrees(basePath)` | Lista worktrees GSD-gerenciados |
| `removeWorktree(basePath, name, opts?)` | Remove worktree e opcionalmente deleta branch |
| `diffWorktreeGSD(basePath, name)` | Diff de `.gsd/` entre worktree e main |
| `diffWorktreeAll(basePath, name)` | Diff completo entre worktree e main |
| `diffWorktreeNumstat(basePath, name)` | Stats de linhas por arquivo |
| `getWorktreeGSDDiff(basePath, name)` | Unified diff de `.gsd/` (para LLM) |
| `getWorktreeCodeDiff(basePath, name)` | Unified diff de código não-GSD (para LLM) |
| `getWorktreeLog(basePath, name)` | Log de commits desde divergência |
| `mergeWorktreeToMain(basePath, name, message)` | Squash-merge do worktree para main |

---

## 10. Comparação: GSD2 vs AIOX vs BMAD

### Git Automation

| Aspecto | GSD2 | AIOX | BMAD |
|---------|------|------|------|
| **Tipo de implementação** | Programática (TypeScript execSync) | Prompt-based (instrui o Claude) | Sem automação git |
| **Branch por slice** | Automático — `gsd/M001/S01` | Prompt sugere, Claude executa | Manual |
| **Auto-commit** | Sim — antes/após cada operação | Não | Não |
| **Squash-merge** | Automático com mensagem rich | Instrução no prompt | Manual |
| **Worktrees** | Suporte nativo (create/list/merge/remove) | Via Claude Code `/worktree` skill | Não |
| **Conflitos** | Auto-resolve `.gsd/`, throw no código | LLM lida | Manual |
| **Snapshots** | refs/gsd/snapshots (opt-in) | Não | Não |
| **Integration branch** | Rastreia branch de início do auto-mode | Não | Não |
| **Pre-merge check** | Implementado (incompleto — stub) | Não | Não |
| **Classificação** | REAL | PROMPT-BASED | N/A |

### Detalhes por Sistema

**GSD2 — Programático TS:**
- Toda operação git é executada pelo processo Node via `execSync`
- O Claude **nunca** recebe instrução para executar git
- A instrução no prompt `execute-task.md` diz explicitamente: "Do not commit manually — the system auto-commits your changes after this unit completes."
- Commits usam `git commit -F -` (mensagem via stdin) para segurança com caracteres especiais

**AIOX — Prompt-based:**
- Instruções no Synapse system context guiam o Claude a fazer commits
- Hooks `PreToolUse`/`PostToolUse` não executam git diretamente
- Depende do Claude Code ter permissão e executar os comandos bash corretos

**BMAD — Sem automação:**
- Nenhuma automação git no framework
- Depende inteiramente do desenvolvedor gerenciar o git manualmente
- Os agentes BMAD podem executar git se solicitados, mas não é parte do workflow

---

## 11. Classificação Final por Componente

| Componente | Classificação | Evidência |
|-----------|--------------|-----------|
| `runGit` | REAL | `execSync` direto, linha 161 |
| `smartStage` | REAL | `git add -A` + `git reset HEAD` por exclusão |
| `autoCommit` | REAL | Chamado automaticamente em múltiplos pontos |
| `commit` (manual) | REAL | Via `git commit -F -` com stdin |
| `ensureSliceBranch` | REAL | Cria e faz checkout de branch programaticamente |
| `mergeSliceToMain` | REAL | Squash-merge completo com conflict resolution |
| Branch naming | REAL | Regex `SLICE_BRANCH_RE` e `getSliceBranchName` |
| `createWorktree` | REAL | `git worktree add -b` |
| `removeWorktree` | REAL | `git worktree remove --force` |
| Resolução de conflitos | REAL | Auto-resolve para `.gsd/`, throw para código |
| `createSnapshot` | REAL (opt-in) | `git update-ref` para refs/gsd/snapshots |
| `runPreMergeCheck` | INCOMPLETA | Comentário "Stub: to be implemented in T03" |
| Merge LLM-guided | REAL (fallback) | Apenas quando squash-merge falha com conflito |
