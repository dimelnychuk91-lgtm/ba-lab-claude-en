# Lab log

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

Time spent on each stage, so that after 10 days the time per epic can be calculated (a tip from the comments on the article).

| Date | Stage | What was done | Time, min |
|---|---|---|---|
| 04.12 | 1 | Claude created the scaffold: CLAUDE.md, 4 context files, WBS draft, git | |
| 08.12 | 1–2 | WBS review through questions to the client: 16 questions in three rounds, transcript, Product Context 0.4 (11 BR rules, 6 FR, 2 statuses, 5 entities), WBS corrected in two places | 20 |
| 09.12 | 2 | Two more rounds (T22–T26): carrier curator, partners, transaction reversal; Product Context 0.9, all questions closed except the postponed Q-19 | 10 |
| 09.12 | 2 | Skill elicitation-analysis 0.1 → 0.3; second transcript (Head of Support, stuck refunds, T1–T12); first run of the skill; Product Context 1.1; a wrapper for calling the skill from the working directory | 15 |
| 09.12 | 3 | Skill elicitation-prep 0.1, run (meeting with the PO, 10 questions), context hygiene, analysis of the answers with the skill, FR-04 changed, WBS agreed, Product Context 1.3 | 20 |
| 14.12 | 4 | Manual decomposition of EP-01: 6 stories (A, B, D, E, F, G), 2 moved (C to EP-03, the amount to EP-02), working epic file with a rule coverage map, Q-33–Q-35 | 20 |
| 16–17.12 | 4 | Skills ac-validation 0.1 and ac-ears 0.1; AC for stories A and E generated and validated (13 edits, 6 new questions Q-39–Q-44). There was no manual reference answer for AC | |
| 17.12 | 4 | AC review with the PO: of the validator's 13 edits, 10 accepted, for 3 an answer was given instead of a question; Q-41–Q-44 closed, FR-23–FR-27, FR-16 clarified, Product Context 1.4 | |
| 17.12 | 5 | Data Context (3 sources, keys, DQ-01–07, classification), skills s2t 0.1 and recon-plan 0.1, run: S2T of the reconciliation mart (22 fields, 4 dictionaries), reconciliation plan (13 checks at 5 levels, SQL) | |
| 17.12 | eval | "Mistake → rule" log (11 rows), elicitation-analysis test: 12 cases, without the skill / 0.2 / 0.4, 2 runs each, blind scoring | |
| 22.12 | 2 | Answers to open questions: BR-08 and BR-20 clarified, FR-28 new, Q-30 and Q-31 closed, Q-29 partly, Product Context 1.5; TBD removed from AC-6 of both stories | |
| 22.12 | eval | A mistake found in the test of 17.12: the agents saw extra context. The test was repeated in isolation on Opus 5.5 and Opus 5.6, 12 runs, two graders | |
