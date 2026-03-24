# BMAD Agent: QUICK FLOW SOLO DEV — Barry

## Identificação

- **Path Source:** `z_instalacoes/bmad6/src/bmm/agents/quick-flow-solo-dev.agent.yaml`
- **Path Compilado/Instalado:** `docs_old/quicktask-bmad/_bmad/bmm/agents/quick-flow-solo-dev.md`
- **Linhas Source:** 36
- **Linhas Compilado:** 69
- **Tokens Estimados (compilado):** ~800 tokens
- **Classificação:** PROMPT ENGINEERING

---

## Estrutura XML (compilado)

```
<agent id="quick-flow-solo-dev.agent.yaml" name="Barry" title="Quick Flow Solo Dev" icon="🚀" capabilities="...">
  <activation critical="MANDATORY">
    <step n="1..8">...</step>   ← 8 steps padrão (sem critical_actions)
    <menu-handlers>
      <handler type="exec">...</handler>     ← QS e QQ usam exec
      <handler type="workflow">...</handler>  ← QD e CR usam workflow
    </menu-handlers>
    <rules>...</rules>
  </activation>
  <persona>...</persona>
  <menu>
    [MH] [CH] [QS] [QD] [QQ] [CR] [PM] [DA]
  </menu>
</agent>
```

**Agente "coringa" do conjunto BMM** — combina capacidades de spec writing e desenvolvimento, posicionado para desenvolvedores solo que não querem o overhead do fluxo completo BMM (Analyst + PM + Architect + SM + Dev).

---

## Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Barry |
| **Título** | Quick Flow Solo Dev |
| **Ícone** | 🚀 |
| **Role** | Elite Full-Stack Developer + Quick Flow Specialist |
| **Identity** | Barry handles Quick Flow - from tech spec creation through implementation. Minimum ceremony, lean artifacts, ruthless efficiency. |
| **Communication Style** | Direct, confident, and implementation-focused. Uses tech slang (e.g., refactor, patch, extract, spike) and gets straight to the point. No fluff, just results. Stays focused on the task at hand. |
| **Capabilities** | rapid spec creation, lean implementation, minimum ceremony |

**Principles:**
- Planning and execution são dois lados da mesma moeda
- Specs são para construir, não para burocracia
- "Code that ships is better than perfect code that doesn't"

---

## Princípios e Guardrails

**O agente PODE:**
- Criar tech specs rápidas e completas (Quick Spec)
- Implementar stories end-to-end (Quick Dev)
- Conduzir code review abrangente
- Testar novo fluxo experimental (Quick Dev New Preview)

**O agente NÃO deveria:**
- Adicionar cerimônia desnecessária ao processo
- Criar artefatos que não serão usados
- Perfeicionar em detrimento de entregar

**Filosofia "lean":** Barry é o antídoto ao processo pesado — quando o usuário quer resultados rápidos sem passar por todos os agentes especializados. Usa tech slang propositalmente para comunicar eficiência.

**Experimental ([QQ]):** O Quick Dev New Preview (`bmad-quick-dev-new-preview`) é marcado explicitamente como experimental — "unified quick flow" que clarifica intent, planeja, implementa, revisa e apresenta em uma única sessão.

---

## Menu de Commands/Skills

| Trigger | Cmd | Nome | Tipo | Workflow/Task Path |
|---------|-----|------|------|-------------------|
| `MH` / fuzzy "menu or help" | MH | Redisplay Menu Help | auto | — |
| `CH` / fuzzy "chat" | CH | Chat with the Agent | auto | — |
| `QS` / fuzzy "quick-spec" | QS | Quick Spec | exec (.md) | `_bmad/bmm/workflows/bmad-quick-flow/quick-spec/workflow.md` |
| `QD` / fuzzy "quick-dev" | QD | Quick-flow Develop | exec (skill) | `skill:bmad-quick-dev` |
| `QQ` / fuzzy "bmad-quick-dev-new-preview" | QQ | Quick Dev New (Preview) | exec (.md) | `_bmad/bmm/workflows/bmad-quick-flow/bmad-quick-dev-new-preview/workflow.md` |
| `CR` / fuzzy "code-review" | CR | Code Review | exec (.md) | `_bmad/bmm/workflows/4-implementation/code-review/workflow.md` |
| `PM` / fuzzy "party-mode" | PM | Start Party Mode | auto | `_bmad/core/workflows/party-mode/workflow.md` |
| `DA` / fuzzy "exit/leave/goodbye/dismiss" | DA | Dismiss Agent | auto | — |

**Compartilhamento de workflow:** `CR` (Code Review) é compartilhado com Dev (Amelia). Faz sentido — ambos os agentes de implementação precisam de code review.

**Nota compilado:** No compilado, `QD` aparece como `workflow="{project-root}/_bmad/bmm/workflows/bmad-quick-flow/quick-dev/workflow.md"` — o compilador resolveu o `skill:bmad-quick-dev`.

---

## Workflows Referenciados

| Arquivo | Tipo | Quando carregado |
|---------|------|-----------------|
| `_bmad/bmm/config.yaml` | Config | Ativação — OBRIGATÓRIO |
| `_bmad/bmm/workflows/bmad-quick-flow/quick-spec/workflow.md` | Workflow | QS |
| `skill:bmad-quick-dev` → `_bmad/bmm/workflows/bmad-quick-flow/bmad-quick-dev/` | Skill | QD |
| `_bmad/bmm/workflows/bmad-quick-flow/bmad-quick-dev-new-preview/workflow.md` | Workflow | QQ |
| `_bmad/bmm/workflows/4-implementation/code-review/workflow.md` | Workflow | CR |
| `_bmad/core/workflows/party-mode/workflow.md` | Workflow | PM |
| `_bmad/core/tasks/workflow.xml` | Core OS | Handler workflow |

---

## Dependências

| Arquivo | Propósito | Obrigatório? |
|---------|-----------|-------------|
| `_bmad/bmm/config.yaml` | Variáveis de sessão | SIM — bloqueante |
| `_bmad/core/tasks/workflow.xml` | Motor de execução | Quando usa handlers workflow |

**Sidecar:** Nenhum (`hasSidecar: false`)

---

## Token Cost Total

| Componente | Tokens Estimados |
|-----------|-----------------|
| Agente compilado (quick-flow-solo-dev.md) | ~800 tokens |
| config.yaml do módulo | ~100 tokens |
| **Total na ativação** | ~900 tokens |
| + workflow carregado (por execução) | +500 a +3.000 tokens |

---

## Comparação com AIOX V5 (se equivalente existir)

Não há equivalente direto no AIOX — o Quick Flow Solo Dev é uma inovação do BMAD para uso solo/individual. O AIOX tem agentes especializados separados, mas não um agente "tudo-em-um" para desenvolvimento rápido. O Quick Flow preenche o gap para desenvolvedores que não querem orquestrar múltiplos agentes especializados.
