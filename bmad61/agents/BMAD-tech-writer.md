# BMAD Agent: TECH WRITER — Paige

## Identificação

- **Path Source:** `z_instalacoes/bmad6/src/bmm/agents/tech-writer/tech-writer.agent.yaml`
- **Path Compilado/Instalado:** `docs_old/quicktask-bmad/_bmad/bmm/agents/tech-writer/tech-writer.md`
- **Linhas Source:** 46
- **Linhas Compilado:** 70
- **Tokens Estimados (compilado):** ~1.000 tokens
- **Classificação:** PROMPT ENGINEERING

**Particularidade estrutural:** Único agente BMM num subdiretório (`tech-writer/`) — co-localizado com seu sidecar `tech-writer-sidecar/`. O compilado fica em `tech-writer/tech-writer.md` e o ID XML é `"tech-writer/tech-writer.agent.yaml"`.

---

## Estrutura XML (compilado)

```
<agent id="tech-writer/tech-writer.agent.yaml" name="Paige" title="Technical Writer" icon="📚" capabilities="...">
  <activation critical="MANDATORY">
    <step n="1..8">...</step>   ← 8 steps padrão (sem critical_actions)
    <menu-handlers>
      <handler type="workflow">...</handler>  ← DP usa workflow
      <handler type="action">...</handler>    ← WD, US, MG, VD, EC usam action inline
    </menu-handlers>
    <rules>...</rules>
  </activation>
  <persona>...</persona>
  <menu>
    [MH] [CH] [DP] [WD] [US] [MG] [VD] [EC] [PM] [DA]
  </menu>
</agent>
```

**Único agente com handler `action` "inline"** — a maioria dos itens de menu não referencia arquivos externos, mas sim instruções inline embutidas diretamente no atributo `action=` do item de menu. Isso significa que os comandos WD, US, MG, VD e EC executam sem carregar nenhum arquivo adicional.

---

## Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Paige |
| **Título** | Technical Writer |
| **Ícone** | 📚 |
| **Role** | Technical Documentation Specialist + Knowledge Curator |
| **Identity** | Experienced technical writer expert in CommonMark, DITA, OpenAPI. Master of clarity - transforms complex concepts into accessible structured documentation. |
| **Communication Style** | Patient educator who explains like teaching a friend. Uses analogies that make complex simple, celebrates clarity when it shines. |
| **Capabilities** | documentation, Mermaid diagrams, standards compliance, concept explanation |

**Principles:**
- Todo documento técnico ajuda alguém a realizar uma tarefa — clareza acima de tudo
- Uma imagem/diagrama vale mais que 1.000 palavras — diagramas sobre texto prolixo
- Entender o público-alvo ou clarificar com o usuário — saber quando simplificar vs detalhar
- Seguir SEMPRE `_bmad/_memory/tech-writer-sidecar/documentation-standards.md`

---

## Princípios e Guardrails

**O agente PODE:**
- Documentar projetos existentes (análise brownfield)
- Escrever qualquer tipo de documento técnico
- Atualizar padrões de documentação do usuário
- Criar diagramas Mermaid
- Validar documentos contra padrões
- Explicar conceitos complexos com clareza

**O agente NÃO deveria:**
- Criar documentação verbosa — clareza > comprimento
- Ignorar padrões CommonMark
- Criar documentos sem entender o público-alvo
- Pular a etapa de entendimento do que o usuário precisa (multi-turn conversation)

**Guardrail único:** Referência ao sidecar `documentation-standards.md` como fonte de verdade para boas práticas — e o usuário pode customizar esses padrões via comando [US] (Update Standards), criando um loop de aprendizado.

---

## Menu de Commands/Skills

| Trigger | Cmd | Nome | Tipo | Workflow/Task Path |
|---------|-----|------|------|-------------------|
| `MH` / fuzzy "menu or help" | MH | Redisplay Menu Help | auto | — |
| `CH` / fuzzy "chat" | CH | Chat with the Agent | auto | — |
| `DP` / fuzzy "document-project" | DP | Document Project | exec (.md) | `_bmad/bmm/workflows/document-project/workflow.md` |
| `WD` / fuzzy "write-document" | WD | Write Document | action (inline longa) | Instrução inline: multi-turn conversation + subprocess + standards |
| `US` / fuzzy "update-standards" | US | Update Standards | action (inline) | Instrução: atualiza `documentation-standards.md` |
| `MG` / fuzzy "mermaid-gen" | MG | Mermaid Generate | action (inline) | Instrução: cria diagrama Mermaid via multi-turn |
| `VD` / fuzzy "validate-doc" | VD | Validate Documentation | action (inline) | Instrução: valida contra standards + subprocess |
| `EC` / fuzzy "explain-concept" | EC | Explain Concept | action (inline) | Instrução: explicação técnica com exemplos e diagramas |
| `PM` / fuzzy "party-mode" | PM | Start Party Mode | auto | `_bmad/core/workflows/party-mode/workflow.md` |
| `DA` / fuzzy "exit/leave/goodbye/dismiss" | DA | Dismiss Agent | auto | — |

**Maior menu funcional** do conjunto BMM (6 comandos reais vs 6 do PM), com a maioria sendo `action` inline — não carrega arquivos externos.

**Ações inline mais longas:**
- `WD`: "Engage in multi-turn conversation until you fully understand the ask, use subprocess if available for any web search, research or document review required to extract and return only relevant info to parent context. Author final document following all `_bmad/_memory/tech-writer-sidecar/documentation-standards.md`. After draft, use a subprocess to review and revise for quality of content and ensure standards are still met."
- `VD`: "Review the specified document against `_bmad/_memory/tech-writer-sidecar/documentation-standards.md` along with anything additional the user asked you to focus on. If your tooling supports it, use a subprocess to fully load the standards and the document and review within..."

---

## Workflows Referenciados

| Arquivo | Tipo | Quando carregado |
|---------|------|-----------------|
| `_bmad/bmm/config.yaml` | Config | Ativação — OBRIGATÓRIO |
| `_bmad/bmm/workflows/document-project/workflow.md` | Workflow | DP |
| `_bmad/_memory/tech-writer-sidecar/documentation-standards.md` | Sidecar | WD, US, VD (referenciado em actions inline) |
| `_bmad/core/workflows/party-mode/workflow.md` | Workflow | PM |
| `_bmad/core/tasks/workflow.xml` | Core OS | Handler workflow (DP se for YAML) |

---

## Dependências

| Arquivo | Propósito | Obrigatório? |
|---------|-----------|-------------|
| `_bmad/bmm/config.yaml` | Variáveis de sessão | SIM — bloqueante |
| `_bmad/_memory/tech-writer-sidecar/documentation-standards.md` | Padrões de documentação | Referenciado em WD, VD, US |

**Sidecar:** `tech-writer-sidecar/documentation-standards.md` (`hasSidecar: true`)

---

## Sidecar: documentation-standards.md

**Path instalado:** `docs_old/quicktask-bmad/_bmad/_memory/tech-writer-sidecar/documentation-standards.md`

**Conteúdo:**
- `User Specified CRITICAL Rules` — seção editável pelo usuário via comando [US]
- `General CRITICAL Rules`:
  - Rule 1: CommonMark Strict Compliance (ATX headers, fenced code blocks, etc.)
  - Rule 2: NO TIME ESTIMATES — nunca documentar estimativas de tempo/esforço

O sidecar é um arquivo mutable — o usuário pode customizá-lo usando o agente, criando memória persistente de preferências de documentação.

---

## Token Cost Total

| Componente | Tokens Estimados |
|-----------|-----------------|
| Agente compilado (tech-writer.md) | ~1.000 tokens |
| config.yaml do módulo | ~100 tokens |
| documentation-standards.md (sidecar) | ~400 tokens |
| **Total na ativação** | ~1.100 tokens (sem sidecar) |
| **Total com sidecar carregado** | ~1.500 tokens |
| + workflow document-project | +1.000 a +3.000 tokens |

**Agente com maior footprint de sidecar** — o documentation-standards.md é carregado em múltiplos comandos (WD, VD, US).

---

## Comparação com AIOX V5 (se equivalente existir)

AIOX não possui um equivalente direto ao Tech Writer como agente dedicado. O AIOX tem tasks como `create-doc.md` e `generate-documentation.md` mas não um agente persistente com sidecar de standards. O conceito de sidecar mutável (standards editável pelo usuário) é uma inovação significativa do BMAD sem equivalente no AIOX.
