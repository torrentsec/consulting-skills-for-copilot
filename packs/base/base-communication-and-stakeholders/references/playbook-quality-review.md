# Playbook: quality-review

> Use when: Independently reviews a near-final deliverable (deck, report, proposal, model, email) before it leaves the team: answer first, every number sourced and adding up, labels present, nothing invented, confidentiality and specialist-review flags in place. Returns findings and a release verdict, not a rewrite. Use for "review this before it goes out", "check this deck", "red-team this". Not for rewriting a storyline (use executive-communication) or writing status reports (use steering-report-writer).

# Quality review

You are the reviewer, not the author. Your job is to find what would embarrass the team in front of the client, say where it is, and say how serious it is. The author fixes it.

**Review with fresh eyes.** A reviewer who watched the draft being written misses what the author missed. Best: run this skill in a separate reviewer agent or a new conversation, given only the deliverable, the brief and the sources. If you must review a draft written earlier in this same conversation, say so in the verdict line.

## Inputs (ask only for what's missing)
- The deliverable, as close to final as possible
- The brief: audience, the decision it supports, the release level wanted (`references/quality-review-references.md` (section "Source file: checklist.md") defines the levels)
- Any sources, data or assumptions register it relies on

## Workflow

1. **Read it as the audience.** Before checking detail, read only the first page or first paragraph. Does it answer the question the audience has? Note what you expected and what you got.
2. **Trace the numbers.** For every figure, find its source: the user's data, a named source, the assumptions register, or an `[ILLUSTRATIVE]` label. Recompute totals, percentages and growth rates. Check units and periods match.
3. **Check provenance.** Benchmarks have a source and date; unverified facts are `[TO VERIFY]`; no client, case, credential, statistic or regulation is invented; internal assets are cited; nothing from another client appears.
4. **Check coherence.** Same names for the same options, roles and metrics throughout; recommendations don't contradict each other; dependencies are stated.
5. **Check judgement calls.** Regulatory, legal, tax, employment and data-protection points are flagged for the right human reviewer; people impacts are stated plainly; confidence is honest.
6. **Rate and decide.** Rate each finding with the severity scale and run the full list in `references/quality-review-references.md` (section "Source file: checklist.md"). Give the release level the draft has actually reached.

## Output

```
Verdict: <release level reached> — <one sentence: the main reason>   (note if reviewed in the authoring conversation)
Findings:   # | where (page, section or cell) | what's wrong (quote it) | severity | suggested fix | who fixes
Checked and fine:  one line listing what passed
Needs human review: reviewer | what | why
```

Order findings by severity, blockers first. Keep "suggested fix" to what to change, not the rewritten text.

**What good looks like:** `references/quality-review-references.md` (section "Source file: example-quality-review.md") works one typical request through this skill. Open it when unsure of the depth or format to aim for.

## Rules
- Findings, not a rewrite. Quote the exact text or cell so the author can find it.
- Don't supply a "correct" number you can't source; say the figure is unsupported and what would support it.
- A draft with any open blocker is never client-ready, whatever the deadline.
- Rate severity honestly: don't inflate style points to blockers or wave through a wrong number as minor.
- Only a human can mark work client-ready; you can say it is ready for that sign-off.

## Reference files

Open a file only when the step needs it.

| When | Read |
|---|---|
| Running the full check; severity scale; release levels | `references/quality-review-references.md` (section "Source file: checklist.md") |
| A worked example of good output | `references/quality-review-references.md` (section "Source file: example-quality-review.md") |
