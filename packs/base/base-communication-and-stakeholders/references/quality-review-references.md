# Bundled reference files from the quality-review skill

## Contents

This file combines several reference files. Find the section you need in the table, then go to its heading ("Source file: <name>.md") and read only that section.

| Section | Use it for |
|---|---|
| Source file: checklist.md | Running the full check; severity scale; release levels |
| Source file: example-quality-review.md | A worked example of good output |

---

# Source file: checklist.md

# Quality review checklist

> Last reviewed: 2026-12. Method only; no dated facts.

> The full check a reviewer runs before a deliverable leaves the team, the severity scale, and the release levels. For **quality-review** (`references/playbook-quality-review.md`) and the engagement manager's final QA.

---

## Severity scale

| Severity | Meaning | Release effect |
|---|---|---|
| Blocker | Wrong or unsupported number in the answer, invented content, another client's details, a missing legal or regulatory flag, or an answer to the wrong question | Can't go to the client until fixed |
| Major | Weakens the argument or invites a challenge the team can't answer: missing source, inconsistent names, unstated dependency, buried answer | Fix before client release, or the partner accepts it explicitly |
| Minor | Style, wording, formatting, a label missing on an obviously illustrative figure | Fix if time allows |

## Checklist

Fix or flag every "no".

### The answer
- [ ] The first sentence answers the audience's question.
- [ ] The recommendation is specific: what, who, by when, what it costs, what it delivers.
- [ ] The "so what" of every page is in its title.
- [ ] Options show their trade-offs, not just their benefits.

### The evidence
- [ ] Every number traces to the user's data, an assumptions register or a named source.
- [ ] Totals add up; percentages and growth rates recompute; units and periods are consistent.
- [ ] Example figures are labelled `[ILLUSTRATIVE]`; unverified facts `[TO VERIFY]`.
- [ ] No invented clients, credentials, case studies, statistics or regulations.
- [ ] Benchmarks have a source and a date.

### Coherence
- [ ] Sections don't contradict each other, or the contradiction is shown as a choice.
- [ ] The same option, role and metric names are used throughout.
- [ ] Dependencies between recommendations are stated (B only works if A happens first).
- [ ] The implementation path matches the design that was chosen.

### Risk and judgement
- [ ] Regulatory, legal, employment, tax and data-protection points are flagged for the right reviewer.
- [ ] People impacts (roles affected, consultation duties) are stated plainly.
- [ ] Confidence is stated honestly; nothing partial is presented as complete.

### Client and confidentiality
- [ ] No other client's name or detail appears.
- [ ] Internal assets used are cited; confidentiality of reused credentials checked.
- [ ] Language suits the audience (board, sponsor, working team).

---

## Release levels

State which level a draft has reached.

| Level | Meaning | Who can see it |
|---|---|---|
| Working draft | Not yet reviewed, or open blockers | Engagement team only |
| Reviewed draft | No blockers; majors fixed or accepted; human-review items open | Engagement team, partner |
| Client-ready | Reviewed, and every human-review item closed by a person | Client |

---

# Source file: example-quality-review.md

# Worked example: reviewing a steerco pack before release

> Last reviewed: 2026-12. Written for this suite as a model of good output, not taken from a real engagement. Every figure, name and quote is [ILLUSTRATIVE].

**Request:** "Review this five-page steerco pack before it goes to the sponsor tomorrow. It recommends funding wave 2 of the finance transformation." (Pack, benefits register and last month's report attached. Reviewed in a new conversation, given only those files.)

## Output

**Verdict: Working draft — the headline savings figure doesn't reconcile with the benefits register, so the funding ask rests on an unsupported number.**

| # | Where | What's wrong | Severity | Suggested fix | Who fixes |
|---|---|---|---|---|---|
| 1 | p1 headline | "Wave 1 delivered £4.2m of savings": the benefits register totals £3.1m locked with Finance plus £1.1m "forecast" | Blocker | Report £3.1m delivered and £1.1m forecast separately | Programme lead |
| 2 | p3 table | Wave 2 payback "14 months" doesn't recompute: £2.4m cost ÷ £1.5m a year is about 19 months | Blocker | Recompute, or state the extra benefit that gets it to 14 | Analyst |
| 3 | p4 | "In line with industry benchmarks of 20–25%" has no source or date | Major | Cite the source and year, or drop the claim | Engagement manager |
| 4 | p2 and p5 | Same workstream called "Record to Report" and "R2R close" | Minor | Use one name | Analyst |
| 5 | p5 | Wave 2 moves 40 roles to the shared-service centre; no mention of consultation | Major | Add the consultation step and flag for HR | Engagement manager |

**Checked and fine:** answer on page 1; decision, owner and date stated; RAG matches the milestone evidence; no other client named; trend arrows match last month's report.

| Needs human review | What | Why |
|---|---|---|
| HR business partner | Role moves on p5 | Possible collective-consultation duty |

## Why this is good
- It reads page 1 first and judges the pack on whether the sponsor can trust the ask.
- Each finding quotes the text and gives the page, so the author can find it in seconds.
- It recomputes the payback rather than taking it on trust, but doesn't invent a "right" benefit figure.
- Severity drives the verdict: two blockers mean working draft, whatever the deadline.
- It lists what passed, so the author knows what not to touch.
