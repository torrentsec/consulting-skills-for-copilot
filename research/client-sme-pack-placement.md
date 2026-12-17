# Client SME: proposed pack placement

Superseded (December 2026): the `layered-packs` branch and its packs were removed, so this placement no longer applies. Kept as a record of the decision.

## Decision

- **Collection: `core`.** Agreed: every engagement needs a Client SME, and the skills are sector- and practice-neutral. The four skills sit in `skills/core/` (12 skills now, under the cap of 20).
- **Pack layer: a new `lead-client-sme` pack in the `lead` layer**, next to `lead-engagement-manager`, rather than in a `base` pack.

## Why lead rather than base

Base packs are meant for **every** agent. The Client SME skills only work in an agent whose knowledge is one client's SharePoint site, and the recipe keeps that site out of every other agent. Putting the skills in a base pack would:

1. install them in specialists and the EM, where there's no client site behind them, so they'd produce exactly the generic "client context" they exist to prevent;
2. make specialists compete with the Client SME agent for client-context requests, against the EM recipe's rule "keep specialists specialist";
3. add four descriptions to every agent's routing context for no benefit.

"Every engagement needs it" is true of the **agent**. A lead pack is how the layered design already handles a role agent (the engagement manager). Alternative considered and rejected: adding `client-contextualiser` to `base-communication-and-stakeholders`. Without the client site as knowledge, it can only decorate drafts with the client's name, and the team-wide client-facts rule already stops agents filling client gaps with sector norms.

## Snippet for `packs/packs.json` (layered-packs branch)

Add under `"lead"`:

```json
"lead-client-sme": {
  "title": "Lead pack: client SME",
  "description": "The client's expert on the team, grounded in one client's engagement SharePoint site: one-page client briefs and the client glossary, rewriting generic drafts in the client's language and evidence with a client-specificity score, reading deliverables as named client stakeholders would, and finding gaps and questions for the client. Lead layer: for a Client SME agent, one per client; add to the base packs, not to specialist agents.",
  "skills": ["core/client-context-brief", "core/client-contextualiser", "core/client-stakeholder-review", "core/client-gap-check"]
}
```

## Merge prerequisite

`.github/workflows/sync-layered-packs.yml` runs on every push to `main`. It rebuilds the packs and fails with "Not in any pack" if a skill on `main` isn't listed in `packs/packs.json`. Add the snippet above (or your chosen placement) to the `layered-packs` branch **before or as** this pull request merges, or the sync job will fail until you do.
