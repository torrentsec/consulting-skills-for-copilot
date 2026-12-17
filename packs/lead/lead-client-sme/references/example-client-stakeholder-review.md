# Worked example: CLIENT-REVIEW as the CFO

> Last reviewed: 2026-12. Written for this suite as a model of good output, not taken from a real engagement. Aldmere Bank is a fictional client; every name, figure, quote and file is [ILLUSTRATIVE]. The client files it cites are in the repository's `examples/client-sme/` folder.

**Request:** the engagement manager sends the contextualised executive summary of the options paper (see the worked example in the skill **client-contextualiser** (`references/playbook-client-contextualiser.md`)) with:

```
SME REQUEST: WS4-SME-3
FROM: Engagement manager
MODE: CLIENT-REVIEW
ARTEFACT: Executive summary, options paper v0.3 (pasted)
AUDIENCE: Route 28 Board
STAKEHOLDER: CFO (Tomas Lind)
OBJECTIVE: The CFO supports the recommendation at the Board on 19 January
```

## Output (OUTPUT section of the SME response)

```
CLIENT REVIEW: Options paper executive summary as read by the CFO

THEIR LIKELY VERDICT
"Right direction, and at last it's our numbers. But where's the saving? I can't take
a model to ExCo without a figure I can put in the 2027 budget."
[INFERRED from: 2026-11-04 CFO interview notes: "Show me our numbers"; wants
savings "built from the change book up"]

WHAT THEY LOOK FOR FIRST
- The saving and when it lands in the P&L [INFERRED from: CFO interview notes; owns the
  55% target, Route 28 refresh p.4]
- Whether anything is double-counted with the 2027 budget [STATED: CFO interview notes]

OBJECTIONS
| # | Objection (in their terms) | Where | Basis | Fix |
|---|---|---|---|---|
| 1 | "No number." | Para 3: saving "sized once contractor data arrives" | [STATED: wants savings built from the change book] | State the method (bottom-up from the change book and contractor base) and the date the figure arrives; don't fill the gap with a benchmark |
| 2 | "Is this already in my budget?" | Not addressed | [STATED: "or we'll count it twice"] | Add one line: what's in the 2027 budget is excluded |
| 3 | "Starting after May 2027 means the saving lands in 2028 at best." | Para 3: start after wave 2 | [INFERRED from: 55% target by 2028, Route 28 refresh p.4] | Show the phasing by quarter to 2028 |

SENSITIVITIES
- External benchmarks: the Keystone business case used them and Finance never accepted
  them; the CFO raised this unprompted. Keep them out. [Keystone lessons learned p.4;
  CFO interview notes]
- Contractors: 45% of the Change Delivery Office, mostly from two systems integrators;
  any change touches those contracts. [CFO interview notes]

SO WHAT FOR US
- Clear for Aldmere (faster app change, cost gap). Not yet clear for the CFO's area:
  what changes in the annual change-book funding process he runs? Add one line on
  funding teams rather than projects. [INFERRED from: CFO interview notes: change book]

QUESTIONS THEY WILL ASK
- How much, and when? — answer ready? No: needs contractor data (due 25 Nov)
- What happens to the change-book process? — answer ready? No
- What does it cost to set up? — answer ready? No [NO EVIDENCE in client files on
  set-up cost]

FIXES BEFORE IT GOES
1. State how the saving will be built from the change book, when the figure arrives,
   and the quarterly phasing to 2028 (fixes 1, 3)
2. One line excluding what's already in the 2027 budget (fix 2)
3. One line on moving from project funding to team funding (so what for the CFO)
```

The rest of the SME response adds: **CLIENT-SPECIFICITY 4/5** (the draft is grounded but lacks the number this reader judges it on); the sources above; one assumption (the CFO's finance business partner can supply contractor data on time); and a risk: presenting without a number risks the Board deferring the decision past 9 February.

## Why this works

- Every predicted reaction is labelled [STATED] or [INFERRED from: file]. The set-up cost question is marked [NO EVIDENCE] rather than invented.
- The objections are this CFO's, from his own words and targets, not "what CFOs usually think".
- The fixes are short and tied to the objections, so the EM can act on them before quality review.
