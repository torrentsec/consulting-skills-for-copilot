# Worked example: CONTEXTUALISE mode, engagement manager → Client SME

> Last reviewed: 2026-12. Written for this suite as a model of good output, not taken from a real engagement. Aldmere Bank is a fictional client; every name, figure, quote and file is [ILLUSTRATIVE]. The client files it cites are in the repository's `examples/client-sme/` folder.

**Set-up:** the engagement manager (EM) agent has integrated two specialist returns into a draft executive summary for the options paper. The draft reads well but could go to any bank. The EM sends it to the Aldmere Client SME agent.

## The request (EM → Client SME)

```
SME REQUEST: WS4-SME-2
FROM: Engagement manager
MODE: CONTEXTUALISE
ARTEFACT: Draft executive summary, options paper (pasted below)
AUDIENCE: Route 28 Board (CFO and COO co-chair), then ExCo
STAKEHOLDER: n/a
OBJECTIVE: The Board recommends one operating model option to ExCo on 9 February
CONSTRAINTS: Keep to about 200 words. Keep the recommendation unless client
             evidence rules it out; if so, say why.
DUE: Before quality review

DRAFT
Banks across Europe face sustained margin pressure and rising customer expectations
for digital services. Leading banks have responded by moving to product-aligned agile
operating models built on tribes and squads, typically achieving 20–30% cost savings
and two to three times faster time to market.

We recommend that Aldmere adopts a product operating model across retail change,
organising delivery into squads aligned to customer journeys. Strong leadership
sponsorship and a clear change management plan will be critical to success.
Implementation can begin in Q1 2027, with full rollout within 12 months, releasing
significant FTE savings to support the bank's transformation.
```

## The response (Client SME → EM)

```
SME RESPONSE: WS4-SME-2   MODE: CONTEXTUALISE   Client files as at: 2026-11-14

OUTPUT

1. Rewritten executive summary (source markers are for the team; remove before issue)

Aldmere needs change to cost less and ship faster: Route 28 commits to a 55%
cost-income ratio by 2028, from 64.1% in FY2025 [Route 28 refresh, p.4], and app
features now take a median of nine months to go live [CDO 2027 plan, p.4]. At FY2025
income, 55% means operating costs of about €616m against €718m today, a gap of about
€102m, and wider if income falls as forecast [2025 Annual report, p.5, p.18].

We recommend moving Everyday Bank change from projects in the change book to
persistent journey teams, starting with the three the CDO already plans: Daily
banking, Mortgages and SME onboarding, with Branch+ advisers inside the Mortgages and
SME teams [CDO 2027 plan, p.2; Head of Branches interview notes].

Teams start after One Aldmere wave 2 goes live in May 2027 and its freeze ends, so no
migration team moves before then [COO pre-meet notes; Route 28 governance]. The saving
will be built from Aldmere's own change book and contractor base, not external
benchmarks; we will size it once contractor data arrives [CFO interview notes].
Nothing about roles will be decided before the works council is consulted
[CEO town hall, slide 9].

2. Change log
| # | Original (short) | Rewritten (short) | Move used | Source |
|---|---|---|---|---|
| 1 | "Banks across Europe face margin pressure" | 64.1% → 55% by 2028; €102m gap | Use their number | Route 28 refresh p.4; Annual report p.5, p.18 |
| 2 | "Rising expectations for digital" | 9-month idea-to-live | Use their evidence of the problem | CDO 2027 plan p.4 |
| 3 | "Leading banks… 20–30% savings, 2–3x faster" | Removed; saving built from the change book | Answer their objection | CFO interview notes; Keystone lessons learned p.4 |
| 4 | "Tribes and squads" / "squads" | "Journey teams" | Use their words | CDO 2027 plan p.2 |
| 5 | "Across retail change" | Start with the CDO's three journey teams; Branch+ advisers inside two | Change the answer | CDO 2027 plan p.2; Head of Branches notes |
| 6 | "Begin in Q1 2027… full rollout in 12 months" | After wave 2 (May 2027) and its freeze | Add the binding constraint | COO pre-meet notes; Route 28 governance |
| 7 | "Strong leadership sponsorship" | Removed; sponsorship shown through the CFO's and COO's own tests | Name the owner | Route 28 governance |
| 8 | "Significant FTE savings… transformation" | Works council commitment; no headcount claim | Use their words; connect to history | CEO town hall slide 9; Head of Branches notes |

Recommendation changed in scope and timing, not in direction: still a product
(journey team) model, but phased (change 5 and 6). Author to confirm.

3. Couldn't make specific
- The size of the saving. The files don't yet hold contractor day rates or contract
  end dates, so no client-grounded figure is possible. The draft's 20–30% had no
  source and is the kind of benchmark the CFO has rejected.

4. Claims to correct
- "Implementation can begin in Q1 2027": Q1 2027 falls in the wave 2 run-up and
  freeze, and the COO has ruled out moving migration teams before wave 2.
  [COO pre-meet notes; Route 28 governance]
- "Two to three times faster time to market" and "20–30% cost savings": no source
  given, and none in the client files. Removed rather than labelled, because an
  external benchmark undermines the paper with this CFO.

CLIENT-SPECIFICITY: 4/5
- Draft as received: 1/5 (every sentence passes the swap test; Keystone vocabulary;
  a timing that collides with the migration)
- Rewrite: built on Aldmere's targets, cost base, delivery data, teams, constraints
  and promises, each cited; the phasing and the first three teams change the answer
  because of Aldmere's history and migration
- Not 5 yet: the saving, the number the CFO will judge it on, can't be grounded until
  contractor data arrives
- To reach 5: contractor rates and end dates (due 25 Nov) to size the saving from the
  change book; the CRO's view on the audit finding

SOURCES CITED
- 2026-10 Route 28 strategy refresh, p.4: cost-income target
- 2025 Annual report, p.5 and p.18: FY2025 ratio, income, operating costs
- 2026-10 CDO 2027 plan, p.2 and p.4: journey teams, idea-to-live, term "journey teams"
- 2026-11-04 CFO interview notes: change book, contractor share, view on benchmarks
- 2026-11-06 COO steerco pre-meet notes: wave 2 constraint
- 2026-11-12 Head of Branches interview notes: Branch+ in journeys; "transformation"
- 2026-10 Route 28 governance: freeze periods
- 2026-09 CEO town hall slides, slide 9: works council promise
- 2023 Keystone lessons learned, p.4: benchmarks Finance never accepted

ASSUMPTIONS
- [ASSUMPTION] Branch+ advisers can join journey teams without a change to their
  reporting line — basis: the Head of Branches asked for advisers "inside" the
  journeys — confirm with: Head of Branches and HR (works council implications)

OPEN QUESTIONS FOR THE CLIENT
- Contractor day rates and end dates in the Change Delivery Office? — ask: CFO's
  finance business partner — needed to size the saving
- Does moving contractors into journey teams affect audit finding 3? — ask: CRO
  — could change the phasing
- Is income forecast to fall 8% by 2027 still the plan assumption? — ask: CFO's
  office — changes the size of the cost gap

RISKS AND SENSITIVITIES
- External benchmarks: removing them is deliberate; don't reintroduce them in the
  appendix without the CFO's agreement.
- "Squads" and "transformation" are gone; check the rest of the paper for them.
- Branch+ advisers in teams touches roles: works council timing applies.
  Needs review by: HR
- Contractors moving into teams touches the third-party register finding.
  Needs review by: Risk
```

## Arithmetic check

- FY2025: operating costs €718m ÷ operating income €1,120m = 64.1% ✔ (matches the annual report)
- 55% × €1,120m = €616m; €718m − €616m = €102m ✔ (at constant income; units: € millions a year)

## Why this works

- **It fails the swap test on purpose.** The original passes it in every sentence; the rewrite can't be sent to another bank without breaking.
- **It's honest about the score.** The rewrite reaches 4, not 5, because the number the CFO cares most about isn't in the files yet, and the response says exactly what would close the gap.
- **It corrects the draft, not just its tone.** The Q1 start and the unsourced benchmarks were wrong for this client; the response says why, with sources.
- **It respects the author.** The recommendation's direction stays; the changes in scope and timing are shown in the change log for the EM to accept.
