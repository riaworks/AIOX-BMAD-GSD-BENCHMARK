# GSD2 Pi SDK Core — Engenharia Reversa Completa

**Versão analisada:** gsd-pi v2.10.6
**Data da análise:** 2026-03-13
**Analista:** Claude Sonnet 4.6
**Base:** `<npm-global>/node_modules/gsd-pi/`

---

## 1. Visão Geral da Arquitetura

O GSD2 (gsd-pi) é um **CLI TypeScript** que implementa um agente de coding usando o **Pi SDK** — uma abstração proprietária sobre múltiplos provedores LLM (Anthropic, Google, OpenAI, etc.). Diferente de ferramentas como Claude Code CLI que são *o agente*, o Pi SDK *implementa o agente diretamente* sem spawnar Claude Code como subprocesso.

### Correção Importante de Premissa

A premissa original desta engenharia reversa ("controla Claude Code como subprocesso via Pi SDK") está **parcialmente incorreta**. O GSD2/Pi SDK:

- **NAO spawna Claude Code** como subprocess para agentear
- **SIM usa Claude Code** como um dos *provedores LLM* (via `anthropic-messages` API ou Bedrock)
- **SIM pode ser embedado** em aplicações externas via modo RPC (o `RpcClient` spawna o *próprio* gsd-pi como subprocesso, não o Claude Code)
- Implementa **seu próprio agent loop** completamente do zero

---

## 2. Diagrama ASCII — Arquitetura Completa

```
╔═══════════════════════════════════════════════════════════════════════╗
║                    APLICACAO EXTERNA (embedding)                       ║
║                                                                         ║
║   const client = new RpcClient({ cliPath: "dist/cli.js" });           ║
║   await client.start();                                                 ║
║   await client.prompt("faça X");                                       ║
╚═══════════════════╦═══════════════════════════════════════════════════╝
                    ║ spawn("node", ["dist/cli.js", "--mode", "rpc"])
                    ║ stdio: ["pipe","pipe","pipe"]
                    ▼
╔═══════════════════════════════════════════════════════════════════════╗
║              GSD-PI PROCESSO (pi-coding-agent)                         ║
║                                                                         ║
║  stdin ──► attachJsonlLineReader ──► handleInputLine()                 ║
║                                           │                             ║
║                                           ▼ JSON.parse(line)           ║
║                                      handleCommand(RpcCommand)         ║
║                                           │                             ║
║                              ┌────────────┼────────────────┐           ║
║                              │            │                │           ║
║                           prompt()     get_state()      bash()         ║
║                              │                                         ║
║                              ▼                                         ║
║                      session.prompt(message)                            ║
║                              │                                         ║
║                              ▼                                         ║
║  ┌────────────────────────────────────────────────────────────────┐   ║
║  │                    AgentSession                                  │   ║
║  │                                                                  │   ║
║  │  buildSystemPrompt() → systemPrompt string                      │   ║
║  │  createAllTools(cwd) → [read, bash, edit, write, grep, ...]    │   ║
║  │  agent.prompt(message)                                          │   ║
║  └──────────────────────────┬─────────────────────────────────────┘   ║
║                              │                                         ║
║                              ▼                                         ║
║  ┌────────────────────────────────────────────────────────────────┐   ║
║  │                    Agent (pi-agent-core)                         │   ║
║  │                                                                  │   ║
║  │  _runLoop(messages)                                             │   ║
║  │    → agentLoop(messages, context, config)                       │   ║
║  │    → agentLoopContinue(context, config)  [retries/follow-up]   │   ║
║  └──────────────────────────┬─────────────────────────────────────┘   ║
║                              │                                         ║
║                              ▼                                         ║
║  ┌────────────────────────────────────────────────────────────────┐   ║
║  │                    runLoop() — inner loop                        │   ║
║  │                                                                  │   ║
║  │  while (hasMoreToolCalls || pendingMessages.length > 0):        │   ║
║  │    1. streamAssistantResponse()  ──► LLM via HTTP/SSE           │   ║
║  │    2. detectar toolCalls no AssistantMessage                    │   ║
║  │    3. executeToolCalls() [read/bash/edit/write local]           │   ║
║  │    4. checkSteeringMessages() [interrupções do user]            │   ║
║  │    5. getFollowUpMessages() [mensagens enfileiradas]            │   ║
║  └──────────────────────────┬─────────────────────────────────────┘   ║
║                              │                                         ║
║                              ▼ streamSimple() ou streamProxy()         ║
║  ┌────────────────────────────────────────────────────────────────┐   ║
║  │                    @gsd/pi-ai                                    │   ║
║  │                                                                  │   ║
║  │  Providers:                                                     │   ║
║  │    anthropic  → POST api.anthropic.com/v1/messages (SSE)       │   ║
║  │    google     → Google Generative AI / Gemini                   │   ║
║  │    openai     → OpenAI completions / responses                  │   ║
║  │    bedrock    → AWS Bedrock Converse Stream                     │   ║
║  │    github-copilot, xai, groq, cerebras, openrouter, ...        │   ║
║  └────────────────────────────────────────────────────────────────┘   ║
║                              │                                         ║
║  stdout ◄── serializeJsonLine(event) ◄── session.subscribe(event)     ║
╚═══════════════════════════════════════════════════════════════════════╝
                    ║ JSON lines via stdout
                    ▼
╔═══════════════════════════════════════════════════════════════════════╗
║  RpcClient.handleLine(line)                                             ║
║    → pendingRequests.resolve(response)   [para respostas sync]         ║
║    → eventListeners.forEach(listener)    [para AgentEvents]            ║
╚═══════════════════════════════════════════════════════════════════════╝

MODO PROXY (opcional):
  Agent.streamFn = streamProxy(model, context, {
      proxyUrl: "https://genai.example.com",
      authToken: "Bearer ..."
  })
  → fetch POST /api/stream → servidor proxy → LLM provider
  → Server-Sent Events → reconstrução client-side do AssistantMessage
```

---

## 3. Análise por Arquivo

### 3.1 `packages/pi-agent-core/src/types.ts`

**Linhas:** 195
**Classificação:** CODIGO REAL FUNCIONAL

#### Exports Principais

```typescript
// Tipo de função de streaming (sync ou async)
type StreamFn = (...args: Parameters<typeof streamSimple>) => ReturnType<...>

// Configuração do loop de agente
interface AgentLoopConfig extends SimpleStreamOptions {
    model: Model<any>
    convertToLlm: (messages: AgentMessage[]) => Message[] | Promise<Message[]>
    transformContext?: (messages, signal?) => Promise<AgentMessage[]>
    getApiKey?: (provider) => Promise<string | undefined> | string | undefined
    getSteeringMessages?: () => Promise<AgentMessage[]>
    getFollowUpMessages?: () => Promise<AgentMessage[]>
}

// Nível de pensamento/raciocínio
type ThinkingLevel = "off" | "minimal" | "low" | "medium" | "high" | "xhigh"

// Extensível via declaration merging para mensagens customizadas
interface CustomAgentMessages { /* empty — apps estendem */ }

// Union: mensagens LLM + mensagens customizadas da app
type AgentMessage = Message | CustomAgentMessages[keyof CustomAgentMessages]

// Estado completo do agente
interface AgentState {
    systemPrompt: string
    model: Model<any>
    thinkingLevel: ThinkingLevel
    tools: AgentTool<any>[]
    messages: AgentMessage[]
    isStreaming: boolean
    streamMessage: AgentMessage | null
    pendingToolCalls: Set<string>
    error?: string
}

// Resultado de execução de ferramenta
interface AgentToolResult<T> {
    content: (TextContent | ImageContent)[]   // para o LLM
    details: T                                // para UI/logs
}

// Ferramenta do agente (estende Tool com execute())
interface AgentTool<TParameters, TDetails> extends Tool<TParameters> {
    label: string
    execute: (toolCallId, params, signal?, onUpdate?) => Promise<AgentToolResult<TDetails>>
}

// Contexto passado ao loop
interface AgentContext {
    systemPrompt: string
    messages: AgentMessage[]
    tools?: AgentTool<any>[]
}

// Eventos emitidos pelo agente (para UI)
type AgentEvent =
    | { type: "agent_start" }
    | { type: "agent_end"; messages: AgentMessage[] }
    | { type: "turn_start" }
    | { type: "turn_end"; message: AgentMessage; toolResults: ToolResultMessage[] }
    | { type: "message_start"; message: AgentMessage }
    | { type: "message_update"; message: AgentMessage; assistantMessageEvent: AssistantMessageEvent }
    | { type: "message_end"; message: AgentMessage }
    | { type: "tool_execution_start"; toolCallId; toolName; args }
    | { type: "tool_execution_update"; toolCallId; toolName; args; partialResult }
    | { type: "tool_execution_end"; toolCallId; toolName; result; isError: boolean }
```

#### Lógica Real

O arquivo é puramente declarativo (interfaces e tipos TypeScript). Define o contrato completo do sistema de mensagens e eventos. O design é extensível: apps podem adicionar tipos de mensagem customizados via TypeScript declaration merging sem quebrar o type system.

---

### 3.2 `packages/pi-agent-core/src/agent-loop.ts`

**Linhas:** 418
**Classificação:** CODIGO REAL FUNCIONAL

#### Exports Principais

```typescript
function agentLoop(prompts, context, config, signal?, streamFn?): EventStream<AgentEvent, AgentMessage[]>
function agentLoopContinue(context, config, signal?, streamFn?): EventStream<AgentEvent, AgentMessage[]>
```

#### Lógica Real Implementada

**IMPORTANTE:** Este arquivo NAO spawna Claude Code. Implementa um agent loop que chama diretamente APIs LLM via `streamSimple` (ou `streamFn` customizada).

##### Como spawna processos?
Nao spawna nada. Faz chamadas HTTP diretas via fetch para APIs dos provedores LLM.

##### Protocolo de comunicação com o LLM
- Usa `streamSimple()` de `@gsd/pi-ai` — chama APIs REST dos provedores via fetch
- Para Anthropic: POST `/v1/messages` com `stream: true` → Server-Sent Events
- Para Google: Generative AI API
- Para OpenAI: completions ou responses API
- Respostas chegam como stream de eventos tipados (`AssistantMessageEvent`)

##### Como injeta contexto?
```typescript
// 1. transformContext opcional (poda, injeção externa)
if (config.transformContext) {
    messages = await config.transformContext(messages, signal);
}

// 2. convertToLlm: AgentMessage[] → Message[] (filtra mensagens incompatíveis)
const llmMessages = await config.convertToLlm(messages);

// 3. Monta Context para o LLM
const llmContext: Context = {
    systemPrompt: context.systemPrompt,
    messages: llmMessages,
    tools: context.tools,
};
```

##### Como lê respostas do LLM?
```typescript
for await (const event of response) {
    switch (event.type) {
        case "start":        // início da mensagem
        case "text_start":   // início de bloco de texto
        case "text_delta":   // chunk de texto chegando
        case "text_end":     // fim de bloco de texto
        case "thinking_start": // início de raciocínio
        case "thinking_delta": // chunk de raciocínio
        case "thinking_end":   // fim de raciocínio
        case "toolcall_start": // início de tool call
        case "toolcall_delta": // JSON parcial dos args
        case "toolcall_end":   // tool call completa
        case "done":         // mensagem finalizada
        case "error":        // erro
    }
}
```

##### Como detecta quando o LLM terminou?
- `stopReason === "stop"` → parada natural
- `stopReason === "toolUse"` → há tool calls para executar
- `stopReason === "length"` → atingiu max tokens
- `stopReason === "error"` ou `"aborted"` → finaliza o loop imediatamente
- Quando nao há mais tool calls E nao há steering/follow-up messages → `stream.end()` → `agent_end`

##### Timeout e Retry Logic
- Timeout: delegado ao `AbortController` passado via `signal`
- Retry: gerenciado pela camada acima (`AgentSession`) com `auto_retry`
- Sem retry nativo no loop — sobe erro ao caller

##### Session Lifecycle Completo
```
agentLoop(prompts, context, config, signal, streamFn)
    │
    ├─ stream.push({ type: "agent_start" })
    ├─ stream.push({ type: "turn_start" })
    ├─ [para cada prompt] message_start + message_end
    │
    └─ runLoop(currentContext, newMessages, config, signal, stream, streamFn)
            │
            ├─ pendingMessages = getSteeringMessages() [verifica interrupções]
            │
            └─ OUTER LOOP (while true):
                    │
                    └─ INNER LOOP (while hasMoreToolCalls || pendingMessages):
                            │
                            ├─ injetar pendingMessages no contexto
                            ├─ streamAssistantResponse() → AssistantMessage
                            │       ├─ transformContext()
                            │       ├─ convertToLlm()
                            │       └─ streamSimple() via fetch/SSE
                            │
                            ├─ if (stopReason === error/aborted):
                            │       agent_end → return
                            │
                            ├─ toolCalls = message.content.filter(type==="toolCall")
                            │
                            ├─ if (toolCalls.length > 0):
                            │       executeToolCalls():
                            │           para cada toolCall:
                            │               tool.execute() [local: bash, read, edit, write]
                            │               checkSteeringMessages() → skip restantes se interrompido
                            │
                            ├─ stream.push({ type: "turn_end", ... })
                            └─ pendingMessages = getSteeringMessages()
                    │
                    ├─ followUpMessages = getFollowUpMessages()
                    ├─ if (followUpMessages) → pendingMessages → continuar
                    └─ else → break
            │
            ├─ stream.push({ type: "agent_end", messages: newMessages })
            └─ stream.end(newMessages)
```

---

### 3.3 `packages/pi-agent-core/src/agent.ts`

**Linhas:** 568
**Classificação:** CODIGO REAL FUNCIONAL

#### Classe Principal: `Agent`

##### Métodos Públicos

```typescript
class Agent {
    // Configuração
    setSystemPrompt(v: string): void
    setModel(m: Model<any>): void
    setThinkingLevel(l: ThinkingLevel): void
    setTools(t: AgentTool<any>[]): void
    setTransport(value: Transport): void
    set/get sessionId
    set/get thinkingBudgets
    set/get maxRetryDelayMs

    // Modo de fila
    setSteeringMode(mode: "all" | "one-at-a-time"): void
    setFollowUpMode(mode: "all" | "one-at-a-time"): void

    // Mensagens e estado
    replaceMessages(ms: AgentMessage[]): void
    appendMessage(m: AgentMessage): void
    clearMessages(): void
    get state: AgentState

    // Interação
    prompt(message: string | AgentMessage | AgentMessage[], images?): Promise<void>
    continue(): Promise<void>

    // Controle de fluxo
    steer(m: AgentMessage): void         // interrompe ferramentas em execução
    followUp(m: AgentMessage): void      // enfileira após o agente parar
    abort(): void                        // AbortController.abort()
    waitForIdle(): Promise<void>

    // Observers
    subscribe(fn: (e: AgentEvent) => void): () => void

    // Reset
    reset(): void
    clearSteeringQueue(): void
    clearFollowUpQueue(): void
    clearAllQueues(): void
    hasQueuedMessages(): boolean
}
```

##### Como configura permissões para o LLM?
O `Agent` nao gerencia permissões diretamente. Permissões são:
1. Definidas pelas **ferramentas** passadas via `setTools()` (quais tools o LLM pode usar)
2. Controladas pelo `buildSystemPrompt()` em `AgentSession` (guidelines no system prompt)
3. O `bash-interceptor.js` implementa regras de intercepção de comandos bash perigosos

##### Como passa system prompt?
```typescript
const context: AgentContext = {
    systemPrompt: this._state.systemPrompt,  // ← string pura
    messages: this._state.messages.slice(),
    tools: this._state.tools,
};
// systemPrompt construído por buildSystemPrompt() em AgentSession
```

##### Tool Execution Mechanism
```typescript
// Em executeToolCalls() no agent-loop.ts:
const tool = tools?.find((t) => t.name === toolCall.name);
const validatedArgs = validateToolArguments(tool, toolCall);  // validação TypeBox/JSONSchema
result = await tool.execute(
    toolCall.id,
    validatedArgs,
    signal,
    (partialResult) => { /* streaming updates para UI */ }
);
```

##### Estado interno durante streaming
```typescript
// Atualizado em tempo real via eventos:
case "message_start":  this._state.streamMessage = event.message
case "message_update": this._state.streamMessage = event.message
case "message_end":    this.appendMessage(event.message)
case "tool_execution_start": this._state.pendingToolCalls.add(event.toolCallId)
case "tool_execution_end":   this._state.pendingToolCalls.delete(event.toolCallId)
case "agent_end":      this._state.isStreaming = false
```

##### Steering vs Follow-Up
- **Steering** (`steer()`): interrompe ferramentas em andamento, injeta a mensagem antes da próxima resposta LLM. Modo `one-at-a-time` ou `all`.
- **Follow-up** (`followUp()`): aguarda o agente terminar completamente antes de processar. Ideal para mensagens que dependem do resultado.

---

### 3.4 `packages/pi-agent-core/src/proxy.ts`

**Linhas:** 341
**Classificação:** CODIGO REAL FUNCIONAL

#### O que intercepta e por que?

O `proxy.ts` NAO é um interceptor de requisições. É uma **implementação alternativa de `streamFn`** que roteia chamadas LLM por um servidor proxy ao invés de ir direto para os provedores.

```typescript
export function streamProxy(model, context, options: ProxyStreamOptions): ProxyMessageEventStream
```

##### Motivação
- Gerenciamento centralizado de API keys (empresa/organização)
- Auth OAuth de curta duração (ex: GitHub Copilot tokens)
- Redução de bandwidth: servidor remove campo `partial` dos eventos delta

##### Protocolo do Proxy
**Requisição (cliente → servidor proxy):**
```
POST /api/stream
Authorization: Bearer <authToken>
Content-Type: application/json

{
  "model": { provider, id, api, ... },
  "context": { systemPrompt, messages, tools },
  "options": { temperature, maxTokens, reasoning }
}
```

**Resposta (servidor → cliente):**
SSE stream com eventos `ProxyAssistantMessageEvent`:
```typescript
type ProxyAssistantMessageEvent =
    | { type: "start" }                                      // sem partial (economiza bandwidth)
    | { type: "text_start"; contentIndex: number }
    | { type: "text_delta"; contentIndex: number; delta: string }
    | { type: "text_end"; contentIndex: number; contentSignature?: string }
    | { type: "thinking_start"; contentIndex: number }
    | { type: "thinking_delta"; contentIndex: number; delta: string }
    | { type: "thinking_end"; contentIndex: number; contentSignature?: string }
    | { type: "toolcall_start"; contentIndex: number; id: string; toolName: string }
    | { type: "toolcall_delta"; contentIndex: number; delta: string }
    | { type: "toolcall_end"; contentIndex: number }
    | { type: "done"; reason; usage: AssistantMessage["usage"] }
    | { type: "error"; reason; errorMessage?; usage }
```

**Reconstrução client-side:**
O cliente reconstrói o `AssistantMessage` parcial localmente aplicando os deltas, sem precisar do campo `partial` completo em cada evento.

---

### 3.5 `packages/pi-agent-core/src/index.ts`

**Linhas:** 9
**Classificação:** CODIGO REAL FUNCIONAL

Re-exporta tudo dos 4 módulos do pacote:
```typescript
export * from "./agent.js"
export * from "./agent-loop.js"
export * from "./proxy.js"
export * from "./types.js"
```

---

### 3.6 `packages/pi-coding-agent/src/modes/rpc/rpc-mode.ts`

**Linhas:** 639
**Classificação:** CODIGO REAL FUNCIONAL

#### Função Principal

```typescript
export async function runRpcMode(session: AgentSession): Promise<never>
```

#### Lógica Real

Implementa o servidor RPC que torna o gsd-pi embedavel em outras aplicações. O processo roda para sempre (`return new Promise(() => {})`) escutando comandos JSON no stdin.

##### Fluxo de comunicação
```
stdin → attachJsonlLineReader → JSON.parse → handleCommand → output(response)
                                                                    │
                                               session.subscribe() →│→ output(event)
```

##### Mapa de comandos implementados (todos funcionais)

| Categoria | Comandos |
|-----------|----------|
| Prompting | `prompt`, `steer`, `follow_up`, `abort`, `new_session` |
| Estado | `get_state` |
| Modelo | `set_model`, `cycle_model`, `get_available_models` |
| Thinking | `set_thinking_level`, `cycle_thinking_level` |
| Filas | `set_steering_mode`, `set_follow_up_mode` |
| Compactação | `compact`, `set_auto_compaction` |
| Retry | `set_auto_retry`, `abort_retry` |
| Bash | `bash`, `abort_bash` |
| Sessão | `get_session_stats`, `export_html`, `switch_session`, `fork`, `get_fork_messages`, `get_last_assistant_text`, `set_session_name` |
| Mensagens | `get_messages` |
| Comandos | `get_commands` |

##### Extension UI Context em RPC
O modo RPC implementa `ExtensionUIContext` com suporte bidirecional para UI:
- Notificações fire-and-forget (`notify`, `setStatus`, `setWidget`, `setTitle`)
- Diálogos com aguardo de resposta (`select`, `confirm`, `input`, `editor`)
- Resposta via `extension_ui_response` no stdin

##### Limitações do modo RPC vs interativo
- `setWorkingMessage`: nao suportado (requer TUI loader)
- `setFooter`, `setHeader`: nao suportado (requer TUI)
- `setTheme`: nao suportado
- `setToolsExpanded`: nao suportado
- `getEditorText()`: sempre retorna `""` (sincronismo impossível)

---

### 3.7 `packages/pi-coding-agent/src/modes/rpc/rpc-types.ts`

**Linhas:** 265
**Classificação:** CODIGO REAL FUNCIONAL

Schema completo do protocolo RPC. Arquivo puramente declarativo.

#### Grupos de Tipos

**RpcCommand** (stdin — 20 variantes):
```typescript
| { type: "prompt"; message: string; images?; streamingBehavior?: "steer" | "followUp" }
| { type: "steer"; message; images? }
| { type: "follow_up"; message; images? }
| { type: "abort" }
| { type: "new_session"; parentSession? }
| { type: "get_state" }
| { type: "set_model"; provider; modelId }
| { type: "bash"; command: string }
// ... + 12 outros
```

**RpcResponse** (stdout):
- Uma variante `success: true` com dados tipados para cada comando
- Uma variante `success: false; error: string` para qualquer erro

**RpcExtensionUIRequest** (stdout — 9 variantes):
```typescript
| { method: "select"; title; options; allowMultiple? }
| { method: "confirm"; title; message }
| { method: "input"; title; placeholder? }
| { method: "editor"; title; prefill? }
| { method: "notify"; message; notifyType? }
| { method: "setStatus"; statusKey; statusText }
| { method: "setWidget"; widgetKey; widgetLines; widgetPlacement? }
| { method: "setTitle"; title }
| { method: "set_editor_text"; text }
```

**RpcExtensionUIResponse** (stdin):
```typescript
| { type: "extension_ui_response"; id; value: string }
| { type: "extension_ui_response"; id; values: string[] }
| { type: "extension_ui_response"; id; confirmed: boolean }
| { type: "extension_ui_response"; id; cancelled: true }
```

**RpcSessionState**:
```typescript
interface RpcSessionState {
    model?: Model<any>
    thinkingLevel: ThinkingLevel
    isStreaming: boolean
    isCompacting: boolean
    steeringMode: "all" | "one-at-a-time"
    followUpMode: "all" | "one-at-a-time"
    sessionFile?: string
    sessionId: string
    sessionName?: string
    autoCompactionEnabled: boolean
    messageCount: number
    pendingMessageCount: number
}
```

---

### 3.8 `packages/pi-coding-agent/src/modes/rpc/rpc-client.ts`

**Linhas:** 506
**Classificação:** CODIGO REAL FUNCIONAL

#### Classe `RpcClient`

O componente que efetivamente spawna o gsd-pi como subprocesso.

##### Como spawna o processo
```typescript
this.process = spawn("node", [cliPath, ...args], {
    cwd: this.options.cwd,
    env: { ...process.env, ...this.options.env },
    stdio: ["pipe", "pipe", "pipe"],
});
// args sempre inclui: --mode rpc
// args opcionais: --provider, --model, + args customizados
```

##### Startup e detecção de falha
```typescript
await new Promise((resolve) => setTimeout(resolve, 100));  // aguarda 100ms
if (this.process.exitCode !== null) {
    throw new Error(`Agent process exited immediately...`);
}
// SEM handshake formal — confia no exit code
```

##### Protocolo de comunicação
- **Stdin:** `serializeJsonLine(command)` = `JSON.stringify(cmd) + "\n"`
- **Stdout:** `attachJsonlLineReader` processa linha por linha
- **Correlação:** campo `id` (ex: `"req_1"`, `"req_2"`) — response e request têm o mesmo `id`
- **Timeout por request:** 30 segundos (fixo, sem configuração)

```typescript
private async send(command: RpcCommandBody): Promise<RpcResponse> {
    const id = `req_${++this.requestId}`;
    // ...
    setTimeout(() => reject(new Error(`Timeout...`)), 30000);
    this.process.stdin.write(serializeJsonLine({ ...command, id }));
}
```

##### Distinguindo respostas vs eventos
```typescript
if (data.type === "response" && data.id && this.pendingRequests.has(data.id)) {
    // → resolve pendingRequest (resposta a um comando específico)
} else {
    // → emitir para eventListeners (AgentEvent de streaming)
}
```

##### Shutdown
```typescript
this.process.kill("SIGTERM");
// timeout de 1000ms → SIGKILL
```

##### API de alto nível do RpcClient

```typescript
// Envio de mensagens
await client.prompt(message, images?)
await client.steer(message, images?)
await client.followUp(message, images?)
await client.abort()

// Aguardar e coletar
await client.waitForIdle(timeout = 60000)  // aguarda event agent_end
events = await client.collectEvents(timeout)
events = await client.promptAndWait(message, images?, timeout)

// Sessão
await client.getState()         // → RpcSessionState
await client.getMessages()      // → AgentMessage[]
await client.compact(instructions?)
await client.bash(command)      // → BashResult
await client.fork(entryId)
await client.exportHtml(path?)

// Modelo
await client.setModel(provider, modelId)
await client.getAvailableModels()
await client.cycleModel()
await client.setThinkingLevel(level)
```

---

### 3.9 `packages/pi-coding-agent/src/modes/rpc/jsonl.ts`

**Linhas:** 59
**Classificação:** CODIGO REAL FUNCIONAL

#### Funções

```typescript
function serializeJsonLine(value: unknown): string
// → JSON.stringify(value) + "\n"
// framing: LF-only (nao CR+LF, nao readline)

function attachJsonlLineReader(stream: Readable, onLine): () => void
// usa StringDecoder UTF-8 (nao Node readline)
// razao: readline divide em U+2028 e U+2029 que sao validos dentro de strings JSON
// split apenas em "\n" (LF), remove "\r" trailing se presente
// retorna função de cleanup
```

**Decisao técnica importante:** O uso de `StringDecoder` ao invés de `readline` é intencional — o `readline` do Node.js quebra strings JSON que contém `U+2028` (Line Separator) e `U+2029` (Paragraph Separator), que são válidos em JSON mas seriam interpretados como quebras de linha.

---

## 4. Schema de Mensagens

### 4.1 Hierarquia de Tipos de Mensagem

```
Message (do @gsd/pi-ai)
├── UserMessage     { role: "user"; content: (TextContent | ImageContent)[] }
├── AssistantMessage {
│       role: "assistant"
│       content: (TextContent | ThinkingContent | ToolCall)[]
│       stopReason: "stop" | "toolUse" | "length" | "aborted" | "error"
│       usage: { input, output, cacheRead, cacheWrite, totalTokens, cost: {...} }
│       api: string
│       provider: string
│       model: string
│       timestamp: number
│   }
└── ToolResultMessage {
        role: "toolResult"
        toolCallId: string
        toolName: string
        content: (TextContent | ImageContent)[]
        details: any            // dados para UI/logs
        isError: boolean
        timestamp: number
    }

AgentMessage = Message | CustomAgentMessages[keyof CustomAgentMessages]
```

### 4.2 Fluxo de Mensagens por Turn

```
[input]
UserMessage { role: "user", content: [{ type: "text", text: "..." }] }

[LLM responde com tool calls]
AssistantMessage {
    role: "assistant",
    stopReason: "toolUse",
    content: [
        { type: "text", text: "Vou ler o arquivo..." },
        { type: "toolCall", id: "tc_001", name: "read", arguments: { path: "..." } }
    ]
}

[tool executa localmente]
ToolResultMessage {
    role: "toolResult",
    toolCallId: "tc_001",
    toolName: "read",
    content: [{ type: "text", text: "conteudo do arquivo..." }],
    details: { path: "...", lines: 100 },
    isError: false
}

[LLM responde final]
AssistantMessage {
    role: "assistant",
    stopReason: "stop",
    content: [{ type: "text", text: "O arquivo contém..." }]
}
```

---

## 5. Protocolo de Comunicação Detalhado

### 5.1 Protocolo RPC (gsd-pi como servidor embedado)

```
PARENT PROCESS                    GSD-PI PROCESS (--mode rpc)
     │                                     │
     │  spawn(node [dist/cli.js] [--mode rpc])
     │────────────────────────────────────>│
     │                                     │ inicializa AgentSession
     │  {"type":"prompt","message":"...","id":"req_1"}\n
     │────────────────────────────────────>│ stdin
     │                                     │ handleCommand({ type: "prompt" })
     │                                     │ session.prompt(message) [nao awaita]
     │  {"type":"response","command":"prompt","success":true,"id":"req_1"}\n
     │<────────────────────────────────────│ stdout (resposta imediata)
     │                                     │
     │  {"type":"agent_start"}\n           │
     │<────────────────────────────────────│ stdout (evento)
     │  {"type":"turn_start"}\n            │
     │<────────────────────────────────────│
     │  {"type":"message_start","message":{"role":"user",...}}\n
     │<────────────────────────────────────│
     │  {"type":"message_end","message":{...}}\n
     │<────────────────────────────────────│
     │  {"type":"message_start","message":{"role":"assistant",...}}\n
     │<────────────────────────────────────│ (streaming inicia)
     │  {"type":"message_update",...}\n    │ (múltiplos, 1 por token)
     │<────────────────────────────────────│
     │  {"type":"message_end",...}\n       │
     │<────────────────────────────────────│
     │  {"type":"tool_execution_start",...}\n
     │<────────────────────────────────────│
     │  {"type":"tool_execution_end",...}\n
     │<────────────────────────────────────│
     │  {"type":"turn_end",...}\n          │
     │<────────────────────────────────────│
     │  {"type":"agent_end",...}\n         │
     │<────────────────────────────────────│ stdout (evento final)
     │                                     │
     │  {"type":"get_state","id":"req_2"}\n
     │────────────────────────────────────>│
     │  {"type":"response","command":"get_state","data":{...},"id":"req_2"}\n
     │<────────────────────────────────────│
```

### 5.2 Protocolo LLM (gsd-pi → provedores)

```
GSD-PI AGENT LOOP                    LLM PROVIDER API
     │                                     │
     │  POST /v1/messages                  │
     │  { model, system, messages, tools,  │
     │    stream: true, max_tokens, ... }  │
     │────────────────────────────────────>│
     │                                     │
     │  HTTP/2 200 OK                      │
     │  Content-Type: text/event-stream    │
     │<────────────────────────────────────│
     │  data: {"type":"message_start",...} │
     │<────────────────────────────────────│
     │  data: {"type":"content_block_start","index":0,...}
     │<────────────────────────────────────│
     │  data: {"type":"content_block_delta","delta":{"text":"Olá"}}
     │<────────────────────────────────────│ (múltiplos chunks)
     │  data: {"type":"content_block_stop",...}
     │<────────────────────────────────────│
     │  data: {"type":"message_delta","stop_reason":"tool_use",...}
     │<────────────────────────────────────│
     │  data: {"type":"message_stop"}      │
     │<────────────────────────────────────│
     │                                     │
     │  [executa ferramentas locais]       │
     │  POST /v1/messages (nova chamada)   │
     │  { ..., messages: [..., toolResult] }
     │────────────────────────────────────>│
```

### 5.3 Protocolo Proxy (opcional)

```
AGENT LOOP                    PROXY SERVER                    LLM API
     │                              │                              │
     │  POST /api/stream            │                              │
     │  Authorization: Bearer ...   │                              │
     │  { model, context, options } │                              │
     │─────────────────────────────>│                              │
     │                              │  POST /v1/messages (com auth gerenciada)
     │                              │─────────────────────────────>│
     │                              │  SSE stream                  │
     │                              │<─────────────────────────────│
     │  SSE (sem campo "partial")   │                              │
     │<─────────────────────────────│                              │
     │  reconstrui partial local    │                              │
```

---

## 6. Ferramentas Nativas do Pi SDK

O gsd-pi implementa ferramentas que rodam **localmente no processo**, nao via LLM:

| Tool | Descrição | Implementação |
|------|-----------|---------------|
| `read` | Lê arquivos do disco | `fs.readFileSync` com truncagem |
| `bash` | Executa comandos shell | `child_process.spawn` com interceptor |
| `edit` | Edita arquivos (find+replace exato) | fs + validação de correspondência |
| `write` | Cria/sobrescreve arquivos | `fs.writeFileSync` |
| `grep` | Busca por padrão (respeita .gitignore) | ripgrep ou grep nativo |
| `find` | Busca por glob (respeita .gitignore) | glob + gitignore |
| `ls` | Lista diretório | `fs.readdirSync` |
| `lsp` | Language Server Protocol | cliente LSP real |
| `hashline_read` | Lê com âncoras de hash por linha | read + formatação especial |
| `hashline_edit` | Edita via referências de hash | edit via âncoras hash |

**Bash Interceptor:** O `bash-interceptor.js` implementa `DEFAULT_BASH_INTERCEPTOR_RULES` — regras que podem bloquear ou modificar comandos antes da execução.

---

## 7. Comparação: GSD2 (Pi SDK) vs AIOX vs BMAD

### 7.1 Arquitetura de Controle

```
┌──────────────────────────────────────────────────────────────────────┐
│  DIMENSÃO               │ GSD2 (Pi SDK)  │   AIOX      │   BMAD     │
├──────────────────────────────────────────────────────────────────────┤
│ Quem é o agente?         │ Pi SDK próprio │ Claude Code │ Claude Code │
│ Onde vive a lógica?      │ Processo pai   │ Dentro CC   │ Dentro CC   │
│ Como injeta contexto?    │ system prompt  │ Hooks+Files │ /commands   │
│ Protocolo com LLM        │ HTTP/SSE direto│ CC gerencia │ CC gerencia │
│ Ferramentas de código     │ Próprias (ts)  │ CC nativas  │ CC nativas  │
│ Spawna Claude Code?      │ NAO            │ NAO (é CC)  │ NAO (é CC)  │
│ Multi-provider           │ SIM (20+)      │ NAO (só CC) │ NAO (só CC) │
│ Control flow externo     │ SIM            │ Parcial     │ Limitado    │
└──────────────────────────────────────────────────────────────────────┘
```

### 7.2 Modelo de Controle por Abordagem

**GSD2 (Pi SDK) — Controle Externo Total:**
```
Aplicação
    └─► Pi SDK (Agent + AgentLoop)
            └─► LLM API direta (qualquer provedor)
            └─► Ferramentas locais (implementadas em TS)
```
O processo pai *é* o agente. Claude (Anthropic) é apenas um dos provedores possíveis.

**AIOX — Controle por Hooks Internos:**
```
Desenvolvedor
    └─► Arquivos de configuração (.aiox-core/)
            └─► Claude Code lê e obedece via CLAUDE.md
            └─► Hooks pre/post-tool (scripts externos)
            └─► Context injection via files
```
Claude Code *é* o agente. AIOX configura o comportamento via arquivos que o Claude lê.

**BMAD — Controle por Comandos Internos:**
```
Usuário
    └─► /comando (slash commands)
            └─► Claude Code interpreta e executa
            └─► Prompts estruturados em markdown
            └─► Workflows definidos em YAML
```
Claude Code *é* o agente. BMAD fornece templates e estruturas que o Claude executa.

### 7.3 Análise de Vantagens e Desvantagens

#### GSD2 (Pi SDK) — Controle Externo

**Vantagens:**
- Controle total sobre o loop de agente (timeout, retry, routing)
- Multi-provider nativo (Anthropic, Google, OpenAI, Bedrock, Copilot...)
- Pode ser embedado em qualquer aplicação Node.js
- Lógica de negócio no processo pai, testável unitariamente
- API de streaming tipada, sem parsing de output
- Steering e follow-up como primitivas de primeira classe
- Session management completo e persistível
- Proxy suportado para auth centralizada

**Desvantagens:**
- Ferramentas de código próprias (nao usa ferramentas nativas do Claude Code)
- NAo aproveita o ecossistema de ferramentas MCP do Claude Code
- Mais código para manter (agent loop, ferramentas, protocol)
- Claude Code tem ferramentas superiores (Glob, Grep, WebFetch, etc.)
- Nao usa o sistema de permissões sofisticado do Claude Code
- Sem acesso a features exclusivas do Claude Code (CLAUDE.md hierarchy, etc.)

#### AIOX — Controle por Configuração Interna

**Vantagens:**
- Usa todas as ferramentas nativas do Claude Code
- Aproveita o sistema de permissões granular do Claude Code
- CLAUDE.md hierarchy (global > project > local)
- Hooks pre/post-tool para auditoria e controle
- Sem código de infraestrutura para manter
- Funciona com qualquer update do Claude Code automaticamente

**Desvantagens:**
- Depende completamente do Claude Code como plataforma
- Controle de flow limitado ao que o Claude Code expõe
- Difícil de testar unitariamente
- Sem suporte nativo a outros provedores LLM
- Comportamento do agente depende de prompts (menos determinístico)

#### BMAD — Controle por Prompts Estruturados

**Vantagens:**
- Muito simples de entender e modificar
- Funciona imediatamente sem configuração de infra
- Aproveita capacidades de planejamento do Claude
- Portável para outros clientes LLM (basta copiar os markdowns)

**Desvantagens:**
- Controle de flow completamente dependente do Claude
- Sem estado persistido programaticamente
- Sem integração com CI/CD ou outros sistemas
- Escalabilidade limitada para projetos complexos
- Sem mecanismo de steering mid-execution

---

## 8. Classificação de Componentes

| Arquivo | Linhas | Classificação | Justificativa |
|---------|--------|---------------|---------------|
| `pi-agent-core/types.ts` | 195 | REAL FUNCIONAL | Tipos completos, bem documentados, usados em runtime |
| `pi-agent-core/agent-loop.ts` | 418 | REAL FUNCIONAL | Loop completo com streaming, tools, steering, follow-up |
| `pi-agent-core/agent.ts` | 568 | REAL FUNCIONAL | Classe completa com estado, queues, abort, listeners |
| `pi-agent-core/proxy.ts` | 341 | REAL FUNCIONAL | Proxy SSE com reconstrução client-side completa |
| `pi-agent-core/index.ts` | 9 | REAL FUNCIONAL | Re-export simples |
| `rpc/rpc-mode.ts` | 639 | REAL FUNCIONAL | 20+ comandos implementados, ExtensionUI completo |
| `rpc/rpc-types.ts` | 265 | REAL FUNCIONAL | Schema completo e preciso |
| `rpc/rpc-client.ts` | 506 | REAL FUNCIONAL | Spawn, JSONL, correlação, timeout, streaming events |
| `rpc/jsonl.ts` | 59 | REAL FUNCIONAL | Parser correto com StringDecoder (nao readline) |

**Nenhum stub ou feature incompleta identificada nos 9 arquivos analisados.**

Algumas limitações funcionais existem, mas são **intencionais e documentadas** (features de TUI nao disponíveis em modo RPC).

---

## 9. Descoberta Técnica Crítica

### O GSD2 NAO usa Claude Code como orquestrador

A análise revela que o gsd-pi (Pi SDK) é **um framework de agente independente**, nao um wrapper do Claude Code. A confusão provavelmente vem de:

1. O modo RPC do gsd-pi *pode ser embedado* em ferramentas como o Claude Code via MCP ou processo filho
2. O gsd-pi *pode usar Claude* (via `anthropic` provider) como LLM — mas Claude aqui é apenas uma das opções de modelo
3. O nome "gsd-pi" pode sugerir conexão com o "pi" de "Claude Pi" mas é uma coincidência de naming

### Implicação para BENCHMARKS

Se o objetivo é comparar "GSD2 controlando Claude Code" com "AIOX dentro do Claude Code", a comparação mais precisa seria:

```
GSD2 Pi SDK                    vs    AIOX
─────────────────────────────────────────────────────
Provedor: anthropic/claude-*         Claude Code CLI
Ferramentas: próprias (TS)           Ferramentas nativas CC
Protocolo: HTTP/SSE direto           Process internals
Controle: total externo              Configuração + hooks
```

---

## 10. Referência de Arquivos Analisados

```
<npm-global>/node_modules/gsd-pi/
├── packages/
│   ├── pi-agent-core/src/
│   │   ├── types.ts          (195 linhas)
│   │   ├── agent-loop.ts     (418 linhas)
│   │   ├── agent.ts          (568 linhas)
│   │   ├── proxy.ts          (341 linhas)
│   │   └── index.ts          (9 linhas)
│   ├── pi-coding-agent/src/
│   │   ├── core/
│   │   │   ├── agent-session.ts   (2000+ linhas — nao analisado completo)
│   │   │   ├── system-prompt.ts   (219 linhas — analisado)
│   │   │   └── tools/
│   │   │       └── index.ts       (211 linhas — analisado)
│   │   └── modes/rpc/
│   │       ├── rpc-mode.ts        (639 linhas)
│   │       ├── rpc-types.ts       (265 linhas)
│   │       ├── rpc-client.ts      (506 linhas)
│   │       └── jsonl.ts           (59 linhas)
│   └── pi-ai/src/
│       ├── types.ts               (80+ linhas — parcialmente analisado)
│       └── ...                    (providers, models, stream)
```

---

*Relatório gerado via engenharia reversa estática do código-fonte. Nenhum código foi executado durante a análise.*
