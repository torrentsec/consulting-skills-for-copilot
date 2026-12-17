# Client SME: research notes

Research behind the Client SME recipe and skills (December 2026): the repository's own conventions, public GitHub examples of Copilot agent prompts and multi-agent patterns, and the current Microsoft platform limits. No text was copied from any source; patterns were adapted in this repository's own words. Sources without a clear permissive licence were read for ideas only, and no text was taken from them.

## 1. Repository conventions followed

| Convention | Where it's defined | How the Client SME follows it |
|---|---|---|
| Skills live in `skills/<collection>/<skill>/SKILL.md`, frontmatter with exactly `name` and `description`; body under 20,000 characters and 500 lines | `CONTRIBUTING.md`, `scripts/validate_skills.py` | Four skills in `skills/core/`; bodies 4,500–6,500 characters |
| Description says when to use, in users' words, and ends "Not for … (use X)"; aim under 500 characters | `CONTRIBUTING.md` | Each description names its modes (`MODE: BRIEF` etc.) and a neighbour to use instead; all under 500 |
| One job per skill; recipes (agents) combine up to 8 skills | `CONTRIBUTING.md`, `copilot/agents/README.md` | Six modes split into four skills by job; the agent is a recipe of 8 skills |
| Shared rules live once in agent instructions and `AGENTS.md`, not in skills | `CONTRIBUTING.md` "Separation of concerns" | Grounding, labels and the score scale sit in the recipe's instructions block; skills hold only task rules |
| References one level deep, each with `> Last reviewed:` and mentioned at the step that needs it | `CONTRIBUTING.md` | Every reference file has the line and is named in a workflow step and the reference table |
| Each skill has `references/example-<skill-name>.md` with `[ILLUSTRATIVE]` figures | `CONTRIBUTING.md` | Four worked examples on one fictional client |
| Cross-skill pointers name the skill, not a path | `CONTRIBUTING.md` | Skills point to each other by name |
| Handoffs pass outputs, not conversations | `docs/skill-map.md` | SME REQUEST / SME RESPONSE contract in `docs/client-sme-handoff.md` |
| Every new skill gets a routing prompt (table A) and near-miss prompts (table A2) | `docs/evals.md`, `scripts/eval_routing.py --coverage` | 4 rows in A, 10 near misses in A2, behaviour checks C7–C9 |
| New skills join a pack on `layered-packs` | `CONTRIBUTING.md` | Proposed in `research/client-sme-pack-placement.md`; that branch is untouched |

**Engagement manager interface.** An engagement-manager skill and recipe already exist, with a BRIEF / RETURN contract (`skills/core/engagement-manager/references/handoff-brief.md`). The Client SME contract extends it with a MODE field and a client-specificity score, and maps its response headings onto the EM's return contract. The EM recipe gains a commented-out CLIENT SME block, and the specialist roster gains one row. Because the whole team should work with the Client SME, not only the EM, the EM skill also gains brokering steps and a `client-sme-requests.md` reference. The handoff brief gains a CLIENT CONTEXT section, the specialist return contract gains CLIENT FACTS USED and CLIENT CHECKS, and a client-facts rule joins the shared rules in `AGENTS.md` and `copilot/instructions-template.md`. All are additions.

## 2. Sources

Licences were read from each repository's `LICENSE` file in a shallow clone, December 2026.

| Source | Licence | Pattern it shows | How it's applied here |
|---|---|---|---|
| [github/awesome-copilot](https://github.com/github/awesome-copilot): `agents/gem-orchestrator.agent.md` | MIT | The orchestrator classifies each request into one typed intent with named fields, asks only when a blocker can't be resolved, and otherwise records an assumption and routes | The SME REQUEST has one MODE and named fields; the SME states assumptions instead of asking mid-request |
| awesome-copilot: `agents/gem-researcher.agent.md` | MIT | A structured status return, and negative evidence recorded explicitly ("searched, no matches") rather than left out | GAP-CHECK statuses (Known / Stale / Conflicting / Dossier only / Unknown / Assumed); "Not in the client files I can access" |
| awesome-copilot: `agents/rug-orchestrator.agent.md` | MIT | Work and validation are separate; failed work goes back with the specific failure | Already in the EM ("send it back once"); the SME score and "claims to correct" give the EM something specific to send back |
| awesome-copilot: `agents/devils-advocate.agent.md`, `critical-thinking.agent.md` | MIT | A challenger persona with explicit "won't do" limits, raising the strongest objection first | CLIENT-REVIEW leads with the stakeholder's strongest objection; the SME challenges generic content but doesn't rewrite the recommendation silently |
| awesome-copilot: `instructions/declarative-agents-microsoft365.instructions.md` | MIT | Community guidance for declarative agents | **Cautionary:** it states schema v1.5 limits (e.g. at most 4 conversation starters) that differ from Microsoft's current manifest v1.9 (up to 12). Limits here come from Microsoft's documentation source instead |
| [pnp/copilot-pro-dev-samples](https://github.com/pnp/copilot-pro-dev-samples): `samples/da-smart-router-multiagent` | MIT | Manager/worker pattern built only from declarative agents: an orchestrator with routing rules per worker ("route here when…"), exactly one worker per request, and it tells the user which worker it used | The EM roster row says when to route to the Client SME; the SME says which mode it used when none was named |
| pnp sample: `da-smart-router-multiagent/workers/client-meeting-preparer` | MIT | A persona worker grounded in records: say which meeting or document each fact came from; write "TBD" instead of assuming | Every client fact is cited to a client file; gaps become open questions, never guesses |
| pnp sample: `da-PMSpecReviewer` | MIT | A rubric-driven reviewer that quotes a specific example from the document, says why it needs work, and doesn't write the document for the user | The specificity rubric; CLIENT-REVIEW ties each objection to a place in the draft and a fix |
| pnp sample: `da-executive-helper` | MIT | A `{{VERIFY: …}}` marker for uncertain facts; never guess or fabricate details about a person | `[TO VERIFY]`, `[ASSUMPTION]`, `[STATED]` / `[INFERRED from: file]` labels in stakeholder work |
| pnp sample: `da-sp-agents-finder` | MIT | A SharePoint-grounded agent that tells users when results are hidden by their permissions | "Nothing found may mean no access" rule |
| [microsoft/copilot-camp](https://github.com/microsoft/copilot-camp): lab 09 (connected agents), lab 12 (skills in Agent Builder, last edited 2026-10-28) | MIT | Connected declarative agents via `worker_agents` (preview); Agent Builder skill package limits; zip with `SKILL.md` at the root; a tip that complex role-play in instructions can trip Responsible AI checks | Skill limits in the set-up guide; worker agents named as an admin-only option; the instructions describe a client *expert* role and label stakeholder simulations rather than impersonating people |
| [MicrosoftDocs/m365copilot-docs](https://github.com/MicrosoftDocs/m365copilot-docs): `docs/declarative-agent-manifest-1.9.md` (ms.date 2026-11-16) | CC BY 4.0 (docs), MIT (code) | Current limits: instructions ≤ 8,000 characters; description ≤ 1,000; name ≤ 100; conversation starters ≤ 12; `agent_skills` ≤ 8; `OneDriveAndSharePoint` scoped by URL (omitted = all org content); `discourage_model_knowledge`; `worker_agents` (preview) | The instruction block is sized to the limit (5,077 characters); 6 starters; 8 skills; the set-up guide scopes knowledge to the client site and turns off web and model knowledge |
| [microsoft/CopilotStudioSamples](https://github.com/microsoft/CopilotStudioSamples) | MIT | Multi-agent samples built with the Agents SDK (code) | Surveyed; not used, because users can't run code here. The connected-agent set-up uses the Copilot Studio interface instead |
| [openai/openai-agents-python](https://github.com/openai/openai-agents-python): `docs/handoffs.md` | MIT | Handoffs carry a short description used for routing and a typed input schema for the handoff | The SME REQUEST is a typed input in plain text; the agent description is written for the orchestrator to route on |
| [anthropics/skills](https://github.com/anthropics/skills) | No top-level licence file found | Example skills in the Agent Skills format | Not used for text; this repository already follows the Agent Skills standard |
| Microsoft Learn: Copilot Studio troubleshooting error codes (`ConnectedAgentChainingNotSupported`) and multi-agent guidance ("an agent that doesn't have connected agents" can be connected to several main agents) | Microsoft Learn terms | Connected agents can't be chained | Specialists connected to the EM can't call the Client SME, so the EM brokers client context, and the Client SME stays a leaf agent. From search summaries; `[TO VERIFY]` |
| Microsoft Learn pages on Agent Builder knowledge, Copilot Studio quotas, connected agents and multi-agent patterns | Microsoft Learn terms | Knowledge-source limits, connected-agent set-up, conversation history passed between agents | learn.microsoft.com couldn't be reached from the research environment; values come from search summaries and are marked `[TO VERIFY]` in `docs/client-sme-setup.md` |

## 3. Platform limits checked

| Limit | Value | Status |
|---|---|---|
| Instructions | 8,000 characters | Confirmed (manifest v1.9) |
| Description | 1,000 characters | Confirmed (manifest v1.9) |
| Conversation starters | Up to 12 | Confirmed (manifest v1.9) |
| Skills per Agent Builder / declarative agent | 8 | Confirmed (manifest v1.9; Copilot Camp lab 12) |
| Skill package | 50 MB zip, 25 MB per file, 350 files, depth 3, `SKILL.md` < 20,000 characters | Confirmed (Copilot Camp lab 12) |
| Ground only in configured knowledge | Supported (`discourage_model_knowledge`) | Confirmed (manifest v1.9); interface setting name `[TO VERIFY]` |
| Agent Builder SharePoint and file knowledge limits | 20 uploaded files; up to 100 SharePoint items | `[TO VERIFY]` |
| Copilot Studio instructions and file limits | 8,000 characters; 512 MB / 500 files | `[TO VERIFY]` |

## 4. Design decisions that came from the research

1. **A recipe, not one skill.** The manager/worker samples build each worker as its own agent with its own knowledge. A Client SME needs its own knowledge (one client's site), so it's an agent (a recipe), with skills for the jobs it does.
2. **One agent per client.** Leaving the SharePoint scope empty in a declarative agent gives it all organisational content. Scoping each agent to one client's site is the simplest guard against mixing clients.
3. **Mode as a typed field.** Typed intents (gem-orchestrator) and typed handoff inputs (Agents SDK) make routing reliable; the six modes are an enum the EM fills in.
4. **Evidence labels for people.** Persona samples that handle real people (executive-helper) insist on verification markers. Stakeholder reactions are labelled `[STATED]` or `[INFERRED from: file]`, and positions come from records, not job titles.
5. **A shared service, brokered where the platform requires it.** Everyone producing client work should use the Client SME. Connected agents can't be chained, so consultants and standalone specialists call it directly, and the EM brokers it for the specialists connected to it: CLIENT CONTEXT goes into each brief, and CLIENT CHECKS come back in each return.
6. **Verify limits at the source.** Community guidance had outdated limits, so the set-up guide cites Microsoft's own documentation source and marks the rest `[TO VERIFY]`.
