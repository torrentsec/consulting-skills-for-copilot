# Quality review checklist

> Last reviewed: 2026-12. Method only; no dated facts.

> The full check a reviewer runs before a deliverable leaves the team, the severity scale, and the release levels. For **quality-review** and the engagement manager's final QA.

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
