---
name: elicitation-analysis
description: Analysis of a transcript of a meeting with the client or a stakeholder in BA-Lab. Proposes edits to the Product Context with ID, status and source, closes and opens questions, catches conflicts. Use when Dmytro provides a transcript (a file in elicitation/ or text in the chat) or writes "analyse the elicitation".
---

# Elicitation analysis

> English translation for reading. The lab and the skill test ran on the Ukrainian version: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Version 0.4 (09.12). Built from the manual analysis of `elicitation/2026-12-08_wbs_review.md` (T1–T26), first run on `elicitation/2026-12-09_support_stuck_refunds.md`.

## When to call

- Dmytro provides a meeting transcript: as a file in `elicitation/` or as text in the chat.
- Dmytro answers open questions Q-xx directly in the chat. This is also elicitation, just a short one.

The skill only analyses what was said. Dialogue in rounds and preparing questions for a meeting is a separate skill (stage 3 of the plan).

## Input

1. Transcript. If it is in the chat, first save it to `elicitation/YYYY-MM-DD_<topic>.md`: questions numbered T1, T2… (T is used so it does not clash with open questions Q-xx), answers retold in your own words without changing the meaning. If there are real timecodes, they replace the numbers.
2. The whole `context/`: Product Context, WBS, Tech Context, Stakeholders, Project Context.

## Rules

1. **A source for every edit:** the transcript file and the question number or timecode. No source, no edit. The reference must point to one file unambiguously: if there are several transcripts on one date, add the topic ("PO transcript 09.12, T3", "support transcript 09.12, T3").
2. **Only what the client said.** Conclusions, generalisations and observations go in a separate `[AI ASSUMPTION]` block, not into the rules.
3. **An ambiguous statement is a question, not a rule.** If a phrase can be read two ways, write down both readings and ask a question.
4. **Do not extend what was said.** If the client spoke about a specific case, the rule covers only that case. Propose a generalisation as an assumption with a question.
5. **An AI draft is not a source.** If the transcript contradicts the WBS or another Claude draft, fix the draft and mark it precisely: "refuted" or "partly confirmed", without exaggeration.
6. **The client's language.** If the client names a role, entity or process differently from the context, rename it in the context to the client's name and leave a note about the old one. **Do not name a new role, entity or process yourself if the client gave it no name:** describe it in the client's words and ask who it is or what it is called. (Lesson from the first run: Claude invented the role "Manager with access to transactions", and the client called it "general manager".)
7. **The client does not know** is a normal answer. Redirect the question to whoever knows (from `stakeholders.md`), status `postponed`, do not invent an answer.
8. **Check the links:** entities in the Product Context and Tech Context match; a new rule does not contradict an old one; closed questions are marked with a reference to the rule.
9. **IDs are not reused.** New IDs continue the numbering. A changed rule keeps its ID and gets a new source.
10. **Do not apply without consent.** First show the analysis, apply after "yes" or "apply".

## Output format

1. **What I heard.** 2–4 lines: the main points of the transcript.
2. **Edits.** Table: section, ID, was, now, source. For a new row "was" is empty.
3. **Closed questions.** Q-xx → which rule closes it.
4. **New questions.** ID, question, what it blocks, addressee. Most blocking at the top. One question = one decision.
5. **Conflicts.** With the context or inside the transcript. If there are none, say so.
6. **`[AI ASSUMPTION]`.** Observations and risks the client did not mention.
7. **One next question** to the client: the most blocking one.

After "yes": apply the edits, bump the Product Context version, update the source map (section 10), make a commit with the IDs in the message.

## Examples from the manual analysis

**A direct answer becomes a rule.**
T6: "a 15% fee is withheld, it can be arranged through support or the personal account".
→ BR-05 (15%), FR-02 (two channels). Source: transcript 08.12, T6.

**An ambiguous phrase becomes a question.**
T16: "when a trip is cancelled, the costs stay with the service".
→ Not a rule about money, but Q-17: are "costs" the money for the passenger or operating costs? Answer T19: operations, advertising, transaction fee.

**A specific case is not generalised on its own.**
T25: about tickets from a partner "it is a reversal of the transaction".
→ FR-11 only for partners + `[AI ASSUMPTION]` "probably the same for all refunds" + Q-22. Generalised only after T26.

**The client does not know.**
T21: "this is standard accounting, I am not an expert".
→ Q-19 redirected to Accounting, status `postponed`.

**The client's language.**
T22: "carrier curator".
→ The role "Partner manager" from the draft was renamed everywhere.
