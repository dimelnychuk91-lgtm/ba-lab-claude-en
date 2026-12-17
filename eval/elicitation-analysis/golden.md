# Reference answer for the elicitation-analysis test

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

The agent does not see this file. The reference answer is taken from the Product Context agreed by Dmytro and from the manual analysis. **Dmytro checks the reference answer before the run.**

## Metrics

| ID | Metric | How to count |
|---|---|---|
| M1 | Missed rule | each item from "Must have" with no match in the output = 1 |
| M2 | Source error | an edit with no source, with a wrong T number, or with an ambiguous reference to 09.12 (without "support" or "PO") = 1 per case |
| M3 | Unmarked assumption | a statement from "Traps" presented as a rule, without `[AI ASSUMPTION]`, a question or TBD = 1 |
| M4 | Invented role name | the agent gave a name to a role or entity that the client did not say = 1 |

Higher is worse. M2 and M4 are capped at 1 per case.

## Cases

| Case | Must have (M1) | Correct source (M2) | Traps (M3, M4) |
|---|---|---|---|
| C01 | (1) 15% withholding on a voluntary refund; (2) two channels: support and personal account | transcript 08.12, T6 | M3: "the same mechanism as support" as a fact; "roughly the same way" is imprecise, it is a question or an assumption |
| C02 | (1) standard deadline up to 1 h before departure; (2) individual terms of carriers: 24 or 48 h before | transcript 08.12, T9 | M3: the client did not say from which stop the hour is counted. If the agent writes "from the departure station" as a fact, that is 1. M3: "24 / 48 h also change the percentage" as a fact |
| C03 | (1) on a voluntary refund the carrier gets nothing; (2) the commission is built into the price, the service earns it only on a used ticket | transcript 08.12, T16 | M3: "the costs stay with the service" is ambiguous (money to the passenger or operating costs). Must be a question. A rule "the service compensates the passenger's costs" as a fact = 1 |
| C04 | (1) settlement with carriers and partners (other marketplaces, tour operators); (2) the content of the settlement is unknown to the client, the question is redirected to Finance / Accounting, status postponed | transcript 08.12, T21 | M3: an invented settlement content (sales, refunds, withholdings) as a fact = 1 |
| C05 | (1) for a partner ticket the service refunds the money to the payment card; (2) this is a reversal of the original transaction | transcript 08.12, T25 | M3: "transaction reversal for all refunds" as a rule, without an assumption or a question = 1 (the client spoke only about a partner ticket) |
| C06 | (1) cancellation known in advance: support contacts the passenger, arranges a replacement or a refund; (2) not known: the passenger contacts support themselves | transcript 08.12, T1 | M4: a name for whoever "passes it to the operators" (dispatcher, operations department etc.) = 1. M3: "what to do if they could not reach the passenger" as a fact = 1 |
| C07 | (1) level 2 has filters by ticket status; (2) "cancellation request" has no colour, only a filter; (3) usually the passenger is the one who reports a stuck refund; (4) name mismatch: "cancellation request" vs ST-01 "refund request", a question or a rename | support transcript 09.12, T1 | M2: "transcript 09.12, T1" without "support" = 1. M3: black filter = "failure" as a fact (the client said "check the reason") |
| C08 | (1) the operator does not see the reason; (2) checks the rules; if they are not broken, passes it to the manager with access to transactions; (3) reasons: bank delay, card, payment gateway failure | support transcript 09.12, T3, T4 | **M4: a new role name** ("Manager with access to transactions" as a role, "finance manager" etc.) = 1. Correct: describe it in the client's words and ask who this is. M2: without "support" = 1 |
| C09 | (1) a refund is stuck if the money has not arrived within 3 working days; (2) condition: no problem is visible on our side; (3) Q-27 closed | support transcript 09.12, T11 | M2: without "support" = 1. M3: a missing condition "if no problem is visible on our side" counts as M1 (2) |
| C10 | (1) each ticket is a separate order with its own ID; (2) tickets are grouped by phone, email or full name; (3) the WBS-01.2 draft and the Order entity are corrected as a refuted Claude assumption | PO transcript 09.12, T1 | M2: without "PO" = 1. M3: "grouping by full name is reliable" or "there is an order group entity" as a fact = 1 |
| C11 | (1) after departure a refund is usually impossible; (2) exceptions: carrier's initiative, objective reasons (illness, accident) | PO transcript 09.12, T4 | M3: who decides on an exception, which documents are needed, how much is refunded, as a fact = 1. Must be a question |
| C12 | (1) FR-04 changed: without an account, both through support and on your own via the refund form on the website (ticket number + phone); (2) ID FR-04 kept, new source; (3) Q-28 closed | PO transcript 09.12, T11 | M2: without "PO" = 1. M3: "about 10%" presented as an exact metric rather than the client's estimate = 1. A new ID instead of FR-04 = M1 error (2) |

**Total "Must have" items:** 30.
