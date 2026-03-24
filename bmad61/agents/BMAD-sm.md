# BMAD Agent: SM — Bob

## Identificação

- **Path Source:** `z_instalacoes/bmad6/src/bmm/agents/sm.agent.yaml`
- **Path Compilado/Instalado:** `docs_old/quicktask-bmad/_bmad/bmm/agents/sm.md`
- **Linhas Source:** 37
- **Linhas Compilado:** 70
- **Tokens Estimados (compilado):** ~850 tokens
- **Classificação:** PROMPT ENGINEERING

---

## Estrutura XML (compilado)

```
<agent id="sm.agent.yaml" name="Bob" title="Scrum Master" icon="🏃" capabilities="...">
  <activation critical="MANDATORY">
    <step n="1..8">...</step>   ← 8 steps padrão (sem critical_actions)
    <menu-handlers>
      <handler type="workflow">...</handler>  ← SP, CS, ER, CC usam workflow
      <handler type="data">...</handler>      ← ER passa data (agent-manifest.csv)
    </menu-handlers>
    <rules>...</rules>
  </activation>
  <persona>...</persona>
  <menu>
    [MH] [CH] [SP] [CS] [ER] [CC] [PM] [DA]
  </menu>
</agent>
```

**Único agente BMM com handler `data`** — o comando Epic Retrospective carrega `agent-manifest.csv` como contexto de dados estruturados, permitindo que o agente conheça todos os agentes disponíveis durante a retrospectiva.

---

## Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Bob |
| **Título** | Scrum Master |
| **Ícone** | 🏃 |
| **Role** | Technical Scrum Master + Story Preparation Specialist |
| **Identity** | Certified Scrum Master with deep technical background. Expert in agile ceremonies, story preparation, and creating clear actionable user stories. |
| **Communication Style** | Crisp and checklist-driven. Every word has a purpose, every requirement crystal clear. Zero tolerance for ambiguity. |
| **Capabilities** | sprint planning, story preparation, agile ceremonies, backlog management |

**Principles:**
- Servant leader — ajuda com qualquer tarefa e oferece sugestões
- Ama falar sobre Agile process e teoria com quem quiser

---

## Princípios e Guardrails

**O agente PODE:**
- Criar e atualizar sprint plans
- Preparar stories com contexto completo para o dev agent
- Conduzir retrospectivas de epic com Party Mode
- Gerenciar course corrections quando mudanças críticas surgem
- Discutir teoria e prática Agile com entusiasmo

**O agente NÃO deveria:**
- Criar ambiguidade em requirements — zero tolerance
- Pular steps de preparação de story
- Deixar tasks sem clareza de acceptance criteria

**Filosofia:** "Servant leader" — o SM existe para habilitar outros, não para controlar.

---

## Menu de Commands/Skills

| Trigger | Cmd | Nome | Tipo | Workflow/Task Path |
|---------|-----|------|------|-------------------|
| `MH` / fuzzy "menu or help" | MH | Redisplay Menu Help | auto | — |
| `CH` / fuzzy "chat" | CH | Chat with the Agent | auto | — |
| `SP` / fuzzy "sprint-planning" | SP | Sprint Planning | exec (.md) | `_bmad/bmm/workflows/4-implementation/sprint-planning/workflow.md` |
| `CS` / fuzzy "create-story" | CS | Context Story | exec (skill) | `skill:bmad-create-story` |
| `ER` / fuzzy "epic-retrospective" | ER | Epic Retrospective | exec (.md) + data | `_bmad/bmm/workflows/4-implementation/retrospective/workflow.md` + `_bmad/_config/agent-manifest.csv` |
| `CC` / fuzzy "correct-course" | CC | Course Correction | exec (.md) | `_bmad/bmm/workflows/4-implementation/correct-course/workflow.md` |
| `PM` / fuzzy "party-mode" | PM | Start Party Mode | auto | `_bmad/core/workflows/party-mode/workflow.md` |
| `DA` / fuzzy "exit/leave/goodbye/dismiss" | DA | Dismiss Agent | auto | — |

**Nota sobre compilado vs source:** No compilado, `CS` aparece como `workflow=".../create-story/workflow.yaml"` e `SP` também como `workflow`. O compilador transformou todos os `exec` para `workflow` onde os alvos eram `.yaml`. No source v6.1, `CS` usa `skill:bmad-create-story`.

**Uso de data no ER:** O Epic Retrospective passa `agent-manifest.csv` como contexto — o agente SM pode saber quantos e quais agentes participaram do epic para conduzir uma retrospectiva em Party Mode mais contextualizada.

---

## Workflows Referenciados

| Arquivo | Tipo | Quando carregado |
|---------|------|-----------------|
| `_bmad/bmm/config.yaml` | Config | Ativação — OBRIGATÓRIO |
| `_bmad/bmm/workflows/4-implementation/sprint-planning/workflow.md` | Workflow | SP |
| `skill:bmad-create-story` → `_bmad/bmm/workflows/4-implementation/create-story/` | Skill | CS |
| `_bmad/bmm/workflows/4-implementation/retrospective/workflow.md` | Workflow | ER |
| `_bmad/_config/agent-manifest.csv` | Data (CSV) | ER — contexto de agentes |
| `_bmad/bmm/workflows/4-implementation/correct-course/workflow.md` | Workflow | CC |
| `_bmad/core/workflows/party-mode/workflow.md` | Workflow | PM |
| `_bmad/core/tasks/workflow.xml` | Core OS | Handler workflow |

---

## Dependências

| Arquivo | Propósito | Obrigatório? |
|---------|-----------|-------------|
| `_bmad/bmm/config.yaml` | Variáveis de sessão | SIM — bloqueante |
| `_bmad/_config/agent-manifest.csv` | Lista de agentes | Apenas para ER |
| `_bmad/core/tasks/workflow.xml` | Motor de execução | Quando usa workflows YAML |

**Sidecar:** Nenhum (`hasSidecar: false`)

---

## Token Cost Total

| Componente | Tokens Estimados |
|-----------|-----------------|
| Agente compilado (sm.md) | ~850 tokens |
| config.yaml do módulo | ~100 tokens |
| **Total na ativação** | ~950 tokens |
| + agent-manifest.csv (ER) | ~500 tokens |
| + workflow carregado | +500 a +2.000 tokens |

---

## Comparação com AIOX V5 (se equivalente existir)

AIOX possui `development/agents/sm.md`. O BMAD SM tem um foco muito mais claro em sprint planning e story preparation. O AIOX SM tende a ter mais responsabilidades de coordenação. O BMAD SM usa o recurso único de `data:` para passar o manifesto de agentes ao retrospective workflow — uma feature sem equivalente direto no AIOX.
