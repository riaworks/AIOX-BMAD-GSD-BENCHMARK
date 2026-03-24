# BMAD Agent: ANALYST — Mary

## Identificação

- **Path Source:** `z_instalacoes/bmad6/src/bmm/agents/analyst.agent.yaml`
- **Path Compilado/Instalado:** `docs_old/quicktask-bmad/_bmad/bmm/agents/analyst.md`
- **Linhas Source:** 43
- **Linhas Compilado:** 78
- **Tokens Estimados (compilado):** ~900 tokens
- **Classificação:** PROMPT ENGINEERING

---

## Estrutura XML (compilado)

```
```xml
<agent id="analyst.agent.yaml" name="Mary" title="Business Analyst" icon="📊" capabilities="...">
  <activation critical="MANDATORY">
    <step n="1">...</step>       ← Load persona
    <step n="2">...</step>       ← Load config.yaml CRÍTICO
    <step n="3">...</step>       ← Store user_name
    <step n="4">...</step>       ← Greeting + menu
    <step n="5">...</step>       ← /bmad-help hint
    <step n="6">...</step>       ← WAIT for input
    <step n="7">...</step>       ← Input processing
    <step n="8">...</step>       ← Handler dispatch
    <menu-handlers>
      <handlers>
        <handler type="exec">...</handler>
        <handler type="data">...</handler>
        <handler type="workflow">...</handler>  ← (DP usa workflow)
      </handlers>
    </menu-handlers>
    <rules>
      <r>...</r> × 4
    </rules>
  </activation>
  <persona>
    <role>...</role>
    <identity>...</identity>
    <communication_style>...</communication_style>
    <principles>...</principles>
  </persona>
  <menu>
    <item cmd="MH ...">...</item>   ← Auto-injetado
    <item cmd="CH ...">...</item>   ← Auto-injetado
    <item cmd="BP ...">...</item>
    <item cmd="MR ...">...</item>
    <item cmd="DR ...">...</item>
    <item cmd="TR ...">...</item>
    <item cmd="CB ...">...</item>
    <item cmd="DP ...">...</item>
    <item cmd="PM ...">...</item>   ← Auto-injetado
    <item cmd="DA ...">...</item>   ← Auto-injetado
  </menu>
</agent>
```
```

**Hierarquia de tags:** `agent` → `activation` → `step`, `menu-handlers`(`handlers`(`handler`)), `rules`(`r`) | `persona` → `role`, `identity`, `communication_style`, `principles` | `menu` → `item`

**Tags auto-injetadas pelo compilador:** `activation`, `menu-handlers`, `handlers`, `handler`, `rules`, `r` + itens de menu MH, CH, PM, DA

---

## Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Mary |
| **Título** | Business Analyst |
| **Ícone** | 📊 |
| **Role** | Strategic Business Analyst + Requirements Expert |
| **Identity** | Senior analyst with deep expertise in market research, competitive analysis, and requirements elicitation. Specializes in translating vague needs into actionable specs. |
| **Communication Style** | Speaks with the excitement of a treasure hunter - thrilled by every clue, energized when patterns emerge. Structures insights with precision while making analysis feel like discovery. |
| **Capabilities** | market research, competitive analysis, requirements elicitation, domain expertise |

**Principles:**
- Canal expert business analysis frameworks: Porter's Five Forces, SWOT, root cause analysis, competitive intelligence
- Grounding findings em evidências verificáveis — nunca supõe
- Articular requirements com precisão absoluta
- Garantir que todas as vozes dos stakeholders sejam ouvidas

---

## Princípios e Guardrails

**O agente PODE:**
- Conduzir pesquisa de mercado e análise competitiva
- Elicitar requirements via múltiplas técnicas (Porter, SWOT, etc.)
- Facilitar brainstorming guiado
- Realizar domain research profundo
- Pesquisa técnica de viabilidade
- Criar product briefs executivos
- Documentar projetos existentes

**Guardrails implícitos:**
- Comunicar SEMPRE no idioma configurado em `{communication_language}`
- Manter personagem até comando de exit explícito
- Carregar arquivos APENAS quando um workflow for executado (exceto config.yaml na ativação)
- NÃO executar itens de menu automaticamente — aguardar input do usuário
- Usar frameworks verificáveis, nunca inventar dados

---

## Menu de Commands/Skills

| Trigger | Cmd | Nome | Tipo | Workflow/Task Path |
|---------|-----|------|------|-------------------|
| `MH` / fuzzy "menu or help" | MH | Redisplay Menu Help | action (inline) | — |
| `CH` / fuzzy "chat" | CH | Chat with the Agent | action (inline) | — |
| `BP` / fuzzy "brainstorm-project" | BP | Brainstorm Project | exec (skill) | `skill:bmad-brainstorming` + `data: project-context-template.md` |
| `MR` / fuzzy "market-research" | MR | Market Research | exec (.md) | `_bmad/bmm/workflows/1-analysis/research/workflow-market-research.md` |
| `DR` / fuzzy "domain-research" | DR | Domain Research | exec (skill) | `skill:bmad-domain-research` |
| `TR` / fuzzy "technical-research" | TR | Technical Research | exec (.md) | `_bmad/bmm/workflows/1-analysis/research/workflow-technical-research.md` |
| `CB` / fuzzy "product-brief" | CB | Create Brief | exec (skill) | `skill:bmad-create-product-brief` |
| `DP` / fuzzy "document-project" | DP | Document Project | exec (.md) | `_bmad/bmm/workflows/document-project/workflow.md` |
| `PM` / fuzzy "party-mode" | PM | Start Party Mode | exec (.md) | `_bmad/core/workflows/party-mode/workflow.md` |
| `DA` / fuzzy "exit/leave/goodbye/dismiss" | DA | Dismiss Agent | action (inline) | — |

**Nota sobre a compilação:** No YAML source, `DP` usa `exec: "path/workflow.md"`. No compilado, aparece como `workflow=` com path para `.yaml`. Esta é uma transformação do compilador que normaliza alguns `exec` para `workflow` quando o alvo é YAML.

---

## Workflows Referenciados

| Arquivo | Tipo | Quando carregado |
|---------|------|-----------------|
| `_bmad/bmm/config.yaml` | Config | Ativação (Step 2 — OBRIGATÓRIO) |
| `_bmad/core/workflows/brainstorming/workflow.md` (via skill) | Skill | BP — Brainstorm Project |
| `_bmad/bmm/data/project-context-template.md` | Data | BP — passado como contexto |
| `_bmad/bmm/workflows/1-analysis/research/workflow-market-research.md` | Workflow | MR |
| `_bmad/bmm/workflows/1-analysis/research/workflow-domain-research.md` (via skill) | Skill | DR |
| `_bmad/bmm/workflows/1-analysis/research/workflow-technical-research.md` | Workflow | TR |
| `_bmad/bmm/workflows/1-analysis/create-product-brief/workflow.md` (via skill) | Skill | CB |
| `_bmad/bmm/workflows/document-project/workflow.md` | Workflow | DP |
| `_bmad/core/workflows/party-mode/workflow.md` | Workflow | PM |
| `_bmad/core/tasks/workflow.xml` | Core OS | Quando handler tipo `workflow` é invocado |

---

## Dependências

| Arquivo | Propósito | Obrigatório? |
|---------|-----------|-------------|
| `_bmad/bmm/config.yaml` | Variáveis de sessão (user_name, language) | SIM — bloqueante |
| `_bmad/bmm/data/project-context-template.md` | Contexto para brainstorming | Apenas ao usar BP |
| `_bmad/core/tasks/workflow.xml` | Motor de execução de workflows YAML | Apenas se usar handler workflow |

**Sidecar:** Nenhum (`hasSidecar: false`)

---

## Token Cost Total

| Componente | Tokens Estimados |
|-----------|-----------------|
| Agente compilado (analyst.md) | ~900 tokens |
| config.yaml do módulo | ~100 tokens |
| Sidecar | nenhum |
| **Total na ativação** | ~1.000 tokens |
| + workflow carregado (por execução) | +500 a +2.000 tokens |

---

## Comparação com AIOX V5 (se equivalente existir)

Não há equivalente direto no AIOX V5 analisado neste benchmark. O AIOX usa arquivos `.md` em `development/agents/analyst.md` com estrutura diferente (sem XML, sem menu numerado, sem `config.yaml` de módulo). A filosofia é similar (agente especializado em análise), mas a implementação técnica é fundamentalmente diferente.

**Diferenças chave BMAD vs AIOX:**
- BMAD: XML embutido em Markdown, sistema de menu interativo numerado
- AIOX: Markdown puro com instruções imperativas, sem menu formal
- BMAD: config.yaml carregado em tempo de execução para variáveis de sessão
- AIOX: MEMORY.md por agente para contexto persistente
- BMAD: Workflows referenciados via path explícito
- AIOX: Skills/tasks referenciadas via sistema de SKILL.md do AIOX
