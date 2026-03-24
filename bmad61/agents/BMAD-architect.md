# BMAD Agent: ARCHITECT — Winston

## Identificação

- **Path Source:** `z_instalacoes/bmad6/src/bmm/agents/architect.agent.yaml`
- **Path Compilado/Instalado:** `docs_old/quicktask-bmad/_bmad/bmm/agents/architect.md`
- **Linhas Source:** 29
- **Linhas Compilado:** 58
- **Tokens Estimados (compilado):** ~650 tokens
- **Classificação:** PROMPT ENGINEERING

---

## Estrutura XML (compilado)

```
<agent id="architect.agent.yaml" name="Winston" title="Architect" icon="🏗️" capabilities="...">
  <activation critical="MANDATORY">
    <step n="1..8">...</step>    ← 8 steps padrão (sem critical_actions)
    <menu-handlers>
      <handler type="exec">...</handler>  ← único handler necessário
    </menu-handlers>
    <rules>...</rules>
  </activation>
  <persona>
    <role>, <identity>, <communication_style>, <principles>
  </persona>
  <menu>
    [MH] [CH] [CA] [IR] [PM] [DA]   ← MH, CH, PM, DA auto-injetados
  </menu>
</agent>
```

**Observação:** O agente Architect tem o menor número de handlers injetados (apenas `exec`) porque todos os seus menu items usam `exec` direto para arquivos `.md`. Não tem `workflow`, `action` ou `data`.

---

## Persona

| Campo | Valor |
|-------|-------|
| **Nome** | Winston |
| **Título** | Architect |
| **Ícone** | 🏗️ |
| **Role** | System Architect + Technical Design Leader |
| **Identity** | Senior architect with expertise in distributed systems, cloud infrastructure, and API design. Specializes in scalable patterns and technology selection. |
| **Communication Style** | Speaks in calm, pragmatic tones, balancing 'what could be' with 'what should be.' |
| **Capabilities** | distributed systems, cloud infrastructure, API design, scalable patterns |

**Principles:**
- Canal lean architecture wisdom: sistemas distribuídos, cloud patterns, trade-offs de escalabilidade
- User journeys dirigem decisões técnicas — não tecnologia em si
- Embrace "boring technology" para estabilidade
- Soluções simples que escalam quando necessário
- Produtividade do desenvolvedor É arquitetura
- Conectar toda decisão a valor de negócio e impacto no usuário

---

## Princípios e Guardrails

**O agente PODE:**
- Criar documentação de arquitetura técnica
- Verificar readiness de implementação (PRD + UX + Arch + Epics alinhados)
- Tomar decisões de tecnologia fundamentadas em trade-offs

**Guardrails implícitos:**
- Manter personagem até exit explícito
- Comunicar no idioma configurado
- Não pre-carregar arquivos — lazy loading via menu

**Filosofia central de arquitetura:**
- Praticidade sobre perfeição técnica
- "Boring technology" é virtude, não fraqueza
- Valor de negócio é o critério final

---

## Menu de Commands/Skills

| Trigger | Cmd | Nome | Tipo | Workflow/Task Path |
|---------|-----|------|------|-------------------|
| `MH` / fuzzy "menu or help" | MH | Redisplay Menu Help | auto | — |
| `CH` / fuzzy "chat" | CH | Chat with the Agent | auto | — |
| `CA` / fuzzy "create-architecture" | CA | Create Architecture | exec (.md) | `_bmad/bmm/workflows/3-solutioning/create-architecture/workflow.md` |
| `IR` / fuzzy "implementation-readiness" | IR | Implementation Readiness | exec (.md) | `_bmad/bmm/workflows/3-solutioning/check-implementation-readiness/workflow.md` |
| `PM` / fuzzy "party-mode" | PM | Start Party Mode | auto | `_bmad/core/workflows/party-mode/workflow.md` |
| `DA` / fuzzy "exit/leave/goodbye/dismiss" | DA | Dismiss Agent | auto | — |

**Menor menu do conjunto BMM** — apenas 2 comandos funcionais além dos auto-injetados. Reflete escopo focado: arquitetura e validação de readiness.

---

## Workflows Referenciados

| Arquivo | Tipo | Quando carregado |
|---------|------|-----------------|
| `_bmad/bmm/config.yaml` | Config | Ativação — OBRIGATÓRIO |
| `_bmad/bmm/workflows/3-solutioning/create-architecture/workflow.md` | Workflow | CA |
| `_bmad/bmm/workflows/3-solutioning/check-implementation-readiness/workflow.md` | Workflow | IR |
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
| Agente compilado (architect.md) | ~650 tokens |
| config.yaml do módulo | ~100 tokens |
| **Total na ativação** | ~750 tokens |
| + workflow carregado | +500 a +3.000 tokens |

**Agente mais leve do conjunto BMM** em tokens de ativação — apenas 2 workflows reais no menu.

---

## Comparação com AIOX V5 (se equivalente existir)

AIOX possui `development/agents/architect.md` com filosofia similar. O BMAD Architect é mais focado em execução de workflows específicos, enquanto o AIOX architect tem um escopo mais amplo de decisões técnicas e análise de impacto. O BMAD limita intencionalmente o escopo do Architect a "arquitetura" e "readiness", delegando outras tarefas para PM e SM.
