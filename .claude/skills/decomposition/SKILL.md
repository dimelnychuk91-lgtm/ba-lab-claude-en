---
name: decomposition
description: Decomposition of a BA-Lab epic into user stories with a coverage map of rules and gaps. Two modes: a draft from scratch or a review of Dmytro's manual decomposition (a list of edits). Use when Dmytro writes "split EP-xx into stories", "decompose EP-xx", "review my decomposition".
---

# Epic decomposition

> English translation for reading. The lab and the skill test ran on the Ukrainian version: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Version 0.1 (14.12). Built from the manual decomposition of EP-01: first draft `decomposition/EP-01_manual_v1.md`, working version `decomposition/EP-01.md`. All the rules below grew from the edits between them.

## When to call

- The epic is in the WBS, and its open questions do not block understanding of who does what.
- Not for AC: the skill stops at stories and rules. AC are written separately, one story at a time.

## Modes

1. **Draft:** Dmytro gives an epic. The skill proposes stories, Dmytro reviews them.
2. **Review:** Dmytro gives his stories. The skill returns **a list of edits, not rewritten stories**: what to move, which rule to add or remove, where the title and the body are about different things. Otherwise Dmytro does not see what exactly changed.

## Input

1. The epic from `context/wbs.md` and its parent stories.
2. The whole `context/product_context.md`: rules, roles, states, permission matrix, OOS, open questions.
3. Files already in `decomposition/`: so stories are not duplicated between epics and it is clear what was moved there.

## Rules

1. **Epic boundary first.** One sentence "from what to what" and a check question that every story answers "yes" to. For EP-01: "is there no request yet?". A story that fails the check goes to the "Moved" table with the epic and the reason.
2. **Coverage map.** A table of all rules relevant to the epic: ID, short, story. Every rule has a story or an explanation: "in another epic", "business fact without product behaviour". A rule without a story and without an explanation is a gap, mark it ⚠️.
3. **Split a rule on the boundary of two epics into parts.** Example: FR-20 "sees whether a refund is possible" goes to EP-01, and "sees the amount" goes to EP-02. Write which part goes where.
4. **Attach a rule only to the role and channel it describes.** FR-20 and FR-19 are about the passenger, so do not add them to an operator story. If a role needs an equivalent and there is no rule, that is an open question, not a rule.
5. **One story = one role + one channel or condition + one value.** The title and the body describe the same thing. If not, propose two stories.
6. **A split pattern on every story:** channel (personal account / website / support), role, standard / exception, sees / does, rule variation, process step. If the pattern is not named, the story is hard to check for completeness: you see "standard", you look for "exception".
7. **Every WBS story of the epic has at least one story.** Flows from the context that are in neither the WBS nor any story go to "Gaps".
8. **Every role that touches the epic has a story or an explanation why not.** Example from EP-01: a Level 2 operator creates a request the same way as Level 1, and processing is outside the epic boundary.
9. **The client's language.** Roles, statuses and channels from the Product Context. Do not invent new roles. Take the value in "so that" from the context; if it is not there, mark it `[AI ASSUMPTION]`.
10. **No AC and no UI.** We do not write button placement or texts.
11. **Do not edit the Product Context.** Propose new questions with an addressee from `stakeholders.md` and the mark "proposal". Dmytro applies them, or Claude after his "yes".
12. **Mark the rule allocation made by the skill:** *(proposed by Claude)*. Dmytro confirms it.

## Output format

File `decomposition/EP-xx.md` (in review mode, show the changes in the chat as a list, do not overwrite Dmytro's file):

1. **Epic boundary** and check question.
2. **Epic rules and coverage:** ID | short | story.
3. **Stories.** For each:
   ```
   **A. <who> <what> <under which condition>**
   As a <role>, I want <action>, so that <value>.
   Pattern: <pattern name>
   Rules: <IDs separated by commas>
   ```
4. **Gaps:** rules without a story, flows without a story, WBS stories without a story, roles without a story.
5. **Moved to other epics:** story or part of a rule | where | why.
6. **Open questions:** ID (proposal) | question | story | addressee.

## Example of an edit in review mode (from EP-01)

| What is in the draft | Edit | Why |
|---|---|---|
| C "consultation on the request status" | move to EP-03 | the request already exists, it fails the epic boundary |
| D "how much I will lose before the request" | keep "sees the terms", move the amount to EP-02 | the amount is WBS-02.1 |
| B, BR-20 | remove | the passenger does not arrange a refund after departure on their own, this is an exception for the operator |
| A | add BR-01 | the rule is directly about a self-service refund in the personal account |
| FR-07, BR-20 | ⚠️ no story | a story about broken terms is missing |
