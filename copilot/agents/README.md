# Agent recipes

Ready-made skill line-ups for common consulting roles. Each recipe has **8 skills or fewer**, because Agent Builder allows at most 8 skills per agent. Copilot Studio agents allow many more (100), so there you can combine recipes.

| Recipe | For | Skills |
|---|---|---|
| [Agile transformation consultant](agile-transformation-consultant.md) | Diagnostics, operating models and transformation leadership | 8 |
| [Agile coach](agile-coach.md) | Team and team-of-teams coaching | 8 |
| [Strategy consultant](strategy-consultant.md) | Problem solving, analysis and strategy | 8 |
| [Deals and transformation](deals-and-transformation.md) | Due diligence, integration, cost and delivery | 8 |
| [Case interview coach](case-interview-coach.md) | Consulting recruitment prep | 5 |
| [Engagement manager](engagement-manager.md) | Orchestrates the specialist agents above on multi-specialism engagements | 8 |
| [Client SME](client-sme.md) | The client's expert on the team: grounded in one client's engagement SharePoint site; makes every deliverable client-specific | 8 |

The engagement manager is different from the others: it frames the engagement, briefs connected specialist agents built from the other recipes, and combines their answers. Its instructions have a block per specialist that you uncomment for the ones in play.

The Client SME is different again: build **one per client engagement**, with that client's SharePoint site as its only knowledge. The whole team works with it as they produce their results (contract and working rhythm: [`docs/client-sme-handoff.md`](../../docs/client-sme-handoff.md)):

- **Consultants** use it directly: a brief before drafting, then contextualise and review before sharing.
- **Specialist agents connected to an engagement manager** get client context through the EM, because connected agents can't be chained. Their briefs carry a CLIENT CONTEXT section, and their returns list CLIENT FACTS USED and CLIENT CHECKS. The specialist return contract in `copilot/instructions-template.md` includes both.
- **Specialist agents used on their own** can add the Client SME as a connected agent, but only if they aren't also connected to an EM.

**Add a reviewer.** For work that leaves the team, build a small separate *reviewer* agent with `quality-review` (and `knowledge-base-first`). A reviewer that didn't write the draft, and gets only the draft, the brief and the sources, catches more than the author re-reading their own work. Connect it to the engagement manager, or open it in its own conversation. In Copilot Studio, where the 8-skill limit doesn't apply, you can also add `quality-review` to any recipe.

Every recipe includes **knowledge-base-first**, so the agent looks in your firm's own material before using the generic content.

## Setting up an agent from a recipe

1. Create the agent and paste `copilot/instructions-template.md` into **Instructions**, with the brackets filled in.
2. Add your knowledge base under **Knowledge** (for example a SharePoint library of methods, templates and case studies).
3. Zip each skill in the recipe the Microsoft way (see [docs/install.md](../../docs/install.md)) and upload it under **Skills**.
4. Paste the recipe's **guardrails** block at the end of the instructions (specialist recipes) and run its failure-mode tests.
5. Try the recipe's test prompts. In the activity or reasoning view, check that the expected skill was used.
