# FASE 1: Engenharia Reversa Completa — BMAD-METHOD v6.1

## CONTEXTO
Voce esta na pasta `BENCHMARKS/`. O BMAD-METHOD v6.1 esta instalado em `z_instalacoes/bmad6/`. Sua tarefa e fazer engenharia reversa completa do framework, analisando TODOS os arquivos fonte. Esta e uma analise READ-ONLY — nao execute nada, nao ative agentes, apenas LEIA e DOCUMENTE.

Se ja existem docs em `reports/bmad61/`, LEIA-OS PRIMEIRO como referencia — valide, corrija imprecisoes, e adicione o que falta. Se nao existem, crie do zero.

## REGRAS
- Leia CADA arquivo inteiro antes de avaliar. Sem inferencia, sem achismo.
- Se um arquivo referencia outro, leia o referenciado tambem.
- Documente o que ESTA no codigo, nao o que a documentacao marketing diz.
- Todos os outputs vao em `reports/bmad61/`
- Use portugues BR nos documentos.
- IMPORTANTE: para cada componente, classifique como CODIGO REAL (executavel) vs PROMPT ENGINEERING (instrucoes para LLM) vs CONFIGURACAO (YAML/JSON estatico).

---

## PASSO 1: Inventario Completo

Leia e catalogue a estrutura completa:

```
z_instalacoes/bmad6/_bmad/          → TODA a arvore de diretorios
z_instalacoes/bmad6/.claude/        → commands, rules, settings, CLAUDE.md
```

Gere: `reports/bmad61/BMAD-00-inventario.md`
Conteudo:
- Arvore completa de diretorios com contagem de arquivos
- Lista de TODOS os arquivos .md, .yaml, .xml, .js, .csv com tamanho em linhas e chars
- Mapa: qual arquivo e lido por qual agente/workflow
- Total de tokens estimado por modulo (core, bmm, tea, cis, bmb)
- **IMPORTANTE**: liste TUDO que esta em `.claude/` — commands (TODOS), settings, CLAUDE.md
- Identifique o que e .gitignored vs presente na instalacao
- **Versao confirmada**: verifique o CHANGELOG.md ou package.json para confirmar v6.1

---

## PASSO 2: CRITICAL — Core Engine (Profundidade de Codigo)

O core engine do BMAD e o que processa TODOS os workflows. Leia CADA arquivo:

### 2.1 — workflow.xml (Motor Universal)
Arquivo: `_bmad/core/tasks/workflow.xml`

Leia o arquivo INTEIRO. Documente:
- Quantas linhas? Qual o formato (XML com que estrutura)?
- Como parseia frontmatter de workflows?
- Como implementa progressive disclosure? (IA ve so step atual?)
- Como decide qual step executar proximo?
- Como lida com condicoes (if/else, branching)?
- Ha append-only construction pattern? Como funciona?
- Qual o fluxo completo: input -> processing -> output?
- Como interage com config.yaml?

### 2.2 — bmad-master.md (Orquestrador)
Arquivo: `_bmad/core/agents/bmad-master.md`

- Quantas linhas? Formato (XML tags? Markdown? Misto)?
- Como roteia usuarios para agentes?
- Como ativa agentes (menu system)?
- Qual o mecanismo de troca de agente?

### 2.3 — Party Mode (Multi-Agent)
Diretorio: `_bmad/core/workflows/party-mode/`

- Quantos arquivos? Leia CADA um
- Como funciona multi-agent discussion?
- E simulacao ou execucao real de multiplos agentes?

### 2.4 — Brainstorming Engine
Diretorio: `_bmad/core/workflows/brainstorming/`

- Quantas tecnicas? Como sao indexadas?
- CSV-driven? Como funciona o mecanismo?

### 2.5 — Demais tasks do core
Leia CADA task em `_bmad/core/tasks/`:
- editorial-review, index-docs, shard-doc, help, etc.
- O que cada uma faz?

Gere: `reports/bmad61/BMAD-01-core-engine.md`
Conteudo:
- Diagrama COMPLETO do fluxo: humano digita comando -> Claude Code carrega agent -> workflow.xml processa -> step executado -> output gerado
- Cada componente com linhas de codigo e tokens estimados
- O que o modelo REALMENTE VE quando um workflow e executado (reconstrua o prompt completo de um step)
- Classificacao: CODIGO REAL vs PROMPT ENGINEERING para cada componente

---

## PASSO 3: Compilation Pipeline

Localize e leia:
- Arquivos `.agent.yaml` source em `_bmad/bmm/agents/` (ou onde estiverem)
- Arquivos `.md` compilados correspondentes
- `_bmad/bmm/config.yaml` — schema e opcoes
- `_bmad/_config/` — manifest.yaml e outros configs
- Qualquer script de build/compilacao

Compare YAML source → MD output para pelo menos 2 agentes e documente:
- O que a compilacao ADICIONA (XML tags, activation sequence, menus, rules injection)
- O que a compilacao REMOVE ou TRANSFORMA
- Schema validation — onde esta? Como funciona?
- Feature injection automatica — quais features sao auto-injetadas?
- Customize.yaml — como funciona personalizacao por projeto?

Gere: `reports/bmad61/BMAD-02-compilation-pipeline.md`

---

## PASSO 4: Analise de CADA Agente BMM (Arquivo Individual por Agente)

Para CADA agente em `_bmad/bmm/agents/`:

Leia o arquivo .md COMPLETO. Documente em ARQUIVO SEPARADO:

1. **Arquivo/Tamanho** — path, linhas, chars, tokens estimados
2. **Estrutura XML** — quais tags usa? Hierarquia completa
3. **Persona** — nome, role, identity, communication style, principles
4. **Guardrails** — restricoes, o que o agente NAO pode fazer. Regras padrao + especificas
5. **Menu/Commands** — tabela com TODOS itens: cmd, nome, tipo (exec/workflow/data/action), path do workflow
6. **Workflows referenciados** — quais arquivos externos sao carregados quando cada command executa
7. **Dependencias** — config.yaml, sidecars, outros arquivos carregados
8. **Token cost total** — agente compilado + config + sidecar (se houver)
9. **Autonomia** — o agente pode executar continuamente ou e facilitation-first?
10. **Comparacao com AIOX V5** — se existe agente equivalente no AIOX, compare: tokens, commands, guardrails, autonomia

Gere UM arquivo por agente: `reports/bmad61/agents/BMAD-[name].md`
Agentes esperados: dev, pm, qa, architect, sm, analyst, ux-designer, tech-writer, quick-flow-solo-dev

---

## PASSO 5: Modulos Especializados (Profundidade Equivalente)

### TEA (Test Architecture Enterprise) — ANALISE PROFUNDA
O TEA e o modulo mais sofisticado do BMAD. Merece a mesma profundidade que o Synapse Engine do AIOX.

Leia `_bmad/tea/` COMPLETO:
- `agents/tea.md` — prompt completo do agente Murat. Analise identica ao PASSO 4
- `testarch/knowledge/` — CADA fragment de knowledge base. Quantos? Tamanho total? Tokens totais?
- `testarch/tea-index.csv` — como o indice funciona? Como o agente usa para carregar seletivamente?
- `workflows/testarch/` — CADA workflow (ATDD, Automate, CI, Framework, NFR, Teach Me, Test Design, Test Review, Trace)
- Para cada workflow: quantos steps? Qual o output? Progressive disclosure funciona?

**CRITICO**: Documente o mecanismo de knowledge loading:
- Como o CSV index mapeia para fragments?
- O agente le TODOS os fragments ou apenas os relevantes?
- Quanto isso economiza em tokens vs carregar tudo?

Gere: `reports/bmad61/modules/BMAD-tea.md`

### CIS (Creative Innovation Suite)
Leia `_bmad/cis/` COMPLETO:
- CADA agente (brainstorming-coach, creative-problem-solver, etc.)
- Metodos e frameworks (design-methods, innovation-frameworks, etc.)
- Workflows
Gere: `reports/bmad61/modules/BMAD-cis.md`

### BMB (Module Builder) — META-MODULO
O BMB cria agentes, modulos e workflows. E o equivalente do squad-creator do AIOX V5.

Leia `_bmad/bmb/` COMPLETO:
- agent-builder, module-builder, workflow-builder
- Como cada builder funciona?
- Quantos steps cada workflow tem?
- O que o BMB produz vs o que o squad-creator produz?

Gere: `reports/bmad61/modules/BMAD-bmb.md`

---

## PASSO 6: Workflows e Tasks (Todas as 4 Fases)

Leia TODOS os workflows em `_bmad/bmm/workflows/`:
- Fase 1 (Analysis) — CADA workflow e seus steps
- Fase 2 (Planning) — CADA workflow e seus steps
- Fase 3 (Solutioning) — CADA workflow e seus steps
- Fase 4 (Implementation) — CADA workflow e seus steps

Para cada workflow:
- Qual agente o executa?
- Quantos steps?
- Qual o output esperado?
- Ha progressive disclosure? (LLM ve so step atual?)
- Ha decision points? (LLM escolhe caminho?)
- Tokens estimados por workflow (soma dos steps)

Gere: `reports/bmad61/BMAD-03-workflows-tasks.md`

---

## PASSO 7: Integracao IDE

Analise `z_instalacoes/bmad6/.claude/`:
- Quantos slash commands? Lista COMPLETA com descricao
- Categorize por modulo (BMM, TEA, CIS, BMB, Core, Utility)
- Ha rules files? Conteudo?
- O que esta no CLAUDE.md?
- Ha hooks? Settings?
- Como os commands mapeiam para workflows?

Gere: `reports/bmad61/BMAD-04-ide-integration.md`

---

## PASSO 8: Topologia Completa e Fluxos

Gere: `reports/bmad61/BMAD-05-arquitetura-completa.md`

Conteudo:
- Diagrama de TOPOLOGIA completo do sistema (todas as camadas)
- Fluxo 1: Prompt simples do usuario (sem agente ativo)
- Fluxo 2: Ativacao de agente via slash command
- Fluxo 3: Execucao de workflow com progressive disclosure
- Fluxo 4: Party Mode multi-agent
- Fluxo 5: TEA knowledge loading seletivo
- Fluxo 6: BMB criacao de novo agente
- Mapa de delegacao entre agentes (quem delega para quem)
- Token cost total do framework: overhead fixo + variavel por agente + por workflow
- O que torna o BMAD eficiente (token economy, XML parsing, progressive disclosure, micro-files)
- O que FALTA no BMAD comparado ao AIOX V5 (autonomia, recovery, hooks JS, guardrails multi-camada)
- O que o BMAD FAZ MELHOR que o AIOX V5 (token efficiency, progressive disclosure, TEA, compilation, XML)
- O que FALTA no BMAD comparado ao GSD2 (controle programatico, sessoes frescas, git automation)
