---
name: elicitation-prep
description: Preparing questions for the next meeting with the client or a stakeholder in BA-Lab. Looks for gaps, conflicts and uncovered stories in context/, sorts questions by what they block, with an addressee. Use when Dmytro writes "what to ask next", "prepare questions for the meeting with …" or before a new elicitation.
---

# Elicitation preparation

> English translation for reading. The lab and the skill test ran on the Ukrainian version: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Version 0.1 (09.12). Built from the manual questions in `elicitation/2026-12-08_wbs_review.md` and `elicitation/2026-12-09_support_stuck_refunds.md`.

## When to call

- Before a meeting with a specific stakeholder.
- When the open questions have run out, but the context is not yet ready for decomposition and AC.

The skill only prepares questions. The answers are analysed by `elicitation-analysis`.

## Input

1. The whole `context/`: Product Context, WBS, Tech Context, Stakeholders, Project Context.
2. From Dmytro, if given: who the meeting is with, the topic or epic, how much time. If not stated, pick the addressee with the most blocking questions and say why.

## Where to take questions from (in order)

1. **Open and postponed Q-xx.**
2. **Conflicts and `[AI ASSUMPTION]`** in the context: every assumption must either become a rule or disappear.
3. **Uncovered WBS stories:** a story that no BR/FR rule refers to.
4. **TBD in the structure:** cells of the permission matrix, states without a "from" or "to" transition, entities without a key, integrations without a data set.
5. **Names introduced by Claude, not by the client:** entities, roles, statuses without a source in a transcript.
6. **Rule boundaries:** what is exactly on the boundary (exactly 1 hour before), what is after the boundary, combinations of two rules, failure of an external system, several objects instead of one.

## Rules

1. **One question = one decision.**
2. **An anchor for every question:** the ID of the rule, WBS story, state or cell it grew from. Without an anchor, do not include the question: that is a generic checklist.
3. **Do not ask what is already in the context.** Before including a question, check that the answer is not there.
4. **Answer options where possible:** "A or B?". It is easier for the client to choose than to formulate. But do not suggest the answer.
5. **Sorting:** first what blocks the most stories or the writing of AC; then the rest.
6. **Limit per meeting:** 7–10 questions for one addressee. The rest go to the reserve.
7. **The client's language** in the wording: their names for roles, statuses, systems.

## Output format

1. **Meeting:** with whom, the goal in one sentence, why with this person.
2. **Questions for the meeting.** Table: T, question, anchor, what it blocks. The T numbering continues in the transcript of this meeting.
3. **Reserve**, if there is time left.
4. **For other addressees:** questions that are not for this person, grouped by addressee.
5. **For the BA: context hygiene.** Not questions for the client, but what to fix in the files: broken format, outdated source map, old names.

Save the preparation to `elicitation/YYYY-MM-DD_<topic>_prep.md`. The meeting transcript is then written to a separate file with the same T numbers.
