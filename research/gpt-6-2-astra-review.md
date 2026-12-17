# Review against GPT-6.2 Astra guidance

December 2026. This note checks the repository against OpenAI's published guidance for writing skills and prompts for GPT-6 Astra and GPT-6.2 Astra. It records what changed and why.

## Sources, and how far to trust them

I couldn't open OpenAI's own pages from the review environment, so the guidance below comes from secondary coverage. Each point is `[TO VERIFY]` against the originals:

- OpenAI, "Rethinking skills and prompts for GPT-6 Astra" (developers.openai.com blog), as summarised by OpenAI Developers on X and by [aiweekly.co](https://aiweekly.co/alerts/openai-tells-devs-to-trim-skills-prompts-for-gpt-6-astra), [techtrendsnewsupdate](https://techtrendsnewsupdate.substack.com/p/openai-to-developers-your-agentsmd) and [kamacoder notes](https://notes.kamacoder.com/llm/news/gpt-6-astra-rethinking-skills-prompts.html).
- OpenAI's GPT-6.2 Astra prompting guidance, as summarised by [Search Engine Journal](https://www.searchenginejournal.com/openai-gpt-6-2-astra-prompting-guidance/597877/) and [GPTunneL](https://www.gptunnel.ru/en/blog/gpt-6-2-astra-sol-prompting).

The skills also have to work on other models (Microsoft Copilot's own orchestration, GitHub Copilot, Claude). So I applied only the points that make instructions plainer for any model, and nothing specific to OpenAI's API.

## Guidance and where the repository stands

| Guidance (secondary source) | Before | Change |
|---|---|---|
| Make skill triggers specific; keep descriptions short | Every description has trigger phrases and a "Not for … (use X)" clause and is under 500 characters, enforced by the validator | None. Shortening further needs the model-based routing eval (`scripts/eval_routing.py` with an API key) to show it doesn't hurt routing. |
| Load guidance only when it's relevant (skills as routers, not textbooks) | Bodies are 2.5–8.5k characters; detail sits in `references/`, named at the step that needs it | None |
| Define what done looks like | 14 of 32 skills had no `## Output` section | Every skill now has one. The validator warns when one is missing. AGENTS.md and the instructions template tell the agent to return what the Output section describes. Eval section F checks output shape. |
| Remove prescriptive or legacy instructions carried over from older models | No capitals, "IMPORTANT", "think step by step", "be concise" or similar boilerplate found in skills or agent instructions | CONTRIBUTING now says to keep it that way, and to prune instructions after each model upgrade |
| AGENTS.md as a short table of contents; permanent rules apart from contextual guidance | AGENTS.md holds only shared rules and pointers; procedures live in skills | One shared rule added (Output = done; say which decisions need the user) |
| For long autonomous work, say which decisions need the user; otherwise make reasonable, reversible assumptions and report them | The template already said "ask at most one clarifying question … otherwise state your assumption and proceed" | Extended in AGENTS.md and the instructions template |
| Astra writes more briefly by default; revisit "be concise" lines | No such lines | None |

## Output sections restored and added

- Restored from the deleted `layered-packs` branch (commit `1ecac45`): backlog-coach, leadership-coaching, retrospective-facilitator, case-interview-prep, consulting-career-and-craft, client-and-stakeholder-management.
- Written new, from each skill's existing workflow: agile-metrics-okrs, operating-model-designer, quarterly-planning-facilitator, regulated-industry-lens, problem-solving-and-structuring, executive-communication, proposals-and-commercials, workshop-designer, client-context-brief.

## Not done

- **Shorter descriptions.** Tempting, given the guidance, but routing is the riskiest thing to change without a measurement. Run `python3 scripts/eval_routing.py` with an `ANTHROPIC_API_KEY` (or test in the real host) before trimming.
- **Model-specific API settings** (reasoning effort, sampling, instruction placement). Copilot sets these, not the skills.
