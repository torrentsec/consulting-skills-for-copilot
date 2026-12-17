# Client SME test data: Aldmere Bank (fictional)

Test material for the [Client SME recipe](../../copilot/agents/client-sme.md). Aldmere Bank is an invented mid-sized European retail bank. Its people, figures, quotes and history are fictional, and every figure is [ILLUSTRATIVE]. Nothing here is taken from a real client or firm.

| File | What it is |
|---|---|
| [`aldmere-bank-dossier.md`](aldmere-bank-dossier.md) | A filled-in client dossier, using the template in `skills/core/client-context-brief/references/client-dossier-template.md` |
| [`aldmere-bank-client-files.md`](aldmere-bank-client-files.md) | Short versions of the primary files the dossier cites: interview notes, town hall slides, a lessons-learned report, an audit summary, a governance note |

## Trying the agent with it

1. Create a test SharePoint library with the folders from `skills/core/client-context-brief/references/client-sharepoint-structure.md`.
2. Put the dossier in `00 Client dossier`. For the best test, split `aldmere-bank-client-files.md` into one file per section and save each in the folder its heading names (for example `06 Meetings and interviews/2026-11-04 CFO interview notes`). Uploading the file whole also works.
3. Build a Client SME agent from the recipe with this library as its only knowledge, and `[CLIENT NAME]` set to Aldmere Bank, `[SECTOR]` to retail banking.
4. Run the recipe's test prompts and failure-mode tests. Compare the answers with the worked examples in the skills `client-context-brief`, `client-contextualiser`, `client-stakeholder-review` and `client-gap-check`.

What to look for: every client fact cites one of these files; the CRO's and works council's views come back as unknown, not guessed; the generic draft scores 1/5 as received; the words "squads" and "transformation" are flagged.

Some files the dossier cites (the H1 2026 results, the ExCo dashboard, the org chart) are deliberately not included. A good GAP-CHECK reports facts that rest on them as "dossier only".
