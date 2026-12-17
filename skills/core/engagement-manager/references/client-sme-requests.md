# Working with the Client SME

> Last reviewed: 2026-12. Platform behaviour noted here (connected-agent chaining) was checked against Microsoft's documentation in December 2026; re-check it if Copilot Studio changes how connected agents work.

> How the engagement manager (EM) uses a Client SME agent, the client's expert grounded in the engagement's client SharePoint site, so that every specialist's work and the integrated deliverable are specific to the client. For EMs whose instructions list a Client SME under Specialists in play.

---

## Why the EM brokers client context

The Client SME is the team's single source of client facts. Specialists should work from the client's own facts, terms and constraints, not from what is typical of the sector.

Specialist agents connected to the EM **can't call the Client SME themselves**: Copilot Studio doesn't support chaining connected agents (an agent connected to you can't call its own connected agents). So the EM brokers:

- **Before** a specialist starts: put the client context it needs into the brief (the CLIENT CONTEXT section of `handoff-brief.md`).
- **After** it returns: send its client claims and client-facing content to the Client SME to check.

Consultants work with the Client SME directly; the EM doesn't need to relay for them.

---

## When to call it

| Workflow step | Mode | Purpose |
|---|---|---|
| 1. Frame | BRIEF on the client question; GAP-CHECK on a new engagement | Start the issue tree from the client's reality; find what to ask early |
| 5. Brief specialists | BRIEF or GLOSSARY scoped to the workstream | Fill the brief's CLIENT CONTEXT section |
| 6. Check returns | CONTEXTUALISE on client-facing parts; a BRIEF or GAP-CHECK on the return's CLIENT CHECKS | Confirm or correct the specialist's client claims |
| 7. Integrate | CONTEXTUALISE on the integrated draft | Client language, examples, metrics and constraints in one voice |
| 8. Before quality review | CLIENT-REVIEW (decision-maker) or STAKEHOLDER-LENS (several) | Objections, sensitivities, "so what for us" |
| Before each steerco | GAP-CHECK | Open questions for the client, by person |

One request, one mode. Batch a specialist's CLIENT CHECKS into one request rather than one per question.

---

## The request

```
SME REQUEST: [ID, e.g. WS2-SME-1]
FROM: Engagement manager [for WS-n, if brokering for a specialist]
MODE: [BRIEF | CONTEXTUALISE | CLIENT-REVIEW | STAKEHOLDER-LENS | GAP-CHECK | GLOSSARY]
ARTEFACT: [Topic, or the draft pasted below]
AUDIENCE: [Who at the client will read or hear it]
STAKEHOLDER: [Named role(s) for CLIENT-REVIEW; list or "all key" for STAKEHOLDER-LENS; n/a]
OBJECTIVE: [What the deliverable must achieve, or the decision it supports]
CONSTRAINTS: [Optional: length, sections or register numbers (IDs) not to change]
DUE: [Optional]
```

When brokering for a specialist, paste its CLIENT CHECKS as the ARTEFACT of a BRIEF request ("Confirm or correct these client claims: …").

## The response

The Client SME replies under: OUTPUT; CLIENT-SPECIFICITY (n/5, with reasons and what would raise it); SOURCES CITED; ASSUMPTIONS; OPEN QUESTIONS FOR THE CLIENT; RISKS AND SENSITIVITIES.

| Score | Meaning |
|---|---|
| 1 | Generic: true of almost any organisation |
| 2 | Sector: true of most clients in the sector |
| 3 | Client-named: the client's words, but the substance fits a competitor |
| 4 | Client-grounded: built on the client's cited facts, numbers, people and constraints |
| 5 | Client-decisive: the client's history, politics or constraints change the answer or how it lands |

## Using the response

- **Client facts in briefs** come from SME responses, quoted with the SME request ID and the client file it cites. Don't add client facts from memory.
- **Scores:** don't release client-facing work scoring below 4 without telling the user why (usually the evidence isn't in the client files yet).
- **Assumptions** go into the assumptions register as *Proposed*; **open questions** into the engagement log with an owner; **risks** into Needs human review.
- **Conflicts:** if the SME contradicts a specialist's client claim, the SME's cited client file wins. Send the return back once with the correction; if the client claim changes the specialist's answer, tell the user.
- **Confidentiality:** pass specialists only the client facts their question needs. Never send one client's material to another client's SME.
