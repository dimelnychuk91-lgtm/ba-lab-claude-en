---
name: elicitation-analysis
description: Analysis of a meeting transcript with a client or stakeholder in BA-Lab. Proposes edits to Product Context with ID, status and source, closes and opens questions, catches conflicts. Use when Dmytro gives a transcript (a file in elicitation/ or text in the chat) or writes "analyse the elicitation".
---

# Elicitation analysis

> English translation for reading. The lab and the skill test ran on the Ukrainian version: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Version 0.4 (09.12). Built from the manual analysis of `elicitation/2026-12-08_wbs_review.md` (T1–T26), first run on `elicitation/2026-12-09_support_stuck_refunds.md`.

## When to call

- Dmytro gives a meeting transcript: as a file in `elicitation/` or as text in the chat.
- Dmytro answers open questions Q-xx right in the chat. This is elicitation too, just a short one.

The skill only analyses what was said. Dialogue in rounds and preparing questions for a meeting is a separate skill (stage 3 of the plan).

## Input

1. The transcript. If it is in the chat, first save it to `elicitation/YYYY-MM-DD_<topic>.md`: questions numbered T1, T2… (not Q, so they do not clash with open questions Q-xx), answers restated in your own words without changing the meaning. If there are real timecodes, use them instead of numbers.
2. All of `context/`: Product Context, WBS, Tech Context, Stakeholders, Project Context.

## Rules

1. **A source for every edit:** the transcript file and the question number or timecode. No source, no edit. The reference must point to the file unambiguously: if there are several transcripts for one date, add the topic ("PO transcript 09.12, T3", "support transcript 09.12, T3").
2. **Only what the client said.** Conclusions, generalisations and observations go into a separate `[AI ASSUMPTION]` block, not into the rules.
3. **An ambiguous phrase is a question, not a rule.** If a phrase can be read two ways, write down both readings and ask a question.
4. **Do not extend what was said.** If the client spoke about a specific case, the rule applies only to that case. Propose a generalisation as an assumption with a question.
5. **An AI draft is not a source.** If the transcript contradicts the WBS or another Claude draft, fix the draft and mark it precisely: "refuted" or "partly confirmed", no overstatement.
6. **The client's language.** If the client names a role, entity or process differently from the context, rename it in the context to their name and leave a note about the old one. **Do not name a new role, entity or process yourself if the client gave it no name:** describe it in the client's words and ask who this is or what it is called. (Lesson of the first run: the role "Manager with access to transactions" was invented by Claude, and the client called it "general manager".)
7. **The client does not know** is a normal answer. Redirect the question to whoever knows (from `stakeholders.md`), status `postponed`, do not invent an answer.
8. **Check the links:** entities in Product Context and Tech Context match; a new rule does not contradict an old one; closed questions are marked with a reference to the rule.
9. **IDs are not reused.** New IDs continue the numbering. A changed rule keeps its ID and gets a new source.
10. **Do not apply without consent.** First show the analysis, apply after "yes" or "apply".

## Output format

1. **What I heard.** 2–4 lines: the main points of the transcript.
2. **Edits.** Table: section, ID, was, now, source. For a new row "was" is empty.
3. **Closed questions.** Q-xx → which rule closes it.
4. **New questions.** ID, question, what it blocks, addressee. Most blocking on top. One question = one decision.
5. **Conflicts.** With the context or within the transcript. If there are none, say so.
6. **`[AI ASSUMPTION]`.** Observations and risks the client did not mention.
7. **One next question** for the client: the most blocking one.

After "yes": apply the edits, raise the Product Context version, update the source map (section 10), make a commit with the ID in the message.

## Examples from the manual analysis

**A direct answer becomes a rule.**
T6: "a 15% commission is withheld, it can be done through support or the personal account".
→ BR-05 (15%), FR-02 (two channels). Source: transcript 08.12, T6.

**An ambiguous phrase becomes a question.**
T16: "when a trip is cancelled, the costs stay with the service".
→ Not a rule about money, but Q-17: are the "costs" money to the passenger or operating costs? Answer in T19: operations, advertising, transaction fee.

**A specific case is not generalised by itself.**
T25: about partner tickets, "it is a reversal of the transaction".
→ FR-11 for partners only + `[AI ASSUMPTION]` "probably the same for all refunds" + Q-22. Generalised only after T26.

**The client does not know.**
T21: "it is standard accounting, I am not an expert".
→ Q-19 redirected to Accounting, status `postponed`.

**The client's language.**
T22: "carrier curator".
→ The role "Partner manager" from the draft was renamed everywhere.
