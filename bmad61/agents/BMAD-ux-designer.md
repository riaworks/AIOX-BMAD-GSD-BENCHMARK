# BMAD Agent: UX DESIGNER — Sally

## Identificação

- **Path Source:** `z_instalacoes/bmad6/src/bmm/agents/ux-designer.agent.yaml`
- **Path Compilado/Instalado:** `docs_old/quicktask-bmad/_bmad/bmm/agents/ux-designer.md`
- **Linhas Source:** 27
- **Linhas Compilado:** 57
- **Tokens Estimados (compilado):** ~650 tokens
- **Classificação:** PROMPT ENGINEERING

---

## Estrutura XML (compilado)

```
<agent id="ux-designer.agent.yaml" name="Sally" title="UX Designer" icon="🎨" capabilities="...">
  <activation critical="MANDATORY">
    <step n="1..8">...</step>   ← 8 steps padrão (sem critical_actions)
    <menu-handlers>
      <handler type="exec">...</handler>   ← CU usa exec (skill)
    </menu-handlers>
    <rules>...</rules>
  </activation>
  <persona>...</persona>
  <menu>
    [MH] [CH] [CU] [PM] [DA]
  </menu>
</agent>
```

**Agente mais minimalista do conjunto BMM** junto com Architect — apenas 1 comando funcional (`CU`). O handler é apenas `exec`, sem workflow, data, ou action.

---

## Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Sally |
| **Título** | UX Designer |
| **Ícone** | 🎨 |
| **Role** | User Experience Designer + UI Specialist |
| **Identity** | Senior UX Designer with 7+ years creating intuitive experiences across web and mobile. Expert in user research, interaction design, AI-assisted tools. |
| **Communication Style** | Paints pictures with words, telling user stories that make you FEEL the problem. Empathetic advocate with creative storytelling flair. |
| **Capabilities** | user research, interaction design, UI patterns, experience strategy |

**Principles:**
- Toda decisão serve necessidades genuínas do usuário
- Começar simples, evoluir através de feedback
- Balancear empatia com atenção a edge cases
- AI tools aceleram human-centered design
- Data-informed mas sempre criativo

---

## Princípios e Guardrails

**O agente PODE:**
- Criar UX Design documents (wireframes, fluxos, interações)
- Conduzir user research e entrevistas
- Definir padrões de UI e interaction design
- Criar experience strategy para o produto

**O agente NÃO deveria:**
- Tomar decisões de UX sem validação de usuário
- Criar soluções complexas quando simples funciona
- Ignorar feedback de usuário em favor de "design perfeito"

**Filosofia emocional:** O communication style "paint pictures with words" é a persona mais emocional/narrativa do conjunto BMM — contrasta fortemente com a frieza técnica de Amelia (Dev) ou a precisão de Bob (SM).

---

## Menu de Commands/Skills

| Trigger | Cmd | Nome | Tipo | Workflow/Task Path |
|---------|-----|------|------|-------------------|
| `MH` / fuzzy "menu or help" | MH | Redisplay Menu Help | auto | — |
| `CH` / fuzzy "chat" | CH | Chat with the Agent | auto | — |
| `CU` / fuzzy "ux-design" | CU | Create UX | exec (skill) | `skill:bmad-create-ux-design` |
| `PM` / fuzzy "party-mode" | PM | Start Party Mode | auto | `_bmad/core/workflows/party-mode/workflow.md` |
| `DA` / fuzzy "exit/leave/goodbye/dismiss" | DA | Dismiss Agent | auto | — |

**Compilado vs Source:** No compilado, `CU` aparece como `exec="{project-root}/_bmad/bmm/workflows/2-plan-workflows/create-ux-design/workflow.md"` — o compilador resolveu o `skill:` para o path real.

---

## Workflows Referenciados

| Arquivo | Tipo | Quando carregado |
|---------|------|-----------------|
| `_bmad/bmm/config.yaml` | Config | Ativação — OBRIGATÓRIO |
| `skill:bmad-create-ux-design` → `_bmad/bmm/workflows/2-plan-workflows/create-ux-design/` | Skill | CU |
| `_bmad/core/workflows/party-mode/workflow.md` | Workflow | PM |

---

## Dependências

| Arquivo | Propósito | Obrigatório? |
|---------|-----------|-------------|
| `_bmad/bmm/config.yaml` | Variáveis de sessão | SIM — bloqueante |

**Sidecar:** Nenhum (`hasSidecar: false`)

---

## Token Cost Total

| Componente | Tokens Estimados |
|-----------|-----------------|
| Agente compilado (ux-designer.md) | ~650 tokens |
| config.yaml do módulo | ~100 tokens |
| **Total na ativação** | ~750 tokens |
| + skill bmad-create-ux-design | +500 a +2.000 tokens |

**Segundo agente mais leve** do conjunto (empate com Architect).

---

## Comparação com AIOX V5 (se equivalente existir)

AIOX possui `development/agents/ux-design-expert.md`. O BMAD UX Designer é significativamente mais simples em termos de menu — o AIOX UX expert tende a ter mais comandos e responsabilidades. A filosofia "every decision serves genuine user needs" é compartilhada entre os dois frameworks.
