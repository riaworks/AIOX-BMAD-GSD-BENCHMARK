# BMAD-02: Compilation Pipeline

**Versão analisada:** BMAD Method v6.1.0
**Data da análise:** 2026-03-13
**Source path:** `z_instalacoes/bmad6/src/`
**Legado instalado:** `docs_old/quicktask-bmad/_bmad/`
**Tools path:** `z_instalacoes/bmad6/tools/`

---

## Visão Geral do Pipeline

O BMAD v6.1 usa um pipeline de compilação Node.js onde arquivos-fonte YAML (`*.agent.yaml`) são transformados em arquivos Markdown compilados (`.md`) durante a instalação via CLI. O processo não é um compilador tradicional — é um **gerador de launchers + injetor de contexto XML**, operado pelo comando `npx bmad-method install`.

### Fluxo completo: Source → Installed

```
src/bmm/agents/pm.agent.yaml         (YAML declarativo)
           ↓
tools/cli/installers/lib/core/installer.js  (orquestra tudo)
           ↓
tools/cli/installers/lib/core/config-collector.js  (coleta config do usuário)
           ↓
tools/cli/installers/lib/ide/shared/agent-command-generator.js  (gera launchers)
           ↓
tools/cli/installers/lib/ide/templates/agent-command-template.md  (template do launcher)
           ↓
_bmad/bmm/agents/pm.md               (launcher instalado no projeto do usuário)
```

O arquivo `pm.md` instalado **não é o agente compilado completo** — é um **launcher** que instrui o LLM a carregar o agente real de `_bmad/bmm/agents/pm.md`. A compilação real acontece numa etapa separada que converte o YAML source em um documento Markdown com XML embutido dentro de um bloco de código.

---

## Tools de Build

### `tools/bmad-npx-wrapper.js`
Wrapper NPX para execução via `npx bmad-method install`. Ponto de entrada público.

### `tools/cli/bmad-cli.js`
CLI principal usando `commander`. Carrega dinamicamente todos os arquivos `.js` em `tools/cli/commands/` e registra cada um como subcomando. Verifica atualizações via npm de forma assíncrona. Suporta Windows via `process.stdin` fix.

**Comandos registrados:**
- `install` — Instala agentes e ferramentas BMAD
- `status` — Exibe status da instalação atual
- `uninstall` — Remove instalação BMAD

### `tools/cli/commands/install.js`
Orquestra o fluxo de instalação:
- `--debug` — ativa `BMAD_DEBUG_MANIFEST=true`
- `--modules <ids>` — seleciona módulos para instalar (ex: `bmm,bmb`)
- `--tools <ids>` — configura IDEs (ex: `claude-code,cursor`)
- `--action <type>` — `install`, `update`, `quick-update`, `compile-agents`
- `--user-name` / `--communication-language` / `--document-output-language` / `--output-folder`
- `--yes` / `-y` — aceita todos os defaults sem prompts

**Três fluxos distintos:**
1. `quick-update` — preserva settings, atualiza módulos
2. `compile-agents` — recompila agentes com customizações aplicadas
3. `install` — fluxo completo (padrão)

### `tools/cli/installers/lib/core/installer.js`
Classe `Installer` — orquestra o pipeline completo. Usa:
- `Detector` — detecta instalações existentes
- `Manifest` — lê/escreve `manifest.yaml`
- `ModuleManager` — gerencia módulos (builtin e externos npm)
- `IdeManager` — gerencia configurações de IDE
- `FileOps` — operações de arquivo com substituição de placeholder
- `Config` — gerencia configurações de módulo
- `XmlHandler` — processa XML nos arquivos de agente
- `DependencyResolver` — resolve dependências entre módulos
- `ConfigCollector` — coleta configurações via prompts interativos
- `IdeConfigManager` — gerencia configurações específicas de IDE
- `ManifestGenerator` — gera todos os arquivos CSV de manifesto

**Método chave `copyFileWithPlaceholderReplacement`:** Copia arquivos de texto com possibilidade de substituição de placeholders (ex: `_bmad` → nome customizado da pasta). Suporta extensões: `.md`, `.yaml`, `.yml`, `.txt`, `.json`, `.js`, `.ts`, `.html`, `.css`, `.sh`, `.bat`, `.csv`, `.xml`.

### `tools/cli/installers/lib/core/manifest-generator.js`
Classe `ManifestGenerator` — gera 7 arquivos CSV de manifesto na instalação:
1. `manifest.yaml` — manifesto principal da instalação
2. `workflow-manifest.csv` — todos os workflows disponíveis
3. `skill-manifest.csv` — todas as skills (SKILL.md)
4. `agent-manifest.csv` — todos os agentes com metadata
5. `task-manifest.csv` — todas as tarefas disponíveis
6. `tool-manifest.csv` — todas as ferramentas
7. `files-manifest.csv` — inventário de todos os arquivos instalados

**Detecção de Skills:** Um diretório é uma skill se contiver `bmad-skill-manifest.yaml` com `type: skill` E um arquivo `SKILL.md`.

### `tools/cli/installers/lib/core/config-collector.js`
Coleta configurações do usuário durante a instalação. Lê `module.yaml` de cada módulo para saber quais perguntas fazer. Detecta instalações V6+ pela presença de `_config/manifest.yaml`.

### `tools/cli/installers/lib/ide/shared/agent-command-generator.js`
Classe `AgentCommandGenerator` — gera launchers para cada agente. Suporta dois formatos de naming:
- **Dash format (NOVO padrão):** `bmad-agent-bmm-pm.md`
- **Underscore/Colon format (LEGACY):** `bmad_bmm_agent_pm.md`

O launcher usa o template em `tools/cli/installers/lib/ide/templates/agent-command-template.md`.

### `tools/cli/installers/lib/ide/shared/skill-manifest.js`
Gerencia `bmad-skill-manifest.yaml`:
- **Single-entry:** `canonicalId` no topo — aplica a todos os arquivos do diretório
- **Multi-entry:** keyed por nome de arquivo fonte (ex: `pm.agent.yaml`)

### `tools/cli/installers/lib/ide/shared/path-utils.js`
Utilitários de naming convention:
- `toDashPath()` — converte `bmm/agents/pm.md` → `bmad-agent-bmm-pm.md`
- `toUnderscorePath()` — formato legado `bmad_bmm_agent_pm.md`
- `resolveSkillName()` — usa `canonicalId` se disponível, senão deriva do path

### `tools/cli/installers/lib/ide/shared/module-injections.js`
Gerencia injeções de conteúdo em agentes baseadas em `injections.yaml`. Permite que sub-módulos injetem instruções em agentes existentes (sistema de extensão).

### `tools/lib/xml-utils.js`
Utilitário único: `escapeXml(text)` — escapa caracteres especiais XML (`&`, `<`, `>`, `"`, `'`). Usado durante a compilação para inserir texto seguro em atributos XML.

### `tools/schema/agent.js`
Schema Zod para validação de arquivos `*.agent.yaml`. Ver seção de Schema Validation.

### `tools/validate-agent-schema.js`
CLI que varre `src/{core,bmm}/agents/**/*.agent.yaml` e valida contra o schema Zod. Saída: `✅` ou `❌` por arquivo.

### `tools/build-docs.mjs`
Pipeline de build de documentação (não é o build dos agentes — é para o site Astro+Starlight). Gera `llms.txt` e `llms-full.txt` com limite de 600.000 chars (~150k tokens) para consumo por LLMs.

---

## Arquitetura SKILL.md (novo em v6.1)

### O que é SKILL.md

`SKILL.md` é um **entrypoint declarativo** para skills/workflows, introduzido em v6.1. Cada diretório de skill contém um `SKILL.md` com frontmatter YAML que declara nome e descrição, mais uma instrução simples de execução.

**Estrutura de um SKILL.md:**
```yaml
---
name: bmad-dev-story
description: 'Execute story implementation following a context filled story spec file...'
---

Follow the instructions in [workflow.md](workflow.md).
```

### Como funciona como entrypoint

1. O `ManifestGenerator` identifica diretórios de skill pela presença de `bmad-skill-manifest.yaml` com `type: skill` E um `SKILL.md`
2. O `AgentCommandGenerator` lê o `SKILL.md` para gerar o launcher da skill para o IDE
3. O launcher instalado instrui o LLM: "Follow the instructions in [workflow.md](workflow.md)"
4. A skill é invocada via trigger no menu do agente com `exec: "skill:bmad-dev-story"`

### Skills encontradas em v6.1 (src/)

| Path | Skill Name | Descrição |
|------|-----------|-----------|
| `bmm/workflows/1-analysis/bmad-create-product-brief/` | bmad-create-product-brief | Criar product brief executivo |
| `bmm/workflows/1-analysis/research/bmad-domain-research/` | bmad-domain-research | Pesquisa de domínio industrial |
| `bmm/workflows/2-plan-workflows/bmad-create-ux-design/` | bmad-create-ux-design | Criar design UX |
| `bmm/workflows/4-implementation/bmad-create-story/` | bmad-create-story | Preparar story com contexto completo |
| `bmm/workflows/4-implementation/bmad-dev-story/` | bmad-dev-story | Executar implementação de story |
| `bmm/workflows/bmad-quick-flow/bmad-quick-dev/` | bmad-quick-dev | Quick Flow Develop |
| `bmm/workflows/bmad-quick-flow/bmad-quick-dev-new-preview/` | bmad-quick-dev-new-preview | Quick Dev unificado (experimental) |
| `core/tasks/bmad-advanced-elicitation/` | bmad-advanced-elicitation | Elicitação avançada de requisitos |
| `core/tasks/bmad-editorial-review-prose/` | bmad-editorial-review-prose | Revisão editorial de prosa |
| `core/tasks/bmad-editorial-review-structure/` | bmad-editorial-review-structure | Revisão editorial de estrutura |
| `core/tasks/bmad-help/` | bmad-help | Orientação sobre próximo passo |
| `core/tasks/bmad-index-docs/` | bmad-index-docs | Indexar documentação do projeto |
| `core/tasks/bmad-review-adversarial-general/` | bmad-review-adversarial-general | Review adversarial |
| `core/tasks/bmad-review-edge-case-hunter/` | bmad-review-edge-case-hunter | Caçar edge cases |
| `core/tasks/bmad-shard-doc/` | bmad-shard-doc | Fragmentar documentos grandes |
| `core/workflows/bmad-brainstorming/` | bmad-brainstorming | Sessão de brainstorming facilitada |
| `core/workflows/bmad-party-mode/` | bmad-party-mode | Party Mode (múltiplos agentes) |

### Comparação com o sistema anterior

**Antes (v5/v6.0):** Workflows eram referenciados diretamente via path absoluto nos menus dos agentes:
```yaml
exec: "{project-root}/_bmad/bmm/workflows/4-implementation/dev-story/workflow.yaml"
```
O agente carregava o arquivo workflow YAML e usava `workflow.xml` como motor de execução.

**Em v6.1 com SKILL.md:** A skill tem identidade própria (`canonicalId: bmad-dev-story`), é tratada como artefato de primeira classe no manifesto, tem launcher dedicado no IDE, e é invocada por nome semântico:
```yaml
exec: "skill:bmad-dev-story"
```
O LLM resolve `skill:bmad-dev-story` buscando o SKILL.md instalado em `_bmad/bmm/...` e seguindo suas instruções que apontam para o `workflow.md` local.

---

## Config Files

### `_config/manifest.yaml`

Manifesto da instalação gerado automaticamente pelo installer. Registra versão, data, módulos instalados (com source, npmPackage, repoUrl) e IDEs configuradas.

```yaml
installation:
  version: 6.0.3
  installDate: 2026-02-25T23:56:15.258Z
modules:
  - name: core
    source: built-in
  - name: bmm
    source: built-in
  - name: bmb
    source: external
    npmPackage: bmad-builder
ides:
  - claude-code
```

### `_config/agents/` — Customize Files

Cada agente tem um arquivo `[module]-[agente].customize.yaml` gerado automaticamente. Permite sobrescrever qualquer seção do agente sem modificar os arquivos fonte.

**Campos customizáveis:**
- `agent.metadata.name` — Sobrescrever nome do agente
- `persona.role/identity/communication_style/principles` — Substituir persona inteira (não merge)
- `critical_actions[]` — Adicionar ações críticas (append após as padrão)
- `memories[]` — Adicionar memórias persistentes do agente
- `menu[]` — Adicionar itens de menu customizados (append ao menu base)
- `prompts[]` — Adicionar prompts para handlers `action="#id"`

**Exemplo de agents no legado analisado:**
- `bmm-analyst.customize.yaml`, `bmm-architect.customize.yaml`, `bmm-dev.customize.yaml`
- `core-bmad-master.customize.yaml`
- `bmb-agent-builder.customize.yaml`, etc.

Todos os arquivos analisados tinham todos os campos em branco (valores default), indicando que nenhuma customização foi aplicada neste projeto.

### `_config/ides/claude-code.yaml`

Configuração do IDE Claude Code:
```yaml
ide: claude-code
configured_date: 2026-02-25T23:56:16.247Z
configuration:
  _noConfigNeeded: true
```
Claude Code não necessita de configuração especial — é o IDE mais simples de integrar. IDEs como Cursor, Windsurf, Kilo e Codex têm configurações mais elaboradas.

### `_config/*.csv` — Manifests CSV

Gerados pelo `ManifestGenerator` durante instalação:
- `agent-manifest.csv` — Nome, displayName, title, icon, capabilities, role, identity, communicationStyle, principles, module, path de cada agente
- `workflow-manifest.csv`, `task-manifest.csv`, `tool-manifest.csv`, `files-manifest.csv`
- `bmad-help.csv` — Índice de ajuda para o comando `/bmad-help`

O `agent-manifest.csv` é usado pelo agente SM no comando Epic Retrospective (`data: "{project-root}/_bmad/_config/agent-manifest.csv"`).

---

## Comparação Source → Compiled

### O que o compilador ADICIONA

O compilador (`XmlHandler` + `AgentCommandGenerator`) transforma o YAML source em Markdown compilado, adicionando:

1. **Frontmatter YAML** com `name` e `description` (extraídos do YAML source)
   ```markdown
   ---
   name: "pm"
   description: "Product Manager"
   ---
   ```

2. **Instrução de personagem** (hardcoded no template):
   ```
   You must fully embody this agent's persona and follow all activation instructions
   exactly as specified. NEVER break character until given an exit command.
   ```

3. **Bloco de código XML** envolvendo todo o conteúdo do agente:
   ````
   ```xml
   <agent id="..." name="..." title="..." icon="..." capabilities="...">
   ...
   </agent>
   ```
   ````

4. **Tag `<activation critical="MANDATORY">`** com steps numerados de ativação:
   - Step 1: Carrega persona do arquivo atual (já em contexto)
   - Step 2: **Carrega `config.yaml`** do módulo — armazena `{user_name}`, `{communication_language}`, `{output_folder}` como variáveis de sessão. **CRÍTICO: PARA se não conseguir.**
   - Step 3: Memoriza nome do usuário
   - Steps extras se houver `critical_actions` no YAML: cada item vira um `<step n="N">`
   - Step N: Exibe saudação com nome do usuário + idioma + menu numerado
   - Step N+1: Informa sobre `/bmad-help`
   - Step N+2: PARA e aguarda input do usuário
   - Step N+3: Lógica de processamento de input (número/texto/fuzzy/ambíguo)
   - Step N+4: Verifica handlers e executa

5. **Bloco `<menu-handlers>`** injetado automaticamente com apenas os handlers necessários para os itens de menu do agente:
   - `<handler type="exec">` — carrega e segue arquivo .md
   - `<handler type="workflow">` — carrega `workflow.xml` e passa YAML como parâmetro
   - `<handler type="data">` — carrega arquivo de dados como `{data}`
   - `<handler type="action">` — executa inline ou referencia prompt por `#id`

6. **Bloco `<rules>`** sempre injetado:
   - Comunicar em `{communication_language}`
   - Manter personagem até exit
   - Exibir menu na ordem dada
   - Carregar arquivos APENAS quando necessário

7. **Tag `<persona>`** com dados do YAML transformados via `escapeXml()` (apostrofes → `&apos;`, etc.)

8. **Tag `<menu>`** com itens transformados de YAML para XML:
   - YAML `trigger: "BP or fuzzy match on brainstorm-project"` → atributo `cmd`
   - `exec: "skill:bmad-brainstorming"` → exec resolvido para path absoluto
   - `exec: "skill:X"` → path real do SKILL.md instalado
   - Adicionados automaticamente: `[MH] Redisplay Menu Help`, `[CH] Chat`, `[PM] Party Mode`, `[DA] Dismiss Agent`

9. **Tag `<prompts>`** com conteúdo de prompts (para agentes que têm prompts definidos como QA)

10. **Tag `<step>` extras** para `critical_actions` — cada item do array vira um step numerado na sequência de ativação, **antes** do step de greeting

### O que o compilador REMOVE

- A estrutura hierárquica YAML (`agent:`, `metadata:`, `persona:`, `menu:` como campos YAML)
- Comentários e notas no YAML source (como `# Architect Agent Definition`)
- O campo `module:` da metadata (não aparece no XML compilado)
- O campo `hasSidecar:` (usado internamente pelo installer, não vai para o XML)
- O campo `id:` do YAML source (substituído por `id` derivado do path no atributo XML)
- Listas de principles em formato `|` — convertidas para texto linear com `-` separadores

### Feature Injection Automática

| Feature | Origem | Sempre? |
|---------|--------|---------|
| Instrução "NEVER break character" | Template hardcoded | Sempre |
| Step 1: Load persona | Gerado | Sempre |
| Step 2: Load config.yaml CRÍTICO | Gerado | Sempre |
| Steps de critical_actions | YAML `critical_actions[]` | Se houver critical_actions |
| Step: greeting + menu | Gerado | Sempre |
| Step: /bmad-help hint | Gerado | Sempre |
| Step: WAIT for input | Gerado | Sempre |
| Step: Input processing logic | Gerado | Sempre |
| handler `exec` | Detectado nos itens de menu | Se houver item com exec |
| handler `workflow` | Detectado nos itens de menu | Se houver item com workflow |
| handler `data` | Detectado nos itens de menu | Se houver item com data |
| handler `action` | Detectado nos itens de menu | Se houver item com action |
| `<rules>` block | Hardcoded | Sempre |
| Item [MH] Menu Help | Auto-injetado | Sempre |
| Item [CH] Chat | Auto-injetado | Sempre |
| Item [PM] Party Mode | Auto-injetado | Sempre |
| Item [DA] Dismiss Agent | Auto-injetado | Sempre |

---

## Schema Validation

O schema Zod em `tools/schema/agent.js` valida arquivos `*.agent.yaml` em tempo de desenvolvimento/CI.

### Estrutura obrigatória do agente YAML

```yaml
agent:
  metadata:
    id: string (non-empty)
    name: string (non-empty)
    title: string (non-empty)
    icon: string (non-empty)
    module: string (optional)
    capabilities: string (optional)
    hasSidecar: boolean (obrigatório)

  persona:
    role: string (non-empty)
    identity: string (non-empty)
    communication_style: string (non-empty)
    principles: string | string[] (min 1)

  critical_actions: string[] (opcional)

  menu: MenuItem[] (min 1 item)

  prompts: Prompt[] (opcional)

  discussion: boolean (opcional)
  conversational_knowledge: object[] (opcional, recomendado se discussion: true)
```

### Formatos de Menu Item

**Formato Legacy (trigger simples):**
```yaml
- trigger: "create-prd"           # ou "CP or fuzzy match on create-prd"
  exec: "path/to/file.md"
  description: "[CP] Create PRD..."
  # Obrigatório: ao menos um de exec, action, tmpl, data, validate-workflow
```

**Formato Multi (múltiplos triggers):**
```yaml
- multi: "categoria"
  triggers:
    - trigger: "subtrigger-1"
      input: "description"
      route: "path/to/handler"
```

### Regras de Trigger

- **Simples:** `kebab-case` (`/^[a-z0-9]+(?:-[a-z0-9]+)*$/`)
- **Compound:** `"XX or fuzzy match on kebab-name"` — shortcut derivado automaticamente da primeira letra de cada palavra do kebab (ex: `create-prd` → `CP`)
- **Uniqueness:** Sem triggers duplicados no mesmo agente

### Validação via CI

```bash
npm run validate:schemas   # Valida todos os *.agent.yaml
npm run test:schemas       # Testes unitários do schema
npm run test:refs          # Valida referências de arquivo (CSV)
```

---

## data/ — Dados e Templates

### `src/bmm/data/project-context-template.md` (= `_bmad/bmm/data/project-context-template.md`)

Template de contexto para sessões de brainstorming. Contém seções de orientação sobre áreas de exploração: problemas do usuário, ideias de features, abordagens técnicas, UX, modelo de negócio, diferenciação, riscos técnicos, métricas de sucesso.

Este arquivo é passado como `data` no menu do Analyst para o comando Brainstorm Project:
```yaml
data: "{project-root}/_bmad/bmm/data/project-context-template.md"
```

O arquivo SOURCE e o COMPILADO são **idênticos** — `data/` não passa por transformação.

### `_bmad/bmm/config.yaml` — Configuração do Módulo

Gerado durante a instalação. Contém as variáveis de sessão que TODOS os agentes BMM carregam no Step 2 da ativação:

```yaml
project_name: quicktask-bmad
user_skill_level: intermediate
planning_artifacts: "{project-root}/_bmad-output/planning-artifacts"
implementation_artifacts: "{project-root}/_bmad-output/implementation-artifacts"
project_knowledge: "{project-root}/docs"
user_name: Jmdri
communication_language: Portuguese
document_output_language: Portuguese
output_folder: "{project-root}/_bmad-output"
```

### `_bmad/core/config.yaml` — Configuração do Core

Mesmo padrão, mas para o módulo core (usado pelo BMad Master).

### Sidecars

**`tech-writer-sidecar/documentation-standards.md`:**
Padrões CommonMark e guia de estilo técnico. Contém:
- User Specified CRITICAL Rules (personalizável pelo usuário via comando [US])
- General CRITICAL Rules (regras fixas)
- Regras de formatação: headers ATX, fenced code blocks, listas consistentes, links inline

**`storyteller-sidecar/story-preferences.md`:** Template vazio para registrar preferências de narrativa do usuário. **`storyteller-sidecar/stories-told.md`:** Log de histórias contadas (integração de memória do storyteller).

Os sidecars são copiados para `_bmad/_memory/[nome]-sidecar/` na instalação e **não compilados** — são arquivos Markdown puros que o agente lê em tempo de execução.
