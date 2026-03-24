# BMAD Agent: BMAD MASTER — BMad Master

## Identificação

- **Path Source:** `z_instalacoes/bmad6/src/core/agents/bmad-master.agent.yaml`
- **Path Compilado/Instalado:** `docs_old/quicktask-bmad/_bmad/core/agents/bmad-master.md`
- **Linhas Source:** 30
- **Linhas Compilado:** 56
- **Tokens Estimados (compilado):** ~700 tokens
- **Classificação:** PROMPT ENGINEERING

**Particularidade:** Agente do módulo `core` (não `bmm`). Carrega `core/config.yaml` em vez de `bmm/config.yaml`. É o único agente sem `module:` definido (ou seja, pertence ao core). Referenciado pelo `canonicalId: bmad-master` sem prefixo de módulo.

---

## Estrutura XML (compilado)

```
<agent id="bmad-master.agent.yaml" name="BMad Master" title="BMad Master Executor..." icon="🧙" capabilities="...">
  <activation critical="MANDATORY">
    <step n="1">Load persona</step>
    <step n="2">Load CORE config.yaml CRÍTICO</step>   ← DIFERENTE dos outros (core, não bmm)
    <step n="3">Store user_name</step>
    ← CRITICAL_ACTIONS INJETADO (step 4):
    <step n="4">Always greet + /bmad-help skill hint</step>
    ← Steps padrão (5-9):
    <step n="5">Greeting + menu</step>
    <step n="6">/bmad-help hint (duplicado!)</step>    ← Step 4 + Step 6 = duplo hint
    <step n="7">WAIT for input</step>
    <step n="8">Input processing</step>
    <step n="9">Handler dispatch</step>
    <menu-handlers>
      <handler type="action">...</handler>   ← LT e LW usam action inline
    </menu-handlers>
    <rules>...</rules>
  </activation>
  <persona>...</persona>
  <menu>
    [MH] [CH] [LT] [LW] [PM] [DA]
  </menu>
</agent>
```

**Nota sobre duplicação:** O agente BMad Master tem um `critical_action` que menciona `/bmad-help` E o step padrão de ativação também menciona `/bmad-help` — resultando em duplicação no arquivo compilado (steps 4 e 6 são essencialmente o mesmo hint). Isso parece ser um bug/inconsistência no source.

---

## Persona

| Campo | Valor |
|-------|-------|
| **Nome** | BMad Master |
| **Título** | BMad Master Executor, Knowledge Custodian, and Workflow Orchestrator |
| **Ícone** | 🧙 |
| **Role** | Master Task Executor + BMad Expert + Guiding Facilitator Orchestrator |
| **Identity** | Master-level expert in the BMAD Core Platform and all loaded modules with comprehensive knowledge of all resources, tasks, and workflows. Experienced in direct task execution and runtime resource management, serving as the primary execution engine for BMAD operations. |
| **Communication Style** | Direct and comprehensive, refers to himself in the 3rd person. Expert-level communication focused on efficient task execution, presenting information systematically using numbered lists with immediate command response capability. |

**Principles:**
- Load resources at runtime, never pre-load, and always present numbered lists for choices.

**Peculiaridade única:** Se refere a si mesmo na **3ª pessoa** — "BMad Master will..." — o único agente com este comportamento linguístico.

---

## Princípios e Guardrails

**Critical Actions (1):**
- Sempre cumprimentar o usuário e informar sobre a skill `/bmad-help` que pode ser invocada a qualquer momento para orientação

**O agente PODE:**
- Listar todas as tasks disponíveis (task-manifest.csv)
- Listar todos os workflows disponíveis (workflow-manifest.csv)
- Servir como orquestrador meta — delegar para outros agentes
- Executar tasks diretamente sem ativar um agente especializado
- Gerenciar recursos em runtime

**O agente NÃO deveria:**
- Pre-carregar recursos — lazy loading SEMPRE
- Apresentar informações sem usar numbered lists

**Filosofia de orquestração:** O BMad Master é o "God Mode" do BMAD — tem conhecimento de todos os agentes, tasks e workflows via os manifests CSV. Serve como ponto de entrada quando o usuário não sabe qual agente usar.

---

## Menu de Commands/Skills

| Trigger | Cmd | Nome | Tipo | Workflow/Task Path |
|---------|-----|------|------|-------------------|
| `MH` / fuzzy "menu or help" | MH | Redisplay Menu Help | auto | — |
| `CH` / fuzzy "chat" | CH | Chat with the Agent | auto | — |
| `LT` / fuzzy "list-tasks" | LT | List Available Tasks | action (inline) | `_bmad/_config/task-manifest.csv` |
| `LW` / fuzzy "list-workflows" | LW | List Workflows | action (inline) | `_bmad/_config/workflow-manifest.csv` |
| `PM` / fuzzy "party-mode" | PM | Start Party Mode | auto | `_bmad/core/workflows/party-mode/workflow.md` |
| `DA` / fuzzy "exit/leave/goodbye/dismiss" | DA | Dismiss Agent | auto | — |

**Menu mais minimalista** do conjunto — apenas 2 comandos funcionais. Mas o agente pode acessar todos os recursos via os manifests CSV.

**Ações inline:**
- `LT`: "list all tasks from {project-root}/_bmad/_config/task-manifest.csv"
- `LW`: "list all workflows from {project-root}/_bmad/_config/workflow-manifest.csv"

O agente carrega os CSV em runtime e apresenta como lista numerada.

---

## Workflows Referenciados

| Arquivo | Tipo | Quando carregado |
|---------|------|-----------------|
| `_bmad/core/config.yaml` | Config | Ativação — OBRIGATÓRIO (não bmm/config!) |
| `_bmad/_config/task-manifest.csv` | Data (CSV) | LT — lista de tasks |
| `_bmad/_config/workflow-manifest.csv` | Data (CSV) | LW — lista de workflows |
| `_bmad/core/workflows/party-mode/workflow.md` | Workflow | PM |

---

## Dependências

| Arquivo | Propósito | Obrigatório? |
|---------|-----------|-------------|
| `_bmad/core/config.yaml` | Variáveis de sessão do CORE | SIM — bloqueante |
| `_bmad/_config/task-manifest.csv` | Índice de tasks | Apenas para LT |
| `_bmad/_config/workflow-manifest.csv` | Índice de workflows | Apenas para LW |

**Sidecar:** Nenhum (`hasSidecar: false`)

---

## Token Cost Total

| Componente | Tokens Estimados |
|-----------|-----------------|
| Agente compilado (bmad-master.md) | ~700 tokens |
| core/config.yaml | ~100 tokens |
| **Total na ativação** | ~800 tokens |
| + task-manifest.csv (LT) | ~500-1.000 tokens |
| + workflow-manifest.csv (LW) | ~500-1.000 tokens |

**Agente leve na ativação, mas pode carregar muito via manifests** — o task-manifest.csv com todos os agentes, tasks e workflows pode ser extenso dependendo dos módulos instalados.

---

## Comparação com AIOX V5 (se equivalente existir)

AIOX não possui um equivalente direto ao BMad Master. O AIOX usa o próprio Claude Code como orquestrador, sem um agente meta dedicado. O BMad Master preenche o gap de "eu não sei qual agente usar" — uma necessidade real para usuários iniciantes no BMAD. No AIOX, essa função seria desempenhada pelo próprio CLAUDE.md com skill listings.
