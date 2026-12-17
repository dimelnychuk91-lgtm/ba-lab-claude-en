---
name: ac-ears
description: Acceptance criteria in EARS format for one BA-Lab story, with a rule reference on every AC and open questions in a separate block. Use when Dmytro writes "write AC for story …", "AC in EARS for …". One story at a time.
---

# AC in EARS

> English translation for reading. The lab and the skill test ran on the Ukrainian version: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Version 0.2 (17.12). 0.2: rule 8 after validating the AC for EP-01/E. The first version was built from the plan criteria (stage 4) and the context, without a manual reference answer. Edit based on edits from the validator and Dmytro.

## When to call

- The story is in `decomposition/EP-xx.md` with a list of rules.
- One story at a time. After each story, run `ac-validation`.

## Input

1. The story and its rules from `decomposition/EP-xx.md`.
2. `context/product_context.md`: rules, states, roles, OOS, glossary, open questions, `[AI ASSUMPTION]`.
3. Neighbouring stories of the same epic: so as not to take over their behaviour.

## EARS templates

| Template | When | How to write |
|---|---|---|
| Ubiquitous | invariant | The system shall … |
| Event-driven | user or system action | When …, the system shall … |
| State-driven | while a state lasts | While …, the system shall … |
| Unwanted behaviour | error, condition violated | If …, then the system shall … |
| Optional feature | depends on settings or data | Where …, the system shall … |

## Order

1. **Main scenario** with a result: the state after the action, by its name from the context.
2. **Every rule of the story** gives at least one AC.
3. **Rule boundaries:** exactly on the boundary and right after it; a combination of a standard and an individual rule.
4. **Unwanted behaviour:** what the user sees when the action is not possible. Where they are directed, if the context says so.
5. **Story boundary:** do not describe the behaviour of neighbouring stories, refer to them.

## Rules

1. **One AC = one check.** Split two results joined by "and".
2. **The rule ID in brackets on every AC.** Do not write an AC that has no rule as a fact: either `[AI ASSUMPTION]`, or `TBD` with a question.
3. **Terms and statuses from the glossary and the states section**, in quotes, as in the context.
4. **No UI:** no buttons, colours, interface texts. "Show" and "not allow" are fine.
5. **Measurable:** time, quantity, status. No "quickly" or "conveniently".
6. **Open Q-xx from the Product Context** that affect an AC: name them by ID and mark the AC `TBD`.
7. **A rule missing from the story's list but needed for an AC:** use it and list it separately in "Edits to the decomposition".
8. **Do not attribute an action to the system if the context does not say who performs it.** "The system checks the terms" can be written only when the context says so. Otherwise `TBD` with the question "system or person". (Lesson from 0.1: the validator found this in the AC for EP-01/E.)

## Output format

File `ac/EP-xx_<Latin letter>.md`:

1. Story and rules.
2. **AC**, grouped: main scenario, boundaries, unwanted behaviour. AC-1, AC-2… numbering runs through the whole file.
3. **Open questions:** existing Q-xx and new ones (proposal, with an addressee).
4. **Edits to the decomposition:** rules the story is missing, or behaviour that belongs to another story.
