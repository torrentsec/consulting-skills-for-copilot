# Skill map: layers, stages and handoffs

How the suite applies **separation of concerns**: each kind of content lives in one place, each skill does one job, skills hand work to each other at fixed points, and the author and the reviewer are different roles. Use this page to decide where a change belongs and which skill picks up next.

## 1. Four layers: where each kind of content lives

| Layer | Holds | Changes when | Lives in | Loaded |
|---|---|---|---|---|
| Shared rules | Rules for every task: labels (`[ILLUSTRATIVE]`, `[TO VERIFY]`), naming sources, checking arithmetic, answer first, confidentiality, tone | The firm's quality bar changes | `AGENTS.md` and `copilot/instructions-template.md` (the agent instructions) | Every turn |
| Procedure | One task's steps, its own rules and its output shape | The method changes | `skills/<collection>/<skill>/SKILL.md` | When the skill is selected |
| Knowledge | Frameworks, benchmarks, primers, templates, worked examples | The world changes (dated, with `> Last reviewed:`) | The skill's `references/` | When a step needs it |
| Firm context | The firm's terms, house style, where material lives, confidentiality rules | The firm changes | `skills/core/knowledge-base-first/references/firm-profile.md` and the connected knowledge base | When searching firm material |

Rules of thumb:
- A rule that would be true in every skill goes in the shared rules, not in a skill. `scripts/validate_skills.py` warns when a `SKILL.md` restates one.
- A fact with a date goes in a reference file, not in `SKILL.md`, so its review date travels with it.
- Anything specific to one firm goes in the firm profile or the knowledge base, never in a skill.
- The one deliberate repeat is the short **Firm material first** line at the top of most skills. Copilot can't be made to load another skill, so each skill says inline to search firm material first and names **knowledge-base-first** as the full method.

## 2. Stages: who does what, in what order

| Stage | Question it answers | Skills |
|---|---|---|
| 1. Gather | What do we, and the world, already know? | knowledge-base-first, industry-intelligence, corporate-case-library |
| 2. Frame | What is the real question, and how do we split it? | problem-solving-and-structuring; engagement-manager when it spans specialisms; client-and-stakeholder-management for who matters |
| 3. Analyse and design | What's the answer in this domain? | quantitative-analysis, strategy-and-corporate-agenda, pricing-growth-and-product, ai-and-digital-strategy, cost-operations-and-org-design, deals-and-due-diligence, operating-model-designer, agile-maturity-assessment, agile-metrics-okrs |
| 3b. Check against constraints | Does the design survive regulation and sector norms? | regulated-industry-lens, industry-intelligence (as a lens on another skill's output) |
| 4. Produce | How do we say it to this audience? | executive-communication, steering-report-writer, proposals-and-commercials, workshop-designer |
| 5. Review | Is it safe to send? | quality-review (a different agent or conversation from the author) |

Running across every stage, when a Client SME agent is in play: client-context-brief, client-contextualiser, client-stakeholder-review and client-gap-check. They supply and check client facts for whoever is producing the work (see `docs/client-sme-handoff.md`).

Running alongside the engagement, not in the pipeline: transformation-delivery, quarterly-planning-facilitator, retrospective-facilitator, backlog-coach, leadership-coaching. Outside client work: case-interview-prep, consulting-career-and-craft.

## 3. Handoffs: what passes between skills

A handoff passes an **output**, not the conversation. The receiving skill shouldn't redo the earlier stage.

| From | To | What is handed over |
|---|---|---|
| knowledge-base-first | any skill | Ranked list of firm assets (file, date, fit) and the gaps found |
| problem-solving-and-structuring | quantitative-analysis | The issue-tree branch to quantify and the hypothesis it tests |
| problem-solving-and-structuring | engagement-manager | The issue tree, when its branches need different specialists |
| engagement-manager | a specialist | A handoff brief: one question, context, assumptions to use, format to return |
| a specialist | engagement-manager | A return in the specialist return contract (answer, findings, assumptions, confidence, sources, flags) |
| operating-model-designer | regulated-industry-lens | The draft design, for a control and accountability check |
| any analysis skill | executive-communication | The answer, its 2–4 supporting reasons and their evidence |
| transformation-delivery | steering-report-writer | Programme status, benefits register and RAID for the period |
| any produce skill | quality-review | Only the draft, the brief (audience, decision, release level) and the sources |
| quality-review | the author | Severity-rated findings and a release verdict; the author fixes, the reviewer doesn't rewrite |
| engagement-manager | Client SME (client-context-brief, client-contextualiser, client-stakeholder-review, client-gap-check) | An SME REQUEST: mode, artefact, audience, stakeholder, objective (`docs/client-sme-handoff.md`) |
| Client SME | engagement-manager, or a consultant or standalone specialist agent | An SME RESPONSE: output, client-specificity score, sources, assumptions, open questions for the client, risks |
| engagement-manager | a specialist | A CLIENT CONTEXT section in the handoff brief, taken from the Client SME's response |
| a specialist | engagement-manager → Client SME | CLIENT FACTS USED and CLIENT CHECKS in the return; the EM has the SME confirm or correct them |
| client-gap-check | client-context-brief | Answered questions, for the team to add to the client dossier |
| client-stakeholder-review | client-and-stakeholder-management | Evidence-based stakeholder reactions, when the team needs a full stakeholder map or comms plan |

## 4. Roles: author and reviewer

The skill that writes a deliverable doesn't approve it. **quality-review** works best in a separate reviewer agent (see `copilot/agents/README.md`) or a new conversation, because a reviewer that watched the draft being written misses what the author missed. Only a person marks work client-ready.
