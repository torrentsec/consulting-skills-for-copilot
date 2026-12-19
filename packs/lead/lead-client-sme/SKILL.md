---
name: lead-client-sme
description: The client's expert on the team, grounded in one client's engagement SharePoint site, covering one-page client briefs and the client glossary, rewriting generic drafts in the client's language and evidence with a client-specificity score, reading deliverables as named client stakeholders would, and finding gaps and questions for the client. Lead layer, for a Client SME agent, one per client; add to the base packs, not to specialist agents.
---

# Lead pack: client SME

<!-- Generated automatically from skills/ on main. Edit the source skills, not this file. -->

This pack bundles 4 skills as playbooks.

## How to use this pack

1. Pick the playbook below whose "Use when" matches the request.
2. Open that playbook in `references/` and follow it.
3. Open other reference files only when the playbook points to them.
4. When a playbook names a skill that isn't in this pack, it says which pack holds it; if that pack isn't installed, continue with general practice and say so.

## Playbooks

| Playbook | Use when | File |
|---|---|---|
| client-context-brief | Briefs the team on one client from the engagement's client files (the client SharePoint site and client dossier). Gives a one-page client context for a topic (BRIEF), or the client's glossary of terms, acronyms and words to avoid (GLOSSARY). Use for "brief me on the client", "what's the client's position on X", "client context for", "client glossary", or MODE: BRIEF or GLOSSARY. Not for sector primers (use industry-intelligence) or the firm's own material (use knowledge-base-first). | `references/playbook-client-context-brief.md` |
| client-contextualiser | Rewrites a draft deck, memo, workshop plan or recommendation so it is specific to one client, using their language, examples, metrics, constraints and history from the client files, with each change cited and a client-specificity score. Use for "make this specific to the client", "this is too generic", "put this in their language", or MODE: CONTEXTUALISE. Not for tightening structure or exec summaries (use executive-communication) or a pre-release check (use quality-review). | `references/playbook-client-contextualiser.md` |
| client-stakeholder-review | Reads a deliverable as the client's own stakeholders would, using evidence from the client files. Covers one named stakeholder's likely objections, sensitivities and "so what for us" (CLIENT-REVIEW), or how each key stakeholder will react and what each needs to see (STAKEHOLDER-LENS). Use for "how will the CFO read this", "red-team this as the client", or MODE: CLIENT-REVIEW or STAKEHOLDER-LENS. Not for building a stakeholder map or comms plan (use client-and-stakeholder-management). | `references/playbook-client-stakeholder-review.md` |
| client-gap-check | Finds what the team doesn't yet know about the client that the work needs: gaps, stale facts and conflicts in the client files and dossier, ranked by impact, with questions and who to ask. Use for "what don't we know", "what should we ask the client", "is the dossier up to date", or MODE: GAP-CHECK. Not for interview guides for stakeholder research (use client-and-stakeholder-management) or gaps in the firm's own material (use knowledge-base-first). | `references/playbook-client-gap-check.md` |

## Reference files

Open only the file (and, in a combined file, only the section) the playbook step needs.

| File | Contains | Use it for |
|---|---|---|
| `references/client-sharepoint-structure.md` | client-sharepoint-structure.md (from client-context-brief) | Finding your way round the client site; what should be in each folder; file naming; freshness; confidentiality |
| `references/client-dossier-template.md` | client-dossier-template.md (from client-context-brief) | The dossier's sections, or helping the team set up or fill in the dossier |
| `references/example-client-context-brief.md` | example-client-context-brief.md (from client-context-brief) | A worked example of a full EM → SME exchange in BRIEF mode |
| `references/specificity-rubric.md` | specificity-rubric.md (from client-contextualiser) | Scoring a draft; the swap test; the moves that make a point client-specific; signs of generic content |
| `references/example-client-contextualiser.md` | example-client-contextualiser.md (from client-contextualiser) | A worked example of a full EM → SME exchange in CONTEXTUALISE mode |
| `references/stakeholder-evidence-card.md` | stakeholder-evidence-card.md (from client-stakeholder-review) | Building the evidence card for each stakeholder; what counts as evidence; what not to record |
| `references/example-client-stakeholder-review.md` | example-client-stakeholder-review.md (from client-stakeholder-review) | A worked example of a CLIENT-REVIEW |
| `references/gap-question-bank.md` | gap-question-bank.md (from client-gap-check) | Listing what the work needs to know, section by section; question wording |
| `references/example-client-gap-check.md` | example-client-gap-check.md (from client-gap-check) | A worked example of a gap check |

## Layers

Agents are built in layers: the three base packs, then one specialty, one industry and one geography pack. An engagement-manager agent takes the lead pack in place of a specialty and orchestrates specialist agents. See `copilot/agents/README.md` in the repository.
