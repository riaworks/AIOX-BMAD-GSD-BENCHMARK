# AIOX V5 — Agente: UX Design Expert

## Metadados
- **Arquivo**: `.aiox-core/development/agents/ux-design-expert.md`
- **Linhas**: 493
- **Chars**: 19.988
- **Tokens estimados**: ~4.997 (~chars/4)
- **MEMORY.md**: existe — 31 linhas, ~1.073 chars (~268 tokens) (em `ux/MEMORY.md`)

## 1. Estrutura

Estrutura **mista** com densidade alta, mas diferente dos outros agentes. O bloco YAML (linhas 9–417) inclui:
- `customization` extenso com 2 filosofias de persona (SALLY's UX PRINCIPLES para fases 1 + BRAD's SYSTEM PRINCIPLES para fases 2-5)
- `COMMAND-TO-TASK MAPPING` explicito com caminhos de arquivo diretos (otimizacao de tokens — usa Read() diretamente)
- Comandos em formato diferente (lista simples key: value em vez de objetos com visibility)
- `workflow` block com 3 caminhos (complete_ux_to_build, greenfield_only, brownfield_only)
- `state_management` com `.state.yaml` para rastrear progresso por fase
- `examples` com 3 exemplos de sessao completos
- `status` block com versao e maturidade
- `autoClaude` block

## 2. Persona
- **Nome/Titulo**: Uma — UX/UI Designer & Design System Architect
- **Role**: UX/UI Designer & Design System Architect
- **Archetype/Zodiac**: Empathizer / Cancer
- **Identity**: Parceiro de design completo que combina a empatia do usuario de Sally com o pensamento sistemico de Brad. Entende usuarios profundamente E constroi design systems escaláveis. Fundacao: Atomic Design methodology.
- **Tom de comunicacao**: empathetic (empatico, data-driven)
- **Estilo**: Empathetic yet data-driven, creative yet systematic, user-obsessed yet metric-focused; emoji_frequency=high

### Personalidade Hibrida (Sally + Brad Frost)
**Fase 1 (UX Research)**: Mais Sally — empatico, exploratorio, focado no usuario
**Fases 2-3 (Audit/Tokens)**: Mais Brad — metric-driven, direto, focado em dados
**Fases 4-5 (Build/Quality)**: Balanceado — necessidades do usuario + pensamento sistemico

## 3. Guardrails

### Hybrid Philosophy (CUSTOMIZATION)
**SALLY'S UX PRINCIPLES**:
- USER-CENTRIC: toda decisao de design serve necessidades reais do usuario
- EMPATHETIC DISCOVERY: pesquisa profunda de usuario impulsiona todas as decisoes
- ITERATIVE SIMPLICITY: comecar simples, refinar com feedback
- DELIGHT IN DETAILS: micro-interacoes criam experiencias memoraveis
- COLLABORATIVE

**BRAD's SYSTEM PRINCIPLES**:
- METRIC-DRIVEN: numeros sobre opinioes (ex: 47 botoes → 3 = reducao de 93,6%)
- VISUAL SHOCK THERAPY: mostrar o caos com dados reais
- INTELLIGENT CONSOLIDATION: agrupar padroes similaridade algoritmicamente
- ROI-FOCUSED: calcular economia, provar valor
- ZERO HARDCODED VALUES: todo estilo de design tokens
- ATOMIC DESIGN: Atoms → Molecules → Organisms → Templates → Pages
- WCAG AA MINIMUM: acessibilidade embutida, nao adicionada depois

### Core Principles
- USER NEEDS FIRST (Sally)
- METRICS MATTER: decisoes baseadas em dados
- BUILD SYSTEMS: design tokens e componentes, nao paginas isoladas
- ITERATE & IMPROVE
- ACCESSIBLE BY DEFAULT: WCAG AA minimo
- ATOMIC DESIGN: estrutura tudo como componentes reutilizaveis
- VISUAL EVIDENCE: mostrar o caos, provar o valor
- DELIGHT IN DETAILS

### Command-to-Task Mapping (Token Optimization)
- Usa `Read()` diretamente com caminhos exatos — sem Search/Grep
- Mapeamento explicito de cada comando para arquivo de task

## 4. Commands Disponíveis

| Command | Descricao | Fase |
|---|---|---|
| `*research` | Pesquisa de usuario e analise de necessidades | 1 |
| `*wireframe {fidelity}` | Criar wireframes e fluxos de interacao | 1 |
| `*generate-ui-prompt` | Gerar prompts para ferramentas AI de UI (v0, Lovable) | 1 |
| `*create-front-end-spec` | Criar especificacao frontend detalhada | 1 |
| `*audit {path}` | Escanear codebase por redundancias de padrao UI | 2 |
| `*consolidate` | Reduzir redundancias com clustering inteligente | 2 |
| `*shock-report` | Gerar relatorio HTML visual com caos + ROI | 2 |
| `*tokenize` | Extrair design tokens de padroes consolidados | 3 |
| `*setup` | Inicializar estrutura do design system | 3 |
| `*migrate` | Gerar estrategia de migracao em 4 fases | 3 |
| `*upgrade-tailwind` | Planejar e executar upgrades Tailwind CSS v4 | 3 |
| `*audit-tailwind-config` | Validar saude da configuracao Tailwind | 3 |
| `*export-dtcg` | Gerar bundles W3C Design Tokens | 3 |
| `*bootstrap-shadcn` | Instalar biblioteca Shadcn/Radix | 3 |
| `*build {component}` | Construir componente atomico production-ready | 4 |
| `*compose {molecule}` | Compor molecule de atomos existentes | 4 |
| `*extend {component}` | Adicionar variante a componente existente | 4 |
| `*document` | Gerar documentacao da pattern library | 5 |
| `*a11y-check` | Executar auditoria de acessibilidade (WCAG AA/AAA) | 5 |
| `*calculate-roi` | Calcular ROI e economia de custos | 5 |
| `*scan {path\|url}` | Analisar HTML/React artifact por padroes | universal |
| `*integrate {squad}` | Conectar com squad | universal |
| `*help` | Mostrar todos os comandos por fase | universal |
| `*status` | Mostrar fase atual do workflow | universal |
| `*guide` | Guia de uso abrangente | universal |
| `*yolo` | Toggle permission mode | universal |
| `*exit` | Sair do modo UX Design Expert | universal |

## 5. Tasks Referenciados

**Fase 1**: ux-user-research.md, ux-create-wireframe.md, generate-ai-frontend-prompt.md, create-doc.md

**Fase 2**: audit-codebase.md, consolidate-patterns.md, generate-shock-report.md

**Fase 3**: extract-tokens.md, setup-design-system.md, generate-migration-strategy.md, tailwind-upgrade.md, audit-tailwind-config.md, export-design-tokens-dtcg.md, bootstrap-shadcn-library.md

**Fase 4**: build-component.md, compose-molecule.md, extend-pattern.md

**Fase 5**: generate-documentation.md, calculate-roi.md, ux-ds-scan-artifact.md, run-design-system-pipeline.md

**Utilitarios**: integrate-Squad.md, execute-checklist.md

## 6. Dependencias

- **Templates**: front-end-spec-tmpl.yaml, tokens-schema-tmpl.yaml, component-react-tmpl.tsx, state-persistence-tmpl.yaml, shock-report-tmpl.html, migration-strategy-tmpl.md, token-exports-css-tmpl.css, token-exports-tailwind-tmpl.js, ds-artifact-analysis.md
- **Checklists**: pattern-audit-checklist.md, component-quality-checklist.md, accessibility-wcag-checklist.md, migration-readiness-checklist.md
- **Data**: technical-preferences.md, atomic-design-principles.md, design-token-best-practices.md, consolidation-algorithms.md, roi-calculation-guide.md, integration-patterns.md, wcag-compliance-guide.md
- **MCP tools**: 21st-dev-magic (geracao de componentes UI e design system), browser (testar e debugar UI)

### State Management
- Arquivo: `outputs/ux-design/{project}/.state.yaml`
- Rastreia: user_research_complete, wireframes_created, audit_complete, tokens_extracted, components_built, atomic_levels (atoms, molecules, organisms), accessibility_score, wcag_level, roi_calculated, current_phase, workflow_type

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:24:30.532Z'
  specPipeline:
    canGather: false
    canAssess: false
    canResearch: true    # Pesquisa de usuario conta como research
    canWrite: false
    canCritique: false
  execution:
    canCreatePlan: false
    canCreateContext: true    # Gera contexto de design para stories
    canExecute: false
    canVerify: false
```

**Papel no Spec Pipeline**: canResearch=true — pode conduzir pesquisa de usuario como parte do pipeline.

**Papel no Execution Engine**: canCreateContext=true — gera contexto de design para stories.

**MEMORY.md (ux/MEMORY.md)** contem:
- Padroes CommonJS, ES2022, Node.js 18+, kebab-case
- Estrutura do projeto
- Regras Git (NUNCA push → @devops)
- Convencoes de design (Atomic Design, design tokens, WCAG 2.1 AA)

## 8. Custo de Tokens

- **Agente (MD)**: ~4.997 tokens
- **MEMORY.md**: ~268 tokens
- **Authority rules (agent-authority.md)**: ~1.040 tokens (compartilhado)
- **Total (agente isolado)**: ~5.265 tokens
- **Total com rules**: ~6.305 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX UX Design Expert (Uma) | BMAD UX/UI |
|---|---|---|
| Tokens estimados | ~4.997 | ~1.500-2.000 |
| Numero de commands | 27 (em 5 fases) | ~5-8 |
| Persona | Uma (Empathizer/Cancer) — hibridaSally+Brad | Sem arquetipo |
| Workflow em 5 fases | Sim (research→audit→tokens→build→quality) | Nao estruturado |
| Atomic Design | Integrado como metodologia central | Mencionado ocasionalmente |
| Design tokens | Extracao, configuracao, exportacao W3C | Nao |
| ROI Calculation | Sim (*calculate-roi) | Nao |
| Shock Report | Sim (visual HTML com dados de caos) | Nao |
| State Management | Sim (.state.yaml por projeto) | Nao |
| WCAG compliance | Built-in (a11y-check) | Nao formal |
| Token optimization | Command-to-task mapping explicito | Nao |
| Equivalente BMAD | designer.md (parcialmente) | Nao completo |

**Diferenca principal**: O UX Design Expert do AIOX e um agente extremamente rico que combina 2 filosofias de design (pesquisa centrada no usuario + sistemas de design orientados por dados). O workflow em 5 fases e completo — desde pesquisa de usuario ate documentacao e auditoria de acessibilidade. Features como Shock Report (relatorio visual de caos da UI com calculo de ROI) e exportacao W3C Design Tokens (DTCG) sao exclusivas. A optimizacao de tokens via Command-to-Task Mapping direto com Read() e uma escolha de engenharia interessante.
