# GSD2-00 — Inventário Completo
**gsd-pi v2.10.6 · Engenharia Reversa · 2026-03-13**

---

## 1. Identificação e Versão

| Campo | Valor |
|-------|-------|
| Nome npm | `gsd-pi` |
| Versão confirmada | **2.10.6** |
| Descrição | GSD — Get Shit Done coding agent |
| Licença | MIT |
| Repositório | `github.com/glittercowboy/gsd-pi` |
| Executável | `gsd` / `gsd-cli` → `dist/loader.js` |
| Config dir | `.gsd` (campo `piConfig.configDir`) |
| Node mínimo | `>=20.6.0` |
| Sub-pacotes (internos) | 5 (`@gsd/native`, `@gsd/pi-ai`, `@gsd/pi-agent-core`, `@gsd/pi-coding-agent`, `@gsd/pi-tui`) |

---

## 2. Estatísticas Globais de Código

| Métrica | Valor |
|---------|-------|
| Total de arquivos `.ts` | **402** |
| Total de linhas `.ts` | **140.153** |
| Arquivos em `packages/` | 239 |
| Arquivos em `src/` (raiz GSD) | 163 |
| Arquivos de teste (`.test.ts`) | 51 |
| Maior arquivo | `pi-ai/src/models.generated.ts` (13.387 linhas) |
| Segundo maior | `pi-coding-agent/src/modes/interactive/interactive-mode.ts` (4.555 linhas) |

### Distribuição por sub-pacote

| Pacote | Arquivos .ts | Linhas estimadas |
|--------|-------------|-----------------|
| `@gsd/pi-coding-agent` | ~113 | ~40.000 |
| `src/resources/extensions/gsd/` | ~81 | ~20.000 |
| `@gsd/pi-ai` | ~42 | ~20.000 |
| `@gsd/pi-tui` | ~24 | ~9.000 |
| `@gsd/native` | ~33 | ~2.000 |
| `@gsd/pi-agent-core` | 5 | ~1.500 |
| Outras extensões src/ | ~82 | ~47.000 |

---

## 3. Árvore Completa por Diretório com Contagem de Arquivos

```
gsd-pi/                                    [raiz npm workspace]
├── package.json                           [versão 2.10.6]
├── LICENSE
├── README.md
│
├── src/                                   [163 arquivos .ts — código GSD-específico]
│   └── resources/
│       ├── agents/                        [3 arquivos .md]
│       │   ├── researcher.md
│       │   ├── scout.md
│       │   └── worker.md
│       └── extensions/                    [código TypeScript das extensões]
│           ├── ask-user-questions.ts      [289 linhas]
│           ├── get-secrets-from-user.ts   [625 linhas]
│           │
│           ├── async-jobs/                [4 arquivos .ts]
│           │   ├── index.ts               [133 linhas]
│           │   ├── async-bash-tool.ts     [211 linhas]
│           │   ├── await-tool.ts          [101 linhas]
│           │   ├── cancel-job-tool.ts     [34 linhas]
│           │   └── job-manager.ts         [250 linhas]
│           │
│           ├── bg-shell/                  [1 arquivo .ts]
│           │   └── index.ts               [3.135 linhas — extensão mais densa]
│           │
│           ├── browser-tools/             [17 arquivos .ts]
│           │   ├── index.ts               [51 linhas]
│           │   ├── core.d.ts              [205 linhas]
│           │   ├── state.ts               [408 linhas]
│           │   ├── capture.ts             [165 linhas]
│           │   ├── lifecycle.ts           [270 linhas]
│           │   ├── refs.ts                [264 linhas]
│           │   ├── settle.ts              [197 linhas]
│           │   ├── evaluate-helpers.ts    [184 linhas]
│           │   ├── utils.ts               [660 linhas]
│           │   └── tools/                 [9 arquivos]
│           │       ├── interaction.ts     [865 linhas]
│           │       ├── forms.ts           [801 linhas]
│           │       ├── intent.ts          [614 linhas]
│           │       ├── refs.ts            [541 linhas]
│           │       ├── inspection.ts      [492 linhas]
│           │       ├── session.ts         [400 linhas]
│           │       ├── assertions.ts      [342 linhas]
│           │       ├── navigation.ts      [232 linhas]
│           │       ├── pages.ts           [303 linhas]
│           │       ├── screenshot.ts      [83 linhas]
│           │       └── wait.ts            [247 linhas]
│           │
│           ├── context7/                  [1 arquivo .ts]
│           │   └── index.ts               [428 linhas]
│           │
│           ├── google-search/             [1 arquivo .ts]
│           │   └── index.ts               [336 linhas]
│           │
│           ├── gsd/                       [~81 arquivos .ts — núcleo GSD]
│           │   ├── index.ts               [674 linhas — entry point da extensão]
│           │   ├── auto.ts                [2.959 linhas — loop autônomo principal]
│           │   ├── commands.ts            [528 linhas]
│           │   ├── guided-flow.ts         [866 linhas]
│           │   ├── git-service.ts         [770 linhas]
│           │   ├── preferences.ts         [745 linhas]
│           │   ├── files.ts               [824 linhas]
│           │   ├── doctor.ts              [709 linhas]
│           │   ├── state.ts               [460 linhas]
│           │   ├── dashboard-overlay.ts   [521 linhas]
│           │   ├── worktree-command.ts    [845 linhas]
│           │   ├── worktree-manager.ts    [392 linhas]
│           │   ├── worktree.ts            [202 linhas]
│           │   ├── session-forensics.ts   [500 linhas]
│           │   ├── metrics.ts             [374 linhas]
│           │   ├── observability-validator.ts [408 linhas]
│           │   ├── workspace-index.ts     [203 linhas]
│           │   ├── activity-log.ts        [69 linhas]
│           │   ├── crash-recovery.ts      [85 linhas]
│           │   ├── dispatch-guard.ts      [65 linhas]
│           │   ├── exit-command.ts        [18 linhas]
│           │   ├── gitignore.ts           [196 linhas]
│           │   ├── native-parser-bridge.ts [135 linhas]
│           │   ├── paths.ts               [308 linhas]
│           │   ├── prompt-loader.ts       [50 linhas]
│           │   ├── roadmap-slices.ts      [50 linhas]
│           │   ├── skill-discovery.ts     [137 linhas]
│           │   ├── types.ts               [187 linhas]
│           │   ├── unit-runtime.ts        [184 linhas]
│           │   ├── migrate/               [9 arquivos .ts]
│           │   │   ├── index.ts           [42 linhas]
│           │   │   ├── command.ts         [218 linhas]
│           │   │   ├── parsers.ts         [624 linhas]
│           │   │   ├── parser.ts          [323 linhas]
│           │   │   ├── transformer.ts     [346 linhas]
│           │   │   ├── types.ts           [370 linhas]
│           │   │   ├── validator.ts       [55 linhas]
│           │   │   ├── writer.ts          [539 linhas]
│           │   │   └── preview.ts         [48 linhas]
│           │   └── tests/                 [~43 arquivos .test.ts]
│           │       ├── git-service.test.ts     [1.695 linhas]
│           │       ├── parsers.test.ts          [1.687 linhas]
│           │       ├── derive-state.test.ts     [689 linhas]
│           │       ├── migrate-parser.test.ts   [786 linhas]
│           │       └── ... (38 outros testes)
│           │
│           ├── mac-tools/                 [1 arquivo .ts + Swift CLI]
│           │   ├── index.ts               [852 linhas]
│           │   └── swift-cli/             [código Swift para macOS APIs]
│           │
│           ├── mcporter/                  [1 arquivo .ts]
│           │   └── index.ts               [429 linhas]
│           │
│           ├── remote-questions/          [8 arquivos .ts]
│           │   ├── types.ts               [75 linhas]
│           │   ├── manager.ts             [192 linhas]
│           │   ├── config.ts              [81 linhas]
│           │   ├── store.ts               [77 linhas]
│           │   ├── format.ts              [163 linhas]
│           │   ├── status.ts              [31 linhas]
│           │   ├── slack-adapter.ts       [92 linhas]
│           │   ├── discord-adapter.ts     [128 linhas]
│           │   └── remote-command.ts      [307 linhas]
│           │
│           ├── search-the-web/            [10 arquivos .ts]
│           │   ├── index.ts               [65 linhas]
│           │   ├── tool-search.ts         [576 linhas]
│           │   ├── tool-fetch-page.ts     [519 linhas]
│           │   ├── tool-llm-context.ts    [561 linhas]
│           │   ├── native-search.ts       [156 linhas]
│           │   ├── http.ts                [238 linhas]
│           │   ├── format.ts              [258 linhas]
│           │   ├── provider.ts            [118 linhas]
│           │   ├── tavily.ts              [116 linhas]
│           │   ├── cache.ts               [78 linhas]
│           │   ├── url-utils.ts           [91 linhas]
│           │   └── command-search-provider.ts [95 linhas]
│           │
│           ├── shared/                    [8 arquivos .ts — UI reutilizável]
│           │   ├── interview-ui.ts        [613 linhas]
│           │   ├── wizard-ui.ts           [551 linhas]
│           │   ├── ui.ts                  [400 linhas]
│           │   ├── progress-widget.ts     [282 linhas]
│           │   ├── next-action-ui.ts      [197 linhas]
│           │   ├── confirm-ui.ts          [126 linhas]
│           │   ├── thinking-widget.ts     [107 linhas]
│           │   └── terminal.ts            [23 linhas]
│           │
│           ├── slash-commands/            [5 arquivos .ts]
│           │   ├── index.ts               [12 linhas]
│           │   ├── create-slash-command.ts [234 linhas]
│           │   ├── create-extension.ts    [297 linhas]
│           │   ├── audit.ts               [88 linhas]
│           │   └── clear.ts               [10 linhas]
│           │
│           ├── subagent/                  [3 arquivos .ts]
│           │   ├── index.ts               [1.071 linhas]
│           │   ├── isolation.ts           [498 linhas]
│           │   └── agents.ts              [126 linhas]
│           │
│           ├── ttsr/                      [3 arquivos .ts]
│           │   ├── index.ts               [163 linhas]
│           │   ├── ttsr-manager.ts        [430 linhas]
│           │   └── rule-loader.ts         [121 linhas]
│           │
│           ├── universal-config/          [7 arquivos .ts]
│           │   ├── index.ts               [118 linhas]
│           │   ├── scanners.ts            [579 linhas]
│           │   ├── discovery.ts           [78 linhas]
│           │   ├── format.ts              [160 linhas]
│           │   ├── tools.ts               [60 linhas]
│           │   ├── types.ts               [116 linhas]
│           │   └── tests/                 [3 arquivos .test.ts]
│           │
│           └── voice/                     [1 arquivo .ts]
│               └── index.ts               [195 linhas — macOS apenas]
│
├── packages/                              [239 arquivos .ts — bibliotecas vendorizadas]
│   ├── native/                            [@gsd/native v0.1.0 — bindings Rust]
│   │   └── src/                           [33 arquivos .ts + tests]
│   │       ├── index.ts                   [128 linhas]
│   │       ├── native.ts                  [142 linhas — loader do .node addon]
│   │       ├── ast/         [2 arquivos]
│   │       ├── clipboard/   [2 arquivos]
│   │       ├── diff/        [2 arquivos]
│   │       ├── fd/          [2 arquivos]
│   │       ├── glob/        [3 arquivos]
│   │       ├── grep/        [2 arquivos]
│   │       ├── gsd-parser/  [2 arquivos]
│   │       ├── highlight/   [2 arquivos]
│   │       ├── html/        [2 arquivos]
│   │       ├── image/       [2 arquivos]
│   │       ├── json-parse/  [1 arquivo]
│   │       ├── ps/          [2 arquivos]
│   │       ├── stream-process/ [1 arquivo]
│   │       ├── text/        [2 arquivos]
│   │       ├── truncate/    [1 arquivo]
│   │       ├── ttsr/        [2 arquivos]
│   │       └── xxhash/      [1 arquivo]
│   │
│   ├── pi-agent-core/                     [@gsd/pi-agent-core v0.57.1]
│   │   └── src/                           [5 arquivos .ts]
│   │       ├── index.ts    [8 linhas]
│   │       ├── agent.ts    [568 linhas]
│   │       ├── agent-loop.ts [417 linhas]
│   │       ├── proxy.ts    [340 linhas]
│   │       └── types.ts    [194 linhas]
│   │
│   ├── pi-ai/                             [@gsd/pi-ai v0.57.1]
│   │   └── src/                           [~42 arquivos .ts]
│   │       ├── index.ts    [32 linhas]
│   │       ├── models.generated.ts [13.387 linhas — catálogo completo]
│   │       ├── providers/  [13 arquivos — Anthropic, OpenAI, Google, Mistral, Bedrock…]
│   │       └── utils/oauth/ [8 arquivos — fluxos OAuth por provedor]
│   │
│   ├── pi-coding-agent/                   [@gsd/pi-coding-agent v0.57.1]
│   │   └── src/                           [~113 arquivos .ts]
│   │       ├── index.ts    [344 linhas — API pública]
│   │       ├── main.ts     [821 linhas — entry point CLI]
│   │       ├── core/       [motor do agente — ~50 arquivos]
│   │       ├── modes/      [interactive, rpc, print — ~30 arquivos]
│   │       ├── cli/        [5 arquivos]
│   │       └── utils/      [10 arquivos]
│   │
│   └── pi-tui/                            [@gsd/pi-tui v0.57.1]
│       └── src/                           [24 arquivos .ts]
│           ├── tui.ts      [1.187 linhas]
│           ├── keys.ts     [1.255 linhas]
│           ├── components/ [10 arquivos]
│           └── ...
│
├── pkg/                                   [binário Bun pré-compilado]
└── scripts/                               [postinstall.js, install/uninstall globais]
```

---

## 4. Tabela Completa de Arquivos .ts por Linhas (top 80)

| Posição | Arquivo (relativo ao root) | Linhas |
|---------|---------------------------|--------|
| 1 | `packages/pi-ai/src/models.generated.ts` | 13.387 |
| 2 | `packages/pi-coding-agent/src/modes/interactive/interactive-mode.ts` | 4.555 |
| 3 | `src/resources/extensions/bg-shell/index.ts` | 3.135 |
| 4 | `packages/pi-coding-agent/src/core/agent-session.ts` | 3.127 |
| 5 | `src/resources/extensions/gsd/auto.ts` | 2.959 |
| 6 | `packages/pi-tui/src/components/editor.ts` | 2.035 |
| 7 | `packages/pi-coding-agent/src/core/package-manager.ts` | 1.794 |
| 8 | `src/resources/extensions/gsd/tests/git-service.test.ts` | 1.695 |
| 9 | `src/resources/extensions/gsd/tests/parsers.test.ts` | 1.687 |
| 10 | `packages/pi-coding-agent/src/core/session-manager.ts` | 1.526 |
| 11 | `packages/pi-coding-agent/src/core/extensions/types.ts` | 1.413 |
| 12 | `packages/pi-tui/src/keys.ts` | 1.255 |
| 13 | `packages/pi-tui/src/tui.ts` | 1.187 |
| 14 | `packages/pi-coding-agent/src/modes/interactive/components/tree-selector.ts` | 1.184 |
| 15 | `packages/pi-coding-agent/src/modes/interactive/theme/theme.ts` | 1.089 |
| 16 | `src/resources/extensions/subagent/index.ts` | 1.071 |
| 17 | `packages/pi-coding-agent/src/modes/interactive/components/session-selector.ts` | 1.019 |
| 18 | `packages/pi-coding-agent/src/core/settings-manager.ts` | 1.013 |
| 19 | `packages/pi-ai/src/providers/google-gemini-cli.ts` | 967 |
| 20 | `packages/pi-coding-agent/src/core/lsp/index.ts` | 943 |
| 21 | `packages/pi-ai/src/providers/anthropic.ts` | 926 |
| 22 | `packages/pi-coding-agent/src/modes/interactive/components/tool-execution.ts` | 920 |
| 23 | `packages/pi-coding-agent/src/core/extensions/runner.ts` | 884 |
| 24 | `packages/pi-coding-agent/src/core/lsp/client.ts` | 880 |
| 25 | `packages/pi-ai/src/providers/openai-codex-responses.ts` | 875 |
| 26 | `packages/pi-coding-agent/src/core/resource-loader.ts` | 868 |
| 27 | `src/resources/extensions/gsd/guided-flow.ts` | 866 |
| 28 | `src/resources/extensions/browser-tools/tools/interaction.ts` | 865 |
| 29 | `src/resources/extensions/mac-tools/index.ts` | 852 |
| 30 | `src/resources/extensions/gsd/worktree-command.ts` | 845 |
| 31 | `src/resources/extensions/gsd/files.ts` | 824 |
| 32 | `packages/pi-coding-agent/src/main.ts` | 821 |
| 33 | `packages/pi-ai/src/providers/openai-completions.ts` | 820 |
| 34 | `packages/pi-coding-agent/src/core/compaction/compaction.ts` | 813 |
| 35 | `packages/pi-tui/src/components/markdown.ts` | 806 |
| 36 | `src/resources/extensions/browser-tools/tools/forms.ts` | 801 |
| 37 | `src/resources/extensions/gsd/tests/migrate-parser.test.ts` | 786 |
| 38 | `src/resources/extensions/gsd/git-service.ts` | 770 |
| 39 | `packages/pi-ai/src/providers/amazon-bedrock.ts` | 751 |
| 40 | `src/resources/extensions/gsd/preferences.ts` | 745 |
| 41 | `packages/pi-coding-agent/src/core/auth-storage.ts` | 719 |
| 42 | `src/resources/extensions/gsd/doctor.ts` | 709 |
| 43 | `packages/pi-coding-agent/src/core/model-registry.ts` | 696 |
| 44 | `src/resources/extensions/gsd/tests/derive-state.test.ts` | 689 |
| 45 | `packages/pi-coding-agent/src/core/lsp/utils.ts` | 682 |
| 46 | `src/resources/extensions/gsd/index.ts` | 674 |
| 47 | `src/resources/extensions/browser-tools/utils.ts` | 660 |
| 48 | `src/resources/extensions/gsd/tests/migrate-transformer.test.ts` | 657 |
| 49 | `packages/pi-tui/src/autocomplete.ts` | 641 |
| 50 | `packages/pi-coding-agent/src/modes/rpc/rpc-mode.ts` | 638 |
| 51 | `src/resources/extensions/get-secrets-from-user.ts` | 625 |
| 52 | `src/resources/extensions/gsd/migrate/parsers.ts` | 624 |
| 53 | `src/resources/extensions/gsd/tests/worktree.test.ts` | 616 |
| 54 | `src/resources/extensions/browser-tools/tools/intent.ts` | 614 |
| 55 | `src/resources/extensions/shared/interview-ui.ts` | 613 |
| 56 | `packages/pi-coding-agent/src/core/model-resolver.ts` | 606 |
| 57 | `packages/pi-ai/src/utils/oauth/google-gemini-cli.ts` | 599 |
| 58 | `packages/pi-coding-agent/src/modes/interactive/components/config-selector.ts` | 592 |
| 59 | `packages/pi-ai/src/providers/mistral.ts` | 582 |
| 60 | `src/resources/extensions/universal-config/scanners.ts` | 579 |
| 61 | `src/resources/extensions/search-the-web/tool-search.ts` | 576 |
| 62 | `packages/pi-agent-core/src/agent.ts` | 568 |
| 63 | `src/resources/extensions/search-the-web/tool-llm-context.ts` | 561 |
| 64 | `packages/pi-coding-agent/src/core/extensions/loader.ts` | 557 |
| 65 | `src/resources/extensions/shared/wizard-ui.ts` | 551 |
| 66 | `packages/pi-coding-agent/src/resources/extensions/memory/pipeline.ts` | 547 |
| 67 | `src/resources/extensions/browser-tools/tools/refs.ts` | 541 |
| 68 | `src/resources/extensions/gsd/migrate/writer.ts` | 539 |
| 69 | `src/resources/extensions/gsd/commands.ts` | 528 |
| 70 | `packages/pi-coding-agent/src/core/tools/hashline.ts` | 525 |
| 71 | `src/resources/extensions/gsd/tests/replan-slice.test.ts` | 522 |
| 72 | `src/resources/extensions/gsd/dashboard-overlay.ts` | 521 |
| 73 | `packages/pi-tui/src/components/input.ts` | 521 |
| 74 | `src/resources/extensions/search-the-web/tool-fetch-page.ts` | 519 |
| 75 | `src/resources/extensions/gsd/tests/doctor.test.ts` | 505 |
| 76 | `packages/pi-coding-agent/src/modes/rpc/rpc-client.ts` | 505 |
| 77 | `src/resources/extensions/gsd/session-forensics.ts` | 500 |
| 78 | `src/resources/extensions/subagent/isolation.ts` | 498 |
| 79 | `packages/pi-ai/src/providers/openai-responses-shared.ts` | 496 |
| 80 | `src/resources/extensions/browser-tools/tools/inspection.ts` | 492 |

*(Lista completa: 402 arquivos, 140.153 linhas)*

---

## 5. Arquitetura de Packages: Como se Relacionam

### Grafo de Dependências

```
gsd-pi (v2.10.6 — CLI raiz)
    │
    ├── @gsd/pi-coding-agent (v0.57.1)
    │       ├── @gsd/native (v0.1.0)
    │       ├── @gsd/pi-agent-core (v0.57.1)
    │       │       └── @gsd/pi-ai (v0.57.1)
    │       ├── @gsd/pi-ai (v0.57.1)
    │       └── @gsd/pi-tui (v0.57.1)
    │               └── @gsd/native (v0.1.0)
    │                   [+ koffi opcional no Windows]
    │
    ├── @gsd/pi-agent-core (v0.57.1)
    ├── @gsd/pi-ai (v0.57.1)
    └── @gsd/pi-tui (v0.57.1)
```

### Tabela de Responsabilidades

| Package | Versão | Origem | Responsabilidade Principal |
|---------|--------|--------|---------------------------|
| `gsd-pi` | 2.10.6 | proprietário | CLI raiz, extensões GSD, orchestração |
| `@gsd/pi-coding-agent` | 0.57.1 | vendorizado de `pi-mono` | Motor do agente, sessões, ferramentas, LSP, TUI interativo, modos |
| `@gsd/pi-ai` | 0.57.1 | vendorizado de `pi-mono` | Abstração de todos os provedores LLM (Anthropic, OpenAI, Google, Mistral, Bedrock, Azure, Codex, GitHub Copilot) |
| `@gsd/pi-agent-core` | 0.57.1 | vendorizado de `pi-mono` | Loop de agente genérico, proxy de ferramentas |
| `@gsd/pi-tui` | 0.57.1 | vendorizado de `pi-mono` | Biblioteca TUI (Editor, Markdown, Select, imagens Kitty/iTerm2, keybindings) |
| `@gsd/native` | 0.1.0 | proprietário GSD | Módulos Rust de alta-performance via N-API |

### Observação sobre `vendorização`

Todos os packages `@gsd/pi-*` são descritos como "vendored from pi-mono" em seus `package.json`. Isto significa que são cópias modificadas de uma suite chamada `pi-mono` (provavelmente o projeto original do criador Mario Zechner / mariozechner). Os alias de módulos no `loader.ts` confirmam isso:

```typescript
"@mariozechner/pi-agent-core": _bundledPiAgentCore,
"@mariozechner/pi-tui": _bundledPiTui,
"@mariozechner/pi-ai": _bundledPiAi,
```

Ou seja: extensões escritas para o `pi` original (mariozechner) funcionam no GSD sem modificações.

---

## 6. O que é Instalado vs. Executado em Runtime

### Instalado (distribuído via npm)

```
gsd-pi/
├── dist/              JS compilado — dist/loader.js é o binário principal
├── packages/*/dist/   JS compilado de cada sub-pacote
├── packages/*/src/    TypeScript source — carregado via jiti em runtime!
├── pkg/               Binário Bun pré-compilado (alternativa ao dist/)
└── src/resources/     Extensões TypeScript — carregadas via jiti em runtime
```

**Dependências de produção bundladas:**
- `@gsd/native` + `@gsd/pi-agent-core` + `@gsd/pi-ai` + `@gsd/pi-coding-agent` + `@gsd/pi-tui`
- `playwright` (browser automation)
- `sharp` (processamento de imagens)

**Bindings nativos Rust (opcionais por plataforma):**
- `@gsd-build/engine-darwin-arm64` (Mac Apple Silicon)
- `@gsd-build/engine-darwin-x64` (Mac Intel)
- `@gsd-build/engine-linux-x64-gnu`
- `@gsd-build/engine-linux-arm64-gnu`
- `@gsd-build/engine-win32-x64-msvc` (Windows)

### Carregamento em Runtime via jiti

O mecanismo central é: **os arquivos `.ts` NÃO são pré-compilados para as extensões**. O loader usa `@mariozechner/jiti` (fork especial com `virtualModules`) para executar TypeScript diretamente:

```
Extensão .ts → jiti (transpila em runtime) → executa com virtualModules
```

Os `virtualModules` injetam as dependências bundladas:
```typescript
"@gsd/pi-coding-agent" → pacote bundlado no binário
"@gsd/pi-ai" → pacote bundlado no binário
"@gsd/pi-tui" → pacote bundlado no binário
// etc.
```

Isso permite que extensões de terceiros importem `from "@gsd/pi-coding-agent"` sem instalação adicional.

---

## 7. Bindings Nativos (package @gsd/native)

O `native.ts` carrega o addon Rust compilado `.node` com a seguinte ordem de resolução:

1. `@gsd-build/engine-{plataforma}` (produção via npm)
2. `native/addon/gsd_engine.{plataforma}.node` (build local release)
3. `native/addon/gsd_engine.dev.node` (build local debug)

### Funções expostas pelo addon Rust (`gsd_engine.node`)

| Categoria | Funções |
|-----------|---------|
| **grep** (ripgrep) | `search`, `grep` |
| **process tree** | `killTree`, `listDescendants`, `processGroupId`, `killProcessGroup` |
| **glob** | `glob`, `invalidateFsScanCache` |
| **highlight** (syntect) | `highlightCode`, `supportsLanguage`, `getSupportedLanguages` |
| **clipboard** | `copyToClipboard`, `readTextFromClipboard`, `readImageFromClipboard` |
| **AST** (ast-grep) | `astGrep`, `astEdit` |
| **html→markdown** | `htmlToMarkdown` |
| **text ANSI** | `wrapTextWithAnsi`, `truncateToWidth`, `sliceWithWidth`, `extractSegments`, `sanitizeText`, `visibleWidth` |
| **fuzzy find** (fd) | `fuzzyFind`, `normalizeForFuzzyMatch`, `fuzzyFindText` |
| **diff** | `generateDiff` |
| **images** | `NativeImage` (decode/encode/resize) |
| **TTSR** | `ttsrCompileRules`, `ttsrCheckBuffer`, `ttsrFreeRules` |
| **stream** | `processStreamChunk`, `stripAnsiNative`, `sanitizeBinaryOutputNative` |
| **gsd-parser** | `parseFrontmatter`, `extractSection`, `extractAllSections`, `batchParseGsdFiles`, `parseRoadmapFile` |
| **truncate** | `truncateTail`, `truncateHead`, `truncateOutput` |
| **json-parse** | `parseJson`, `parsePartialJson`, `parseStreamingJson` |
| **xxhash** | `xxHash32` |

**Plataformas suportadas:** darwin-arm64, darwin-x64, linux-x64-gnu, linux-arm64-gnu, win32-x64-msvc

---

## 8. Relação entre gsd-pi e pi-coding-agent

O `gsd-pi` é um **wrapper e extensão** sobre `@gsd/pi-coding-agent`:

1. **Configuração via `piConfig`**: O `package.json` raiz define `piConfig.name = "gsd"` e `piConfig.configDir = ".gsd"`, sobrescrevendo os padrões do pi-coding-agent (`name = "pi"`, `configDir = ".pi"`).

2. **Extensão GSD**: Todo o comportamento específico do GSD (roadmaps, milestones, worktrees, doctor, auto-mode, etc.) vive em `src/resources/extensions/gsd/`. Esta extensão é carregada pelo sistema de extensões do pi-coding-agent.

3. **Extensões bundladas**: O GSD inclui extensões prontas que o pi-coding-agent genérico não tem: bg-shell, browser-tools, context7, search-the-web, subagent, ttsr, etc.

4. **O GSD NÃO modifica o core**: A arquitetura do motor (AgentSession, SessionManager, ferramentas de código) é 100% herdada do pi-coding-agent sem alteração.
