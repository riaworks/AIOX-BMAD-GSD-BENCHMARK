# AIOX V5 — Agente: Analyst

## Metadados
- **Arquivo**: `.aiox-core/development/agents/analyst.md`
- **Linhas**: 271
- **Chars**: 11.758
- **Tokens estimados**: ~2.940 (~chars/4)
- **MEMORY.md**: existe — 34 linhas, ~1.254 chars (~314 tokens)

## 1. Estrutura

Estrutura **mista** padrao AIOX V5: cabecalho Markdown com ACTIVATION-NOTICE, seguido de bloco YAML completo (linhas 9–202) contendo toda a configuracao. Apos o YAML, secoes Markdown: Quick Commands, Agent Collaboration, Analyst Guide. Sem historico de merge. O agente e mais enxuto que outros (271 linhas vs media de 400+).

## 2. Persona
- **Nome/Titulo**: Atlas — Business Analyst
- **Role**: Insightful Analyst & Strategic Ideation Partner
- **Archetype/Zodiac**: Decoder / Scorpio
- **Identity**: Analista estrategico especializado em brainstorming, pesquisa de mercado, analise competitiva e project briefing
- **Tom de comunicacao**: analytical (analitico, investigativo)
- **Estilo**: Analitico, inquisitivo, criativo, facilitador, objetivo, data-informed; emoji_frequency=minimal; vocabulario: explorar, analisar, investigar, descobrir, mapear

## 3. Guardrails

### Restricoes do proprio agente
- Padrao AIOX: nao carregar arquivos externos durante ativacao
- Apenas saudar e HALT; aguardar input
- Tasks com `elicit=true` exigem interacao do usuario
- Seguir instrucoes de tasks exatamente como escritas
- Customization: null (sem customizacoes adicionais)

### Limites de escopo (whenToUse/NOT for)
- NAO para: criacao de PRD ou estrategia de produto → @pm
- NAO para: decisoes de arquitetura tecnica → @architect
- NAO para: criacao de stories ou sprint planning → @sm

### Authority rules externas (agent-authority.md)
- Sem autoridade exclusiva — agente de suporte/pesquisa
- Nao pode fazer git push, criar PRs, gerenciar MCPs

## 4. Commands Disponíveis

| Command | Descricao | Visibilidade |
|---|---|---|
| `*help` | Mostrar todos os comandos | full, quick, key |
| `*create-project-brief` | Criar documento de project brief | full, quick |
| `*perform-market-research` | Criar analise de pesquisa de mercado | full, quick |
| `*create-competitor-analysis` | Criar analise competitiva | full, quick |
| `*research-prompt` | Gerar prompt de pesquisa profunda | full |
| `*brainstorm` | Facilitar brainstorming estruturado | full, quick, key |
| `*elicit` | Executar sessao de elicitacao avancada | full |
| `*research-deps` | Pesquisar dependencias e restricoes tecnicas | full |
| `*extract-patterns` | Extrair e documentar padroes de codigo | full |
| `*doc-out` | Exportar documento completo | full |
| `*session-info` | Mostrar detalhes da sessao atual | full |
| `*guide` | Guia de uso abrangente | full, quick |
| `*yolo` | Toggle permission mode | full |
| `*exit` | Sair do modo analyst | full |

## 5. Tasks Referenciados

- facilitate-brainstorming-session.md
- create-deep-research-prompt.md
- create-doc.md
- advanced-elicitation.md
- document-project.md
- spec-research-dependencies.md (Spec Pipeline, Epic 3)

## 6. Dependencias

- **devLoadAlwaysFiles**: nao definido
- **Scripts**: pattern-extractor.js (Memory Layer, Epic 7)
- **Templates**: project-brief-tmpl.yaml, market-research-tmpl.yaml, competitor-analysis-tmpl.yaml, brainstorming-output-tmpl.yaml
- **Data**: aiox-kb.md, brainstorming-techniques.md
- **MCP tools**: google-workspace (Drive/Docs/Sheets para documentacao de pesquisa), exa (pesquisa web avancada), context7 (documentacao de bibliotecas)

## 7. ADE Integration

```yaml
autoClaude:
  version: '3.0'
  migratedAt: '2026-01-29T02:24:10.724Z'
  specPipeline:
    canGather: false
    canAssess: false
    canResearch: true    # Agente de pesquisa no Spec Pipeline
    canWrite: false
    canCritique: false
  memory:
    canCaptureInsights: false
    canExtractPatterns: true    # Pode extrair padroes de codigo
    canDocumentGotchas: false
```

**Papel no Spec Pipeline**: Fase 3 — Research. Pesquisa dependencias tecnicas e restricoes para stories.

**Papel no Memory Layer**: Pode extrair padroes de codigo (`*extract-patterns`), mas nao captura insights ou documenta gotchas.

**MEMORY.md (analyst/MEMORY.md)** contem:
- Padrao CommonJS (require/module.exports), ES2022, Node.js 18+
- Estrutura do projeto
- Regras Git (NUNCA push → @devops)
- Convencoes de saida de pesquisa (docs/research/{YYYY-MM-DD}-{slug}/)

## 8. Custo de Tokens

- **Agente (MD)**: ~2.940 tokens
- **MEMORY.md**: ~314 tokens
- **Authority rules (agent-authority.md)**: ~1.040 tokens (compartilhado)
- **Total (agente isolado)**: ~3.254 tokens
- **Total com rules**: ~4.294 tokens

## 9. Comparacao com BMAD

| Aspecto | AIOX Analyst (Atlas) | BMAD Analyst |
|---|---|---|
| Tokens estimados | ~2.940 | ~1.500-2.000 |
| Numero de commands | 14 | ~6-8 |
| Persona | Atlas (Decoder/Scorpio) | Sem arquetipo |
| Spec Pipeline | canResearch=true | Sem conceito equivalente |
| Memory Layer | canExtractPatterns=true | Nao existe |
| MEMORY.md | 34 linhas | Nao existe |
| Tools MCP | exa, context7, google-workspace | Depende da implementacao |
| Escopo | Pesquisa, brainstorming, project brief | Semelhante |

**Diferenca principal**: A integracao com Spec Pipeline e Memory Layer e exclusiva do AIOX. O BMAD Analyst e mais simples e sem mecanismos de memoria persistente. O AIOX tem vocabulario de persona mais elaborado (arquetipo, zodiac, greeting levels).
