# FASE 3: Engenharia Reversa Completa — GSD2 (gsd-pi) v2.10.6

## CONTEXTO
Voce esta na pasta `BENCHMARKS/`. O GSD2 e diferente dos outros dois frameworks: **nao e um framework de prompts instalado no projeto** — e uma **aplicacao TypeScript standalone** que controla o Claude Code como subprocesso via Pi SDK.

- **Produto**: GSD2 — "Get Shit Done" v2.10.6
- **Instalacao**: Global npm em `<npm-global>/node_modules/gsd-pi/`
- **Comando de uso**: `gsd` (CLI global)
- **Tecnologia**: TypeScript + Pi SDK (`packages/pi-agent-core/`)
- **Modelo de controle**: External CLI que spawna e controla sessoes Claude Code programaticamente

Se ja existem docs em `reports/gsd2/`, LEIA-OS PRIMEIRO como referencia. Se nao existem, crie do zero.

## REGRAS
- Leia CADA arquivo TypeScript inteiro. Sem achismo.
- O GSD2 e CODIGO REAL, nao prompt engineering. Trate-o como software, nao como framework de LLM.
- Documente o que o CODIGO faz, nao o que o README marketing diz.
- Todos os outputs vao em `reports/gsd2/`
- Use portugues BR.
- **Classificacao obrigatoria**: para cada componente, classifique como CODIGO REAL FUNCIONAL vs STUB vs FEATURE-INCOMPLETA.
- **Caminho base**: `<npm-global>/node_modules/gsd-pi/`

---

## PASSO 1: Inventario Completo

Leia e catalogue:

```
[base]/src/                          → codigo-fonte GSD2 (TypeScript)
[base]/packages/pi-agent-core/       → SDK core que controla Claude
[base]/packages/pi-ai/               → integracao AI
[base]/packages/pi-coding-agent/     → agent de coding
[base]/packages/pi-tui/              → terminal UI
[base]/packages/native/              → bindings nativos
[base]/src/resources/extensions/gsd/ → logica central do GSD2
```

Gere: `reports/gsd2/GSD2-00-inventario.md`
- Arvore completa com contagem de arquivos por diretorio
- Lista de TODOS os .ts com tamanho em linhas e chars
- **Contagem total esperada**: ~163 arquivos .ts em src/, ~239 em packages/ = ~402 total
- **Contagem de linhas**: src/ tem ~56.340 linhas TS; pi-agent-core tem ~1.527 linhas
- Versao confirmada: verificar package.json (esperado: 2.10.6)
- Arquitetura de pacotes: como os packages se relacionam?
- O que e instalado vs o que e executado em runtime?

---

## PASSO 2: CRITICAL — Pi SDK Core (Como o GSD2 Controla o Claude)

Esta e a diferenca fundamental do GSD2. Leia CADA arquivo do pi-agent-core:

### 2.1 — Agent Loop (O Motor Central)
Arquivo: `packages/pi-agent-core/src/agent-loop.ts`

Leia INTEIRO. Documente:
- Como spawna o Claude Code como subprocess?
- Protocolo de comunicacao (stdin/stdout/JSON?)
- Como injeta contexto no inicio da sessao?
- Como le e processa respostas do Claude?
- Como detecta quando o Claude terminou uma tarefa?
- Timeout e retry logic
- Session lifecycle completo

### 2.2 — Agent Principal
Arquivo: `packages/pi-agent-core/src/agent.ts`

- Classe principal — metodos publicos
- Como configura permissoes e ferramentas disponiveis para o Claude?
- Como passa system prompt?
- Mecanismo de tool execution

### 2.3 — Proxy
Arquivo: `packages/pi-agent-core/src/proxy.ts`

- O que intercepta? Por que?

### 2.4 — Types
Arquivo: `packages/pi-agent-core/src/types.ts`

- Schema completo de mensagens
- Tipos de eventos
- Interfaces de configuracao

Gere: `reports/gsd2/GSD2-01-pi-sdk-core.md`
- Diagrama COMPLETO: como o GSD2 controla o Claude (externo -> subprocess -> resultado)
- Comparacao com AIOX (hooks dentro do Claude) e BMAD (commands dentro do Claude)
- Vantagens e desvantagens do controle externo vs interno

---

## PASSO 3: CRITICAL — GSD2 Auto Mode (Autonomia Real)

Esta e a feature principal: execucao automatica de milestones sem intervencao humana.

### 3.1 — Auto Engine
Arquivo: `src/resources/extensions/gsd/auto.ts`

Leia INTEIRO. Documente:
- State machine: quais estados? Quais transicoes?
- Como le o roadmap e deriva slices/milestones?
- Como despacha cada slice para o Claude?
- Stuck detection: quando e como detecta que o Claude travou?
- Retry logic: quantas tentativas? O que muda na re-tentativa?
- Auto-advance: como avanca para proximo milestone automaticamente?
- Reassessment automatico: quando e como reavalia o roadmap?

### 3.2 — Roadmap Slices
Arquivo: `src/resources/extensions/gsd/roadmap-slices.ts`

- Como parseia ROADMAP.md?
- Como deriva slices a partir do roadmap?
- Como gerencia dependencias entre slices?

### 3.3 — State Management
Arquivo: `src/resources/extensions/gsd/state.ts`

- Schema completo do estado em `.gsd/`
- O que e persistido? (lock files, sessao, progresso)
- Como resume de estado anterior?
- Locking mechanism para evitar execucoes paralelas

### 3.4 — Crash Recovery
Arquivo: `src/resources/extensions/gsd/crash-recovery.ts`

- Detecta sessoes mortas como?
- Session forensics — o que analisa?
- Como recomeca de onde parou?

### 3.5 — Session Forensics
Arquivo: `src/resources/extensions/gsd/session-forensics.ts`

- O que analisa numa sessao crasha?
- Como determina ponto de retomada?

### 3.6 — Dispatch Guard
Arquivo: `src/resources/extensions/gsd/dispatch-guard.ts`

- O que valida antes de despachar uma tarefa?
- Previne loops infinitos como?

### 3.7 — Unit Runtime
Arquivo: `src/resources/extensions/gsd/unit-runtime.ts`

- Como executa uma unidade de trabalho isolada?
- Sessao fresca por unidade ou compartilhada?

Gere: `reports/gsd2/GSD2-02-auto-mode.md`
- Fluxo completo do auto mode: inicio -> milestone -> slices -> execucao -> verificacao -> next milestone
- O que e REAL vs ASPIRACIONAL
- Comparacao com ADE do AIOX V5 e com autonomia do BMAD

---

## PASSO 4: Git Automation Real

O GSD2 tem git automation programatica (nao prompt-based).

### 4.1 — Git Service
Arquivo: `src/resources/extensions/gsd/git-service.ts`

Leia INTEIRO. Documente:
- Quais operacoes git executa?
- Branch strategy: como nomeia branches por milestone/slice?
- Squash merge: como implementa?
- Worktree management: como isola trabalho?
- Commit strategy: automatico ou controlado?

### 4.2 — Worktree
Arquivo: `src/resources/extensions/gsd/worktree.ts`
Arquivo: `src/resources/extensions/gsd/worktree-manager.ts`

- Como cria/destroi worktrees?
- Isolamento por slice?

Gere: `reports/gsd2/GSD2-03-git-automation.md`
- Comparacao: GSD2 (programatico) vs AIOX (prompt-based) vs BMAD (sem automacao git)

---

## PASSO 5: Context Injection e Prompt Loading

O GSD2 injeta contexto programaticamente, sem hooks no Claude Code.

### 5.1 — Prompt Loader
Arquivo: `src/resources/extensions/gsd/prompt-loader.ts`

- Como constroi o prompt de dispatch?
- Quais arquivos injeta no contexto?
- Token management: ha limite? Como prioriza?

### 5.2 — Files Management
Arquivo: `src/resources/extensions/gsd/files.ts`

- Como determina quais arquivos sao relevantes para uma tarefa?
- Como le e serializa o conteudo para o Claude?

### 5.3 — Workspace Index
Arquivo: `src/resources/extensions/gsd/workspace-index.ts`

- Como indexa o projeto?
- Como encontra arquivos relevantes?

### 5.4 — Skill Discovery
Arquivo: `src/resources/extensions/gsd/skill-discovery.ts`

- Como detecta skills relevantes automaticamente?
- O que sao "skills" no contexto do GSD2?

Gere: `reports/gsd2/GSD2-04-context-injection.md`
- Comparacao: GSD2 (inject antes de spawnar sessao) vs AIOX Synapse (inject via hook per-prompt) vs BMAD (sem inject, so slash commands)

---

## PASSO 6: Observabilidade e Metricas

### 6.1 — Metrics
Arquivo: `src/resources/extensions/gsd/metrics.ts`

- O que rastreia? (tokens, custo, tempo, unidades)
- Como persiste metricas?
- Dashboard de custo: como calcula projecao?

### 6.2 — Activity Log
Arquivo: `src/resources/extensions/gsd/activity-log.ts`

- Schema do log
- O que registra por evento?
- Prune strategy?

### 6.3 — Dashboard Overlay
Arquivo: `src/resources/extensions/gsd/dashboard-overlay.ts`

- O que mostra no terminal durante execucao?
- Informacoes em tempo real?

Gere: `reports/gsd2/GSD2-05-observabilidade.md`
- Comparacao: GSD2 (metricas programaticas em TS) vs AIOX (metricas via hooks JS) vs BMAD (sem metricas)

---

## PASSO 7: Comandos e Fluxo do Usuario

### 7.1 — Commands
Arquivo: `src/resources/extensions/gsd/commands.ts`

Leia INTEIRO. Documente:
- Lista COMPLETA de comandos disponíveis (`/gsd *`)
- Para cada comando: o que faz, parametros, pre-condicoes
- Fluxo: usuario roda `/gsd auto` -> o que acontece passo a passo?

### 7.2 — Guided Flow
Arquivo: `src/resources/extensions/gsd/guided-flow.ts`

- Como guia usuario na configuracao inicial?
- Perguntas que faz?
- O que gera?

### 7.3 — Migrate
Diretorio: `src/resources/extensions/gsd/migrate/`

- Como migra projetos GSD v1 para v2?
- O que muda entre as versoes?

Gere: `reports/gsd2/GSD2-06-comandos-fluxo.md`
- Tabela completa de comandos
- Fluxo tipico: do zero a primeiro milestone executado

---

## PASSO 8: Extensoes e Ecossistema

### 8.1 — Extensoes Disponiveis
Diretorio: `src/resources/extensions/`

Catalogue TODAS as extensoes alem do GSD:
- browser-tools, async-jobs, bg-shell, context7, google-search, etc.
- O que cada extensao adiciona?
- Sao opcionais ou sempre ativas?

### 8.2 — Packages Overview
Para cada package em `packages/`:
- `pi-ai/` — o que abstrai?
- `pi-coding-agent/` — como usa o pi-agent-core?
- `pi-tui/` — que UI oferece?
- `native/` — que bindings nativos usa?

Gere: `reports/gsd2/GSD2-07-ecossistema.md`

---

## PASSO 9: Topologia Completa e Fluxos

Gere: `reports/gsd2/GSD2-08-topologia-fluxos.md`

Conteudo:
- Diagrama de TOPOLOGIA: camadas do sistema (CLI -> Pi SDK -> Agent Loop -> Claude subprocess -> filesystem)
- Fluxo 1: `gsd` basico (usuario roda o GSD, sem auto)
- Fluxo 2: `gsd auto` — autonomia completa do inicio ao fim
- Fluxo 3: Recovery apos crash
- Fluxo 4: Git automation (branch -> commit -> merge)
- Fluxo 5: Sessao fresca por slice (como limpa contexto entre unidades)
- Token cost: como o GSD2 gerencia tokens (fresco por sessao vs acumulado)
- Latencia: overhead de spawnar subprocesso vs hook inline

---

## PASSO 10: Sintese — Posicionamento do GSD2

Gere: `reports/gsd2/GSD2-09-posicionamento.md`

Conteudo:
- **Proposta unica de valor**: o que o GSD2 oferece que NENHUM dos outros dois oferece?
- **O que o GSD2 NAO oferece** que AIOX V5 e BMAD oferecem (agentes especializados, prompt engineering, TEA, etc.)
- Classificacao de TODO o codigo: % REAL vs STUB vs FEATURE-INCOMPLETA
- Para quais cenarios o GSD2 e a melhor escolha?
- Para quais cenarios e a pior escolha?
- **Comparacao dos 3 modelos de controle**:
  - BMAD: slash command -> workflow.xml -> progressive disclosure (DENTRO do Claude, orquestrado pelo LLM)
  - AIOX V5: hooks JS -> synapse layers -> ADE pipeline (DENTRO do Claude, com automacao JS)
  - GSD2: CLI TypeScript -> Pi SDK -> Claude subprocess (FORA do Claude, controle programatico total)
