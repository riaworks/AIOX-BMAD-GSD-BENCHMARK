# GSD2-07 — Ecossistema: Packages, Extensões e Comparações
**gsd-pi v2.10.6 · Engenharia Reversa · 2026-03-13**

---

## 1. Catálogo Completo de Extensões

O GSD possui **18 extensões** (contando gsd como 1 extensão principal). Todas residem em `src/resources/extensions/`. Cada extensão é um arquivo `.ts` ou diretório com `index.ts` que exporta uma função `default(pi: ExtensionAPI)`.

### 1.1 Tabela Geral de Extensões

| Extensão | Tipo | Status | Classificação | Ferramentas LLM | Comandos Slash |
|----------|------|--------|---------------|-----------------|----------------|
| `gsd` | Diretório (81 .ts) | Obrigatória | REAL — núcleo do produto | sim (via hooks) | /gsd, /gsd auto, /gsd status, /gsd stop |
| `ask-user-questions` | Arquivo único | Obrigatória | REAL — UI de perguntas | `ask_user_questions` | — |
| `get-secrets-from-user` | Arquivo único | Obrigatória | REAL — coleta segura | `get_secrets_from_user` | — |
| `bg-shell` | Diretório (1 .ts) | Obrigatória | REAL — avançada | `bg_shell` | /bg |
| `async-jobs` | Diretório (5 .ts) | Obrigatória | REAL | `async_bash`, `await_job`, `cancel_job` | /jobs |
| `subagent` | Diretório (3 .ts) | Obrigatória | REAL — paralelo | `delegate` | — |
| `search-the-web` | Diretório (10 .ts) | Obrigatória | REAL | `search-the-web`, `fetch_page`, `search_and_read` | /search-provider |
| `ttsr` | Diretório (3 .ts) | Obrigatória | REAL — guardrail | — (hooks apenas) | — |
| `slash-commands` | Diretório (5 .ts) | Obrigatória | REAL — meta | — | /create-slash-command, /create-extension, /audit, /clear |
| `browser-tools` | Diretório (17 .ts) | Opcional | REAL — pesado | ~20 ferramentas browser | — |
| `context7` | Arquivo único | Opcional | REAL | `resolve_library`, `get_library_docs` | — |
| `google-search` | Arquivo único | Opcional | REAL | `google_search` | — |
| `mac-tools` | Arquivo único | Opcional (macOS) | REAL — Swift CLI | ~10 ferramentas macOS | — |
| `mcporter` | Arquivo único | Opcional | REAL (requer mcporter global) | `mcp_servers`, `mcp_discover`, `mcp_call` | — |
| `remote-questions` | Diretório (8 .ts) | Opcional | REAL (requer Slack/Discord) | — (integrado em ask-user-questions) | /remote |
| `search-the-web` sub: native search | Parte do index | Opcional (Anthropic) | REAL — nativo Anthropic | (injeta `web_search_20250305`) | — |
| `ttsr` | Diretório | Opcional (config) | REAL — guardrail | — | — |
| `universal-config` | Diretório (7 .ts) | Opcional | REAL | `discover_configs` | /configs |
| `voice` | Arquivo único | Opcional (macOS) | REAL — Swift | — (input de voz) | — |

---

## 2. Análise Detalhada de Cada Extensão

### 2.1 gsd — Extensão Principal (OBRIGATÓRIA)

**Localização:** `src/resources/extensions/gsd/`
**Tamanho:** ~81 arquivos .ts, ~20.000 linhas
**Classificação:** REAL — é o produto em si

Esta é a extensão que transforma o `pi-coding-agent` genérico no produto GSD. Registra hooks e comandos que implementam toda a gestão de projeto.

**Componentes principais:**

| Arquivo | Papel |
|---------|-------|
| `index.ts` (674 linhas) | Entry point: registra hooks `before_agent_start`, `agent_end`, `session_before_compact`. Orquestra todos os módulos. |
| `auto.ts` (2.959 linhas) | Loop autônomo `/gsd auto`: gerencia sessões autônomas, avança milestones automaticamente |
| `commands.ts` (528 linhas) | Registra o comando `/gsd` e suas subações |
| `guided-flow.ts` (866 linhas) | Fluxo guiado de criação de projetos e milestones |
| `git-service.ts` (770 linhas) | Abstração de operações git (commits, branches, diff) |
| `files.ts` (824 linhas) | Leitura/escrita de arquivos GSD (.gsd format, continue.md, summary.md) |
| `preferences.ts` (745 linhas) | Gerenciamento de preferências do usuário, skills do projeto |
| `doctor.ts` (709 linhas) | Diagnóstico e validação do projeto GSD |
| `state.ts` (460 linhas) | Estado derivado do projeto (milestone atual, status, etc.) |
| `dashboard-overlay.ts` (521 linhas) | Overlay visual no TUI com progresso |
| `worktree-command.ts` (845 linhas) | Gestão de git worktrees para desenvolvimento paralelo |
| `worktree-manager.ts` (392 linhas) | Lógica de criação/remoção de worktrees |
| `session-forensics.ts` (500 linhas) | Análise forense de sessões anteriores |
| `metrics.ts` (374 linhas) | Coleta e armazenamento de métricas de uso e custo |
| `observability-validator.ts` (408 linhas) | Validação de observabilidade do projeto |
| `migrate/` | Migração de projetos de versões anteriores do GSD |
| `paths.ts` (308 linhas) | Resolução de caminhos para arquivos GSD |

**Hooks registrados:**
- `before_agent_start`: Injeta contexto GSD no system prompt (roadmap, milestone atual, preferências, skills)
- `agent_end`: Avança o loop autônomo após cada turn
- `session_before_compact`: Salva `continue.md` ou bloqueia compaction durante auto-mode

**Comandos registrados:**
- `/gsd` — wizard contextual
- `/gsd auto` — inicia modo autônomo
- `/gsd stop` — para auto-mode graciosamente
- `/gsd status` — dashboard de progresso
- `/gsd worktree` — gestão de worktrees

---

### 2.2 ask-user-questions (OBRIGATÓRIA)

**Localização:** `src/resources/extensions/ask-user-questions.ts` (289 linhas)
**Classificação:** REAL — ferramenta de UI bem implementada

Expõe a ferramenta `ask_user_questions` ao LLM. Baseada no design do OpenAI Codex.

**Funcionalidade:**
- Apresenta 1-3 perguntas ao usuário com 2-3 opções cada
- Suporta single-select (padrão) e multi-select (`allowMultiple: true`)
- Adiciona automaticamente "None of the above" para single-select
- Integra com `remote-questions` (se configurado): envia perguntas via Slack/Discord
- UI implementada via `shared/interview-ui.ts`

**Ferramenta:** `ask_user_questions`
**Parâmetros:** `questions[]` com `id`, `header`, `question`, `options[]`, `allowMultiple?`

---

### 2.3 get-secrets-from-user (OBRIGATÓRIA)

**Localização:** `src/resources/extensions/get-secrets-from-user.ts` (625 linhas)
**Classificação:** REAL — coleta segura de secrets com UI mascarada

Expõe `get_secrets_from_user`. Coleta secrets via input mascarado no TUI e aplica em destinos configurados.

**Funcionalidade:**
- UI página-por-página com input mascarado (caracteres exibidos como `****`)
- Destinos suportados: `.env` (local), Vercel (`vercel env add`), Convex (`convex env set`)
- Detecção automática do destino baseada no projeto
- Pode carregar lista de secrets necessários do `SecretsManifest` (arquivo GSD)
- Usa `pi.exec()` para operações de CLI (sem deps externas além de Node.js)

**Ferramenta:** `get_secrets_from_user`

---

### 2.4 bg-shell — Background Shell v2 (OBRIGATÓRIA)

**Localização:** `src/resources/extensions/bg-shell/index.ts` (3.135 linhas)
**Classificação:** REAL — extensão sofisticada de gerenciamento de processos

A extensão mais densa do GSD (excluindo o núcleo). Gerencia processos em background com capacidades avançadas.

**Funcionalidade:**
- **Multi-tier output**: digest (~30 tokens) → highlights → raw (contexto completo)
- **Readiness detection**: sondagem de porta, matching de padrão, auto-classificação
- **Process lifecycle events**: starting → ready → error → exited
- **Output diffing & dedup**: detecta novos erros vs. ruído repetido
- **Process groups**: gerencia processos relacionados como unidade
- **Cross-session persistence**: sobrevive a resets de contexto
- **Expect-style interactions**: `send_and_wait` para CLIs interativos
- **Context injection**: alertas proativos para crashes e mudanças de estado
- **Windows VT Input**: restaura flag `ENABLE_VIRTUAL_TERMINAL_INPUT` após subprocessos (via koffi)

**Ferramenta:** `bg_shell` com subcomandos: `start`, `output`, `digest`, `wait_for_ready`, `send`, `send_and_wait`, `run`, `signal`, `list`, `kill`, `restart`, `group_status`

**Comando:** `/bg` — overlay interativo de gerenciador de processos

---

### 2.5 async-jobs (OBRIGATÓRIA)

**Localização:** `src/resources/extensions/async-jobs/` (5 arquivos, ~730 linhas)
**Classificação:** REAL

Execução de comandos bash em background com retorno imediato de job ID.

**Funcionalidade:**
- Agente recebe job ID imediatamente e continua trabalhando
- Resultados entregues via mensagens follow-up quando jobs completam
- Manager destruído no `session_shutdown`

**Ferramentas:** `async_bash`, `await_job`, `cancel_job`
**Comando:** `/jobs` — lista jobs em execução e recentes

---

### 2.6 subagent (OBRIGATÓRIA)

**Localização:** `src/resources/extensions/subagent/` (3 arquivos: index.ts 1071, isolation.ts 498, agents.ts 126)
**Classificação:** REAL — arquitetura de multi-agente real

Delega tarefas para agentes especializados, cada um em processo `pi` isolado com contexto próprio.

**Funcionalidade:**
- **Três modos**:
  - Single: `{ agent: "name", task: "..." }` — um agente
  - Parallel: `{ tasks: [...] }` — até 8 tarefas, 4 em paralelo
  - Chain: `{ chain: [...] }` — agentes em sequência com resultado do anterior
- Descoberta de agentes em `.gsd/agents/` e `src/resources/agents/` (researcher, scout, worker)
- **Isolamento**: suporte a workdir isolado, clone de repo, patch delta
- Usa JSON mode para capturar output estruturado dos subagentes
- Exibe métricas de tokens/custo por subagente no TUI

**Ferramenta:** `delegate`
**Agentes built-in:** researcher.md, scout.md, worker.md

---

### 2.7 search-the-web v4 (OBRIGATÓRIA)

**Localização:** `src/resources/extensions/search-the-web/` (10 arquivos, ~2.400 linhas)
**Classificação:** REAL — implementação completa e sofisticada

Busca web com múltiplos provedores e fallback inteligente.

**Ferramentas:**
- `search-the-web`: busca rica (Brave API) com snippets, filtros de data, scoping de domínio, summarizer AI, formato compacto
- `fetch_page`: extrai markdown de qualquer URL via Jina Reader com suporte a offset, CSS selector, content-type
- `search_and_read`: Brave LLM Context API — busca + extração de conteúdo em uma chamada

**v4 — Funcionalidade especial (Anthropic nativo):**
- Quando usando provedor Anthropic **sem** BRAVE_API_KEY: injeta `web_search_20250305` server-side tool via `before_provider_request`
- Busca cobrada via API Anthropic ($0.01/busca) sem key externa
- Ferramentas Brave são desabilitadas automaticamente neste modo

**Variáveis de ambiente:**
- `BRAVE_API_KEY` — opcional com Anthropic, obrigatório com outros provedores
- `JINA_API_KEY` — opcional (rate limits maiores)

**Comando:** `/search-provider` — configura provedor de busca

---

### 2.8 ttsr — Time Traveling Stream Rules (OBRIGATÓRIA)

**Localização:** `src/resources/extensions/ttsr/` (3 arquivos: index.ts 163, ttsr-manager.ts 430, rule-loader.ts 121)
**Classificação:** REAL — guardrail de streaming sem custo de contexto

Sistema de guardrails que monitora output em streaming contra padrões regex. **Custo zero de contexto** até que uma regra dispare.

**Funcionalidade:**
- Regras carregadas de arquivos `.ttsr` no diretório do projeto
- Monitoramento de streaming em tempo real (text, thinking, toolcall deltas)
- Em match: aborta stream, injeta regra como system reminder, força retry
- Regras têm escopo: text, thinking, tool (por nome e path de arquivo)
- Compilação nativa via `@gsd/native` (`ttsrCompileRules`)

**Hooks:**
- `session_start`: carrega regras
- `turn_start`: reseta buffers
- `message_update`: checa delta contra regras, aborta em match
- `turn_end`: incrementa contador de mensagens
- `agent_end`: injeta violação pendente via `sendMessage`

---

### 2.9 slash-commands (OBRIGATÓRIA)

**Localização:** `src/resources/extensions/slash-commands/` (5 arquivos)
**Classificação:** REAL — meta-extensão para criação de comandos e extensões

**Comandos registrados:**
- `/create-slash-command` — cria um novo slash command no projeto
- `/create-extension` — cria uma nova extensão TypeScript
- `/audit` — audita slash commands existentes (encontra conflitos, etc.)
- `/clear` — limpa contexto da sessão

---

### 2.10 browser-tools (OPCIONAL — requer playwright)

**Localização:** `src/resources/extensions/browser-tools/` (17 arquivos, ~7.000 linhas)
**Classificação:** REAL — automação browser completa via Playwright

Integração Playwright com ~20 ferramentas organizadas em categorias.

**Categorias de ferramentas:**
- **navigation**: navegar, voltar, avançar
- **screenshot**: capturar tela
- **interaction**: clicar, digitar, arrastar, hover
- **inspection**: inspecionar DOM, acessibilidade
- **session**: gerenciar sessão browser
- **assertions**: verificar estado da página
- **refs**: referências a elementos por snapshot
- **wait**: aguardar eventos/condições
- **pages**: gerenciar múltiplas abas
- **forms**: preencher formulários
- **intent**: ações de alto nível baseadas em intenção

**Arquitetura interna:**
- `state.ts`: estado global do browser
- `lifecycle.ts`: open/close/navegação
- `capture.ts`: captura de estado compacto
- `settle.ts`: aguarda mutações DOM
- `refs.ts`: sistema de referências versionadas
- `evaluate-helpers.ts`: helpers para execução JS

---

### 2.11 context7 (OPCIONAL)

**Localização:** `src/resources/extensions/context7/index.ts` (428 linhas)
**Classificação:** REAL — substitui o MCP server context7 com extensão nativa

Fornece documentação de bibliotecas via API context7.com. Implementação nativa que substitui o MCP server externo.

**Ferramentas:**
- `resolve_library`: busca biblioteca por nome, retorna candidatos com metadados
- `get_library_docs`: busca docs por ID, com query/topic opcional e budget de tokens

**Funcionalidades:**
- Autenticação via `CONTEXT7_API_KEY` (opcional, aumenta rate limits)
- Cache in-session de resultados de busca e páginas de docs
- Smart token budgeting: padrão 5000, configurável por chamada, máximo 10000
- Renderização TUI customizada

---

### 2.12 google-search (OPCIONAL — requer GEMINI_API_KEY)

**Localização:** `src/resources/extensions/google-search/index.ts` (336 linhas)
**Classificação:** REAL

Busca web usando grounding do Google via Gemini Flash.

**Funcionamento:**
- Envia queries ao Gemini com `googleSearch: {}` habilitado
- Gemini realiza buscas Google internamente, sintetiza resposta
- Retorna resposta + URLs de fontes do grounding metadata

**Ferramenta:** `google_search`
**Requer:** `GEMINI_API_KEY`
**Modelo configurável:** `GEMINI_SEARCH_MODEL` (padrão: `gemini-2.5-flash`)

---

### 2.13 mac-tools (OPCIONAL — macOS apenas)

**Localização:** `src/resources/extensions/mac-tools/index.ts` (852 linhas)
**Classificação:** REAL — Swift CLI compilado on-demand

Automação macOS via Swift CLI que usa Accessibility APIs, NSWorkspace, CGWindowList.

**Arquitetura:**
- TypeScript invoca CLI Swift (`swift-cli/`) por comando via `execFileSync`
- Protocolo JSON: stdin `{ command, params }` → stdout `{ success, data?, error? }`
- Cache baseado em mtime: recompila Swift apenas quando fontes mudam
- Todo output debug Swift vai para stderr; apenas JSON no stdout

**Ferramentas incluem:** listar janelas, capturar texto via acessibilidade, interagir com aplicações, etc.

---

### 2.14 mcporter (OPCIONAL — requer `mcporter` global)

**Localização:** `src/resources/extensions/mcporter/index.ts` (429 linhas)
**Classificação:** REAL — bridge preguiçosa para servidores MCP

Integração lazy com todos os servidores MCP configurados no sistema (Claude Desktop, Cursor, VS Code, etc.).

**Funcionamento:**
- Uso próximo-zero de tokens até que o agente precise de uma ferramenta MCP
- Descobre servidores MCP configurados em `~/.config/mcporter/`, `~/.claude/`, `~/.cursor/`, etc.

**Ferramentas:**
- `mcp_servers`: lista servidores MCP disponíveis (cacheado após primeira chamada)
- `mcp_discover`: obtém assinaturas de ferramentas de um servidor específico
- `mcp_call`: chama uma ferramenta em um servidor MCP

**Requer:** `npm i -g mcporter` (pacote externo)

---

### 2.15 remote-questions (OPCIONAL — requer Slack ou Discord)

**Localização:** `src/resources/extensions/remote-questions/` (8 arquivos)
**Classificação:** REAL — integração de comunicação remota

Extensão de `ask-user-questions` que envia perguntas para Slack/Discord quando o agente precisa de input humano.

**Tipos:** `RemoteChannel = "slack" | "discord"`
**Funcionamento:**
- Manager recebe perguntas, cria prompt, envia via adapter (Slack/Discord)
- Polling até resposta ou timeout
- Persiste registros em `.gsd/remote-questions/`
- Integrado automaticamente em `ask-user-questions` se configurado

**Requer:** Tokens de bot Slack ou Discord configurados

---

### 2.16 universal-config (OPCIONAL)

**Localização:** `src/resources/extensions/universal-config/` (7 arquivos)
**Classificação:** REAL — descoberta de configurações de ferramentas AI

Detecta e exibe configurações de 8 ferramentas AI no projeto do usuário.

**Ferramentas detectadas:** Claude Code, Cursor, Windsurf, Gemini CLI, Codex, Cline, GitHub Copilot, VS Code

**O que descobre:** servidores MCP, regras/instruções, arquivos de contexto, configurações

**Ferramenta:** `discover_configs`
**Comando:** `/configs`
**Read-only:** nunca modifica arquivos de configuração de outras ferramentas

---

### 2.17 voice (OPCIONAL — macOS apenas)

**Localização:** `src/resources/extensions/voice/index.ts` (195 linhas)
**Classificação:** REAL — apenas macOS, compila Swift em runtime

Reconhecimento de voz para input no TUI. Compila `speech-recognizer.swift` na primeira execução usando frameworks Speech e AVFoundation do macOS.

**Comportamento:** retorna imediatamente em sistemas não-macOS (`process.platform !== "darwin"`).

---

## 3. Análise Detalhada de Cada Package

### 3.1 @gsd/pi-ai (v0.57.1)

**Origem:** Vendorizado de `pi-mono` (projeto de Mario Zechner)
**Arquivo principal:** `src/providers/` + `src/models.generated.ts`

**Propósito:** Abstração unificada para todos os provedores LLM.

#### Provedores implementados

| Provider | Arquivo | Linhas | Nota |
|----------|---------|--------|------|
| Anthropic (Claude) | `providers/anthropic.ts` | 926 | Principal provedor |
| Google AI (Gemini) | `providers/google.ts` | 455 | API direta |
| Google Gemini CLI | `providers/google-gemini-cli.ts` | 967 | OAuth flow especial |
| Google Vertex AI | `providers/google-vertex.ts` | 485 | Enterprise |
| OpenAI (Responses API) | `providers/openai-responses.ts` | 262 | API moderna |
| OpenAI (Completions) | `providers/openai-completions.ts` | 820 | API legada |
| OpenAI Codex | `providers/openai-codex-responses.ts` | 875 | Codex específico |
| Azure OpenAI | `providers/azure-openai-responses.ts` | 259 | Azure endpoint |
| Amazon Bedrock | `providers/amazon-bedrock.ts` | 751 | AWS |
| Mistral | `providers/mistral.ts` | 582 | Mistral AI |
| GitHub Copilot | via headers + oauth | — | OAuth flow |

#### Fluxos OAuth implementados

| Provider | Arquivo | Linhas |
|----------|---------|--------|
| Google Gemini CLI | `utils/oauth/google-gemini-cli.ts` | 599 |
| Google Antigravity | `utils/oauth/google-antigravity.ts` | 457 |
| OpenAI Codex | `utils/oauth/openai-codex.ts` | 455 |
| GitHub Copilot | `utils/oauth/github-copilot.ts` | 381 |
| Anthropic | `utils/oauth/anthropic.ts` | 138 |

#### models.generated.ts
O arquivo com 13.387 linhas contém o catálogo completo de modelos suportados — gerado automaticamente. Inclui configurações de contexto, preços, capacidades (thinking, vision, etc.) para cada modelo de cada provedor.

**O que o GSD usa de pi-ai:**
- `streamSimple()` — chamada principal ao LLM
- `getModel()` — resolução de modelos por ID
- Tipos: `Message`, `Model`, `Transport`, `ThinkingBudgets`
- Provedores: principalmente Anthropic, mas configurável

---

### 3.2 @gsd/pi-agent-core (v0.57.1)

**Origem:** Vendorizado de `pi-mono`
**Arquivos:** apenas 5 (568 + 417 + 340 + 194 + 8 linhas)

**Propósito:** Loop de agente genérico. Não inclui ferramentas de código — apenas o mecanismo de orquestração LLM → ferramentas → LLM.

#### Componentes

| Arquivo | Responsabilidade |
|---------|-----------------|
| `agent.ts` | Classe `Agent`: inicializa state, chama `agentLoop`, expõe eventos |
| `agent-loop.ts` | `agentLoop()`: loop LLM → tool calls → resultados → repete |
| `proxy.ts` | Proxy de ferramentas para subagentes (JSON-RPC over stdin/stdout) |
| `types.ts` | Tipos: `AgentTool`, `AgentState`, `AgentEvent`, `AgentContext`, `ThinkingLevel` |

**Interface principal:**
```typescript
new Agent({
    stream: (messages, options) => AsyncIterable<AgentEvent>,
    tools: AgentTool[],
    systemPrompt: string,
    // ...
})
```

**O que o GSD usa de pi-agent-core:**
- `AgentToolResult` (tipo de resultado de ferramenta)
- `AgentMessage` (tipo de mensagem do agente)
- Para o subagent: `AgentContext`, `AgentState`
- O pi-coding-agent usa o loop diretamente via `AgentSession`

---

### 3.3 @gsd/pi-coding-agent (v0.57.1)

**Origem:** Vendorizado de `pi-mono`
**Arquivos:** ~113 arquivos .ts

**Propósito:** O motor central — sessões, ferramentas de código, sistema de extensões, LSP, TUI interativo.

#### Subsistemas principais

| Subsistema | Arquivos | Responsabilidade |
|------------|---------|-----------------|
| `AgentSession` | `core/agent-session.ts` (3127 linhas) | Orquestra sessão: model, tools, extensions, compaction, events |
| `SessionManager` | `core/session-manager.ts` (1526 linhas) | Persistência de sessões em SQLite |
| `SettingsManager` | `core/settings-manager.ts` (1013 linhas) | Configurações do agente (YAML/JSON) |
| `PackageManager` | `core/package-manager.ts` (1794 linhas) | Download e instalação de extensões/skills |
| `ResourceLoader` | `core/resource-loader.ts` (868 linhas) | Carrega skills, prompts, temas |
| `ModelRegistry` | `core/model-registry.ts` (696 linhas) | Registro de modelos disponíveis |
| `ModelResolver` | `core/model-resolver.ts` (606 linhas) | Resolução de modelo por perfil/custo |
| `AuthStorage` | `core/auth-storage.ts` (719 linhas) | Armazenamento de credenciais OAuth |
| `ExtensionLoader` | `core/extensions/loader.ts` (557 linhas) | Carrega extensões via jiti |
| `ExtensionRunner` | `core/extensions/runner.ts` (884 linhas) | Executa hooks de extensão |
| `LSP` | `core/lsp/` (8 arquivos) | Language Server Protocol para completions |
| `Compaction` | `core/compaction/` (4 arquivos) | Sumarização de contexto quando fica longo |
| **Ferramentas** | `core/tools/` (14 arquivos) | bash, edit, read, write, grep, find, ls, hashline |
| **Modos** | `modes/` (~30 arquivos) | Interactive (TUI), RPC (JSON-RPC), Print |

#### Sistema de Extensões

A API `ExtensionAPI` (definida em `core/extensions/types.ts`, 1413 linhas) expõe:

```typescript
pi.registerTool({ name, execute, renderCall, renderResult, ... })
pi.registerCommand(name, { handler })
pi.on(event, handler)  // hooks de lifecycle
pi.sendMessage({ content, customType }, { deliverAs, triggerTurn })
pi.exec(command, options)
```

**Eventos de lifecycle disponíveis:**
- `session_start` / `session_shutdown` / `session_switch`
- `before_agent_start` / `agent_end` / `agent_start`
- `turn_start` / `turn_end`
- `message_update` (streaming delta)
- `before_provider_request` (interceptar chamadas LLM)
- `context` (injetar contexto adicional)
- `tool_call` / `tool_result`
- `user_bash` / `bash_tool_call`
- `input` (interceptar input do usuário)
- `session_before_compact` / `session_compact`
- `session_before_fork` / `session_fork`
- `session_before_tree` / `session_tree`
- `resources_discover` (descoberta de recursos)

**O que o GSD usa de pi-coding-agent:**
- `ExtensionAPI` — interface principal de extensão
- `createBashTool`, `createWriteTool`, `createReadTool`, `createEditTool` — ferramentas de código
- `formatSkillsForPrompt`, `loadSkills` — sistema de skills
- `SettingsManager` — configurações
- `AgentSession` — orquestração de sessão
- `truncateHead`, `DEFAULT_MAX_BYTES`, `DEFAULT_MAX_LINES` — formatação de output
- `getMarkdownTheme`, `Theme` — temas TUI
- `getShellConfig`, `sanitizeCommand` — utilitários de shell
- Tipos: `ExtensionAPI`, `ExtensionContext`, `ExtensionCommandContext`

#### Sistema de Ferramentas Nativas (Hashline)

Mecanismo interessante: as ferramentas `edit` e `read` usam um sistema de "hashlines" para endereçar linhas de arquivo. Em vez de usar números de linha (instáveis), usa hashes de conteúdo para localizar exatamente onde fazer edições.

```
core/tools/hashline.ts (525 linhas)
core/tools/hashline-edit.ts (318 linhas)
core/tools/hashline-read.ts (196 linhas)
```

---

### 3.4 @gsd/pi-tui (v0.57.1)

**Origem:** Vendorizado de `pi-mono`
**Arquivos:** 24 arquivos .ts

**Propósito:** Biblioteca TUI completa para terminal.

#### Componentes principais

| Componente | Arquivo | Linhas | Descrição |
|------------|---------|--------|-----------|
| `TUI` | `tui.ts` | 1.187 | Engine de renderização TUI com overlays, containers, foco |
| `Editor` | `components/editor.ts` | 2.035 | Editor de texto com syntax highlight, undo/redo, seleção |
| `keys.ts` | `keys.ts` | 1.255 | Parsing de teclas, protocolo Kitty, Key IDs |
| `Markdown` | `components/markdown.ts` | 806 | Renderização Markdown no terminal |
| `Input` | `components/input.ts` | 521 | Input de linha única |
| `SelectList` | `components/select-list.ts` | 188 | Lista de seleção com fuzzy |
| `autocomplete.ts` | `autocomplete.ts` | 641 | Autocompletar com fuzzy matching |
| Terminal Images | `terminal-image.ts` | 255 | Protocolo Kitty/iTerm2 para imagens |
| `StdinBuffer` | `stdin-buffer.ts` | 386 | Buffer de stdin para batch input |

**O que o GSD usa de pi-tui:**
- `Text`, `Container`, `Markdown` — renderização TUI
- `Key`, `matchesKey`, `isKeyRelease` — handling de teclas
- `truncateToWidth`, `visibleWidth` — medição de texto ANSI
- `TUI` — engine de UI
- `Editor` — editor de código integrado
- `SelectList`, `SettingsList` — componentes de lista

---

### 3.5 @gsd/native (v0.1.0)

**Origem:** Proprietário GSD — bindings Rust via N-API
**Arquivos:** 33 arquivos .ts (wrappers) + binário `.node` compilado em Rust

**Propósito:** Performance nativa para operações críticas que seriam lentas em JS puro.

#### Módulos Rust expostos

| Módulo | Tecnologia Rust | Performance |
|--------|----------------|-------------|
| `grep` | ripgrep | Busca de conteúdo extremamente rápida |
| `glob` | ignore crate + cache | Discovery de arquivos com cache de scan |
| `highlight` | syntect | Syntax highlighting |
| `clipboard` | arboard | Acesso ao clipboard nativo |
| `ps` | sysinfo | Process tree cross-platform |
| `ast` | ast-grep | Busca e edição baseada em AST |
| `html` | htmd | HTML→Markdown |
| `text` | unicode-width | Medição ANSI-aware |
| `fd` | skim | Fuzzy find de arquivos |
| `image` | image crate | Decode/encode/resize |
| `diff` | similar | Diff e fuzzy matching |
| `json-parse` | serde_json | Parse JSON com streaming |
| `gsd-parser` | nom | Parser nativo de arquivos `.gsd` |
| `ttsr` | regex crate | Compilação e matching de regras TTSR |
| `xxhash` | xxhash-rust | Hashing rápido |
| `stream-process` | — | Processamento de chunks de stream |
| `truncate` | — | Truncação de output com byte counting |

**Carregamento:** `native.ts` tenta 3 estratégias em ordem:
1. `@gsd-build/engine-{platform}` (npm optional dep)
2. `native/addon/gsd_engine.{platform}.node` (build local release)
3. `native/addon/gsd_engine.dev.node` (build local debug)

---

## 4. O que a Extensão GSD Usa de Cada Package

### Mapa de uso GSD → packages

| Package | Uso pelo código GSD |
|---------|---------------------|
| `@gsd/pi-coding-agent` | `ExtensionAPI` (interface principal), ferramentas de código (`createBashTool`, etc.), skills, settings, `truncateHead`, `getMarkdownTheme`, `getShellConfig` |
| `@gsd/pi-ai` | `StringEnum` (TypeBox helper), tipos de mensagens |
| `@gsd/pi-tui` | `Text`, `Container`, `Key`, `matchesKey`, `truncateToWidth`, `visibleWidth`, `wrapTextWithAnsi`, `isKeyRelease` |
| `@gsd/native` | Indiretamente via `@gsd/pi-coding-agent` (ferramentas usam grep/glob nativos). Diretamente: `parseFrontmatter`, `batchParseGsdFiles`, `parseRoadmapFile` via `native-parser-bridge.ts` |
| `@gsd/pi-agent-core` | `AgentToolResult`, `AgentMessage` (no subagent) |
| `@sinclair/typebox` | `Type.*` para definir schemas de ferramentas |

---

## 5. Extensões Opcionais vs. Obrigatórias

### Obrigatórias (sempre carregadas)

| Extensão | Justificativa |
|----------|---------------|
| `gsd` | Núcleo do produto — sem ela, é apenas `pi` genérico |
| `ask-user-questions` | Ferramenta fundamental de interação |
| `get-secrets-from-user` | Coleta de credentials de forma segura |
| `bg-shell` | Gestão de processos em background essencial para dev |
| `async-jobs` | Operações assíncronas (builds, testes, etc.) |
| `subagent` | Delegação para agentes especializados |
| `search-the-web` | Acesso à informação web atual |
| `ttsr` | Guardrails de segurança (carrega regras do projeto) |
| `slash-commands` | Meta-extensão para criação de comandos |

### Opcionais (dependem de configuração/plataforma)

| Extensão | Condição de ativação |
|----------|---------------------|
| `browser-tools` | Requer playwright instalado |
| `context7` | Funciona sem key (rate limited), melhor com `CONTEXT7_API_KEY` |
| `google-search` | Requer `GEMINI_API_KEY` |
| `mac-tools` | Apenas macOS (retorna silenciosamente em outras plataformas) |
| `mcporter` | Requer `mcporter` instalado globalmente |
| `remote-questions` | Requer configuração de Slack/Discord |
| `universal-config` | Sempre disponível, mas útil apenas se usando outras ferramentas AI |
| `voice` | Apenas macOS (retorna imediatamente em outras plataformas) |

---

## 6. Comparação com Ecossistema AIOX

O AIOX (`.aiox-core/`) é um sistema de orquestração de agentes para Claude Code com arquitetura diferente do GSD.

### Tabela Comparativa AIOX vs. GSD2

| Aspecto | AIOX | GSD2 (gsd-pi) |
|---------|------|--------------|
| **Paradigma** | Orquestrador YAML + agentes MD | CLI TypeScript que controla Claude Code como subprocesso |
| **Motor de execução** | Claude Code (subprocesso) + hooks | `pi-coding-agent` (motor próprio, não usa Claude Code) |
| **Linguagem principal** | JavaScript (Node.js) + YAML + Markdown | TypeScript compilado + TypeScript em runtime via jiti |
| **Sistema de extensões** | Scripts JS em hooks, `.aiox-core/core/` | Extensions API TypeScript (`ExtensionAPI`) |
| **Ferramentas nativas** | Sem módulos nativos | Módulos Rust via N-API (`@gsd/native`) |
| **Browser automation** | Via MCP playwright | Extensão `browser-tools` (Playwright direto) |
| **Multi-agente** | `subagent-dispatcher.js`, wave executor | Extensão `subagent` (spawna processos `pi`) |
| **Gestão de tarefas** | Epics, stories, workflows YAML | Milestones, slices, arquivos `.gsd` |
| **Modo autônomo** | `build-autonomous.md`, `orchestrate.md` | `/gsd auto` (loop de sessões) |
| **TUI** | Nenhum (é headless) | TUI completo (`@gsd/pi-tui`) |
| **Guardrails** | Hooks de validação, permission-mode | TTSR (stream rules), dispatch-guard |
| **Provedores LLM** | Via Claude Code (apenas Anthropic/Google) | 10+ provedores via `@gsd/pi-ai` |
| **Versionamento de docs** | YAML workflows, skills `.md` | Skills `.md`, `.gsd` files, worktrees git |

### Equivalências Funcionais

| Funcionalidade | AIOX | GSD2 |
|----------------|------|------|
| System prompt | `core/synapse/layers/` (L0-L7) | `core/system-prompt.ts` + `before_agent_start` hook |
| Extensões | `core/` modules + hooks | `ExtensionAPI` + jiti loader |
| Agentes | `development/agents/` (md) | `src/resources/agents/` (md) |
| Tasks/Skills | `development/tasks/` (md) | `src/resources/extensions/gsd/` skills |
| Workflows | `development/workflows/` (yaml) | auto.ts + guided-flow.ts |
| Busca web | `search-the-web/` extension | Extensão `search-the-web` |
| Browser | `browser-tools/` (MCP) | Extensão `browser-tools` (Playwright) |
| Doctor | `core/doctor/` | `gsd/doctor.ts` |
| Métricas | `data/metrics/` | `gsd/metrics.ts` |

### Diferenças Arquiteturais Fundamentais

**AIOX é um orquestrador:** configura e controla Claude Code via subprocesso. Toda a inteligência está nas prompts YAML/MD, e o Claude Code faz o trabalho real.

**GSD é um agente próprio:** o `pi-coding-agent` é o runtime de agente completo. O Claude (ou outro LLM) é apenas o modelo de linguagem chamado. O GSD tem controle total sobre cada aspecto do loop de agente.

---

## 7. Comparação com Ecossistema BMAD

O BMAD (Build Me A Dot-something) é uma metodologia de desenvolvimento com agentes especializados para Claude Code/Cursor.

### Tabela Comparativa BMAD vs. GSD2

| Aspecto | BMAD | GSD2 |
|---------|------|------|
| **Paradigma** | Agentes especializados (PM, Dev, QA, etc.) | CLI unificado com extensões modulares |
| **Motor** | Claude Code / IDE AI | Motor próprio `pi-coding-agent` |
| **Agentes** | PM, Dev, QA, Analyst, Architect, etc. | researcher, scout, worker (subagent) |
| **Autonomia** | Semi-autônomo (aprovações humanas) | Totalmente autônomo (`/gsd auto`) |
| **Estado** | Arquivos YAML de épicos/stories | Arquivos `.gsd` (formato proprietário) |
| **TUI** | Nenhum (usa IDE) | TUI completo |
| **Provedores** | Depende do IDE (Claude, Gemini, Copilot) | 10+ provedores via `@gsd/pi-ai` |
| **Instalação** | Copia arquivos em projeto | `npm i -g gsd-pi` |

### Pontos de Convergência

- Ambos usam arquivos Markdown para definir comportamento de agentes
- Ambos têm conceito de "skills" (BMAD: tasks, GSD: skills files)
- Ambos suportam autonomia (BMAD: workflow orchestration, GSD: `/gsd auto`)
- Ambos têm mecanismos de validação/quality gates

### Diferencial Principal do GSD

O GSD tem uma vantagem técnica significativa: **é um CLI independente com motor de agente próprio**, não dependendo de um IDE ou do Claude Code. Isso permite:
- Rodar em CI/CD
- Múltiplos provedores LLM
- Automação completa sem UI humana
- Controle fino sobre o loop de agente
- Guardrails em nível de stream (TTSR)
