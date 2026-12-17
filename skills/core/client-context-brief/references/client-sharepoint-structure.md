# Client SharePoint site: structure and upload guide

> Last reviewed: not yet. Treat dated figures, benchmarks and regulatory statements here as [TO VERIFY] until a reviewer checks them.

> How the consulting team should lay out the client SharePoint site that the Client SME agent reads, what to upload, how to name files and how to handle confidential material. For the team that runs the engagement, and for the agent when it finds its way round the site.

---

## Why the layout matters

The Client SME agent knows only what is on this site (and what users attach). Copilot finds content by searching it, so the agent answers well when the files are current, well named and focused, and badly when the site holds hundreds of near-duplicate drafts. A tidy site is the single biggest factor in how client-specific the agent's work is.

Set up **one site (or one document library) per client engagement**, and connect only that site to that client's SME agent. Don't point one agent at several clients' sites: search can then mix clients up, and a fact from one client can end up in another's deliverable.

---

## Recommended folder layout

Keep it flat: one level of folders, numbered so they sort in order.

| Folder | What goes in it | Examples |
|---|---|---|
| `00 Client dossier` | The client dossier (the team's living summary, from `client-dossier-template.md`) and the glossary. **Only the current version.** | `client-dossier.docx` or `.md`, `client-glossary` |
| `01 Strategy and financials` | Published and internal strategy, annual and interim reports, investor presentations, budgets, targets | Annual report, strategy deck, capital markets day slides |
| `02 Organisation and stakeholders` | Org charts, leadership bios from public sources, stakeholder map, RACI or decision-rights documents | Org chart [month year], stakeholder map v3 |
| `03 Operating model and technology` | Process maps, operating model descriptions, application landscape, architecture overviews, sourcing contracts summaries | Application landscape, TOM v2 |
| `04 Regulation and risk` | Regulator correspondence the client has shared, audit findings, risk appetite statement, compliance plans | Internal audit summary, remediation plan |
| `05 History and past initiatives` | Close-out reports, lessons learned, post-implementation reviews of earlier programmes | "Programme X lessons learned" |
| `06 Meetings and interviews` | Meeting notes, steerco minutes, interview write-ups, workshop outputs | `2026-11-04 CFO interview notes` |
| `07 Engagement scope and hypotheses` | Statement of work or engagement letter summary, issue tree, hypotheses log, engagement log | SoW summary, engagement log v5 |
| `08 Deliverables` | Issued deliverables (final versions only) | `2026-11-20 Steerco pack v1.0` |
| `99 Archive` | Superseded material. Exclude this folder from the agent's knowledge if your platform lets you pick folders. | Old drafts |

If the client gives the team access to its own SharePoint, don't connect the client's tenant to the agent unless your firm's policy and the client's agreement allow it. Copy the specific documents the engagement needs onto the team's engagement site instead.

---

## What to upload

**High value, upload early:**
- Latest annual report and strategy document (the client's own words for its aims)
- Org chart for the areas in scope, and the stakeholder map
- Meeting and interview notes, written up the same week (the richest source of priorities, objections and language)
- Lessons-learned or close-out reports from earlier programmes in the same area
- Board or steerco papers the client has shared about this topic
- Regulator findings or audit points that touch the scope
- The engagement's scope document and hypotheses

**Useful:**
- Investor presentations and analyst call transcripts (public)
- Internal newsletters or town-hall decks (language and tone)
- Process maps, application landscape, sourcing summaries
- Employee survey summaries

**Don't upload:**
- Personal data that the work doesn't need (home addresses, health, performance ratings of named individuals, salary data at individual level)
- Material the client has marked as not to be shared with advisers, or that your engagement letter excludes
- Other clients' material, even as an example
- Raw data extracts (large spreadsheets). Upload a summary with the numbers the work uses, and keep the extract elsewhere.

---

## Naming and format

- **Date first, then subject, then version**: `2026-11-04 CFO interview notes`, `2026-10 Strategy refresh v2`. Dates let the agent prefer the newest source.
- **Say what it is in the name.** "Notes" is unfindable; "2026-11-04 Head of Retail interview notes" is easy to find.
- **One topic per file where you can.** Copilot retrieves passages; a 200-page combined pack is harder to search than ten focused files.
- **Prefer text formats.** Word, PDF with real text (not scans), PowerPoint and Markdown all work. Scanned images and pictures of slides are harder for search to read.
- **Final versions in the main folders, drafts in `99 Archive`.** Near-duplicate drafts make the agent cite the wrong version.
- **Write meeting notes for a reader who wasn't there**: who attended (roles), what was said (attribute views to roles), decisions, actions, and the words people used.

---

## Freshness

- The dossier carries a *Last updated* date and an owner. Update it after every significant meeting or at least every two weeks during active work.
- When a new document supersedes an old one, move the old one to `99 Archive`.
- The agent treats a dossier more than a month older than the newest meeting notes as possibly stale and says so.

---

## Confidentiality

Follow your firm's confidentiality and data-handling policy and the engagement letter. This guide doesn't replace them. Points to check with your firm's risk or data-protection team before you start:

- **Who can open the site.** The agent can only see what the user asking can see (search is permission-trimmed), so site permissions are the main control. Limit the site to the engagement team.
- **Sensitivity labels.** If your organisation uses them, label the site and files to match the client data's classification.
- **Personal data.** Stakeholder notes are personal data about named people. Keep them factual and professional, record positions and stated views rather than opinions about personalities, and keep only what the work needs.
- **Material non-public information.** If the client is listed and the site holds inside information, follow your firm's insider-list and information-barrier rules.
- **End of engagement.** Agree when the site and the agent are closed or archived, and who does it.
- **Which agents can read it.** Only the client's own SME agent should have this site as knowledge. Other agents (the engagement manager, specialists) get what they need through the SME's responses.
