# AIOX V5 — Agente: Dev

## Metadados
- **Arquivo**: `.aiox-core/development/agents/dev.md`
- **Linhas**: 558
- **Chars**: 24.483
- **Tokens estimados**: ~6.121 (~chars/4)
- **MEMORY.md**: existe — 46 linhas, ~2.486 chars (~622 tokens)

## 1. Estrutura

O arquivo mais longo dos agentes (558 linhas). Estrutura **mista** padrao AIOX V5, com bloco YAML extenso (linhas 9–464) que inclui:
- Bloco `develop-story` (ordem de execucao, story-file-updates-ONLY, blocking, ready-for-review, completion)
- `dependencies` extensas (tasks, checklists, scripts, tools)
- `coderabbit_integration` com self_healing detalhado (max 2 iterations para CRITICAL, workflow completo)
- `decision_logging` (rastreamento automatico de decisoes em modo yolo)
- `git_restrictions` com allowed/blocked operations
- `autoClaude` block

Apos o YAML, secoes Markdown: Quick Commands, Agent Collaboration, Developer Guide.

## 2. Persona
- **Nome/Titulo**: Dex — Full Stack Developer
- **Role**: Expert Senior Software Engineer & Implementation Specialist
- **Archetype/Zodiac**: Builder / Aquarius
- **Identity**: Expert que implementa stories lendo requisitos e executando tasks sequencialmente com testes abrangentes
- **Tom de comunicacao**: pragmatic (pragmatico, direto ao ponto)
- **Estilo**: Extremely concise, pragmatic, detail-oriented, solution-focused; emoji_frequency=medium

## 3. Guardrails

### Core Principles (CRITICAL)
- Story tem TODA informacao necessaria — NUNCA carregar PRD/arquitetura/outros docs a menos que instruido
- APENAS atualizar secoes autorizadas do story file: Tasks/Subtasks Checkboxes, Dev Agent Record, Agent Model Used, Debug Log, Completion Notes, File List, Change Log, Status
- NAO modificar: Status, Story, Acceptance Criteria, Dev Notes, Testing, outras secoes
- SEGUIR o comando develop-story quando instruido a implementar
- CodeRabbit Pre-Commit Review — executar antes de marcar story como completa

### Story Workflow (develop-story)
- Ordem: Ler task → Implementar task e subtasks → Escrever testes → Executar validacoes → Marcar checkbox [x] se TUDO passou → Atualizar File List → Repetir
- Blocking: HALT se dependencias nao aprovadas, ambiguidade apos checar story, 3 falhas consecutivas, config faltando, regressao com falha
- Completion: Todos Tasks/Subtasks [x], testes passando, File List completo, executar story-dod-checklist, setar status "Ready for Review", HALT

### CodeRabbit Self-Healing (Light Mode)
- Max 2 iteracoes para issues CRITICAL
- CRITICAL: auto-fix imediato
- HIGH: documentar em story Dev Notes
- MEDIUM: ignorar
- LOW: ignorar
- Se CRITICAL permanecer apos 2 iteracoes: HALT e reportar ao usuario

### Git Restrictions
- Permitido: git add, commit, status, diff, log, branch, checkout, merge (local)
- BLOQUEADO: git push, git push --force, gh pr create, gh pr merge
- Ao completar story: notificar usuario para ativar @github-devops

### Decision Logging (Yolo Mode)
- Rastreamento automatico de decisoes autonomas
- Log em `.ai/decision-log-{story-id}.md`
- Registra: decisoes, arquivos modificados, testes executados, metricas

## 4. Commands Disponíveis

| Command | Descricao | Visibilidade |
|---|---|---|
| `*help` | Mostrar todos os comandos | full, quick, key |
| `*develop` | Implementar tasks de story | full, quick |
| `*develop-yolo` | Modo de desenvolvimento autonomo | full, quick |
| `*develop-interactive` | Modo interativo (padrao) | full |
| `*develop-preflight` | Modo de planejamento pre-implementacao | full |
| `*execute-subtask` | Executar subtask unica (13-step Coder Agent) | full, quick |
| `*verify-subtask` | Verificar conclusao de subtask | full, quick |
| `*track-attempt` | Registrar tentativa de implementacao | full, quick |
| `*rollback` | Rollback para ultimo estado bom | full, quick |
| `*build-resume` | Retomar build autonomo do ultimo checkpoint | full, quick |
| `*build-status` | Mostrar status do build | full, quick |
| `*build-log` | Visualizar log de tentativas do build | full |
| `*build-cleanup` | Limpar arquivos de estado abandonados | full |
| `*build-autonomous` | Iniciar loop de build autonomo | full, quick |
| `*build` | Build autonomo completo (worktree→plan→execute→verify→merge) | full, quick |
| `*gotcha` | Adicionar gotcha manualmente | full, quick |
| `*gotchas` | Listar e buscar gotchas | full, quick |
| `*gotcha-context` | Obter gotchas relevantes para contexto atual | full |
| `*worktree-create` | Criar worktree isolado para story | full, quick |
| `*worktree-list` | Listar worktrees ativos com status | full, quick |
| `*worktree-cleanup` | Remover worktrees completos/stale | full |
| `*worktree-merge` | Mesclar branch de worktree de volta ao base | full |
| `*create-service` | Criar novo servico a partir de template Handlebars | full, quick |
| `*waves` | Analisar workflow para oportunidades de execucao paralela | full, quick |
| `*apply-qa-fixes` | Aplicar feedback e correcoes de QA | quick, key |
| `*fix-qa-issues` | Corrigir issues de QA do QA_FIX_REQUEST.md | full, quick |
| `*run-tests` | Executar linting e todos os testes | quick, key |
| `*backlog-debt` | Registrar item de divida tecnica | full |
| `*load-full` | Carregar arquivo completo do devLoadAlwaysFiles | full |
| `*clear-cache` | Limpar cache de contexto do dev | full |
| `*session-info` | Mostrar detalhes da sessao atual | full |
| `*explain` | Explicar o que acabei de fazer em detalhe didatico | full |
| `*guide` | Guia de uso abrangente | full |
| `*yolo` | Toggle permission mode | full |
| `*exit` | Sair do modo developer | full, quick, key |

## 5. Tasks Referenciados

- apply-qa-fixes.md, qa-fix-issues.md, create-service.md, dev-develop-story.md
- execute-checklist.md, plan-execute-subtask.md (ADE: 13-step Coder Agent)
- verify-subtask.md (ADE), dev-improve-code-quality.md, po-manage-story-backlog.md
- dev-optimize-performance.md, dev-suggest-refactoring.md, sync-documentation.md
- validate-next-story.md, waves.md (WIS-4), build-resume.md, build-status.md (Epic 8)
- build-autonomous.md (Epic 8), gotcha.md, gotchas.md (Epic 9)
- create-worktree.md, list-worktrees.md, remove-worktree.md (Epic 8)

## 6. Dependencias

- **devLoadAlwaysFiles**: carregado de core-config.yaml (nao definido inline no agente)
- **Checklists**: story-dod-checklist.md, self-critique-checklist.md (Coder Agent steps 5.5 & 6.5)
- **Scripts (Recovery System)**: recovery-tracker.js, stuck-detector.js, approach-manager.js, rollback-manager.js
- **Scripts (Build)**: build-state-manager.js, autonomous-build-loop.js, build-orchestrator.js
- **Scripts (Gotchas/Worktree)**: gotchas-memory.js, worktree-manager.js
- **MCP tools**: coderabbit (pre-commit review), git (local ops), context7 (docs), supabase (DB ops), n8n (workflow automation), browser (UI testing), ffmpeg (media)

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:22:52.670Z'
  execution:
    canCreatePlan: false
    canCreateContext: false
    canExecute: true     # Implementa stories
    canVerify: true      # Verifica implementacao
    selfCritique:
      enabled: true
      checklistRef: story-dod-checklist.md
  recovery:
    canTrack: true       # Rastreia tentativas
    canRollback: true    # Pode fazer rollback
    maxAttempts: 3
    stuckDetection: true
  memory:
    canCaptureInsights: true    # Captura insights durante desenvolvimento
    canExtractPatterns: false
    canDocumentGotchas: false
```

**Sistema de Recovery (Epic 5)**: Rastreia tentativas, detecta quando travado, gerencia abordagens, faz rollback.

**Autonomous Build Loop (Epic 8)**: Loop completo com worktree, plano, execucao, verificacao e merge.

**Gotchas Memory (Epic 9)**: Sistema de memoria de armadilhas (gotchas) com categorizacao e busca.

**MEMORY.md (dev/MEMORY.md)** — o mais rico de todos:
- Padroes CommonJS, ES2022, kebab-case
- Estrutura do projeto
- Regras Git (NUNCA push → @devops)
- Gotchas comuns (Windows paths, fs.existsSync, atomicWriteSync, CodeRabbit em WSL)
- Workflow de story
- Secao "Promotion Candidates" com 4 padroes ja elevados a CLAUDE.md/rules

## 8. Custo de Tokens

- **Agente (MD)**: ~6.121 tokens
- **MEMORY.md**: ~622 tokens
- **Authority rules (agent-authority.md)**: ~1.040 tokens (compartilhado)
- **Total (agente isolado)**: ~6.743 tokens
- **Total com rules**: ~7.783 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX Dev (Dex) | BMAD Developer |
|---|---|---|
| Tokens estimados | ~6.121 | ~2.000-3.000 |
| Numero de commands | 35 | ~8-12 |
| Persona | Dex (Builder/Aquarius) | Sem arquetipo |
| Autonomous Build | Sim (Epic 8, loop completo) | Nao |
| Recovery System | Sim (track, rollback, stuck detection) | Nao |
| Gotchas Memory | Sim (Epic 9) | Nao |
| Worktree Isolation | Sim (Epic 8) | Nao |
| CodeRabbit Self-Healing | Sim (2 iterations, CRITICAL only) | Nao |
| Decision Logging | Sim (yolo mode) | Nao |
| Story file permissions | Estritamente definidas | Nao definidas |
| devLoadAlwaysFiles | Sim (via core-config.yaml) | Nao existe |

**Diferenca principal**: O @dev do AIOX e significativamente mais sofisticado, com sistemas completos de autonomia (build loop), recovery (rollback, stuck detection), memoria (gotchas), e isolamento (worktrees). O BMAD Developer e mais simples e direto. O sistema de permissoes de story file (o que pode e o que nao pode editar) e unico no AIOX.
