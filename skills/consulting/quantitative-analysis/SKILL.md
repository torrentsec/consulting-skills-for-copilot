---
name: quantitative-analysis
description: Quantitative and qualitative analysis for consulting work, covering market sizing, unit economics, financial diagnostics, statistics, NPV, interview coding and themes, SQL, process mining and quantitative risk. Use when the user needs numbers worked out, a market sized, a model or analysis designed, survey or interview data analysed, or an estimate sanity-checked. Not for chart design (use executive-communication) or framing the problem (use problem-solving-and-structuring).
---

# Quantitative analysis

Get to a defensible number fast, show the working, and sanity-check everything.

**Firm material first.** Search the connected knowledge sources for your firm's own methods, templates and prior work on this topic, cite what you use, and use this skill's material only to fill gaps (full method: **knowledge-base-first**). If the user has supplied data, analyse that data rather than estimating.

## Workflow
1. **Restate the question as a number**: what exactly is being estimated or tested, for what decision, at what precision.
2. **Choose the method**: top-down, bottom-up, supply-side, or two methods reconciled (`references/guesstimation.md`, `references/commercial-dd-market-sizing-shortcuts.md`).
3. **Lay out the equation spine** before plugging in numbers; state every assumption with its source or label it `[ILLUSTRATIVE]`.
4. **Calculate**: unit economics, price waterfalls and break-even in `references/quantitative-toolkit.md`; data QA and financial diagnostics in `references/quantitative-analysis.md`; statistics and NPV/IRR in `references/stats-and-capital-budgeting-primer.md`.
5. **Sanity-check**: compare against a benchmark or a second method; show the range and the sensitivities that matter most.
6. **Qualitative data**: code transcripts, validate themes, count frequency vs intensity (`references/qualitative-analysis.md`).
7. **Answer the "so what"**: what the number means for the decision.

## Output
Lead with the number and what it means for the decision. Then the equation spine; an assumptions table (assumption | value | source or `[ILLUSTRATIVE]` | sensitivity); the calculation; a cross-check by a second method; and a low/base/high range. If the user wants a model, lay it out as an Excel-ready table: inputs, calculations and outputs on separate blocks, with every input labelled.

**What good looks like:** `references/example-quantitative-analysis.md` works one typical request through this skill. Open it when unsure of the depth or format to aim for.

## Rules
- Show the equation before the numbers, and units on every figure.
- Give a range (low/base/high) and the two or three sensitivities that move it most.
- Cross-check every headline number by a second method or benchmark, and say how far apart they are.
- Analyse the user's data when they supply it; never replace it with estimates.

## Reference files

Open a file only when the task needs it.

| When | Read |
|---|---|
| Financial modeling, data analysis, quantitative work | `references/tools-and-analysis.md` |
| Back-of-envelope sizing, unit economics, price waterfall | `references/quantitative-toolkit.md` |
| Data QA protocol, Excel tools, financial diagnostics | `references/quantitative-analysis.md` |
| Coding transcripts, theme validation, affinity mapping | `references/qualitative-analysis.md` |
| Business statistics (central tendency, dispersion, distributions, hypothesis tests, z/t/χ²), reading an A/B test readout, sample size; capital budgeting (TVM, NPV, IRR, PI, payback, when they conflict), balance-sheet/cash-flow quick read | `references/stats-and-capital-budgeting-primer.md` |
| Market sizing, Fermi estimation, guesstimate | `references/guesstimation.md` |
| Fast market sizing for commercial DD: three-source triangulation, five sanity checks, uncertainty language | `references/commercial-dd-market-sizing-shortcuts.md` |
| SQL for product/analyst questions — joins, GROUP BY/HAVING, PM-lens queries | `references/sql-for-pm-analysts.md` |
| Process mining: event logs, conformance checking, tool landscape, quantifying the financial impact | `references/process-mining-operational-intelligence.md` |
| Enterprise and quantitative risk: ISO 31000/COSO, risk taxonomy, Monte Carlo (P10/P50/P90), VaR/CVaR, stress testing | `references/erm-quantitative-risk.md` |
| A worked example of good output | `references/example-quantitative-analysis.md` |
