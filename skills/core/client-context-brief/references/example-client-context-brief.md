# Worked example: BRIEF mode, engagement manager → Client SME

> Last reviewed: 2026-12. Written for this suite as a model of good output, not taken from a real engagement. Aldmere Bank is a fictional client; every name, figure, quote and file is [ILLUSTRATIVE]. The client files it cites are in the repository's `examples/client-sme/` folder.

**Set-up:** the engagement manager (EM) agent is framing an engagement for Aldmere Bank, a mid-sized European retail bank. Before it builds the issue tree it asks the Aldmere Client SME agent, which has the engagement's SharePoint site as its knowledge source, for a brief.

## The request (EM → Client SME)

```
SME REQUEST: ENG-SME-1
FROM: Engagement manager
MODE: BRIEF
ARTEFACT: Client context for moving Retail change delivery to persistent product teams
AUDIENCE: Engagement team (to frame the issue tree and Day 1 answer)
STAKEHOLDER: n/a
OBJECTIVE: Frame the options paper the Route 28 Board sees on 19 January and
           ExCo decides on 9 February
CONSTRAINTS: One page
DUE: Before the issue tree is drafted
```

## The response (Client SME → EM)

```
SME RESPONSE: ENG-SME-1   MODE: BRIEF   Client files as at: 2026-11-14

OUTPUT
CLIENT BRIEF: Moving Retail change to journey teams
For: engagement team, framing the options paper     Client files as at: 2026-11-14

THE ANSWER IN ONE LINE
Aldmere wants faster app change and a cheaper change function, but will only accept
a model that starts after One Aldmere wave 2 (May 2027), counts savings from its own
change book, and doesn't look like Keystone. [Dossier §2, §8; COO pre-meet notes]

WHAT THEY'RE TRYING TO DO
- "App-first for everyday, people for the big moments" (Everyday Bank) and 70% active
  app users by 2027, from 58% today [Route 28 refresh, p.3]
- Cost-income ratio from 64.1% (FY2025) to 55% by 2028; "most of the gap now has to be
  cost" because income is forecast to fall [Route 28 refresh, p.4; CFO interview notes]

WHERE THEY ARE NOW
- Change is run as ~120 projects funded annually through the "change book", delivered
  by a central Change Delivery Office of ~410 people, ~45% contractors
  [CFO interview notes]
- Median idea-to-live for app features: 9 months, crossing ~6 handoffs
  [CDO 2027 plan, p.4]
- ~90 Change Delivery Office people are on One Aldmere migration [COO pre-meet notes]

WHO CARES AND WHY
| Stakeholder (role) | Position on this topic | Evidence |
|---|---|---|
| CFO (decides on the case) | Sceptical: wants savings from Aldmere's own numbers | "Show me our numbers." [CFO interview notes] |
| COO (co-sponsor, owns migration) | Supports if it doesn't touch migration teams before wave 2 | [COO pre-meet notes] |
| Chief Digital Officer | Champion; already plans three "journey teams" for 2027 | [CDO 2027 plan, p.2] |
| Head of Branches | Sceptical: fears "branches last" | [Head of Branches interview notes] |
| CRO | Unknown: interview on 20 Nov; owns an open audit finding that touches contractors | [Internal audit summary] |
| Works council | Unknown: not yet engaged; CEO promised no job numbers before consultation | [CEO town hall, slide 9] |

CONSTRAINTS THAT SHAPE ANY ANSWER
- Change freeze 15 Nov–10 Jan and four weeks either side of each migration wave
  [Route 28 governance]
- Works council consultation before changes to roles or reporting lines
  [Route 28 governance]
- Open audit finding: ICT third-party register incomplete for contractor services;
  remediation due March 2027. Any move of contractors into teams touches it.
  [Internal audit summary]
- ExCo papers: six pages plus appendix [Route 28 governance]

HISTORY THAT WILL BE REMEMBERED
- Keystone (2019–22): changed platform and organisation at once, ~60% over budget,
  paused. Its business case used external benchmarks Finance never accepted.
  [Keystone lessons learned, p.3–4]
- Fit for Future (2021): closures announced before staff were told; one-day strike
  [Keystone lessons learned, p.9]

HOW TO SAY IT HERE
- Use: "journey teams", "change book", "Route 28", "Everyday Bank", "Branch+"
- Avoid: "squads"/"tribes" (Keystone), "transformation" (redundancies),
  "FTE savings" (works council promise), "digital-first" (branches hear "last")
  [Dossier §9 glossary; CDO 2027 plan, p.2; Head of Branches interview notes]

SECTOR BACKDROP (not specific to Aldmere)
- Many retail banks have moved change to persistent product teams; that alone
  won't persuade this CFO. [SECTOR NORM: general practice, no benchmark cited]

OPEN QUESTIONS FOR THE CLIENT
- Contractor day rates and contract end dates? — ask: CFO's finance business partner
- CRO's view on journey teams and the audit finding? — ask: CRO (20 Nov)
- When and how will the works council be informed? — ask: COO and HR director

CLIENT-SPECIFICITY: 5/5
- Every client fact is cited to a client file
- The constraints (wave 2, freeze, audit finding, works council promise) change
  what any recommendation can say and when
- To stay at 5 after the CRO interview: add the CRO's position

SOURCES CITED
- Dossier (2026-11-14) §2, §8, §9: strategy, history, glossary
- 2026-10 Route 28 strategy refresh, p.3–4: app and cost targets
- 2026-11-04 CFO interview notes: change book, contractor share, benchmarks
- 2026-11-06 COO steerco pre-meet notes: wave 2 constraint, migration staffing
- 2026-10 CDO 2027 plan, p.2 and p.4: journey teams, idea-to-live, handoffs
- 2026-11-12 Head of Branches interview notes: branch concerns, language
- 2026-06 Internal audit summary: finding 3
- 2026-10 Route 28 governance: freeze, consultation, paper length
- 2023 Keystone lessons learned, p.3–4, p.9
- 2026-09 CEO town hall slides, slide 9

ASSUMPTIONS
- [ASSUMPTION] Business Banking change stays in the Change Delivery Office for now
  — basis: out of scope in the SoW summary — confirm with: COO

OPEN QUESTIONS FOR THE CLIENT
- As listed in the brief

RISKS AND SENSITIVITIES
- A savings figure from external benchmarks will lose the CFO in the first minute.
- Any mention of role changes before the works council is engaged breaks a public
  CEO promise. Needs review by: HR (works council timing)
- Moving contractors into teams before the third-party register is fixed may widen
  audit finding 3. Needs review by: Risk
```

## What the EM does with it

- Builds the issue tree around the client's three tests: faster app change, a saving from the change book, and no Keystone risk (phasing after wave 2).
- Adds the three open questions and the assumption to the engagement log.
- Briefs the operating-model specialist with the constraints and terms above, not the client files.

## Why this works

- **It passes the swap test.** Replace "Aldmere" with a competitor and almost nothing survives: the wave 2 date, the change book, Keystone, the CFO's words and the works council promise are Aldmere's alone.
- **Every client fact is cited**, and the one generic point is fenced off as `[SECTOR NORM]` with no invented benchmark.
- **Unknowns are visible.** The CRO and works council are marked unknown, with dated questions, instead of guessed positions.
- **It changes the work.** The brief doesn't just describe the client. It tells the EM what any recommendation must survive.
