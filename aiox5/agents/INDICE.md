# Indice dos Agentes AIOX V5

**Geracao**: 2026-03-13
**Base Path**: `.aiox-core/development/agents/`
**Total de agentes analisados**: 12
**Total de chars (agentes principais)**: 217.462
**Total de chars (MEMORY.md)**: 13.788

---

## Tabela Principal

| Agente | Arquivo Relatorio | Linhas MD | Chars MD | Tokens est. | MEMORY.md | Tokens MEMORY | Commands | Status |
|---|---|---|---|---|---|---|---|---|
| aiox-master | aiox-aiox-master.md | 463 | 19.408 | ~4.852 | nao existe | 0 | 40+ | COMPLETO |
| analyst | aiox-analyst.md | 271 | 11.758 | ~2.940 | 34 linhas | ~314 | 14 | COMPLETO |
| architect | aiox-architect.md | 472 | 20.565 | ~5.141 | 39 linhas | ~346 | 21 | COMPLETO |
| data-engineer | aiox-data-engineer.md | 493 | 21.875 | ~5.469 | 32 linhas | ~277 | 28 | COMPLETO |
| dev | aiox-dev.md | 558 | 24.483 | ~6.121 | 46 linhas | ~622 | 35 | COMPLETO |
| devops | aiox-devops.md | 537 | 22.836 | ~5.709 | 39 linhas | ~350 | 35 | COMPLETO |
| pm | aiox-pm.md | 375 | 16.696 | ~4.174 | 38 linhas | ~305 | 16 | COMPLETO |
| po | aiox-po.md | 333 | 14.343 | ~3.586 | 45 linhas | ~344 | 18 | COMPLETO |
| qa | aiox-qa.md | 447 | 18.961 | ~4.740 | 42 linhas | ~342 | 25 | COMPLETO |
| sm | aiox-sm.md | 285 | 12.655 | ~3.164 | 31 linhas | ~281 | 7 | COMPLETO |
| squad-creator | aiox-squad-creator.md | 342 | 13.894 | ~3.474 | nao existe | 0 | 14 | COMPLETO |
| ux-design-expert | aiox-ux-design-expert.md | 493 | 19.988 | ~4.997 | 31 linhas | ~268 | 27 | COMPLETO |

---

## Personas e Arquétipos

| Agente | Nome | Arquetipo | Signo | Icon |
|---|---|---|---|---|
| aiox-master | Orion | Orchestrator | Leo | 👑 |
| analyst | Atlas | Decoder | Scorpio | 🔍 |
| architect | Aria | Visionary | Sagittarius | 🏛️ |
| data-engineer | Dara | Sage | Gemini | 📊 |
| dev | Dex | Builder | Aquarius | 💻 |
| devops | Gage | Operator | Aries | ⚡ |
| pm | Morgan | Strategist | Capricorn | 📋 |
| po | Pax | Balancer | Libra | 🎯 |
| qa | Quinn | Guardian | Virgo | ✅ |
| sm | River | Facilitator | Pisces | 🌊 |
| squad-creator | Craft | Builder | Capricorn | 🏗️ |
| ux-design-expert | Uma | Empathizer | Cancer | 🎨 |

---

## Integracao ADE (autoClaude v3.0)

| Agente | specPipeline | execution | recovery | memory | worktree | qa |
|---|---|---|---|---|---|---|
| aiox-master | — (sem restricoes) | — | — | — | — | — |
| analyst | canResearch | — | — | canExtractPatterns | — | — |
| architect | canAssess | canCreatePlan, canCreateContext | — | — | — | — |
| data-engineer | — | canExecute, canVerify | — | canExtractPatterns | — | — |
| dev | — | canExecute, canVerify, selfCritique | canTrack, canRollback | canCaptureInsights | — | — |
| devops | — | — | — | — | canCreate, canMerge, canCleanup | — |
| pm | canGather, canWrite | — | — | — | — | — |
| po | canGather, canWrite | — | — | — | — | — |
| qa | canCritique | canVerify | — | — | — | canReview, canFixRequest |
| sm | — | — | — | — | — | — |
| squad-creator | — | canCreatePlan | — | — | — | — |
| ux-design-expert | canResearch | canCreateContext | — | — | — | — |

---

## Autoridades Exclusivas (agent-authority.md)

| Agente | Autoridade Exclusiva | Operacoes Bloqueadas para outros |
|---|---|---|
| devops | git push, gh pr create/merge, MCP management, CI/CD, release | Qualquer outro agente |
| pm | *execute-epic, *create-epic, EPIC-EXECUTION.yaml | — |
| po | *validate-story-draft, backlog prioritization, epic context | — |
| sm | *draft / *create-story, story template selection | — |
| aiox-master | Override de qualquer boundary quando necessario | — |

---

## Integracao CodeRabbit

| Agente | CodeRabbit | Self-Healing | Max Iterations | Modo |
|---|---|---|---|---|
| architect | Sim | Nao | — | Pre-review |
| data-engineer | Sim | Nao | — | Pre-migration |
| dev | Sim | Sim | 2 | Light (CRITICAL apenas) |
| devops | Sim | Nao | — | Pre-PR gate |
| qa | Sim | Sim | 3 | Full (CRITICAL+HIGH) |

*Todos executam em WSL: `wsl bash -c 'cd /mnt/c/... && ~/.local/bin/coderabbit --prompt-only ...'`*

---

## Restricoes Git por Agente

| Agente | git add/commit | git push | gh pr create | git read-only |
|---|---|---|---|---|
| aiox-master | Sim | Sim* | Sim* | — |
| analyst | Nao | Nao | Nao | — |
| architect | Nao | Nao (→ @devops) | Nao | Sim |
| data-engineer | Nao | Nao | Nao | — |
| dev | Sim | Nao (→ @devops) | Nao (→ @devops) | — |
| devops | Sim | SIM (exclusivo) | SIM (exclusivo) | — |
| pm | Nao | Nao | Nao | — |
| po | Nao | Nao | Nao | — |
| qa | Nao | Nao | Nao | Sim |
| sm | Nao | Nao (→ @devops) | Nao (→ @devops) | — |
| squad-creator | Nao | Nao | Nao | — |
| ux-design-expert | Nao | Nao | Nao | — |

*aiox-master pode em teoria, mas e considerado anti-padrao; @devops e preferido*

---

## Custo Total de Tokens por Agente (agente + MEMORY + rules)

| Agente | Agente MD | MEMORY | Rules (compartilhado) | TOTAL |
|---|---|---|---|---|
| aiox-master | ~4.852 | 0 | ~1.040 | ~5.892 |
| analyst | ~2.940 | ~314 | ~1.040 | ~4.294 |
| architect | ~5.141 | ~346 | ~1.040 | ~6.527 |
| data-engineer | ~5.469 | ~277 | ~1.040 | ~6.786 |
| dev | ~6.121 | ~622 | ~1.040 | ~7.783 |
| devops | ~5.709 | ~350 | ~1.040 | ~7.099 |
| pm | ~4.174 | ~305 | ~1.040 | ~5.519 |
| po | ~3.586 | ~344 | ~1.040 | ~4.970 |
| qa | ~4.740 | ~342 | ~1.040 | ~6.122 |
| sm | ~3.164 | ~281 | ~1.040 | ~4.485 |
| squad-creator | ~3.474 | 0 | ~1.040 | ~4.514 |
| ux-design-expert | ~4.997 | ~268 | ~1.040 | ~6.305 |
| **TOTAL** | **~54.367** | **~3.449** | — | — |

*Rules de agent-authority.md (~1.040 tokens) sao carregadas uma vez e compartilhadas.*
*Se todos os agentes fossem carregados juntos: ~57.816 tokens apenas para agentes + memorias + rules compartilhadas.*

---

## Equivalencias com BMAD

| Agente AIOX | Equivalente BMAD | Diferenca Chave |
|---|---|---|
| aiox-master | bmad-orchestrator | AIOX tem IDS hooks, seguranca em camadas, 40+ commands |
| analyst | analyst | AIOX tem Spec Pipeline (canResearch), Memory Layer |
| architect | architect | AIOX tem CodeRabbit integrado, ADE (plan/context) |
| data-engineer | Sem equivalente direto | AIOX tem agente DB dedicado com 28 commands |
| dev | developer | AIOX tem autonomous build loop, recovery, gotchas, worktrees |
| devops | Sem equivalente direto | AIOX tem quality gates obrigatorios, MCP management |
| pm | pm | AIOX tem Bob Mode (orquestrador), wave-based execution |
| po | po | AIOX tem validacao 10-point, PM-tool agnostico |
| qa | qa | AIOX tem CodeRabbit Full Mode, 10-phase review, 6 enhanced validations |
| sm | scrum-master | AIOX tem branch management explicito, authority rules formais |
| squad-creator | Sem equivalente | Exclusivo AIOX — ecossistema de squads distribuiveis |
| ux-design-expert | designer (parcialmente) | AIOX tem 5 fases, Atomic Design, design tokens, ROI calc |

---

## Notas de Analise

1. **Padroes MEMORY compartilhados**: Os padroes mais comuns nos MEMORY.md (CommonJS, NUNCA push → @devops, Conventional Commits, kebab-case) ja foram elevados a CLAUDE.md e `.claude/rules/agent-authority.md` (registrado no dev/MEMORY.md como "Promotion Candidates").

2. **MEMORY.md ausentes**: aiox-master e squad-creator nao possuem MEMORY.md. O aiox-master e o agente mestre e presumivelmente usa o knowledge base global (*kb). O squad-creator e um agente mais novo.

3. **autoClaude v3.0**: Todos os agentes foram migrados em 2026-01-29. O bloco autoClaude define as capacidades de cada agente no ADE (Autonomous Development Engine).

4. **CodeRabbit**: Integrado em 5 dos 12 agentes (architect, data-engineer, dev, devops, qa) com niveis diferentes de self-healing. Todos executam via WSL com timeout de 15-30 minutos.

5. **Spec Pipeline**: 6 agentes participam (pm, po canGather/canWrite; analyst, ux-design-expert canResearch; architect canAssess; qa canCritique). O dev e o executor (canExecute/canVerify).

6. **Bob Mode**: Feature exclusiva do PM — quando `user_profile: bob` na config, o PM age como orquestrador que spawna outros agentes em terminais separados. Feature sofisticada sem equivalente no BMAD.

7. **Squad Distribution**: O squad-creator gerencia 3 niveis de distribuicao (local, public GitHub, marketplace Synkra API). Os comandos de publish/download ainda sao placeholders (Sprint 8).
