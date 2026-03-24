# Benchmark Enterprise: AIOX V5 vs BMAD v6.1 vs GSD2 v2.10.6

## Visão Geral

Este benchmark compara 3 arquiteturas distintas de AI coding frameworks de forma técnica e rigorosa.

| Produto | Versão | Tipo | Instalação | Fonte |
|---------|--------|------|-----------|-------|
| BMAD-METHOD | v6.1 | Framework de prompts (XML/Markdown) | Local no projeto | `z_instalacoes/bmad6/` |
| AIOX V5 (Synkra aiox-Core) | v5 | Middleware hooks + prompts | Local no projeto | `z_instalacoes/aiox5/` |
| GSD2 (gsd-pi) | v2.10.6 | CLI TypeScript standalone (Pi SDK) | Global npm | `z_instalacoes/gsd2` |

> **NOTA ARQUITETURAL CRÍTICA**: GSD2 é categoricamente diferente dos outros dois.
> AIOX e BMAD são frameworks que vivem **dentro** do Claude Code.
> GSD2 é uma aplicação TypeScript que **controla** o Claude Code como subprocesso.

---

## Estrutura de Reports

```
reports/
  bmad61/          ← análise BMAD v6.1
    agents/
    modules/
  aiox5/           ← análise AIOX V5
    agents/
  gsd2/            ← análise GSD2 v2.10.6
  comparative/     ← comparações entre os 3
  benchmark-final.md
```

---

## Ordem de Execução

Execute **em terminais separados**, **nesta ordem** (cada fase depende da anterior):

```
TERMINAL 1 (paralelo)   → phase1-bmad61-analysis.md
TERMINAL 2 (paralelo)   → phase2-aiox5-analysis.md
TERMINAL 3 (paralelo)   → phase3-gsd2-analysis.md

Aguarde os 3 terminais concluirem, depois:

TERMINAL 4 (sequencial) → phase4-comparative-3way.md
TERMINAL 5 (sequencial) → phase5-benchmark-final.md
```

### Como executar cada fase

1. Abra um terminal novo no diretório `BENCHMARKS/`
2. Abra Claude Code: `claude`
3. Cole o conteúdo do prompt e execute

---

## Correções vs Versão Anterior

| Item | Versão Anterior | Versão Atual | Motivo |
|------|----------------|-------------|--------|
| Nome AIOS | AIOS / aios | AIOX V5 / aiox5 | Produto renomeado |
| BMAD versão | v6 | v6.1 | Versão instalada real |
| AIOX linhas JS | ~7.000 linhas | ~70.284 linhas (core: 69.958 + hooks: 326) | Contagem anterior incorreta por 10x |
| GSD2 | Ausente | Adicionado (fase 3) | Novo produto no benchmark |
| Comparativo | 2 produtos | 3 produtos | Inclusão do GSD2 |
| Reports path | reports/aiox5/ e reports/bmad6/ | reports/aiox5/, reports/bmad61/, reports/gsd2/ | Padronização |
