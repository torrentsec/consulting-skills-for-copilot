# Working with the Client SME: who calls it, when, and the handoff contract

The Client SME is the team's single source of client facts. Everyone who produces something for the client works with it as they go: consultants directly, the engagement manager (EM) agent for itself and for the specialist agents it briefs, and standalone specialist agents where they're connected to it. This page sets out who calls it and when, and the request and response format every caller uses. The format is simple enough for an agent to fill in from its instructions alone, and for a consultant to type by hand.

The contract extends the EM's existing brief and return contract (`skills/core/engagement-manager/references/handoff-brief.md`) with two additions: a **MODE**, which tells the Client SME which job to do, and a **client-specificity score**, which tells the EM how far the output is grounded in the client's own evidence.

- Recipe for the Client SME agent: [`copilot/agents/client-sme.md`](../copilot/agents/client-sme.md)
- Set-up guide: [`docs/client-sme-setup.md`](client-sme-setup.md)

---

## 1. Who calls it, and when

### Consultants: the working rhythm

| When | Mode | Ask |
|---|---|---|
| Before drafting anything, or before a client meeting | BRIEF | "Brief me on the client's position on [topic] for [deliverable or meeting]." |
| While writing | GLOSSARY, or a direct question | "What does the client call [thing]? Which words should I avoid?" |
| Before sharing a draft with the team or the EM | CONTEXTUALISE | "Make this specific to the client." Aim for 4/5 or higher. |
| Before anything goes to the client | CLIENT-REVIEW or STAKEHOLDER-LENS | "How will the [role] read this?" |
| After a client meeting | GAP-CHECK | Upload the notes to the site first, then: "What don't we know yet for [next deliverable]?" |

### The engagement manager

| Point in the EM workflow | Mode | What the EM gets |
|---|---|---|
| Framing the engagement (step 1) | BRIEF; GAP-CHECK on a new engagement | The client context for the question, so the issue tree and Day 1 answer start from the client's reality |
| Briefing specialists (step 5) | BRIEF or GLOSSARY, scoped to the workstream | The CLIENT CONTEXT section of each brief |
| Checking specialist returns (step 6) | BRIEF on the return's CLIENT CHECKS; CONTEXTUALISE on client-facing text | Client claims confirmed, corrected or marked not in the files |
| Integrating (step 7) | CONTEXTUALISE | The integrated draft in the client's language, with the client's examples, metrics and constraints |
| Before quality review (step 8) | CLIENT-REVIEW, STAKEHOLDER-LENS | How named stakeholders will read the draft |
| Before each steerco | GAP-CHECK | Questions for the client, by person |

### Specialist agents

Specialist agents connected to the EM **can't call the Client SME themselves**. Copilot Studio doesn't support chaining connected agents. So client context flows through the EM:

1. **In:** the EM's brief carries a CLIENT CONTEXT section: the client facts, terms and constraints the question depends on, each with the SME request ID and client file.
2. **While working:** the specialist uses only those client facts. Anything else it assumes about the client is labelled `[ASSUMPTION]`.
3. **Out:** its return adds CLIENT FACTS USED and CLIENT CHECKS (its client assumptions and questions for the SME).
4. **Check:** the EM sends the CLIENT CHECKS to the Client SME, which marks each claim Confirmed, Corrected or Not in the client files. Corrections that change the answer go back to the specialist once.

A specialist agent used **on its own** (not connected to an EM) can have the Client SME as its own connected agent and call it directly, with the same modes as a consultant.

### Reviewer agent

The reviewer gets the SME's score and CLIENT-REVIEW with the draft, through the EM. It doesn't call the Client SME itself; it checks that client facts carry citations.

One request, one mode. For two modes, send two requests.

---

## 2. The request (any caller → Client SME)

Fill every required field. Write "n/a" rather than leaving a field out.

```
SME REQUEST: [ID, e.g. WS2-SME-1]
FROM: [Consultant (role) | Engagement manager | EM for WS-n (specialist) | specialist agent name]
MODE: [BRIEF | CONTEXTUALISE | CLIENT-REVIEW | STAKEHOLDER-LENS | GAP-CHECK | GLOSSARY]
ARTEFACT: [The topic (BRIEF, GLOSSARY, GAP-CHECK), or the draft itself pasted
          below / its file name (CONTEXTUALISE, CLIENT-REVIEW, STAKEHOLDER-LENS)]
AUDIENCE: [Who at the client will read or hear the deliverable]
STAKEHOLDER: [Named role(s) to read as (CLIENT-REVIEW); "all key" or a list
             (STAKEHOLDER-LENS); n/a otherwise]
OBJECTIVE: [What the deliverable must achieve, or the decision it supports]
CONSTRAINTS: [Optional: length, format, sections not to change, assumption IDs
             from the engagement log to keep]
DUE: [Optional]

[Draft text, if the mode works on a draft]
```

| Field | Required | Notes |
|---|---|---|
| FROM | Yes | Who is asking. When the EM brokers for a specialist, "EM for WS-n". |
| MODE | Yes | One of the six. If missing, the Client SME picks the closest and says so. |
| ARTEFACT | Yes | Paste the draft text when you can. A file name works only if the Client SME can open the file. |
| AUDIENCE | Yes | Drives language and the "so what". |
| STAKEHOLDER | For CLIENT-REVIEW and STAKEHOLDER-LENS | Use roles as named in the client dossier. |
| OBJECTIVE | Yes | Phrase it as the decision or outcome, not the activity. |
| CONSTRAINTS | No | For example "keep the six-page limit", "don't change the numbers in section 3; they're from the assumptions register [A1–A4]". |
| DUE | No | |

### What each mode needs in ARTEFACT

| Mode | ARTEFACT holds | Example |
|---|---|---|
| BRIEF | The topic | "Client context for moving Retail change to product teams" |
| CONTEXTUALISE | The draft | A pasted executive summary |
| CLIENT-REVIEW | The draft | A pasted options paper |
| STAKEHOLDER-LENS | The draft or the proposal in one paragraph | "Proposal: three journey teams from June 2027" |
| GAP-CHECK | The topic or the deliverable coming up | "Options paper for the Route 28 Board on 19 January" |
| GLOSSARY | The scope | "Everyday Bank and change delivery" |

---

## 3. The response (Client SME → caller)

Every response uses these headings, in this order.

```
SME RESPONSE: [ID]   MODE: [mode]   Client files as at: [newest file date used]

OUTPUT
[The deliverable for the mode: the brief, the rewritten draft, the review, the
stakeholder table, the gap list or the glossary.]

CLIENT-SPECIFICITY: [n]/5
- [Why this score, in two to four bullets]
- [For CONTEXTUALISE, CLIENT-REVIEW and STAKEHOLDER-LENS: the draft as received
  scored [n]/5]
- To reach [n+1]: [what evidence or change would raise it]

SOURCES CITED
- [Client file name, date, section]: [what it supported]

ASSUMPTIONS
- [ASSUMPTION] [statement] — basis: [why it's reasonable] — confirm with: [role]

OPEN QUESTIONS FOR THE CLIENT
- [Question] — ask: [role] — matters because: [effect on the work]

RISKS AND SENSITIVITIES
- [Risk: political, regulatory, people, history, language] — [what to do about it]
- Needs review by: [Risk / Legal / Compliance / HR / works council / none]
```

### The client-specificity score

The score says how far the output is grounded in **this** client's evidence. It isn't a quality score: a well-written generic paragraph still scores 1.

| Score | Label | Test |
|---|---|---|
| 1 | Generic | Would be true of almost any organisation. |
| 2 | Sector | True of most clients in the sector; nothing only this client would recognise. |
| 3 | Client-named | Uses the client's name and terms, but the substance could be swapped to a competitor; few cited client facts. |
| 4 | Client-grounded | Built on the client's own facts, numbers, stakeholders and constraints, each cited to a client file. |
| 5 | Client-decisive | Grounded, and the client's history, politics or constraints change the recommendation or how it is landed. A competitor would need a different answer. |

**The bar:** client-facing work should score **4 or higher** before release; below 4, say why (usually the evidence isn't in the client files yet). Aim for **5** in recommendations and executive summaries, but don't force it: a 5 must come from real client history or constraints, never from invented angles. Internal working notes have no bar.

The quickest test is the **swap test**: replace the client's name with a competitor's. Every sentence that still reads as true is generic.

### How callers use the response

- **Output:** use it as an input to the draft (EM, consultant or specialist). It isn't client-ready until the EM's own checks and **quality-review** have run.
- **Score:** don't send a client-facing deliverable that scores below 4 without telling the user why (for example, the client files don't yet hold the evidence).
- **Sources:** keep the citations in the engagement log, so a reviewer can check them. In the client deliverable, cite the client's own documents the way the firm normally does.
- **Assumptions:** add them to the engagement log's assumptions register with status *Proposed* until the client confirms.
- **Open questions:** add them to the engagement log's open questions, with an owner.
- **Risks:** carry review flags into **Needs human review**.

The response maps onto the EM's return contract: OUTPUT is the ANSWER and KEY FINDINGS; ASSUMPTIONS is ASSUMPTIONS USED; OPEN QUESTIONS and the score are CONFIDENCE AND GAPS; RISKS AND SENSITIVITIES is FLAGS.

---

## 4. Rules for every caller

- **The Client SME doesn't ask questions mid-request.** It states its assumption and lists the question under OPEN QUESTIONS.
- **Nobody forwards the client files.** The Client SME owns the client site. Specialists connected to the EM get the client facts they need through the EM's brief, taken from the SME's response.
- **Client facts have one source.** Across the team, client facts come from the Client SME (or the client files it cites) or from the user. Anything else is `[ASSUMPTION]` until the SME confirms it.
- **Client facts come only from client files.** If the EM's draft contains a client "fact" the Client SME can't find in the files, the SME flags it rather than repeating it.
- **One client per Client SME agent.** Never send one client's material to another client's SME.

---

## 5. Example: the EM checks a specialist's client claims [ILLUSTRATIVE]

The operating-model specialist's return for WS2 lists:

```
CLIENT CHECKS
- [ASSUMPTION] Change Delivery Office contractors are about 30% of headcount
- [ASSUMPTION] Team changes can start in Q1 2027
- Question: does the client already use "product teams" as a term?
```

The EM sends them to the Client SME:

```
SME REQUEST: WS2-SME-4
FROM: EM for WS2 (operating-model specialist)
MODE: BRIEF
ARTEFACT: Confirm or correct these client claims: [the three CLIENT CHECKS above]
AUDIENCE: Engagement team
STAKEHOLDER: n/a
OBJECTIVE: Accept the WS2 return only with confirmed client facts
```

The OUTPUT of the response:

```
| Claim | Verdict | Client fact | Source |
|---|---|---|---|
| Contractors ~30% | Corrected | ~45% of ~410 people, mostly from two systems integrators | 2026-11-04 CFO interview notes |
| Start in Q1 2027 | Corrected | Not before One Aldmere wave 2 (May 2027) and its four-week freeze | 2026-11-06 COO pre-meet notes; Route 28 governance |
| "Product teams" | Corrected | The client says "journey teams"; avoid "squads" | 2026-10 CDO 2027 plan, p.2 |
```

All three corrections change the specialist's cost and phasing, so the EM sends the return back once with the corrected facts (round 2).

## 6. Example exchange [ILLUSTRATIVE]

A short GLOSSARY example; the full worked examples are in the skills `client-context-brief` (BRIEF) and `client-contextualiser` (CONTEXTUALISE), for a fictional bank.

```
SME REQUEST: WS2-SME-3
FROM: Engagement manager
MODE: GLOSSARY
ARTEFACT: Everyday Bank and change delivery
AUDIENCE: Engagement team and specialist agents
STAKEHOLDER: n/a
OBJECTIVE: Specialists write in Aldmere's language from the first draft
CONSTRAINTS: Ten terms at most, plus words to avoid
DUE: Before WS2 briefs go out
```

```
SME RESPONSE: WS2-SME-3   MODE: GLOSSARY   Client files as at: 2026-11-12

OUTPUT
| Client term | Meaning here | Use instead of | Source |
|---|---|---|---|
| Change book | Annual portfolio of ~120 funded change projects | "project portfolio" | 2026-11-04 CFO interview notes |
| Journey teams | The CDO's term for persistent product teams | "squads", "product teams" | 2026-10 CDO 2027 plan, p.2 |
| ... | | | |

Words to avoid
| Avoid | Why | Say instead | Source |
|---|---|---|---|
| "Squads" | Keystone vocabulary; "we know how that ended" | "journey teams" | 2026-10 CDO 2027 plan, p.2 |
| "Transformation" | Means redundancies to branch staff | name the change | 2026-11-12 Head of Branches interview notes |

CLIENT-SPECIFICITY: 5/5
- Every term is drawn from client files and cited
- Words to avoid are tied to the client's own history (Keystone, Fit for Future)

SOURCES CITED
- 2026-11-04 CFO interview notes: change book
- 2026-10 CDO 2027 plan, p.2: journey teams; reason to avoid "squads"
- 2026-11-12 Head of Branches interview notes: "transformation"

ASSUMPTIONS
- none

OPEN QUESTIONS FOR THE CLIENT
- Does Business Banking use "journey teams" too, or only Retail? — ask: CDO

RISKS AND SENSITIVITIES
- Using "squads" in any paper to the Route 28 Board would invite the Keystone
  comparison. Search drafts for it before release.
- Needs review by: none
```
