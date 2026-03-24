# AIOX V5 — Constitution e Governança

> Análise por engenharia reversa. Data: 2026-03-13.

---

## Resumo

A Constitution do AIOX V5 é um documento formal com **6 artigos** que definem os princípios inegociáveis do sistema. Existe em dois locais distintos:

1. `.aiox-core/constitution.md` — Documento principal completo (172 linhas)
2. `.claude/rules/constitution.md` — **Não existe** como arquivo separado. O conteúdo equivalente está embutido em `.claude/CLAUDE.md` como seção `<!-- AIOX-MANAGED-START: constitution -->`

O enforcement ocorre em três camadas:
- **L0 Layer JS** (`l0-constitution.js`) — Injeta as regras constitucionais no sistema Synapse
- **CLAUDE.md** — Referência textual às regras para o LLM
- **Task Files** — Gates mencionados nos artigos (ex.: `dev-develop-story.md`, `pre-push.md`)

**Status geral**: A Constitution é um documento bem estruturado, mas o enforcement real depende quase inteiramente de texto/prompt para o LLM. Os "gates automáticos" mencionados são arquivos Markdown de task — não código que bloqueia autonomamente.

---

## Artigos

### Artigo I: CLI First (NON-NEGOTIABLE)

**Texto completo**:
> O CLI é a fonte da verdade onde toda inteligência, execução, e automação vivem.
>
> Regras:
> - MUST: Toda funcionalidade nova DEVE funcionar 100% via CLI antes de qualquer UI
> - MUST: Dashboards apenas observam, NUNCA controlam ou tomam decisões
> - MUST: A UI NUNCA é requisito para operação do sistema
> - MUST: Ao decidir onde implementar, sempre CLI > Observability > UI
>
> Hierarquia: CLI (Máxima) → Observability (Secundária) → UI (Terciária)

**Enforcement declarado**: `dev-develop-story.md` — WARN se UI criada antes de CLI funcional

**Mecanismo real de enforcement**:
- O arquivo `.aiox-core/development/tasks/dev-develop-story.md` é um documento Markdown que orienta o agente @dev
- O "WARN" é uma instrução textual ao LLM, não uma verificação automatizada de código
- A L0 layer injeta o texto desta regra no contexto Synapse, mas não executa nenhuma verificação de arquivo ou processo

**Efetividade**: PARCIAL

**Justificativa**: O princípio é estruturalmente reforçado pela arquitetura do sistema (BobOrchestrator, WorkflowExecutor etc. são todos CLI-first). Entretanto, a verificação de "se UI foi criada antes de CLI" depende de julgamento do LLM, sem automação real de bloqueio.

---

### Artigo II: Agent Authority (NON-NEGOTIABLE)

**Texto completo**:
> Cada agente tem autoridades exclusivas que não podem ser violadas.
>
> Regras:
> - MUST: Apenas @devops pode executar `git push` para remote
> - MUST: Apenas @devops pode criar Pull Requests
> - MUST: Apenas @devops pode criar releases e tags
> - MUST: Agentes DEVEM delegar para o agente apropriado quando fora de seu escopo
> - MUST: Nenhum agente pode assumir autoridade de outro
>
> Tabela de exclusividades: @devops (git push, PR creation, Release/Tag), @sm/@po (Story creation), @architect (Architecture decisions), @qa (Quality verdicts)

**Enforcement declarado**: "Implementado via definição de agentes (não requer gate adicional)"

**Mecanismo real de enforcement**:
- Definido em `.claude/rules/agent-authority.md` — documento Markdown carregado pelo Claude Code automaticamente para contexto
- Definido em `.claude/CLAUDE.md` seção `sistema-de-agentes`
- **Não existe código** que verifique se um agente está tentando executar `git push` e bloqueie
- O bloqueio acontece via instrução de contexto ao LLM: se o LLM seguir as instruções, ele delegará; se não seguir, não há mecanismo técnico que impeça

**Efetividade**: PARCIAL

**Justificativa**: A tabela de autoridades está bem documentada e carregada no contexto do LLM. Entretanto, como é enforcement via prompt, um LLM "alucinando" ou recebendo instrução direta do usuário pode violar sem impedimento técnico. Não há `deny rules` no nível de código que bloqueie comandos Git específicos por agente.

---

### Artigo III: Story-Driven Development (MUST)

**Texto completo**:
> Todo desenvolvimento começa e termina com uma story.
>
> Regras:
> - MUST: Nenhum código é escrito sem uma story associada
> - MUST: Stories DEVEM ter acceptance criteria claros antes de implementação
> - MUST: Progresso DEVE ser rastreado via checkboxes na story
> - MUST: File List DEVE ser mantida atualizada na story
> - SHOULD: Stories seguem o workflow: @po/@sm cria → @dev implementa → @qa valida → @devops push

**Enforcement declarado**: `dev-develop-story.md` — BLOCK se não houver story válida

**Mecanismo real de enforcement**:
- O task file `dev-develop-story.md` instrui o agente @dev a verificar se existe story antes de codificar
- O `WorkflowExecutor` (`workflow-executor.js`) executa o development cycle carregando um arquivo de story — mas a verificação da existência da story é feita via `fs.readFileSync(storyPath, 'utf8')` no `BobOrchestrator._executeStory()`. Se o arquivo não existir, lança erro
- `SessionState` persiste progresso de histórias em `.session-state.yaml`
- É o artigo com enforcement mais próximo do real via código: `BobOrchestrator` realmente precisa de um `storyPath` para executar

**Efetividade**: REAL (na arquitetura Bob) / DECORATIVO (no fluxo interativo direto)

**Justificativa**: Quando o usuário usa o fluxo automatizado via BobOrchestrator, o sistema realmente requer um caminho de story. No fluxo interativo (usuário conversa diretamente com agente @dev), o enforcement é apenas textual.

---

### Artigo IV: No Invention (MUST)

**Texto completo**:
> Especificações não inventam - apenas derivam dos requisitos.
>
> Regras:
> - MUST: Todo statement em spec.md DEVE rastrear para:
>   - Um requisito funcional (FR-*)
>   - Um requisito não-funcional (NFR-*)
>   - Uma constraint (CON-*)
>   - Um finding de research (verificado e documentado)
> - MUST NOT: Adicionar features não presentes nos requisitos
> - MUST NOT: Assumir detalhes de implementação não pesquisados
> - MUST NOT: Especificar tecnologias não validadas

**Enforcement declarado**: `spec-write-spec.md` — BLOCK se spec contiver invenções

**Mecanismo real de enforcement**:
- O arquivo `spec-write-spec.md` é um task de instrução ao agente @pm
- A verificação de "invenções" é julgamento semântico do LLM, não verificação algorítmica
- O `GateEvaluator` (`gate-evaluator.js`) no MasterOrchestrator pode avaliar gates, mas os critérios são configurados por texto, não regras determinísticas de verificação de conteúdo

**Efetividade**: DECORATIVO

**Justificativa**: Não existe código que parse um arquivo `spec.md`, extraia statements e verifique se cada um rastreia para FR/NFR/CON. O enforcement é 100% dependente do julgamento do LLM seguindo as instruções do task file.

---

### Artigo V: Quality First (MUST)

**Texto completo**:
> Qualidade não é negociável. Todo código passa por múltiplos gates antes de merge.
>
> Regras:
> - MUST: `npm run lint` passa sem erros
> - MUST: `npm run typecheck` passa sem erros
> - MUST: `npm test` passa sem falhas
> - MUST: `npm run build` completa com sucesso
> - MUST: CodeRabbit não reporta issues CRITICAL
> - MUST: Story status é "Done" ou "Ready for Review"
> - SHOULD: Cobertura de testes não diminui

**Enforcement declarado**: `pre-push.md` — BLOCK se qualquer check falhar

**Mecanismo real de enforcement**:
- O `WorkflowExecutor` inclui uma fase de "self_healing" onde verifica linting via subagente @qa
- O `RecoveryHandler` (`recovery-handler.js`) classifica erros e tenta recovery automático
- O `GateEvaluator` tem lógica de avaliação de gates: `GateVerdict.BLOCKED` pode interromper o pipeline do MasterOrchestrator
- O task file `qa-gate.md` instrui @qa a executar os comandos e reportar resultados
- **Código real que bloqueia**: o `MasterOrchestrator.executeEpic()` checa o resultado do GateEvaluator e pode parar o pipeline se `verdict === GateVerdict.BLOCKED`

**Efetividade**: PARCIAL (no pipeline Bob) / DECORATIVO (no fluxo interativo)

**Justificativa**: No pipeline automatizado (BobOrchestrator + WorkflowExecutor + MasterOrchestrator), há código real que pode bloquear progressão baseado em resultados de gates. Entretanto, os comandos `npm run lint` etc. são executados pelo agente @qa como subprocesso via LLM — não há integração direta de CI/CD.

---

### Artigo VI: Absolute Imports (SHOULD)

**Texto completo**:
> Imports relativos criam acoplamento e dificultam refatoração.
>
> Regras:
> - SHOULD: Sempre usar imports absolutos com alias `@/`
> - SHOULD NOT: Usar imports relativos (`../../../`)
> - EXCEPTION: Imports dentro do mesmo módulo/feature podem ser relativos
>
> Exemplo:
> ```typescript
> // CORRETO
> import { useStore } from '@/stores/feature/store'
> // INCORRETO
> import { useStore } from '../../../stores/feature/store'
> ```

**Enforcement declarado**: ESLint rule (já implementado)

**Mecanismo real de enforcement**:
- Referencia configuração de ESLint no projeto que usa `@/` alias
- Este é provavelmente o único artigo com enforcement verdadeiramente automatizado — ESLint rejeita imports relativos se configurado corretamente
- O próprio código do AIOX core usa `require()` com caminhos relativos extensivamente (ex.: `require('../domain/domain-loader')`, `require('./executor-assignment')`), indicando que o artigo se aplica ao código do **projeto**, não ao framework

**Efetividade**: REAL (para projetos TypeScript com ESLint configurado) / DECORATIVO (para o próprio código JS do framework)

**Justificativa**: É o artigo mais concreto tecnicamente, pois aponta para uma ferramenta de enforcement real (ESLint). Entretanto, o próprio framework AIOX não segue esta regra em seu código interno.

---

## Comparação: constitution.md vs .claude/rules/constitution.md

| Aspecto | `.aiox-core/constitution.md` | `.claude/CLAUDE.md` (seção constitution) |
|---|---|---|
| Existência | SIM — arquivo completo, 172 linhas | SIM — como seção embutida no CLAUDE.md |
| Conteúdo | Texto completo com artigos, regras, gates | Tabela resumida dos 6 artigos com severidade |
| Nível de detalhe | Detalhado: texto, exemplos, hierarquias | Resumido: apenas artigo, princípio, severidade |
| Referência cruzada | `<!-- Derivado de CLAUDE.md -->` | `Documento completo: .aiox-core/constitution.md` |
| Propósito | Documento canônico/referência | Contexto rápido para o LLM |

**Diferença principal**: O `constitution.md` é o documento formal completo. O trecho no `CLAUDE.md` é uma tabela de referência rápida para injeção de contexto. Ambos são consistentes em artigos e severidades. Não existe um arquivo `.claude/rules/constitution.md` separado — o conteúdo equivalente vive dentro do `CLAUDE.md`.

---

## Mecanismos de Enforcement

### L0 Layer JS (`l0-constitution.js`)

O arquivo implementa a classe `L0ConstitutionProcessor` que estende `LayerProcessor`:

```javascript
class L0ConstitutionProcessor extends LayerProcessor {
  constructor() {
    super({ name: 'constitution', layer: 0, timeout: 5 });
  }

  process(context) {
    // Carrega rules de um domain file (arquivo de texto)
    const rules = loadDomainFile(domainFile);
    return {
      rules,          // Array de strings com regras
      metadata: {
        layer: 0,
        source: 'constitution',
        nonNegotiable: domain.nonNegotiable === true,
      },
    };
  }
}
```

**O que faz**: Lê um arquivo de domínio Synapse e retorna as regras como array de strings a serem injetadas no contexto do LLM. **Não executa nenhuma verificação ativa** — apenas prepara texto para contexto.

**Degradação graciosa**: Se o domain file não existir, retorna `null` silenciosamente.

### Enforcement via Código Real (parcial)

Os seguintes componentes de código **realmente** enforce algumas regras:

| Componente | Artigo | O que verifica |
|---|---|---|
| `BobOrchestrator._executeStory()` | III | `fs.readFileSync(storyPath)` — falha se story não existir |
| `MasterOrchestrator.executeEpic()` | V | Checa `GateVerdict.BLOCKED` — pode parar pipeline |
| `LockManager.acquireLock()` | — | Previne execução concorrente via lock files |
| `RecoveryHandler.handleEpicFailure()` | V | Recovery automático em falhas |
| ESLint config | VI | Bloqueia imports relativos (se configurado no projeto) |

### Enforcement via Prompt/Texto (decorativo)

| Mecanismo | Artigos | Limitação |
|---|---|---|
| `L0ConstitutionProcessor` injeta texto | I-VI | LLM pode ignorar ou "alucinar" |
| `.claude/CLAUDE.md` seção constitution | I-VI | Dependente de atenção do LLM ao contexto |
| Task files (`.md`) com gate instructions | I-V | Julgamento semântico do LLM |
| `.claude/rules/agent-authority.md` | II | Instrução textual, sem bloqueio técnico |

---

## Conclusão

### Distribuição de Enforcement

| Artigo | Enforcement Real (código) | Enforcement Decorativo (texto) | Classificação |
|---|---|---|---|
| I — CLI First | Arquitetura do sistema favorece CLI | L0 layer, CLAUDE.md, task file | PARCIAL |
| II — Agent Authority | Nenhum bloqueio técnico | agent-authority.md, CLAUDE.md | DECORATIVO |
| III — Story-Driven | BobOrchestrator requer storyPath | task files, L0 layer | PARCIAL |
| IV — No Invention | Nenhuma verificação algorítmica | spec task files, L0 layer | DECORATIVO |
| V — Quality First | GateEvaluator pode bloquear pipeline | task files, L0 layer | PARCIAL |
| VI — Absolute Imports | ESLint (se configurado no projeto) | L0 layer | REAL* |

*Apenas para código TypeScript do projeto. O próprio framework usa imports relativos.

### Avaliação Final

**2 artigos** têm enforcement majoritariamente decorativo (II, IV).
**3 artigos** têm enforcement parcial — código real existe, mas depende do fluxo automatizado ser usado (I, III, V).
**1 artigo** tem enforcement real via ferramenta externa (VI, via ESLint).

A Constitution é um **documento de intenções bem estruturado** que guia o comportamento do LLM via contexto. O enforcement técnico existe principalmente nos componentes de orquestração automatizada (BobOrchestrator, MasterOrchestrator), mas o sistema em si depende fundamentalmente de que o LLM siga as instruções. Não existe um "guardrail" técnico que impeça violações quando o usuário interage diretamente com agentes fora do fluxo Bob.
