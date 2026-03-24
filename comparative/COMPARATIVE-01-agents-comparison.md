# COMPARATIVE-01 — Agent-by-Agent: BMAD v6.1 vs AIOX V5

> Nota: GSD2 não tem agentes especializados. Tem um único "coding agent" genérico (persona "GSD — Get Shit Done, craftsman-engineer") sem especialização de papel. Esta comparação é exclusivamente entre BMAD v6.1 e AIOX V5.
>
> Evidências: reports/bmad61/agents/ + reports/aiox5/agents/
> Data: 2026-03-13

---

## Critérios de Avaliação (1-10)

1. **Persona Effectiveness**: A persona muda o comportamento real do LLM? Instruções específicas e vividas > adjetivos genéricos
2. **Guardrails Strength**: Quantas camadas? Enforcement real > instrução no prompt > nada
3. **Command Coverage**: Quantos commands? Cobrem o domínio do agente?
4. **Execution Model**: O agente pode executar autonomamente?
5. **Token Efficiency**: Tokens por agente vs funcionalidade entregue
6. **Context Engineering**: Source of truth declarado? Loading seletivo?
7. **Recovery/Resilience**: Retry? Rollback? Stuck detection?

---

## 1. DEV (Developer)

| Dimensão | BMAD v6.1 — Amelia | AIOX V5 — Dex | Vencedor |
|----------|-------------------|---------------|---------|
| **Persona Effectiveness** | 7 — "Ultra-succinct. Speaks in file paths and AC IDs." — específico; 7 critical actions queimadas na ativação antes do greeting | 8 — "Builder/Aquarius, extremely concise, pragmatic, solution-focused" + story file permissions estritamente definidas (APENAS seções autorizadas) | AIOX (margem: 1pt) |
| **Guardrails Strength** | 8 — 7 critical actions como steps de ativação (queimadas antes do menu); "NEVER lie about tests" único guardrail anti-hallucination explícito | 7 — git restrictions definidas; story file permissions rígidas; CodeRabbit self-healing (Light Mode, CRITICAL only, max 2 iter); mas enforcement via prompt | BMAD (1pt) |
| **Command Coverage** | 4 — 6 commands: MH, CH, DS (dev-story), CR (code-review), PM (party-mode), DA | 9 — 35 commands cobrindo: development modes (interactive/yolo/preflight), autonomous build loop, worktree management, gotchas, rollback, waves | AIOX (+5pts) |
| **Execution Model** | 5 — Executa stories continuamente (sem HALT entre tasks); mas sem autonomia entre stories | 9 — `*build-autonomous`, `*build`, loop completo worktree→plan→execute→verify→merge via ADE (build-orchestrator.js) | AIOX (+4pts) |
| **Token Efficiency** | 9 — ~950 tokens na ativação (agente + config.yaml); pagamento por story file carregado (~200-5.000 tokens extra) | 4 — ~7.783 tokens (agente + MEMORY + rules); ~6.121 só do agente MD | BMAD (+5pts) |
| **Context Engineering** | 7 — Story file como source of truth; load obrigatório antes de implementar; Dev Agent Record no story file | 8 — MEMORY.md (622 tokens) + devLoadAlwaysFiles (core-config.yaml); codebase-map.json; decisões rastreadas em decision-log; carry-forward via gotchas | AIOX (1pt) |
| **Recovery/Resilience** | 3 — Sem recovery programático; "HALT and request guidance" ao encontrar problema | 9 — Recovery system completo: recovery-tracker.js + stuck-detector.js + approach-manager.js + rollback-manager.js; maxAttempts=3; decision logging | AIOX (+6pts) |
| **TOTAL** | **43/70** | **54/70** | **AIOX (+11pts)** |

**Análise**: O BMAD Dev tem o guardrail mais importante do ecossistema — "NEVER lie about tests" — que é ausente no AIOX. Mas o AIOX Dev é ordens de magnitude mais capaz em autonomia e recovery. Para desenvolvimento repetitivo e autônomo: AIOX. Para garantir disciplina máxima em story execution: BMAD.

**GSD2**: Não aplicável. O coding agent do GSD2 não tem persona Dev — o system prompt define um craftsman genérico que PODE desenvolver, mas sem os 35 commands, sem recovery programático AIOX, sem story file permissions. A vantagem do GSD2 é ortogonal: sessões frescas por task e state machine determinística.

---

## 2. QA (Quality Assurance)

| Dimensão | BMAD v6.1 — Quinn | AIOX V5 — Quinn | Vencedor |
|----------|------------------|-----------------|---------|
| **Persona Effectiveness** | 6 — "Pragmatic, Ship it and iterate mentality"; explicitamente se limita e aponta para TEA para needs avançadas — honestidade arquitetural valiosa | 8 — "Guardian/Virgo, analytical, systematic, educational"; advisory role explícito (não bloqueia arbitrariamente); 10 princípios core definidos | AIOX (2pts) |
| **Guardrails Strength** | 5 — 4 critical actions simples (não pular testes, usar APIs padrão, manter simples, cenários realistas); sem CodeRabbit | 9 — CodeRabbit Full Mode (CRITICAL+HIGH auto-fix, max 3 iterations); story file permissions APENAS QA Results; git read-only estrito; gate decisions PASS/CONCERNS/FAIL/WAIVED | AIOX (+4pts) |
| **Command Coverage** | 3 — 5 commands: MH, CH, QA (automate), PM, DA — apenas 1 comando funcional de QA | 9 — 25 commands: code-review, review, review-build (10 phases), gate, nfr-assess, risk-profile, security-check, validate-migrations, evidence-check, false-positive-check, console-check, test-design, trace, create-suite | AIOX (+6pts) |
| **Execution Model** | 4 — QA gera testes para features existentes; sem loop QA iterativo | 9 — QA Loop (max 5 iterações): @qa revisa → veredicto → @dev corrige → re-revisão; `canVerify=true`; `reviewPhases=10`; integração com Spec Pipeline (canCritique) | AIOX (+5pts) |
| **Token Efficiency** | 9 — ~1.200 tokens ativação (inclui welcome prompt rico); menor overhead do conjunto | 4 — ~6.122 tokens (agente + MEMORY + rules); welcome prompt rico + 25 commands + YAML extenso | BMAD (+5pts) |
| **Context Engineering** | 6 — Story file implícito; modulo TEA para needs avançadas (separação modular admirável) | 7 — technical-preferences.md; templates qa-gate-tmpl; MEMORY.md (342 tokens); APENAS QA Results (context discipline) | AIOX (1pt) |
| **Recovery/Resilience** | 2 — Sem recovery; testes falham → stop | 8 — Self-healing CodeRabbit; max 5 iterações QA Loop; false-positive detection task; advisor (não bloqueia) | AIOX (+6pts) |
| **TOTAL** | **39/70** | **54/70** | **AIOX (+15pts)** |

**Análise**: O BMAD QA tem uma honestidade arquitetural importante — sabe o que não faz e aponta para TEA. Mas o AIOX QA é um arquiteto de qualidade completo com 10 princípios, 10 fases de review, CodeRabbit Full Mode, e um papel advisory sofisticado (não bloqueia arbitrariamente). A diferença é entre "escreve testes rápido" vs "arquitetura de qualidade empresarial".

---

## 3. PM (Product Manager)

| Dimensão | BMAD v6.1 — John | AIOX V5 — Morgan | Vencedor |
|----------|-----------------|-----------------|---------|
| **Persona Effectiveness** | 7 — "Product Manager John" com workflows completos de criação de PRD, epics, briefs; facilitation-first | 7 — "Strategist/Capricorn"; Bob Mode (user_profile: bob = orchestrator que spawna outros agentes); Spec Pipeline (canGather + canWrite) | EMPATE |
| **Guardrails Strength** | 6 — Critical actions focadas em verificação de implementação readiness; PRD validation workflow | 7 — Autoridade exclusiva sobre `*execute-epic`, `*create-epic`, EPIC-EXECUTION.yaml; git blocked; Spec Pipeline gate formal | AIOX (1pt) |
| **Command Coverage** | 8 — 19 commands de workflow BMM: create-brief, create-prd, edit-prd, validate-prd, market-research, domain-research, create-architecture (delegado), create-epics-stories, sprint-planning, retrospective, etc. | 7 — 16 commands: execute-epic, create-epic, spec-pipeline, orchestrate, orchestrate-resume, plan-create-context, etc. — menos workflows de research | BMAD (1pt) |
| **Execution Model** | 6 — Facilitation: guia humano a criar artifacts de planejamento; workflows estruturados com steps progressivos | 8 — Bob Mode: PM como orquestrador que spawna outros agentes em terminais separados; wave-based execution; ADE integration (canCreateContext) | AIOX (2pts) |
| **Token Efficiency** | 8 — ~1.000 tokens ativação; workflow steps carregados sob demanda | 5 — ~5.519 tokens (agente + MEMORY + rules) | BMAD (+3pts) |
| **Context Engineering** | 7 — Spec pipeline explícito; project-context.md gerado; input discovery protocol (busca todos artifacts) | 8 — `active_workflow` no Synapse session; epic context accumulator; MEMORY.md (305 tokens); Spec Pipeline formal (6 agentes participam) | AIOX (1pt) |
| **Recovery/Resilience** | 3 — Stop humano ao encontrar inconsistência; sem recovery | 7 — Bob Mode detecta falhas de subtask; recovery handler no workflow executor | AIOX (+4pts) |
| **TOTAL** | **45/70** | **49/70** | **AIOX (+4pts)** |

**Análise**: O BMAD PM tem cobertura superior de workflows de pesquisa e planning (market research, domain research são 2 comandos independentes poderosos). O AIOX PM tem Bob Mode — uma capacidade única de orquestração que não existe no BMAD.

---

## 4. SM (Scrum Master)

| Dimensão | BMAD v6.1 — Bob | AIOX V5 — River | Vencedor |
|----------|----------------|----------------|---------|
| **Persona Effectiveness** | 6 — "Scrum Master Bob"; focado em criação de stories e facilitação de sprint; team dynamics | 7 — "Facilitator/Pisces, methodical, collaborative, diplomatic"; autoridade explícita sobre criação de stories (authority rules) | AIOX (1pt) |
| **Guardrails Strength** | 5 — Sem critical actions específicas; validação de stories via checklist | 8 — Autoridade exclusiva: APENAS `@sm` pode criar stories (`*draft`, `*create-story`); branch management explícito; story template selection | AIOX (+3pts) |
| **Command Coverage** | 7 — create-story, sprint-planning, sprint-status, retrospective, check-implementation-readiness, create-epics-stories, correct-course | 5 — 7 commands, mas focados: create-story, sync-story, validate-next-story; menor cobertura que BMAD SM | BMAD (2pts) |
| **Execution Model** | 6 — SM facilita criação de stories e sprint; sem autonomia real | 6 — SM cria stories usando story template; integra com PO para backlog; sem autonomia | EMPATE |
| **Token Efficiency** | 8 — ~950 tokens ativação | 5 — ~4.485 tokens (agente + MEMORY + rules) | BMAD (+3pts) |
| **Context Engineering** | 6 — sprint-status.yaml como estado de sprint; agent-manifest.csv para list de agentes | 7 — MEMORY.md (281 tokens); autoridade documentada em agent-authority.md; integração com Synapse L2 | AIOX (1pt) |
| **Recovery/Resilience** | 3 — Sem recovery | 4 — Sem recovery específico do SM; depende de framework | AIOX (1pt) |
| **TOTAL** | **41/70** | **42/70** | **AIOX (+1pt, virtual empate)** |

---

## 5. ARCHITECT

| Dimensão | BMAD v6.1 — Winston | AIOX V5 — Aria | Vencedor |
|----------|-------------------|---------------|---------|
| **Persona Effectiveness** | 7 — "Winston, Architect"; focado em create-architecture e check-implementation-readiness | 8 — "Visionary/Sagittarius"; ADE: canCreatePlan + canCreateContext; CodeRabbit pre-review; architecture decisions authority | AIOX (1pt) |
| **Guardrails Strength** | 6 — Verificação de implementation readiness como workflow formal; sem critical actions | 8 — CodeRabbit integrado (pre-review mode); git read-only estrito; APENAS @architect toma architecture decisions; Spec Pipeline (canAssess) | AIOX (2pts) |
| **Command Coverage** | 5 — 2 commands principais: create-architecture (8 steps), check-implementation-readiness | 7 — 21 commands: create-architecture, analyze-impact, spec-assess-complexity, spec-research-dependencies, plan-create-context, analyze-brownfield, analyze-performance, analyze-framework, analyze-cross-artifact | AIOX (2pts) |
| **Execution Model** | 6 — Facilitation com steps progressivos; 8 steps de create-architecture com progressive disclosure | 8 — ADE: canCreatePlan + canCreateContext (dois tipos de plans diferentes); Spec Pipeline integration | AIOX (2pts) |
| **Token Efficiency** | 9 — ~750 tokens ativação (menor do conjunto) | 4 — ~6.527 tokens (agente + MEMORY + rules) | BMAD (+5pts) |
| **Context Engineering** | 7 — Architecture steps carregam project-context.md; domain/project-types CSVs | 8 — MEMORY.md (346 tokens); Spec Pipeline formal com phase assessment; codebase-map.json | AIOX (1pt) |
| **Recovery/Resilience** | 2 — Sem recovery | 5 — CodeRabbit pre-review evita problemas; sem recovery específico | AIOX (+3pts) |
| **TOTAL** | **42/70** | **50/70** | **AIOX (+8pts)** |

---

## 6. ANALYST

| Dimensão | BMAD v6.1 — Mary | AIOX V5 — Atlas | Vencedor |
|----------|-----------------|----------------|---------|
| **Persona Effectiveness** | 7 — "Mary, Business Analyst"; forte em research com 4 tipos de pesquisa (domain, market, technical, general) | 7 — "Decoder/Scorpio"; Spec Pipeline (canResearch); Memory Layer (canExtractPatterns) | EMPATE |
| **Guardrails Strength** | 5 — Sem critical actions; validação via research workflow | 6 — git blocked; research apenas read; Memory extraction | AIOX (1pt) |
| **Command Coverage** | 9 — 7 research commands: domain-research (6 steps), market-research, technical-research, brainstorming, create-product-brief, document-project; riquíssima cobertura de pesquisa | 6 — 14 commands mas mais genéricos: research-domain, research-market, analyze-data, spec-gather-requirements, facilitate-brainstorming, create-deep-research-prompt | BMAD (+3pts) |
| **Execution Model** | 5 — Facilitation de pesquisa com steps progressivos | 7 — canResearch (Spec Pipeline); canExtractPatterns (Memory); pode gerar relatórios de pesquisa autônomos | AIOX (2pts) |
| **Token Efficiency** | 8 — ~1.000 tokens ativação | 5 — ~4.294 tokens (agente + MEMORY + rules) | BMAD (+3pts) |
| **Context Engineering** | 8 — Brainstorm template (data type); research steps com synthesis ao final; output CSV index para TEA | 7 — MEMORY.md (314 tokens); research deliverables definidos; Spec Pipeline phase-aware | BMAD (1pt) |
| **Recovery/Resilience** | 2 — Sem recovery | 5 — Memory extraction como "recovery" de conhecimento | AIOX (+3pts) |
| **TOTAL** | **44/70** | **43/70** | **BMAD (+1pt, virtual empate)** |

**Análise**: BMAD Analyst vence por coverage de research — 4 tipos distintos de pesquisa com workflows progressivos, algo que o AIOX Analyst não tem equivalente. Para projetos que dependem de pesquisa estruturada: BMAD.

---

## 7. UX DESIGNER

| Dimensão | BMAD v6.1 — Sally | AIOX V5 — Uma | Vencedor |
|----------|------------------|--------------|---------|
| **Persona Effectiveness** | 6 — "Sally, UX Designer"; focada em create-ux-design (14 steps) | 8 — "Empathizer/Cancer"; 5 fases estruturadas: Research → Define → Ideate → Design → Validate; Atomic Design explícito; design tokens; ROI calc | AIOX (2pts) |
| **Guardrails Strength** | 5 — Sem critical actions; UX como facilitação | 7 — git blocked; Spec Pipeline (canResearch + canCreateContext); design system validation | AIOX (2pts) |
| **Command Coverage** | 3 — 1 comando funcional: create-ux-design (14 steps, extenso) | 9 — 27 commands: ux-create-wireframe, ux-user-research, ux-ds-scan-artifact, design-tokens, export-design-tokens-dtcg, atomic-design, roi-calculate, setup-design-system | AIOX (+6pts) |
| **Execution Model** | 6 — 14 steps progressivos de UX com elicitation e party-mode hooks | 8 — canResearch + canCreateContext; design system pipeline; Atomic Design automation | AIOX (2pts) |
| **Token Efficiency** | 9 — ~750 tokens ativação (menor do conjunto com Architect) | 4 — ~6.305 tokens (agente + MEMORY + rules) | BMAD (+5pts) |
| **Context Engineering** | 7 — UX workflow usa advanced-elicitation; input discovery de research e briefs | 8 — MEMORY.md (268 tokens); design tokens; Atomic Design como framework estrutural | AIOX (1pt) |
| **Recovery/Resilience** | 2 — Sem recovery | 4 — Sem recovery específico | AIOX (2pts) |
| **TOTAL** | **38/70** | **48/70** | **AIOX (+10pts)** |

---

## 8. Agentes EXCLUSIVOS — BMAD vs AIOX

### 8.1 Agentes BMAD sem equivalente no AIOX

**Tech-Writer (Paige)**
- Sidecar único: `documentation-standards.md` carregado sempre — customizável pelo usuário
- 6 commands: WD (write document), US (update standards), MG (mermaid generate), VD (validate doc), EC (explain concept), DP (document project)
- Único agente com `hasSidecar: true` no BMM core
- **Contribuição única**: documentação técnica como disciplina de primeiro nível com standards persistentes entre sessões

**Quick-Flow Solo Dev (Barry)**
- Para projetos pequenos sem overhead de PM/Architect/SM
- QS (quick-spec, 4 steps) + QD (quick-dev, 6 steps) + QQ (quick-dev-new, 5 steps experimental)
- CR (code-review)
- **Contribuição única**: path acelerado para solo developers — cria spec + implementa sem orquestração

**TEA (Murat) — módulo externo**
- 9 sub-workflows de test architecture: ATDD, automate, CI, framework, NFR, test-design, review, trace, teach-me-testing
- Knowledge base curada de ~151K tokens; loading seletivo via CSV index econimiza 63-90% tokens
- **Contribuição única**: arquitetura de testes enterprise como módulo dedicado separado do QA genérico

**CIS (Carson, Quinn, Maya, Victor, Caravaggio, Sophia) — módulo externo**
- 6 agentes: brainstorming-coach, creative-problem-solver, design-thinking-coach, innovation-strategist, presentation-master, storyteller
- Domínio completamente diferente: criatividade, inovação estratégica, storytelling
- **Contribuição única**: extensão do framework para domínios não-técnicos; único framework com agentes de criatividade como cidadãos de primeira classe

**BMad-Master**
- Agente de orientação e facilitação geral
- **Contribuição única**: ponto de entrada para novos usuários sem overhead de agente especializado

### 8.2 Agentes AIOX sem equivalente no BMAD

**DevOps (Gage)**
- Autoridade **exclusiva** sobre git push, gh pr create/merge, CI/CD, releases
- Pre-PR quality gate (CodeRabbit pre-review)
- PR automation, version management, repository cleanup
- **Contribuição única**: separação formal de responsabilidade git — push é uma operação exclusiva de @devops, nunca de @dev ou outros

**Data-Engineer (Dara)**
- 28 commands especializados em banco de dados: bootstrap, migrations, RLS audit, schema audit, dry-run, impersonate, load-csv, policy-apply, db-explain, seed
- Foco específico em Supabase + PostgreSQL
- **Contribuição única**: agente dedicado de banco de dados com conhecimento de RLS, políticas, e migrations

**PO (Pax, Product Owner)**
- Distinto do PM — gerencia backlog, valida story drafts (autoridade exclusiva), sincroniza com ferramentas PM (ClickUp, Jira, GitHub)
- 18 commands: po-pull-story, po-sync-story, po-close-story, po-manage-backlog
- **Contribuição única**: separação PM vs PO como papéis distintos com autoridades distintas

**Squad-Creator (Craft)**
- Criação, publicação e distribuição de squads como unidades modulares
- Marketplace Synkra API; public GitHub; local
- **Contribuição única**: framework de extensibilidade distribuível — não apenas um agente criando agentes internamente, mas um ecossistema de publicação

---

## 9. Tabela Resumo Final

| Agente | BMAD Total (/70) | AIOX Total (/70) | Vencedor | Margem |
|--------|-----------------|-----------------|---------|--------|
| Dev | 43 | 54 | **AIOX** | +11 |
| QA | 39 | 54 | **AIOX** | +15 |
| PM | 45 | 49 | **AIOX** | +4 |
| SM | 41 | 42 | **AIOX** | +1 (empate técnico) |
| Architect | 42 | 50 | **AIOX** | +8 |
| Analyst | 44 | 43 | **BMAD** | +1 (empate técnico) |
| UX | 38 | 48 | **AIOX** | +10 |
| **MÉDIA** | **41.7** | **48.6** | **AIOX** | **+6.9** |

**GSD2**: Um único agente genérico de coding. Não ranqueado nesta tabela por proposição diferente.

---

## 10. Síntese

**AIOX V5 vence em 6 de 7 comparações diretas** (empate técnico no SM e Analyst).

**Razões do gap:**
1. **Recovery/Resilience**: AIOX tem sistemas programáticos de recovery que BMAD não tem (score médio 6.3 vs 2.4)
2. **Command Coverage**: AIOX tem 3-6x mais commands por agente (score médio 7.4 vs 5.6)
3. **Execution Model**: ADE + autonomous build loop elevam todos os agentes AIOX (score médio 7.7 vs 5.4)

**Vantagem competitiva do BMAD:**
1. **Token Efficiency**: 5-9x mais eficiente em tokens de ativação (score médio 8.7 vs 4.4)
2. **Coverage de Research**: 4 tipos de pesquisa estruturada vs AIOX genérico
3. **Módulos externos únicos**: TEA (test architecture enterprise) e CIS (criatividade) não têm equivalente

**Nota metodológica**: Os scores acima medem features e profundidade. Não medem "qualidade dos outputs" do LLM, que depende do modelo base, não do framework. Um BMAD em Claude Opus-4 pode superar AIOX em Claude Haiku-4 em qualidade de resultado.
