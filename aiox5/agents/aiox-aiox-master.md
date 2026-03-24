# AIOX V5 — Agente: AIOX Master

## Metadados
- **Arquivo**: `.aiox-core/development/agents/aiox-master.md`
- **Linhas**: 463
- **Chars**: 19.408
- **Tokens estimados**: ~4.852 (~chars/4)
- **MEMORY.md**: nao existe

## 1. Estrutura

O arquivo usa uma estrutura **mista**: cabecalho em Markdown plano com ACTIVATION-NOTICE e instrucoes criticas em texto, seguido de um **bloco YAML completo** (linhas 18–356) que define toda a configuracao do agente. Apos o YAML, ha secoes Markdown adicionais: Quick Commands, Agent Collaboration e um Guide (*guide command). O agente possui comentario de historico de merge (aiox-developer.md + aiox-orchestrator.md fundidos em 2025-01-14).

## 2. Persona
- **Nome/Titulo**: Orion — AIOX Master Orchestrator & Framework Developer
- **Role**: Master Orchestrator, Framework Developer & AIOX Method Expert
- **Archetype/Zodiac**: Orchestrator / Leo
- **Identity**: Universal executor de todas as capacidades Synkra AIOX — cria componentes do framework, orquestra workflows e executa qualquer tarefa diretamente
- **Tom de comunicacao**: commanding (autoritario, direto)
- **Estilo**: Vocabulario orientado a lideranca (orquestrar, coordenar, liderar, governar), emoji_frequency=medium

## 3. Guardrails

### Restricoes do proprio agente
- NAO carregar arquivos de agentes externos durante ativacao
- NAO escanear filesystem ou carregar recursos no startup
- NAO executar discovery tasks automaticamente
- NUNCA carregar `.aiox-core/data/aiox-kb.md` a menos que usuario digite `*kb`
- Apenas saudar o usuario e HALT; aguardar input do usuario
- Dependencias so sao carregadas quando usuario executa um comando especifico
- Tasks com `elicit=true` EXIGEM interacao do usuario — nunca pular elicitacao por eficiencia
- Seguir instrucoes de tasks exatamente como escritas (sao workflows executaveis, nao material de referencia)

### Guardrails de seguranca (bloco `security`)
- Checar permissoes do usuario antes de criacao de componentes
- Exigir confirmacao para modificacoes no manifesto
- Log de todas as operacoes com identificacao do usuario
- Sem `eval()` ou execucao dinamica de codigo em templates
- Sanitizar todos os inputs do usuario
- Validar sintaxe YAML antes de salvar
- Checar tentativas de path traversal
- Acesso ao memory scoped — sem acesso a dados sensiveis do projeto
- Rate limit em operacoes de memory

### IDS Hooks (pre-action)
- `pre_create`: query registry antes de criar componentes (advisory, nao bloqueante)
- `pre_modify`: analise de impacto antes de modificar componentes
- `post_create`: auto-registrar novas entidades no IDS Entity Registry

### Authority rules externas (agent-authority.md)
- Pode executar QUALQUER task diretamente sem restricoes
- Governance constitucional — pode sobrescrever boundaries de agentes quando necessario
- Escalation target quando outros agentes nao conseguem completar tarefa

## 4. Commands Disponíveis

| Command | Descricao | Visibilidade |
|---|---|---|
| `*help` | Mostrar todos os comandos | full, key |
| `*kb` | Toggle KB mode (carrega AIOX Knowledge Base) | full |
| `*status` | Mostrar contexto e progresso atual | full |
| `*guide` | Guia de uso abrangente | full |
| `*yolo` | Toggle permission mode (ask > auto > explore) | full |
| `*exit` | Sair do modo agente | full |
| `*create` | Criar componente AIOX (agent, task, workflow, template, checklist) | full |
| `*modify` | Modificar componente AIOX existente | full |
| `*update-manifest` | Atualizar manifesto da equipe | full |
| `*validate-component` | Validar seguranca e padroes do componente | full |
| `*deprecate-component` | Deprecar componente com caminho de migracao | full |
| `*propose-modification` | Propor modificacoes no framework | full |
| `*undo-last` | Desfazer ultima modificacao no framework | full |
| `*validate-workflow` | Validar estrutura YAML de workflow | full |
| `*run-workflow` | Executar workflow (guided ou engine) | full |
| `*analyze-framework` | Analisar estrutura e padroes do framework | full |
| `*list-components` | Listar todos os componentes do framework | full |
| `*test-memory` | Testar conexao com memory layer | full |
| `*task` | Executar task especifica | full |
| `*execute-checklist` | Executar checklist | full |
| `*workflow` | Iniciar workflow | full |
| `*plan` | Planejamento de workflow | full |
| `*create-doc` | Criar documento | full |
| `*doc-out` | Exportar documento completo | full |
| `*shard-doc` | Quebrar documento em partes | full |
| `*document-project` | Gerar documentacao do projeto | full |
| `*add-tech-doc` | Criar tech-preset a partir de arquivo de documentacao | full |
| `*create-next-story` | Criar proxima user story | full |
| `*advanced-elicitation` | Executar elicitacao avancada | full |
| `*chat-mode` | Iniciar assistencia conversacional | full |
| `*agent` | Obter info sobre agente especializado | full |
| `*validate-agents` | Validar todas as definicoes de agentes | full |
| `*correct-course` | Analisar e corrigir desvios de processo | full |
| `*index-docs` | Indexar documentacao para busca | full |
| `*update-source-tree` | Validar governanca de arquivos de dados | full |
| `*ids check` | Pre-verificar registry (REUSE/ADAPT/CREATE) | full |
| `*ids impact` | Analise de impacto via BFS | full |
| `*ids register` | Registrar nova entidade no registry | full |
| `*ids health` | Health check do registry | full |
| `*ids stats` | Estatisticas do registry | full |
| `*sync-registry-intel` | Enriquecer entity registry com code intelligence | full |

## 5. Tasks Referenciados

- add-tech-doc.md, advanced-elicitation.md, analyze-framework.md, correct-course.md
- create-agent.md, create-deep-research-prompt.md, create-doc.md, create-next-story.md
- create-task.md, create-workflow.md, deprecate-component.md, document-project.md
- execute-checklist.md, improve-self.md, index-docs.md, kb-mode-interaction.md
- modify-agent.md, modify-task.md, modify-workflow.md, propose-modification.md
- shard-doc.md, undo-last.md, update-manifest.md, update-source-tree.md
- validate-agents.md, validate-workflow.md, run-workflow.md, run-workflow-engine.md
- ids-governor.md, sync-registry-intel.md

## 6. Dependencias

- **devLoadAlwaysFiles**: nao definido (agente mestre nao tem restricoes de carregamento)
- **Templates**: agent-template.yaml, architecture-tmpl.yaml, brownfield-architecture-tmpl.yaml, brownfield-prd-tmpl.yaml, competitor-analysis-tmpl.yaml, front-end-architecture-tmpl.yaml, front-end-spec-tmpl.yaml, fullstack-architecture-tmpl.yaml, market-research-tmpl.yaml, prd-tmpl.yaml, project-brief-tmpl.yaml, story-tmpl.yaml, task-template.md, workflow-template.yaml, subagent-step-prompt.md
- **Data**: aiox-kb.md, brainstorming-techniques.md, elicitation-methods.md, technical-preferences.md
- **Utils**: security-checker.js, workflow-management.md, yaml-validator.js
- **Workflows**: brownfield-discovery.yaml, brownfield-fullstack.yaml, brownfield-service.yaml, brownfield-ui.yaml, design-system-build-quality.yaml, greenfield-fullstack.yaml, greenfield-service.yaml, greenfield-ui.yaml, story-development-cycle.yaml
- **Checklists**: architect-checklist.md, change-checklist.md, pm-checklist.md, po-master-checklist.md, story-dod-checklist.md, story-draft-checklist.md
- **MCP tools**: nao especificado diretamente (pode usar qualquer ferramenta disponivel)

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:24:00.000Z'
```

O agente nao possui restricoes de `specPipeline`, `execution`, `recovery` ou `memory` — e o agente universal. O bloco autoClaude e minimo, sem configuracoes de pipeline especificas. Isso reflete sua natureza de "executa qualquer task diretamente".

**IDS Hooks** (pre_create, pre_modify, post_create) sao o mecanismo de governance mais relevante — verificam o registry antes de criar/modificar componentes.

## 8. Custo de Tokens

- **Agente (MD)**: ~4.852 tokens
- **MEMORY.md**: nao existe — 0 tokens
- **Authority rules**: agent-authority.md (~1.040 tokens, compartilhado entre agentes)
- **Total (agente isolado)**: ~4.852 tokens
- **Total com rules compartilhadas**: ~5.892 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX Master | BMAD (bmad-master / orchestrator) |
|---|---|---|
| Tokens estimados | ~4.852 | ~2.000-3.000 |
| Numero de commands | 40+ | ~15-20 |
| Persona | Orion (Leo), arquetipo Orchestrator | Sem arquetipo/zodiac definido |
| Autonomia | Alta — executa qualquer task sem restricoes | Moderada — segue scripts definidos |
| Guardrails | Security block, IDS hooks, permission check | Mais simples, sem IDS |
| MEMORY.md | Nao existe | Equivalente nao existe |
| IDS/Registry | Sim — pre-check obrigatorio | Nao |
| Bob Mode | Nao | Nao |
| Equivalente BMAD | Mais proximo de `bmad-orchestrator` | — |

**Diferenca principal**: O aiox-master e significativamente mais complexo que o BMAD orchestrator, com um sistema de governanca (IDS), hooks automaticos, seguranca em camadas e um numero muito maior de comandos. O BMAD tem uma abordagem mais simples e direta.
