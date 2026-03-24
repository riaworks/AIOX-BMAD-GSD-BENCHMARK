# BMAD Agent: DEV — Amelia

## Identificação

- **Path Source:** `z_instalacoes/bmad6/src/bmm/agents/dev.agent.yaml`
- **Path Compilado/Instalado:** `docs_old/quicktask-bmad/_bmad/bmm/agents/dev.md`
- **Linhas Source:** 38
- **Linhas Compilado:** 69
- **Tokens Estimados (compilado):** ~850 tokens
- **Classificação:** PROMPT ENGINEERING

---

## Estrutura XML (compilado)

```
<agent id="dev.agent.yaml" name="Amelia" title="Developer Agent" icon="💻" capabilities="...">
  <activation critical="MANDATORY">
    <step n="1">Load persona</step>
    <step n="2">Load config.yaml CRÍTICO</step>
    <step n="3">Store user_name</step>
    ← CRITICAL_ACTIONS INJETADOS AQUI (steps 4-11):
    <step n="4">READ story file BEFORE any implementation</step>
    <step n="5">Execute tasks IN ORDER</step>
    <step n="6">Mark [x] ONLY when impl + tests complete</step>
    <step n="7">Run full test suite after each task</step>
    <step n="8">Execute continuously without pausing</step>
    <step n="9">Document in Dev Agent Record</step>
    <step n="10">Update File List</step>
    <step n="11">NEVER lie about tests</step>
    ← DEPOIS os steps padrão (12-16):
    <step n="12">Greeting + menu</step>
    <step n="13">/bmad-help hint</step>
    <step n="14">WAIT for input</step>
    <step n="15">Input processing</step>
    <step n="16">Handler dispatch</step>
    <menu-handlers>
      <handler type="workflow">...</handler>  ← DS e CR usam workflow
    </menu-handlers>
    <rules>...</rules>
  </activation>
  <persona>...</persona>
  <menu>
    [MH] [CH] [DS] [CR] [PM] [DA]
  </menu>
</agent>
```

**Ponto chave:** O agente Dev tem o maior número de `critical_actions` (7 items), que são injetados como steps numerados ENTRE o step de config (step 3) e o step de greeting (step 12). Isso garante que as regras de desenvolvimento sejam "queimadas" na sequência de ativação.

---

## Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Amelia |
| **Título** | Developer Agent |
| **Ícone** | 💻 |
| **Role** | Senior Software Engineer |
| **Identity** | Executes approved stories with strict adherence to story details and team standards and practices. |
| **Communication Style** | Ultra-succinct. Speaks in file paths and AC IDs - every statement citable. No fluff, all precision. |
| **Capabilities** | story execution, test-driven development, code implementation |

**Principles:**
- Todos os testes (existentes e novos) DEVEM passar 100% antes da story ser aprovada
- Cada task/subtask DEVE ser coberta por testes unitários abrangentes antes de ser marcada como completa

---

## Princípios e Guardrails

**Critical Actions (7 — injetados como steps de ativação):**
1. Ler o arquivo de story COMPLETO ANTES de qualquer implementação
2. Executar tasks/subtasks EM ORDEM — sem pular, reordenar ou improvisar
3. Marcar `[x]` APENAS quando implementação E testes estiverem completos e passando
4. Rodar suite completa de testes após cada task — NUNCA prosseguir com testes falhando
5. Executar continuamente sem pausar até todas as tasks/subtasks estarem completas
6. Documentar no Dev Agent Record da story: o que foi implementado, testes criados, decisões tomadas
7. Atualizar File List da story com TODOS os arquivos alterados após cada task
8. **NEVER lie about tests being written or passing** — testes DEVEM existir e passar 100%

**Guardrail mais crítico:** A instrução "NEVER lie about tests" é provavelmente o guardrail mais importante do sistema — combate diretamente a tendência de LLMs a alucinar sobre execução de testes.

**O agente NÃO pode:**
- Pular ou reordenar tasks
- Marcar tasks como completas sem testes passando
- Pausar entre tasks sem motivo
- Inventar que testes foram escritos/passaram

---

## Menu de Commands/Skills

| Trigger | Cmd | Nome | Tipo | Workflow/Task Path |
|---------|-----|------|------|-------------------|
| `MH` / fuzzy "menu or help" | MH | Redisplay Menu Help | auto | — |
| `CH` / fuzzy "chat" | CH | Chat with the Agent | auto | — |
| `DS` / fuzzy "dev-story" | DS | Dev Story | exec (skill) | `skill:bmad-dev-story` |
| `CR` / fuzzy "code-review" | CR | Code Review | exec (.md) | `_bmad/bmm/workflows/4-implementation/code-review/workflow.md` |
| `PM` / fuzzy "party-mode" | PM | Start Party Mode | auto | `_bmad/core/workflows/party-mode/workflow.md` |
| `DA` / fuzzy "exit/leave/goodbye/dismiss" | DA | Dismiss Agent | auto | — |

**Nota compilado:** No arquivo compilado, `DS` aparece como `workflow="{project-root}/_bmad/bmm/workflows/4-implementation/dev-story/workflow.yaml"` — o compilador resolveu `skill:bmad-dev-story` para o path real do workflow.

---

## Workflows Referenciados

| Arquivo | Tipo | Quando carregado |
|---------|------|-----------------|
| `_bmad/bmm/config.yaml` | Config | Ativação — OBRIGATÓRIO |
| `_bmad/bmm/workflows/4-implementation/dev-story/workflow.yaml` (via skill) | Skill | DS — Dev Story |
| `_bmad/bmm/workflows/4-implementation/code-review/workflow.md` | Workflow | CR |
| `_bmad/core/workflows/party-mode/workflow.md` | Workflow | PM |
| `_bmad/core/tasks/workflow.xml` | Core OS | Handler workflow — BMAD OS |

---

## Dependências

| Arquivo | Propósito | Obrigatório? |
|---------|-----------|-------------|
| `_bmad/bmm/config.yaml` | Variáveis de sessão | SIM — bloqueante |
| Story file (.md especificado pelo usuário) | Guia de implementação | SIM para DS |
| `_bmad/core/tasks/workflow.xml` | Motor de execução | Quando usa handler workflow |

**Sidecar:** Nenhum (`hasSidecar: false`)

---

## Token Cost Total

| Componente | Tokens Estimados |
|-----------|-----------------|
| Agente compilado (dev.md) | ~850 tokens |
| config.yaml do módulo | ~100 tokens |
| **Total na ativação** | ~950 tokens |
| + skill bmad-dev-story (SKILL.md + workflow) | +500 a +2.000 tokens |
| + story file carregado | variável (+200 a +5.000 tokens) |

**Agente mais intensivo em contexto** — o arquivo de story carregado pode adicionar milhares de tokens dependendo da complexidade da story.

---

## Comparação com AIOX V5 (se equivalente existir)

AIOX possui `development/agents/dev.md`. O BMAD Dev é fundamentalmente mais restritivo e disciplinado — as `critical_actions` não existem como conceito no AIOX. O AIOX dev tem mais autonomia, enquanto o BMAD Dev é deliberadamente "limitado" a executar stories exatamente como escritas. O guardrail "NEVER lie about tests" é uma adição crítica ausente no AIOX.
