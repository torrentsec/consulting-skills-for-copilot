# Playbook: client-stakeholder-review

> Use when: Reads a deliverable as the client's own stakeholders would, using evidence from the client files. Covers one named stakeholder's likely objections, sensitivities and "so what for us" (CLIENT-REVIEW), or how each key stakeholder will react and what each needs to see (STAKEHOLDER-LENS). Use for "how will the CFO read this", "red-team this as the client", or MODE: CLIENT-REVIEW or STAKEHOLDER-LENS. Not for building a stakeholder map or comms plan (use client-and-stakeholder-management).

# Client stakeholder review

Before a deliverable reaches the client, read it the way the client will. This skill takes a draft and reads it as a named stakeholder would, or as each key stakeholder would. It draws on what those people have said, written and decided, as recorded in the client files. It predicts objections and sensitivities from evidence, not from stereotypes about job titles.

**Client files first.** The evidence is the client SharePoint site the team keeps for this engagement (start with the stakeholder table in the client dossier, then interview notes, minutes and papers) and any files the user attaches.

## Modes

| Mode | Use when | Output |
|---|---|---|
| CLIENT-REVIEW | A draft is nearly ready and someone asks "how will [stakeholder] read this?" | One stakeholder's review of the draft |
| STAKEHOLDER-LENS | A proposal or draft affects several people and the team needs to know who reacts how | A reaction table across key stakeholders |

## Workflow

1. **Name the reader(s).** CLIENT-REVIEW: one stakeholder, by role as named in the dossier. STAKEHOLDER-LENS: the key stakeholders for this decision (sponsor, decision-maker, co-signers, those affected, gatekeepers such as Risk or a works council), or the list in the request.
2. **Build an evidence card for each reader** using `references/stakeholder-evidence-card.md`: their stated priorities, what they've said about this topic, decisions they've made, what they're measured on, history they were part of, and the language they use. Cite every line. Where the files say nothing, write "No evidence" rather than filling the gap.
3. **Read the draft as that person, section by section.** For each section ask, using only the evidence card:
   - What do they look for first? (Usually their measure of success, or the thing they've said they fear.)
   - What will they object to, and on what grounds they've used before?
   - What's sensitive for them: history, a promise they made, their team, their budget?
   - What's missing that they'll ask for?
   - "So what for us?": would they see what this means for the client, for their area and for them?
4. **Separate evidence from inference.** Label each predicted reaction: **[STATED]** (they said or wrote it), **[INFERRED from: file]** (reasoned from their documented priorities or decisions) or **[NO EVIDENCE]** (a gap; don't guess a position).
5. **Recommend fixes to the draft**, most important first: what to add, cut, reword or pre-wire before the meeting. Tie each fix to an objection.
6. **Return the output** below. For a full stakeholder map or a comms plan, hand over to **client-and-stakeholder-management** (in the **base-communication-and-stakeholders** pack).

## Output: CLIENT-REVIEW

```
CLIENT REVIEW: [Draft] as read by [Stakeholder (role)]

THEIR LIKELY VERDICT
[One or two sentences, in the first person, as they might say it.] [STATED/INFERRED]

WHAT THEY LOOK FOR FIRST
- [ ] [evidence]

OBJECTIONS
| # | Objection (in their terms) | Where in the draft | Basis | Fix |
|---|---|---|---|---|
|   |   |   | [STATED: file] / [INFERRED from: file] |   |

SENSITIVITIES
- [Topic, why it's sensitive for them, how to handle it] [source]

SO WHAT FOR US
- [Is the implication for the client, their area and them clear? What's missing?]

QUESTIONS THEY WILL ASK
- [Question] — answer ready? [yes/no; where]

FIXES BEFORE IT GOES
1. [Most important change]
```

## Output: STAKEHOLDER-LENS

| Stakeholder (role) | Likely reaction | Basis | What they need to see | Risk if missed | Pre-wire (who, how) |
|---|---|---|---|---|---|

Then: **Coalitions and conflicts** (where one person's need conflicts with another's, with evidence), **Gaps** (stakeholders with no evidence; question and who to ask), and **Three changes to the draft** that would move the most important stakeholders.

**What good looks like:** `references/example-client-stakeholder-review.md` works one CLIENT-REVIEW request through this skill for a fictional bank. Open it when unsure of the depth or format.

## Rules

- **Evidence, not archetypes.** Never predict a reaction from the job title alone ("CFOs care about cost"). If the files say nothing about a person, say "No evidence" and give the question to ask.
- **Positions and interests, not personalities.** Write every review as if the stakeholder might read it. No speculation about motives, health, private life or relationships beyond what the files record about the work.
- **Quote only from records.** Use a stakeholder's words only from a file that records them (minutes, interview notes, their own papers), and name it.
- **First-person verdicts are labelled.** The "likely verdict" is a simulation; it's always marked [STATED] or [INFERRED], never presented as their words.
- **Keep it inside the team.** Stakeholder reviews are internal working documents. Say so, and follow the firm's confidentiality rules for personal data.

## Reference files

Open a file only when the step needs it.

| When | Read |
|---|---|
| Building the evidence card for each stakeholder; what counts as evidence; what not to record | `references/stakeholder-evidence-card.md` |
| A worked example of a CLIENT-REVIEW | `references/example-client-stakeholder-review.md` |
