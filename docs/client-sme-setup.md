# Setting up a Client SME agent

Step-by-step set-up of the [Client SME recipe](../copilot/agents/client-sme.md) in **Copilot Studio** and in **Microsoft 365 Copilot (Agent Builder, which creates a declarative agent)**, and how to connect it to an engagement manager agent. Everything here is done in the product's web interface. No scripts, no developer tools.

Checked against Microsoft's documentation in December 2026 (see [Platform limits](#platform-limits)). Menu names change often; where a step is marked `[TO VERIFY]`, follow the current Microsoft documentation if the screen looks different.

## Before you start

You need:

- **A Microsoft 365 Copilot licence**, and permission in your tenant to create agents (Agent Builder) or a Copilot Studio environment.
- **A SharePoint site or document library for the client engagement**, with only the engagement team as members. Lay it out as in `skills/core/client-context-brief/references/client-sharepoint-structure.md`.
- **A filled-in client dossier** in the site's `00 Client dossier` folder (template: `skills/core/client-context-brief/references/client-dossier-template.md`).
- **Your firm's go-ahead** on putting this client's material in an agent's knowledge, under your data-handling policy and the engagement letter. Ask your risk or data-protection team if you aren't sure.
- **The skill zips**: one zip per skill in the recipe, built the Microsoft way (`SKILL.md` at the root of the zip). See [install.md](install.md#zipping-for-microsoft-copilot-skillmd-at-the-root). Zipping is a right-click in Windows or macOS; no command line is needed.

To try it first without client data, use the fictional bank in [`examples/client-sme/`](../examples/client-sme/): upload its two files to a test library and run the test prompts in the recipe.

## Option A: Copilot Studio (recommended for teams, and for connecting to an EM agent)

1. **Create the agent.** In Copilot Studio, create a new agent. Name it `Client SME – [Client name]` (or a code name if your firm doesn't put client names in tool names).
2. **Description.** Paste the agent description from the recipe and fill in the brackets.
3. **Instructions.** Paste the instructions block from the recipe and replace every `[BRACKET]`. Check the editor's character counter: it must stay under 8,000.
4. **Knowledge.** Add knowledge → **SharePoint** → paste the URL of the client site, or of the specific folders (`00`–`08`, leaving out `99 Archive`). Add nothing else: no firm-wide libraries, no public websites.
5. **Ground it in the knowledge only.** In the agent's settings, turn **off** web search and the option that lets the agent answer from its general knowledge, so answers come only from the client site `[TO VERIFY: setting names, e.g. "Use general knowledge"]`. The skills and instructions still give it the method.
6. **Authentication.** SharePoint knowledge needs users to sign in with their work account so search respects their permissions `[TO VERIFY: Copilot Studio authentication setting]`. Keep the default Microsoft authentication.
7. **Skills.** On the Build tab, **Skills → Add skill → Upload a skill**, and upload each of the 8 skill zips from the recipe.
8. **Conversation starters.** Add the starters from the recipe as suggested prompts.
9. **Test.** In the test pane, run the recipe's test prompts and failure-mode tests. Open the activity view to check which skill loaded and that citations point to files that exist on the site.
10. **Allow the EM to connect** (if you use one): in the agent's settings, turn on the option that lets other agents connect to and use this agent `[TO VERIFY: menu name]`.
11. **Publish and share** with the engagement team only. Publish to Microsoft Teams and Microsoft 365 Copilot if consultants will use it there.

## Option B: Microsoft 365 Copilot Agent Builder (a declarative agent, no code)

Agent Builder creates a declarative agent from the Microsoft 365 Copilot app.

1. **Open Agent Builder.** In Microsoft 365 Copilot, go to **Agents → Create agent**, then the **Configure** tab.
2. **Name and description.** Keep the name short (Agent Builder limits names; see [Platform limits](#platform-limits)). Paste the description from the recipe.
3. **Instructions.** Paste the recipe's instructions block with the brackets filled in. It's about 5,100 characters, under the 8,000 limit.
4. **Knowledge.** Under **Knowledge**, add the client SharePoint site, or the folders that matter, by URL or by browsing. Don't add other sources.
5. **Web search off.** Turn off the **Search all websites** toggle, so the agent doesn't mix public content with client facts. If your version offers an option to use only the specified sources, turn it on `[TO VERIFY]`.
6. **Skills.** Upload the 8 skill zips. Agent Builder allows at most 8 skills per agent, which is exactly the recipe.
7. **Suggested prompts.** Add the conversation starters from the recipe.
8. **Create, then test** with the recipe's test prompts in the preview pane.
9. **Share** with the engagement team only, not the whole organisation.

Administrators can also deploy declarative agents through an app package in the Microsoft 365 admin center. That's an admin task; consultants don't need it.

## Connecting the Client SME to the team

The whole team works with the Client SME as they produce their results. The request and response formats, and the working rhythm for each role, are in [`client-sme-handoff.md`](client-sme-handoff.md).

**The platform rule that shapes this:** Copilot Studio doesn't support chaining connected agents. Its troubleshooting guide lists a `ConnectedAgentChainingNotSupported` error, and its multi-agent guidance says an agent can be connected to several main agents only if it has no connected agents of its own `[TO VERIFY: read from search summaries of Microsoft Learn]`. So:

- Keep the Client SME a **leaf** agent: give it no connected agents of its own. Then it can be connected to the EM and to any standalone specialist.
- A specialist agent that is connected to the EM **can't** also call the Client SME. The EM brokers client context for it: a CLIENT CONTEXT section in each brief, and a check of each return's CLIENT CHECKS. This is in the engagement-manager skill and the specialist return contract in `copilot/instructions-template.md`; no extra set-up is needed.
- A specialist agent used **on its own** by consultants can have the Client SME added as a connected agent, as long as that specialist isn't connected to an EM.
- **Consultants** use the Client SME directly in Teams or Microsoft 365 Copilot. Share the agent with the whole engagement team.

### Engagement manager agent

The engagement manager (EM) recipe is in [`copilot/agents/engagement-manager.md`](../copilot/agents/engagement-manager.md).

**Copilot Studio (connected agents):**

1. Build the Client SME as in Option A, with step 10 done.
2. Open the EM agent. Make sure **generative orchestration** is on.
3. Under **Agents**, add the Client SME as a connected agent `[TO VERIFY: menu names]`. You must own the Client SME or have it shared with you.
4. In the EM's instructions, uncomment the **CLIENT SME** block and fill in the agent's exact name. Delete every block still commented out.
5. Paste the specialist return contract from `copilot/instructions-template.md` (which includes CLIENT FACTS USED and CLIENT CHECKS) into every specialist agent connected to the EM.
6. Test: ask the EM to "plan the engagement" and check that it sends an SME REQUEST in BRIEF mode before building the issue tree. Then ask it to start a workstream, and check that the brief carries a CLIENT CONTEXT section and that the specialist's CLIENT CHECKS go to the Client SME before the EM accepts the return (evals C7–C8 in `docs/evals.md`).

### Standalone specialist agents

In Copilot Studio, open the specialist agent, check it isn't connected to an EM, and add the Client SME under **Agents** as a connected agent `[TO VERIFY: menu names]`. Add one line to its instructions: "For client facts, terms and constraints, ask the Client SME agent; don't use sector norms in their place." In Agent Builder, consultants use the Client SME side by side and paste its brief into the specialist chat.

Note: when one Copilot Studio agent calls another, the conversation history may be passed along by default `[TO VERIFY in Microsoft's multi-agent guidance]`. Because the Client SME belongs to one client, connect it only to an EM working on that same client.

**Microsoft 365 Copilot (Agent Builder):** Agent Builder agents can't be wired to each other from the Agent Builder screen. Use the **relay by hand** pattern instead: the EM agent writes the SME REQUEST, the consultant pastes it into the Client SME, and pastes the SME RESPONSE back. Declarative agents can call other declarative agents as "worker agents", but that's a preview feature set up with developer tooling, so ask your Microsoft 365 administrator.

## Keeping it useful

| When | Do |
|---|---|
| After every significant client meeting | Upload the notes (date first in the name); update the dossier's stakeholder and history sections |
| Every two weeks | Ask the agent for a GAP-CHECK; move answered questions into the dossier |
| When a document is superseded | Move the old version to `99 Archive` |
| When the agent gives a generic answer | Check whether the evidence is on the site. Usually it isn't, and the agent's open questions say what to add |
| At the end of the engagement | Unpublish or delete the agent and archive the site, as your firm's policy requires |

## Platform limits

Values from Microsoft's documentation source (the `MicrosoftDocs/m365copilot-docs` repository, which publishes to Microsoft Learn) and Microsoft's Copilot Developer Camp labs, read in December 2026. Rows marked `[TO VERIFY]` come from search summaries of Microsoft Learn pages that couldn't be read directly; check them on Microsoft Learn before relying on them.

| Limit | Value | Source |
|---|---|---|
| Agent instructions | 8,000 characters | Declarative agent manifest v1.9 (ms.date 2026-11-16) |
| Agent description | 1,000 characters | Declarative agent manifest v1.9 |
| Agent name (manifest) | 100 characters; Agent Builder's form allows fewer `[TO VERIFY: 30 characters]` | Manifest v1.9; Agent Builder docs (search summary) |
| Conversation starters | Up to 12 | Declarative agent manifest v1.9 |
| Skills per agent | 8 (Agent Builder and declarative agents) | Manifest v1.9 (`agent_skills`); Copilot Developer Camp lab 12 (2026-10-28) |
| Skill package | Zip up to 50 MB, 25 MB per file, 350 files across all skills, directory depth 3, `SKILL.md` under 20,000 characters | Copilot Developer Camp lab 12 (2026-10-28) |
| Ground only in configured knowledge | Declarative agents support a setting that stops the agent using model knowledge (`discourage_model_knowledge`) | Declarative agent manifest v1.9 |
| Worker (connected) agents for declarative agents | Supported, in preview | Declarative agent manifest v1.9 |
| Files uploaded to an Agent Builder agent from your device | 20 files `[TO VERIFY]` | Agent Builder "Add knowledge" page (search summary) |
| SharePoint items as Agent Builder knowledge | Up to 100 files, folders or sites `[TO VERIFY]` | Agent Builder "Add knowledge" page, one language version (search summary) |
| Copilot Studio agent instructions | 8,000 characters `[TO VERIFY]` | Copilot Studio quotas page (search summary) |
| Copilot Studio uploaded knowledge files | 512 MB per file, 500 files (SharePoint sources not counted) `[TO VERIFY]` | Copilot Studio quotas page (search summary) |
| Skills per Copilot Studio agent | 100 | This repo's [install guide](install.md#platform-limits-these-skills-are-built-to) |
