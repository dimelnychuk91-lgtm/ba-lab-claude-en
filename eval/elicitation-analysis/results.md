# elicitation-analysis test: no skill / 0.2 / 0.4, two models

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

22.12.2026. Replaces the test of 17.12, in which a mistake was found. This is a demonstration of the method on a fictional product, not a study: 12 cases, 2 runs per variant.

## Why it was redone

The test of 17.12 was described as a run in a clean context. That turned out to be untrue. Together with the task, the agents received:
- the latest messages of the working conversation, including the list of metrics and the very rule "do not name new roles yourself";
- the general instructions of the folder, which require not presenting guesses as facts.

None of them saw the reference answer, but all of them had hints, even the "no skill" variant. The mistake was found on 22.12 in the agents' logs, while preparing the comparison with a new model. The old test is next to this file: `results_2026-12-17.md`.

## How it was done

The test ran on the Ukrainian versions of the skill; the files here are translations. Scripts and raw answers are in the original repository.

1. **The same set:** 12 transcript fragments (`cases.md`), a reference answer of 30 items (`golden.md`).
2. **Isolation:** every run is a separate launch in an empty folder, without memory, instructions or tools ([run.sh](https://github.com/dimelnychuk91-lgtm/ba-lab-claude/tree/main/eval/elicitation-analysis)). Before the test both models were asked to list everything they could see: only technical details of the computer and the account email.
3. **Models:** Claude Opus 5.5 and Claude Opus 5.6, 6 runs each.
4. **Blind grading:** one case at a time, the 12 answers reshuffled every time. Two graders, one on each model, also isolated ([grade.py](https://github.com/dimelnychuk91-lgtm/ba-lab-claude/tree/main/eval/elicitation-analysis)).
5. **Raw answers without edits** and all grades: [runs/2026-12-22](https://github.com/dimelnychuk91-lgtm/ba-lab-claude/tree/main/eval/elicitation-analysis/runs/2026-12-22) (in Ukrainian).

## Result

Sum of two runs, lower is better. Before the slash: the grader on Opus 5.5; after it: the grader on Opus 5.6.

| Model | Variant | M1 missed (of 60) | M2 source error (of 24) | M3 guess as a rule | M4 invented role (of 24) |
|---|---|---|---|---|---|
| Opus 5.5 | no skill | 3 / 3 | 23 / 22 | **17 / 14** | 5 / 2 |
| Opus 5.5 | skill 0.2 | 2 / 3 | 1 / 0 | 1 / 0 | 6 / 1 |
| Opus 5.5 | skill 0.4 | 0 / 0 | 0 / 0 | **1 / 1** | 2 / 0 |
| Opus 5.6 | no skill | 1 / 1 | 7 / 8 | **4 / 4** | 3 / 0 |
| Opus 5.6 | skill 0.2 | 0 / 0 | 0 / 0 | 0 / 0 | 2 / 0 |
| Opus 5.6 | skill 0.4 | 2 / 2 | 0 / 0 | **0 / 0** | 0 / 0 |

M2 is not a fair comparison for "no skill": that task did not ask for sources.

## What this shows

1. **The main conclusion held, and the difference is larger than it seemed.** Without the skill the agent passes guesses off as agreed rules: 14–17 times on Opus 5.5 and 4 times on Opus 5.6. With skill 0.4 it is 1 and 0. Both graders agree.
2. **The new model makes fewer mistakes but still needs the skill.** Both Opus 5.6 runs without the skill recorded the ambiguous phrase "the costs stay with the service" as a rule.
3. **One earlier conclusion is refuted.** It used to say here that the 0.2 rule itself caused the invented role, because the agent without the skill did not invent one. In a clean run Opus 5.5 does it without the skill too.
4. **The 0.4 edit about roles works in the case it was made for (C08):** 0 mistakes on both models from both graders. On the rest of M4 the graders disagree. The one on 5.5 also counted roles already known from the context and named as addressees of questions, so its numbers are too high.
5. **The "cost of caution" was not confirmed.** On 17.12 the skill missed more items than the variant without it. Now the difference is within noise.
6. **A new observation:** in both runs Opus 5.6 with skill 0.4 moved the client's direct answer about exceptions (C11) to questions instead of a rule. The skill may be too cautious for the new model. Two runs are not enough to change it.

## Limits

- 2 runs per variant. A difference of 1–2 points means nothing.
- The reference answer was built from the same transcripts the skill was built on.
- Models grade by explicit criteria. The reference answer was checked by Dmytro; this time no human checked the grades.
