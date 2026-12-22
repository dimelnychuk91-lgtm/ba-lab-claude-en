# "The client changed their mind": no skill, skill 0.1, skill 0.2

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

22.12.2026, Claude Opus 5.6. One invented change: "If less than 24 hours are left before departure, we withhold 20%, not 15%". A reference answer of 22 items. The test ran in Ukrainian; the [reference answer, raw answers, grades and the quote checker](https://github.com/dimelnychuk91-lgtm/ba-lab-claude/tree/main/eval/change-impact) are in the original repository.

| Variant, 2 runs each | Change (of 9) | Check (of 9) | Questions (of 4) | Length, characters |
|---|---|---|---|---|
| No skill | 9 and 9 | 8–9 and 9 | 3 and 3 | 5600 and 6500 |
| Skill 0.1 | 9 and 9 | 9 and 9 | 3 and 3 | 8100 and 7900 |
| Skill 0.2 | 9 and 9 | 7 and 8 | 3 and 3 | **3300 and 3400** |

The runs are isolated: an empty folder, no memory or tools, the input is the lab documents and the client's phrase. Two graders scored blind (Opus 5.5 and Opus 5.6). On the items found they disagreed once.

## What this shows

1. **Completeness comes from the documents, not from the skill.** The agent without the skill found almost everything: the glossary, multipliers in formulas, a field missing from the data. IDs, sources and links between files are what helps.
2. **The 0.1 answer was complete but hard to check.** Dmytro estimated a careful check at half an hour or more.
3. **So 0.2 is made for the person who checks.** The answer is 2.4 times shorter. The "Change exactly" table holds exact quotes, checked by a script: 28 of 28 were found in the documents. The person is left with the questions to the client and the conclusions.
4. **The price of brevity.** In both runs 0.2 wrote that expected_refund, RC-03 and RC-06 are not affected. The formulas are indeed the same, but 0.1 gave an important warning: these checks will not notice if the system applies the wrong percentage.

## Limits

- One change, two runs per variant. This is an example, not a study.
- 0.2 was tested on the same change it was written after. It was not tested on another one.
- Time saved was not measured.
- The reference answer was written by Claude and not yet checked by a person. Item K2 (exactly 24 hours) is disputable: "less than 24" implies that exactly 24 means 15%. That is why no answer asks about it.
