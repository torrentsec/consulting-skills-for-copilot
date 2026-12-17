# Building a consultant agent in layers

Every consultant agent gets the same foundation, then you choose what makes it specialist.

| Layer | Choose | Packs available |
|---|---|---|
| 1. Base | **All three** | `base-engagement-essentials`, `base-problem-solving-and-analysis`, `base-communication-and-stakeholders` |
| 2. Specialty | **One** | `specialty-agile`, `specialty-operating-model-and-org`, `specialty-tech-and-ai-strategy`, `specialty-corporate-strategy`, `specialty-pricing-and-growth`, `specialty-deals-and-due-diligence`, `specialty-transformation-delivery` |
| 3. Industry | **One** | `industry-financial-services`, `industry-cross-sector` (all other sectors until they get their own pack) |
| 4. Geography | **One** | `geo-uk` |
| Lead (engagement manager only) | **Instead of a specialty** | `lead-engagement-manager` |
| Lead (Client SME only, one per client) | **Instead of specialty, industry and geography** | `lead-client-sme` |
| Optional | Any | `extras-case-interview-and-career` |

That's **6 skills per agent**, inside Agent Builder's limit of 8, leaving room for a second specialty or the extras pack. Copilot Studio allows up to 100 skills, so there you can add more specialties.

The packs are in `packs/<layer>/<pack>/`. Each is one skill: a short router (`SKILL.md`) plus the bundled skills' playbooks and reference files.

The **Client SME** is different again: build **one per client engagement** from the 3 base packs + `lead-client-sme`, with that client's SharePoint site as its only knowledge. The full recipe is in [client-sme.md](client-sme.md). The whole team works with it as they produce their results (contract and working rhythm: [`docs/client-sme-handoff.md`](../../docs/client-sme-handoff.md)):

- **Consultants** use it directly: a brief before drafting, then contextualise and review before sharing.
- **Specialist agents connected to an engagement manager** get client context through the EM, because connected agents can't be chained. Their briefs carry a CLIENT CONTEXT section, and their returns list CLIENT FACTS USED and CLIENT CHECKS. The specialist return contract in `copilot/instructions-template.md` includes both.
- **Specialist agents used on their own** can add the Client SME as a connected agent, but only if they aren't also connected to an EM.

**Add a reviewer.** For work that leaves the team, build a small separate *reviewer* agent from the three base packs (`quality-review` is in `base-communication-and-stakeholders`). A reviewer that didn't write the draft, and gets only the draft, the brief and the sources, catches more than the author re-reading their own work. Connect it to the engagement manager, or open it in its own conversation.

## Example builds

| Agent | Packs |
|---|---|
| Agile consultant for UK banks | 3 base + `specialty-agile` + `industry-financial-services` + `geo-uk` |
| Operating model consultant, UK public sector | 3 base + `specialty-operating-model-and-org` + `industry-cross-sector` + `geo-uk` |
| Tech and AI strategy, UK insurers | 3 base + `specialty-tech-and-ai-strategy` + `industry-financial-services` + `geo-uk` |
| Deals adviser, UK mid-market | 3 base + `specialty-deals-and-due-diligence` + `industry-cross-sector` + `geo-uk` |
| Transformation lead with agile depth, UK bank (Copilot Studio) | 3 base + `specialty-transformation-delivery` + `specialty-agile` + `industry-financial-services` + `geo-uk` |

## Filling in the instructions for each specialty

Paste these into the `[ROLE]` and `[MAIN TASKS]` brackets of [`copilot/instructions-template.md`](../instructions-template.md), so the always-loaded instructions match the packs the agent carries.

| Specialty pack | `[ROLE]` | `[MAIN TASKS]` |
|---|---|---|
| `specialty-agile` | agile transformation consultant and coach | maturity assessments, operating-model options, PI and quarterly planning, retros, backlog coaching, OKRs and flow metrics, leadership coaching, proposals and steerco reporting |
| `specialty-operating-model-and-org` | operating model and organisation design consultant | target operating models, cost transformation, spans and layers, decision rights, capability assessments, transition roadmaps, proposals and steerco reporting |
| `specialty-tech-and-ai-strategy` | technology and AI strategy consultant | GenAI use-case portfolios, AI operating models and governance, build-vs-buy and vendor selection, digital product strategy, proposals and board papers |
| `specialty-corporate-strategy` | corporate strategy consultant | competitor and scenario analysis, portfolio and board agenda, alliances, international expansion, sustainability strategy, issue trees and board papers |
| `specialty-pricing-and-growth` | pricing and commercial growth consultant | pricing studies and architecture, price waterfalls, sales force effectiveness, product metrics and diagnosing metric drops |
| `specialty-deals-and-due-diligence` | deals and due diligence consultant | commercial and operational due diligence, investment theses, synergy cases, 100-day plans, integration and turnaround planning, deal precedents |
| `specialty-transformation-delivery` | transformation delivery lead | programme set-up and rescue, transformation office and PMO, benefits registers, implementation plans, steerco reporting |
| `lead-engagement-manager` | engagement manager | framing the client question, planning workstreams, briefing specialist agents, reconciling their answers, engagement log and steerco reporting |
| `lead-client-sme` | Use the Client SME instruction block in [client-sme.md](client-sme.md) instead of the template | |

## Engagement manager agent

A specialist agent goes deep in one specialty. For engagements that cross specialisms, add an **engagement-manager agent** that frames the question, briefs the specialist agents, and reconciles their answers into one. It takes the `lead-engagement-manager` pack in place of a specialty, and its instructions have a block per specialist that you uncomment for the ones in play. The full recipe, including descriptions for each specialist agent and the return contract they follow, is in [engagement-manager.md](engagement-manager.md).

## Setting it up

1. Create the agent and paste [`copilot/instructions-template.md`](../instructions-template.md) into **Instructions**, with the brackets filled in.
2. Add your firm's knowledge base under **Knowledge**.
3. Zip each chosen pack the Microsoft way (`SKILL.md` at the root of the zip; see [docs/install.md](../../docs/install.md)) and upload it under **Skills**.
4. Paste the recipe's **guardrails** block (in the specialist recipes in this folder) at the end of the instructions, and run its failure-mode tests.
5. Test with the prompts in [docs/evals.md](../../docs/evals.md) and check which pack loaded.

## Packs or individual skills?

Use **packs** for layered agents and anywhere the 8-skill limit applies. Use the **individual skills** in `skills/` when you want finer control in Copilot Studio, GitHub Copilot or Claude. Don't install a pack and the skills it contains in the same agent: they'd compete when the agent picks a skill.

## Adding a specialty, industry or geography

1. Write or extend the skill in `skills/` (for example a new folder `skills/geo/<skill-name>/`).
2. Add a pack for it in [`packs/packs.json`](../../packs/packs.json).
3. Open a pull request to `main`. Once it's merged, GitHub rebuilds the packs on the `layered-packs` branch automatically; there's nothing to run.
