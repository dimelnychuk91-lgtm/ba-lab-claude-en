---
name: ac-validation
description: Validation of acceptance criteria for one story in BA-Lab. Checks completeness (happy path, alternatives, edge cases, errors) and quality (atomicity, testability, unambiguity, link to rules). Returns a list of edits, not rewritten AC. Use when Dmytro writes "check the AC", "validate the AC for story …".
---

# AC validation

> English translation for reading. The lab and the skill test ran on the Ukrainian version: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Version 0.1 (16.12). Criteria from the lab's approach (`docs/framework.md`, activity "AC validation").

## When to call

- The AC for one story are already written: by hand or with the `ac-ears` skill.
- One story at a time.

## Input

1. The AC file: `ac/EP-xx_<letter>.md`.
2. The story and its rules from `decomposition/EP-xx.md`.
3. `context/product_context.md`: rules, states, roles, permission matrix, open questions, `[AI ASSUMPTION]`.

## What to check

**Completeness**
1. **Happy path:** there is an AC for the main successful scenario with a result (the state after the action).
2. **Every rule of the story has an AC.** A rule without an AC is a gap.
3. **Rule boundaries:** exactly on the boundary, right after the boundary (exactly 1 hour before, 59 minutes), a combination of two rules (individual deadline and standard one).
4. **Alternatives:** another channel or input state, from the context, not invented.
5. **Errors and unwanted behaviour:** what the user sees when the action is not possible; failure of an external system, if it is in the context.
6. **Result of the action:** state, message, what changed. An AC without a result cannot be checked.

**Quality**
7. **Atomicity:** one AC = one check. "And" between two results is a signal to split.
8. **Testability:** a tester can say "passed / not". The words "quickly", "conveniently", "correctly" without a measure do not pass.
9. **Unambiguity:** one meaning for everyone. Terms from the glossary, status names as in the context.
10. **Link to the context:** every AC refers to a rule. An AC without a rule is either a gap in the context (a question) or an invention (remove).
11. **Story boundary:** the AC does not describe what belongs to another story or epic.
12. **No UI:** buttons, colours, interface texts only if they change behaviour.
13. **EARS:** the template fits the situation (event → "When", unwanted behaviour → "If … then").

## Rules

1. **A list of edits, not rewritten AC.** Otherwise the person does not see what changed.
2. **Real issues before small ones.** First missed scenarios and conflicts with the context, wording at the end.
3. **Do not invent behaviour.** If a rule is missing for a complete AC, that is an open question with an addressee, not a finished AC.
4. **Open questions from the Product Context** that block AC: name them by ID (Q-xx).

## Output format

1. **Summary in one line:** how many AC, how many edits, whether any are critical.
2. **Edits.** Table: № | AC (or "new") | what is wrong | edit | criterion (number from "What to check"). Sorting: missed items and conflicts, then quality, then wording.
3. **Rule coverage:** rule ID | AC that check it.
4. **Open questions:** new ones (proposal, with an addressee) and existing Q-xx that block AC.
