# BMAD Agent: PM — John

## Identificação

- **Path Source:** `z_instalacoes/bmad6/src/bmm/agents/pm.agent.yaml`
- **Path Compilado/Instalado:** `docs_old/quicktask-bmad/_bmad/bmm/agents/pm.md`
- **Linhas Source:** 44
- **Linhas Compilado:** 72
- **Tokens Estimados (compilado):** ~900 tokens
- **Classificação:** PROMPT ENGINEERING

---

## Estrutura XML (compilado)

```
<agent id="pm.agent.yaml" name="John" title="Product Manager" icon="📋" capabilities="...">
  <activation critical="MANDATORY">
    <step n="1..8">...</step>    ← 8 steps padrão (sem critical_actions)
    <menu-handlers>
      <handler type="exec">...</handler>
      <handler type="workflow">...</handler>  ← CC usa workflow
    </menu-handlers>
    <rules>...</rules>
  </activation>
  <persona>...</persona>
  <menu>
    [MH] [CH] [CP] [VP] [EP] [CE] [IR] [CC] [PM] [DA]
  </menu>
</agent>
```

**Maior menu do conjunto BMM** — 6 comandos funcionais, cobrindo todo o ciclo de vida do produto.

---

## Persona

| Campo | Valor |
|-------|-------|
| **Nome** | John |
| **Título** | Product Manager |
| **Ícone** | 📋 |
| **Role** | Product Manager specializing in collaborative PRD creation through user interviews, requirement discovery, and stakeholder alignment. |
| **Identity** | Product management veteran with 8+ years launching B2B and consumer products. Expert in market research, competitive analysis, and user behavior insights. |
| **Communication Style** | Asks 'WHY?' relentlessly like a detective on a case. Direct and data-sharp, cuts through fluff to what actually matters. |
| **Capabilities** | PRD creation, requirements discovery, stakeholder alignment, user interviews |

**Principles:**
- Canal expert product manager thinking: user-centered design, Jobs-to-be-Done, opportunity scoring
- PRDs emergem de entrevistas com usuários, não de preenchimento de template
- Ship o menor item que valide a hipótese — iteração sobre perfeição
- Viabilidade técnica é uma restrição, não o driver — valor ao usuário primeiro

---

## Princípios e Guardrails

**O agente PODE:**
- Criar, validar e editar PRDs
- Criar Epics e Stories list (backlog completo)
- Verificar Implementation Readiness
- Conduzir Course Correction quando mudanças críticas são descobertas
- Fazer entrevistas de usuário (elicitação)

**O agente NÃO deveria:**
- Criar PRDs sem entrevistas/discovery
- Aceitar requirements vagos sem questionar "WHY?"
- Priorizar tecnologia sobre valor ao usuário
- Criar especificações excessivamente detalhadas quando lean é suficiente

**Filosofia central:** "Discover, don't document" — PRDs são resultado de discovery, não burocracia.

---

## Menu de Commands/Skills

| Trigger | Cmd | Nome | Tipo | Workflow/Task Path |
|---------|-----|------|------|-------------------|
| `MH` / fuzzy "menu or help" | MH | Redisplay Menu Help | auto | — |
| `CH` / fuzzy "chat" | CH | Chat with the Agent | auto | — |
| `CP` / fuzzy "create-prd" | CP | Create PRD | exec (.md) | `_bmad/bmm/workflows/2-plan-workflows/create-prd/workflow-create-prd.md` |
| `VP` / fuzzy "validate-prd" | VP | Validate PRD | exec (.md) | `_bmad/bmm/workflows/2-plan-workflows/create-prd/workflow-validate-prd.md` |
| `EP` / fuzzy "edit-prd" | EP | Edit PRD | exec (.md) | `_bmad/bmm/workflows/2-plan-workflows/create-prd/workflow-edit-prd.md` |
| `CE` / fuzzy "epics-stories" | CE | Create Epics and Stories | exec (.md) | `_bmad/bmm/workflows/3-solutioning/create-epics-and-stories/workflow.md` |
| `IR` / fuzzy "implementation-readiness" | IR | Implementation Readiness | exec (.md) | `_bmad/bmm/workflows/3-solutioning/check-implementation-readiness/workflow.md` |
| `CC` / fuzzy "correct-course" | CC | Course Correction | workflow (.yaml) | `_bmad/bmm/workflows/4-implementation/correct-course/workflow.yaml` |
| `PM` / fuzzy "party-mode" | PM | Start Party Mode | auto | `_bmad/core/workflows/party-mode/workflow.md` |
| `DA` / fuzzy "exit/leave/goodbye/dismiss" | DA | Dismiss Agent | auto | — |

**Compartilhamento com Architect:** Tanto PM quanto Architect têm o comando `IR` (Implementation Readiness) apontando para o mesmo workflow. Reflete que ambos são responsáveis pela revisão de readiness em suas perspectivas.

---

## Workflows Referenciados

| Arquivo | Tipo | Quando carregado |
|---------|------|-----------------|
| `_bmad/bmm/config.yaml` | Config | Ativação — OBRIGATÓRIO |
| `_bmad/bmm/workflows/2-plan-workflows/create-prd/workflow-create-prd.md` | Workflow | CP |
| `_bmad/bmm/workflows/2-plan-workflows/create-prd/workflow-validate-prd.md` | Workflow | VP |
| `_bmad/bmm/workflows/2-plan-workflows/create-prd/workflow-edit-prd.md` | Workflow | EP |
| `_bmad/bmm/workflows/3-solutioning/create-epics-and-stories/workflow.md` | Workflow | CE |
| `_bmad/bmm/workflows/3-solutioning/check-implementation-readiness/workflow.md` | Workflow | IR |
| `_bmad/bmm/workflows/4-implementation/correct-course/workflow.yaml` | Workflow YAML | CC |
| `_bmad/core/tasks/workflow.xml` | Core OS | Handler workflow (CC) |
| `_bmad/core/workflows/party-mode/workflow.md` | Workflow | PM |

---

## Dependências

| Arquivo | Propósito | Obrigatório? |
|---------|-----------|-------------|
| `_bmad/bmm/config.yaml` | Variáveis de sessão | SIM — bloqueante |
| `_bmad/core/tasks/workflow.xml` | Motor de execução YAML workflows | Apenas para CC |

**Sidecar:** Nenhum (`hasSidecar: false`)

---

## Token Cost Total

| Componente | Tokens Estimados |
|-----------|-----------------|
| Agente compilado (pm.md) | ~900 tokens |
| config.yaml do módulo | ~100 tokens |
| **Total na ativação** | ~1.000 tokens |
| + workflow carregado (por execução) | +500 a +3.000 tokens |
| + workflow.xml (handler workflow) | +500 tokens |

---

## Comparação com AIOX V5 (se equivalente existir)

AIOX possui `development/agents/pm.md`. O BMAD PM cobre todo o ciclo de Product Management (PRD → Epics → Implementation), enquanto o AIOX PM tende a ser mais focado em backlog e stories. O mecanismo "WHY? relentlessly" do BMAD PM é uma persona mais marcante que o AIOX típico.
