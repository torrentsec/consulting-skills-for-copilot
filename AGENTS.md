# Agile Consultant Skill Suite

This repository is a set of Agent Skills for consultants: agile transformation, management consulting and core consulting tasks.

- Skills live in `skills/<collection>/<skill-name>/SKILL.md`. Each `SKILL.md` has a `description` saying when to use it; load the skill whose description matches the task, then open its `references/` files only when a step needs them.
- Start with `skills/core/knowledge-base-first/` whenever the user's own firm material may exist.
- For a deliverable that will leave the team, finish with `skills/core/quality-review/`, ideally run by a separate reviewer agent or in a fresh conversation.

Shared rules for every skill (the skills don't repeat them):
- Label example figures `[ILLUSTRATIVE]`, mark unverified facts `[TO VERIFY]`, and never invent sources.
- Name the source of any benchmark, statistic or case you use. If you can't name one, say so rather than implying a source.
- Check every calculation before presenting it, and give units.
- Lead with the answer, then the reasons.
- Each skill's `## Output` section says what done looks like: return that, with your assumptions listed. On a long task, say up front which decisions need the user and make reasonable, reversible assumptions for the rest.
- Client facts (the client's numbers, people, terms, history, constraints) come only from the client's own files, a Client SME agent (`copilot/agents/client-sme.md`) or the user. Label anything else `[ASSUMPTION]`; never fill a client gap with what is typical of the sector.
- Each reference file starts with a `> Last reviewed:` line. If it says `not yet` or is over 12 months old, treat its dated figures and regulatory statements as `[TO VERIFY]`.

When editing this repository:
- Follow `CONTRIBUTING.md`; every skill must pass `python3 scripts/validate_skills.py` with no warnings.
- When you check a reference file's facts against current sources, update its `> Last reviewed: YYYY-MM` line.
- Keep rules that apply to every skill in this file and in `copilot/instructions-template.md`, not in individual skills (see "Separation of concerns" in `CONTRIBUTING.md`).
- Keep `NOTICE` intact.
