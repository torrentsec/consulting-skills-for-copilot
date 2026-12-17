---
name: client-gap-check
description: Finds what the team doesn't yet know about the client that the work needs (gaps, stale facts and conflicts in the client files and dossier), ranked by impact, with questions and who to ask. Use for "what don't we know", "what should we ask the client", "is the dossier up to date", or a request in GAP-CHECK mode. Not for interview guides for stakeholder research (use client-and-stakeholder-management) or gaps in the firm's own material (use knowledge-base-first).
---

# Client gap check

Generic work often comes from missing client facts, not missing skill: the team didn't know the client's target, constraint or history, so it wrote what's true of everyone. This skill finds those gaps before they reach a deliverable, ranks them by how much they could change the work, and turns them into questions for the client.

**Client files first.** The evidence is the client SharePoint site the team keeps for this engagement (start with the client dossier, including its open-questions list) and any files the user attaches.

## Workflow

1. **Set the scope.** What is the gap check for: the whole engagement (kick-off), a deliverable (for example "the options paper for the Board on 19 January"), a meeting, or a topic? The scope decides which facts matter.
2. **List what the work needs to know.** For that scope, list the facts a client-specific answer depends on, section by section of the client dossier: strategy and targets, financial baseline, stakeholders and decision path, operating model, technology, regulation, history, culture and language, scope and hypotheses. `references/gap-question-bank.md` gives prompts for each section.
3. **Check each need against the files.** For each, record one status:
   - **Known**: in a client file, current, cited
   - **Stale**: in a file, but older than the client's latest strategy cycle or more than about six months old for fast-moving facts (org, people, plans), or superseded by a newer file
   - **Conflicting**: two files disagree
   - **Dossier only**: in the dossier with no primary source behind it
   - **Unknown**: not in any file you can access
   - **Assumed**: the team is working on an assumption (from the dossier or engagement log)
4. **Rank by impact.** For each gap ask: if the answer came back different from what we're assuming, would the recommendation, the numbers, the timing or the way we present it change? Rank *High* (changes the answer), *Medium* (changes how it lands), *Low* (nice to know).
5. **Write the question** for each High and Medium gap: one question, phrased as the client would understand it, the best person to ask (role), and the cheapest way to get it (a document request is cheaper than a meeting). Group questions by person, so one conversation clears several.
6. **Check the dossier's health**: last updated date against the newest meeting notes; sections still empty; facts without a source; open questions past their due date.
7. **Return the output** below. Suggest the team adds the answered questions to the dossier.

## Output

```
GAP CHECK: [Scope]          Client files as at: [newest file date]   Dossier last updated: [date]

HEADLINE
[One or two sentences: the gaps that could change the answer, and the one question to ask first.]

GAPS THAT COULD CHANGE THE ANSWER (High)
| # | What we don't know | Status | Why it matters | What we're assuming meanwhile | Source checked |
|---|---|---|---|---|---|

GAPS THAT CHANGE HOW IT LANDS (Medium)
| # | ... same columns ... |

QUESTIONS FOR THE CLIENT, BY PERSON
| Ask (role) | Questions (#) | Best route (document request / meeting / email) | Needed by |
|---|---|---|---|

DOSSIER HEALTH
- Last updated [date]; newest meeting notes [date]: [current / stale]
- Empty or unsourced sections: [ ]
- Overdue open questions: [ ]

LOW-PRIORITY GAPS (one line each)
```

**What good looks like:** `references/example-client-gap-check.md` works one typical request through this skill for a fictional bank. Open it when unsure of the depth or format.

## Rules

- **A gap is only a gap if it matters to the work.** Don't list everything the team doesn't know about the client; list what the scope needs.
- **Never fill a gap to make the list shorter.** If a fact isn't in a file you can access, it's Unknown, even if it seems obvious for the sector.
- **"Not found" may mean "no access".** Say "not in any file you can access" and suggest who may hold it.
- **Questions are for real people.** Phrase each so the named person could answer it in one sentence or one document, and avoid consulting jargon.
- **Sensitive questions need a route.** Questions about people, headcount, pay or regulator matters go through the engagement lead or sponsor, not straight to the person affected. Flag them.

## Reference files

Open a file only when the step needs it.

| When | Read |
|---|---|
| Listing what the work needs to know, section by section; question wording | `references/gap-question-bank.md` |
| A worked example of a gap check | `references/example-client-gap-check.md` |
