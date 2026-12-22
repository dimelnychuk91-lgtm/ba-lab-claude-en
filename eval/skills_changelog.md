# Skills log: mistake → rule

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

Every rule in the lab's skills has a reason. This shows which one: what went wrong, whose mistake it was, which rule was added and what changed after that.
Source: the git history of this folder, `lab_log.md` and the skills themselves.

**Whose mistake:** the agent (Claude as the BA assistant) or the human (Dmytro's manual work that the skill was built from). The skills learn from both.

| # | Skill | Version | What went wrong | Whose | Rule added | What changed |
|---|---|---|---|---|---|---|
| 1 | lab (CLAUDE.md) + elicitation-analysis | 0.2 | BR-01 and BR-02 had the status "agreed", although their only source was a WBS draft written by Claude itself | agent | "An AI draft is not a source": statements that come only from a Claude draft get the status TBD until agreed (skill rule 5) | after the WBS was agreed on 09.12, the statuses were raised officially, with the source "PO transcript 09.12, T10" |
| 2 | elicitation-analysis | 0.2 | WBS-02.2 was marked "refuted", but the client confirmed part of it: the 15% standard exists, and so do exceptions | agent | same place, rule 5: "refuted" or "partly confirmed", no overstatement | ⚠️ the rule did not fully work: on 09.12 the same mistake was repeated with WBS-01.3, fixed by hand after T11. No new rule was added, because the wording is already there. Candidate for checking with a test |
| 3 | elicitation-analysis | 0.2 | questions in transcripts were numbered Q1, Q2… and got mixed up with open questions Q-01, Q-02 | agent | questions in transcripts are numbered T1, T2… (skill input, CLAUDE.md rule 7) | all files renumbered, no more confusion |
| 4 | elicitation-analysis | 0.3 | in the first run on the support transcript, Claude named a new role by itself: "Manager with access to transactions". The client calls it "general manager" | agent | rule 6: do not name a new role, entity or process yourself if the client has not named it; describe it in the client's words and ask a question | later runs: the role name came from the client (T10 of the support transcript). **Test 22.12, case C08: with skill 0.4, 0 invented roles on two models; without the skill and with 0.2 they did occur** |
| 5 | elicitation-analysis | 0.4 | the reference "transcript 09.12, T3" is ambiguous: there are two transcripts for 09.12 (support and PO). Product Context had 21 such places | agent | rule 1: if there are several transcripts for one date, add the topic ("support transcript 09.12, T3") | 21 references fixed. **Test 22.12 showed no effect:** 0.2 also made almost no mistakes on short fragments (0–1); the mistake appeared in a large context |
| 6 | decomposition | 0.1 | the story "consultation on the request status" sat in the epic "Refund request", although the request already exists | human | rule 1: first the epic boundary and a check question ("is there no request yet?") | story moved to EP-03 |
| 7 | decomposition | 0.1 | the story "passenger sees the terms" mixed two epics: the terms (EP-01) and the amount with withholding (EP-02) | human | rule 3: split a rule that sits on the boundary of two epics into parts | in the run on EP-02 the skill itself split FR-20 into "is it possible" and "amount" |
| 8 | decomposition | 0.1 | the story title said "submits a request", but the body said "sees whether a request can be submitted" | human | rule 5: title and body are about one thing, otherwise it is two stories | story split into F and G |
| 9 | decomposition | 0.1 | there was a temptation to attach FR-19 and FR-20, which describe only the passenger, to an operator story | human | rule 4: attach a rule only to the role and channel it describes; the analogue for another role is a question | Q-33 appeared instead of a rule that does not exist |
| 10 | decomposition | 0.1 | the manual decomposition did not show that nothing covers FR-07 and BR-20 | human | rule 2: a "rule → story" coverage map with ⚠️ on uncovered rules | in the run on EP-02 the map found a gap in the already closed EP-01 (BR-03, BR-04) |
| 11 | ac-ears | 0.2 | the AC for story E said "the system checks the terms", although the context does not say who checks: the system or the operator. The validator found it | agent | rule 8: do not assign an action to the system if the context does not say who performs it; this is TBD with a question | added 17.12 after validation. At the AC review the PO confirmed that the system checks (FR-26): the guess turned out right, but without a source. The rule stays, because it is about the source, not the content |
| 12 | skill test | | in the test of 17.12 the agents saw the metrics and a hint about roles, although it was described as a "clean context" | agent (Claude, who built the test) | before a run, ask the model to list everything it can see; after a run, check the logs | the test was repeated on 22.12 in isolation, one conclusion was refuted |
| 13 | change-impact | 0.2 | the 0.1 answer was complete, but a careful check would take at least half an hour | agent | search fully, write briefly: up to 3500 characters, exact quotes, places grouped under the question that decides them | the answer is 2.4 times shorter, a script checks the quotes; one useful warning was lost |

## What this shows

- **Most agent rules appeared after the first run on new material**, not while the skill was being written. A manual reference answer gives the basis, a run shows the holes.
- **A rule in the prompt does not guarantee the behaviour** (row 2): the wording was there, the mistake repeated. That is why a test is needed, not just a new rule. See `eval/elicitation-analysis/`.
- **The skills also learn from human mistakes** (rows 6–10): what Dmytro fixed in his own draft, the skill now checks by itself.
