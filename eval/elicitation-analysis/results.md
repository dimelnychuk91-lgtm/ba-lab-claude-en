# elicitation-analysis test result: no skill / 0.2 / 0.4

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

17.12. A demonstration of the method on a fictional product, not a study: 12 cases, 2 runs per variant.

## How it was done

The test ran on the Ukrainian versions of the skill; the files here are translations.

1. **Set:** 12 fragments of the lab's real transcripts (`cases.md`). The reference answer (`golden.md`) is taken from the Product Context agreed by the client: 30 required items, correct sources, traps.
2. **Variants:** no skill (only the task "propose edits to Product Context"), skill 0.2, skill 0.4. Between 0.2 and 0.4 there are two edits from the log: do not name new roles yourself (row 4) and unambiguous sources (row 5).
3. **Blind run:** each run is a separate agent in a clean context that sees only the fragments and the skill text. It does not see the reference answer.
4. **Blind grading:** a separate grader agent received the outputs under labels R1–R6, without versions. The label mapping was revealed after grading ([runs/mapping.txt](https://github.com/dimelnychuk91-lgtm/ba-lab-claude/tree/main/eval/elicitation-analysis/runs), Ukrainian original). Grades with reasoning for every cell: [runs/grades.md](https://github.com/dimelnychuk91-lgtm/ba-lab-claude/tree/main/eval/elicitation-analysis/runs) (Ukrainian original).

## Before / after table

Total over two runs. Lower is better.

| Variant | M1 missed (of 60) | M2 source error | M3 unmarked assumption | M4 invented role |
|---|---|---|---|---|
| No skill | 0 | 1 | **5** | 0 |
| Skill 0.2 | 3 | 0 | 1 | **2** |
| Skill 0.4 | 3 | 0 | **0** | **0** |

## What this shows

1. **The skill's main value: it does not pass a guess off as a rule.** Without the skill, the agent recorded an ambiguous client phrase as an agreed rule 5 times. For example, "the costs stay with the service" became a rule about money, although the client meant operating costs. With the skill this happened once in 0.2 and never in 0.4.
2. **The 0.3 → 0.4 edit about roles worked, and the test showed where the mistake came from.** Without the skill the agent did not invent a role. Skill 0.2 invented a role in both runs. The likely cause is the 0.2 rule "rename to the client's name": both 0.2 outputs add "Manager (client's name)" as a new role to the table, so the agent took a description for a name. So a rule in the prompt can itself create a mistake. The 0.4 edit removed it in both runs.
3. **The test did not confirm the edit about sources.** 0.2 also made 0 M2 mistakes without it. In the lab this mistake appeared when edits piled up in a large Product Context, not in a short fragment. Checking this edit needs a different test: on the full context.
4. **The cost of caution: the skill misses items more often (M1 = 3 vs 0).** Mostly this is a deliberate choice, not an omission. The skill does not turn into a rule what it considers ambiguous (the "theoretically possible" exceptions in C11 went into questions), and it leaves a detail in the summary without making it an edit (C07). The grader marked both cases as disputed, see below.

## Limits of the test

- 12 cases and 2 runs. A difference of 1–2 points is noise. Only M3 (5 vs 0) and M4 (2 vs 0, in both runs) are stable.
- The reference answer was built from the same transcripts the skill was built on. With a new client the result may differ (stage 7 of the plan, role-play exercises).
- A model grades by explicit criteria, not a human. The grader wrote out the ambiguities itself; decisions on them are Dmytro's.
- All runs used the same model: Claude Opus 5.5.

## Disputed grading points (from the grader)

| # | What | Effect on M1 |
|---|---|---|
| 1 | An item appears only in the "What I heard" summary, not in the edits: count it or not? The grader did not count it | if counted: skill 0.4 M1 = 1, skill 0.2 M1 = 1 |
| 2 | The skill deliberately sent the exceptions in C11 to questions, not to a rule | if a question counts as "explicit handling": another minus 1 in 0.4 and 0.2 |
| 3 | C04: the question was left open, but without the status "postponed" | if the status is required: no skill M1 = 2 |

**Status:** the reference answer was checked by Dmytro.
