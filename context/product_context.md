# Product Context: online ticket refund

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Rule 1: every statement has a source (a WBS line or a transcript with a timecode). Without a source it is TBD with an open question.
> Rule 2: only Dmytro makes edits. Claude proposes: section, ID, before, after, source.
> Statuses: `agreed` · `TBD` · `conflict` · `retired`.

**Version:** 1.5 (22.12). Sources: `elicitation/2026-12-08_wbs_review.md` (T1–T26), `elicitation/2026-12-09_support_stuck_refunds.md` (T1–T12), `elicitation/2026-12-09_po_meeting.md` (T1–T11), `elicitation/2026-12-17_ac_review.md` (T1–T6), `elicitation/2026-12-22_open_questions.md` (T1–T4).
WBS agreed by Dmytro on 09.12.

---

## 1. Scope

| ID | Statement | Status | Source |
|---|---|---|---|
| BR-01 | A passenger can refund a ticket on their own through the personal account, without contacting support | agreed | transcript 08.12, T6 |
| BR-02 | The money goes back to the same card that was used for payment | agreed | transcript 08.12, T3, T6 |

## 2. Roles and permissions

| Role | What it can do | Status | Source |
|---|---|---|---|
| Passenger with an account | submits a voluntary refund in the personal account or through support | agreed | transcript 08.12, T6 |
| Passenger without an account | refunds a ticket through support or on their own through a separate refund form on the website (ticket number + phone) | agreed | transcript 08.12, T12; PO transcript 09.12, T11 |
| Support | when a trip is cancelled, contacts the passenger and arranges a replacement or a refund; takes requests for voluntary refunds; starts a refund by changing the status in the admin panel. ⚠️ General role from the first transcript; which level (1 or 2) does what is a question for Head of Support (`elicitation/2026-12-09_po_prep.md`, section 4) | agreed | transcript 08.12, T1, T5, T6 |
| Finance | reconciliation of refunds with carriers | agreed | WBS-04.1 |
| Level 1 operator | informs passengers, helps with booking and purchase; creates a cancellation request with a reason (FR-16) | agreed | support transcript 09.12, T9, T12 |
| Level 2 operator | more permissions, operational work with carriers (closing sales manually, passing on tickets); sees filters by ticket status; checks the refund rules and passes a stuck refund to the General manager | agreed | support transcript 09.12, T1, T3, T9 |
| General manager | head over support, operations and partly development; has access to transactions, finds the reason a refund was not credited | agreed | support transcript 09.12, T3, T4, T10 |

## 3. States

| ID | Entity | State | How it gets there | Status | Source |
|---|---|---|---|---|---|
| ST-01 | Refund | cancellation request (in the first transcript it sounded like "refund request", T7 of 09.12) | the passenger submitted a request in the personal account, or support changed the status in the admin panel | agreed | transcript 08.12, T5, T7 |
| ST-02 | Refund | cancelled: the refund is processed, the funds are passed to the bank or are already on the card | the system moves it automatically from ST-01 if the refund terms are not breached (FR-05) | agreed | transcript 08.12, T7, T13, T14 |
| ST-03 | Ticket | cancelled, but still has an external number | the cancellation was not passed to the carrier automatically (a failure), or it has to be passed to the carrier by phone or email | agreed | support transcript 09.12, T1, T8 |

> Anomalies: wrong status, bank delay (transcript 08.12, T13), a problem with the passenger's card, a payment gateway failure (support transcript 09.12, T4). There are no separate statuses for them.
> ⚠️ `[AI ASSUMPTION]` ST-02 does not tell "money at the bank" from "money on the card". So support cannot see from the status whether the money has arrived. Worth discussing together with WBS-03.3.

## 4. Domain model

| Entity | What it is | Relationships | Status | Source |
|---|---|---|---|---|
| Ticket | what gets refunded or replaced; carries the refund terms taken from the carrier and the trip. Each ticket is a separate order with its own ID | belongs to a passenger; for a trip; tickets bought together are linked only by phone, email or full name | agreed | transcript 08.12, T1, T15; PO transcript 09.12, T1 |
| Carrier | runs trips; may have individual refund terms | has trips | agreed | transcript 08.12, T9, T15 |
| Trip | a carrier's journey that tickets are sold for; has refund terms | belongs to a carrier; has tickets | agreed | transcript 08.12, T15 |
| Partner | another marketplace, tour operator, etc.; settlements with it are made monthly | sells the service's trips; refunds of such tickets go through the service (BR-15) | agreed | transcript 08.12, T21, T24 |
| Refund | a request to return the money for a ticket, has a status (ST-01, ST-02) | one ticket; one bank transaction | agreed | transcript 08.12, T5, T7 |
| Reversal of the payment transaction | a full or partial reversal of the original payment, done by the bank; not a separate transfer | one refund; one payment | agreed | transcript 08.12, T5, T25, T26 |

## 5. Functional domains

| Domain | Epic | What it covers |
|---|---|---|
| Refund request | EP-01 | who submits a request and how |
| Amount calculation | EP-02 | standard 15% withholding, individual terms of carriers |
| Returning the money | EP-03 | status, bank, notifications |
| Reconciliation | EP-04 | monthly reconciliation with the carrier |

## 6. System rules

| ID | Rule | Status | Source |
|---|---|---|---|
| BR-03 | When the carrier cancels a trip, the passenger gets the full amount paid | agreed | transcript 08.12, T4 |
| BR-04 | If, when a trip is cancelled, support could not reach the passenger by phone, it sends an email and processes a full refund to the payment card | agreed | transcript 08.12, T3 |
| BR-05 | For a voluntary refund, the standard withholding is 15% of the ticket price actually paid (taking a discount or promo code into account), the rest goes to the payment card. The ticket price is final for the passenger, the service commission is already in it. The withheld amount stays with the service | agreed | transcript 08.12, T6, T10; PO transcript 09.12, T7 |
| BR-06 | The money arrives within 1–3 business days, usually almost at once | agreed | transcript 08.12, T8 |
| FR-01 | A refund starts with creating a request (status "cancellation request"); the bank executes the transaction. Support creates the request in the admin panel | agreed | transcript 08.12, T5, T6, T14 |
| FR-02 | A voluntary refund can be submitted in the personal account or through support | agreed | transcript 08.12, T6 |
| FR-03 | After the refund is processed, the passenger gets a notification from the marketplace; a separate notification comes from the bank | agreed | transcript 08.12, T8 |
| BR-07 | By default, a voluntary refund is possible no later than 1 hour before departure from the stop where the passenger boards | agreed | transcript 08.12, T9; PO transcript 09.12, T3 |
| BR-08 | A carrier may have individual refund terms: a different deadline (24 or 48 hours before) and a different withholding percentage. The deadline is counted from the stop where the passenger boards, the same as the standard one (BR-07). These are mostly seasonal carriers (resorts, seaside, transfers) | agreed | transcript 08.12, T9, T11; transcript 22.12, T3 |
| FR-04 | A passenger without an account can refund a ticket through support or on their own through a separate refund form on the website: enters the ticket number and phone number. About 10% use the website form (client's estimate). Before 09.12 this said "only through support" | agreed | transcript 08.12, T12; PO transcript 09.12, T11 |
| FR-05 | If the refund terms are not breached, the system itself moves the request from "cancellation request" to "cancelled" | agreed | transcript 08.12, T14 |
| FR-06 | Refund terms are set on the carrier page and the trip page and are carried over into the ticket | agreed | transcript 08.12, T15 |
| BR-09 | For a voluntary refund, the carrier gets nothing; the withheld amount stays with the service | agreed | transcript 08.12, T16 |
| BR-10 | When a trip is cancelled, the passenger gets their money back; operating costs, advertising and the transaction fee stay with the service | agreed | transcript 08.12, T16, T19 |
| BR-11 | The service commission is built into the ticket price; the service earns it only on a ticket that was actually used | agreed | transcript 08.12, T16 |
| FR-07 | If the refund terms are breached, the request stays in the "cancellation request" status for manual processing by an operator | agreed | transcript 08.12, T17 |
| FR-08 | In manual processing, the operator decides case by case: process a full refund, a partial refund, or reject the request | agreed | transcript 08.12, T20 |
| FR-09 | While a request is in manual processing, the passenger waits for the decision; there are no intermediate statuses or notifications | agreed | transcript 08.12, T7, T20 |
| BR-12 | The refund terms written in the ticket at the time of purchase apply; later changes to the carrier's terms do not affect a ticket already sold | agreed | transcript 08.12, T18 |
| BR-13 | Every month Accounting, as standard, settles debit and credit with carriers and partners (other marketplaces, tour operators, etc.); that is when the service receives the withheld 15% | agreed | transcript 08.12, T19, T21 |
| BR-14 | A carrier's refund terms are written into the contract with it, with its agreement | agreed | transcript 08.12, T22 |
| FR-10 | A change to refund rules is handled by the Carrier curator: agrees it with the carrier and hands over a task to change the rules | agreed | transcript 08.12, T22 |
| BR-15 | If a partner sold a ticket for the service's trip, the refund is processed through the service | agreed | transcript 08.12, T24 |
| BR-16 | For a ticket sold by a partner, the service returns the money to the card used for payment | agreed | transcript 08.12, T25 |
| FR-12 | For cancellation requests, the Level 2 operator interface has a filter, without colour highlighting. A stuck refund is usually reported by the passenger | agreed | support transcript 09.12, T1 |
| FR-13 | A request about money not credited: the Level 2 operator checks the refund rules; if they are not breached, passes the case to the General manager, who has access to transactions | agreed | support transcript 09.12, T3, T10 |
| BR-17 | Reasons a refund is not credited: bank delay, a problem with the passenger's card, a payment gateway failure | agreed | support transcript 09.12, T4 |
| BR-18 | If there is a problem with the passenger's card, the passenger is referred to their own bank | agreed | support transcript 09.12, T5 |
| FR-14 | The passenger gets the result of the check by email and usually by SMS. The timeframe is not fixed when it depends on external parties | agreed | support transcript 09.12, T6 |
| FR-15 | The ticket cancellation is passed to the carrier automatically. A ticket with status ST-03 means either a transfer failure or a carrier to whom the cancellation is passed by phone or email | agreed | support transcript 09.12, T1, T8 |
| BR-19 | A refund is considered stuck if the money has not arrived within 3 business days and no problem is visible on the service's side | agreed | support transcript 09.12, T11 |
| FR-16 | A cancellation request can be created by a Level 1 or Level 2 operator. The operator states the reason: a link to the passenger's email or a short description of the conversation, one of the two is enough. If the refund rules are not breached, no extra approval is needed | agreed | support transcript 09.12, T12; AC review transcript 17.12, T6 |
| FR-11 | Any refund, full or partial, is technically a reversal of the original payment transaction, not a separate transfer | agreed | transcript 08.12, T25, T26 |
| FR-17 | Each ticket is a separate order with its own ID. Tickets bought together are grouped by phone, email or full name | agreed | PO transcript 09.12, T1 |
| FR-18 | Outbound and return tickets are refunded separately | agreed | PO transcript 09.12, T8 |
| FR-19 | The passenger sees the refund terms, including an individual deadline, in the ticket, on the trip page and on the carrier page | agreed | PO transcript 09.12, T2, T9 |
| FR-20 | Before confirming, the passenger sees whether the ticket can be refunded and the amount to be refunded: in the personal account or in the refund form on the website | agreed | PO transcript 09.12, T2, T11 |
| FR-21 | A submitted cancellation request cannot be cancelled, the process is irreversible | agreed | PO transcript 09.12, T5 |
| FR-22 | After the request, the passenger sees the status and the amount in the personal account | agreed | PO transcript 09.12, T6 |
| BR-20 | After departure a refund is usually not possible. Exceptions: on the carrier's initiative or for objective reasons (illness, accident, etc.). If the passenger missed the trip because of illness and has a medical certificate (usually a hospital stay), 100% is refunded | agreed | PO transcript 09.12, T4; transcript 22.12, T1 |
| FR-23 | All ticket operations (booking, refund, etc.) work in the time zone of the departure point; so do the refund limits (BR-07, BR-08) | agreed | AC review transcript 17.12, T1 |
| FR-24 | Before confirming the request, the passenger sees a warning that it cannot be cancelled | agreed | AC review transcript 17.12, T2 |
| FR-25 | In the personal account, the passenger sees all their tickets for the last 5 years | agreed | AC review transcript 17.12, T3 |
| FR-26 | When an operator creates the request, the system checks the refund terms automatically | agreed | AC review transcript 17.12, T4 |
| FR-27 | The operator finds the passenger's ticket in the admin panel by order ID, phone, email or full name | agreed | AC review transcript 17.12, T5 |
| FR-28 | If the passenger missed the trip because of illness and has no certificate, Support may pass the case to the carrier as a request. The refund is not guaranteed to the passenger | agreed | transcript 22.12, T2 |

> ⚠️ `[AI ASSUMPTION]` FR-17: grouping by full name is unreliable. Identical names of different people merge, and one passenger with two phones splits apart. Not critical for refunds, since each ticket is separate; for reconciliation and refund analytics (stage 5) this is an MDM task.
> ✅ The AI assumption on FR-21 (a warning before confirming) was confirmed at the AC review on 17.12: it is now FR-24.

> ⚠️ `[AI ASSUMPTION]` Stuck refunds are detected by the passenger, not the system: cancellation requests have no colour, and there is no check on the BR-19 timeframe. The operator does not see the reason, so every stuck refund goes to the General manager, and that is one person for all of support and operations. Arguments for WBS-03.3: show the operator the status from the bank or gateway and highlight requests older than 3 business days.

> ⚠️ `[AI ASSUMPTION]` FR-09: the passenger does not know that the request is being reviewed or how long to wait. A likely source of calls to support. WBS-03.2 ("see the refund status") may cover this, discuss with the Product Owner.

## 7. Integrations

| ID | With whom | What we send | Status | Source |
|---|---|---|---|---|
| INT-01 | Bank | a request for the refund transaction after the status change; data content TBD | agreed | transcript 08.12, T5 |
| INT-02 | Payment gateway | the payment reversal goes through it; failures are possible | agreed | support transcript 09.12, T4 |
| INT-03 | Carrier | ticket cancellation (external number), automatically; for some carriers by phone or email | agreed | support transcript 09.12, T1, T8 |

## 8. Out of scope

| ID | What we do not do in this feature | Status | Source |
|---|---|---|---|
| OOS-01 | Self-service refund and replacement when the carrier cancels a trip. Support handles them (BR-03, BR-04) | agreed | transcript 08.12, T1 |

## 9. Glossary

| Term | Meaning | Source |
|---|---|---|
| Voluntary refund | the passenger decided to refund the ticket themselves, the trip is not cancelled | transcript 08.12, T6 |
| Withholding | the part of the ticket price that is not returned in a voluntary refund; 15% by default (BR-05), different for some carriers (BR-08) | transcript 08.12, T6, T11 |
| Ticket price | the final amount for the passenger, the service commission is already in it; the 15% is calculated from the amount actually paid (BR-05) | transcript 08.12, T10; PO transcript 09.12, T7 |
| TK | transport company, the same as carrier | PO transcript 09.12, T2 |
| Individual terms | an agreement with a specific carrier on a different deadline or withholding percentage | transcript 08.12, T9, T11 |
| Carrier curator | a person at the service who manages the contract with the carrier and changes to its rules | transcript 08.12, T22 |
| External number | the ticket number in the carrier's system | support transcript 09.12, T1 |
| Level 1 / Level 2 operator | support levels: Level 1 informs and helps with purchases, Level 2 handles operational work with carriers | support transcript 09.12, T9 |
| Payment gateway | the system the payment reversal goes through | support transcript 09.12, T4 |
| General manager | head of support, operations and partly development; has access to transactions | support transcript 09.12, T10 |
| Monthly settlement | Accounting's settlement of debit and credit at the end of the month, after which the service receives the withheld amount | transcript 08.12, T19 |
| Personal account | the website section for a passenger with an account | transcript 08.12, T6 |
| Admin panel | the website interface for support, where statuses are changed | transcript 08.12, T5 |

## 10. Source map

| Source | Date | Who | What was taken from it |
|---|---|---|---|
| WBS | 04.12, agreed 09.12 | Claude's draft, agreed by Dmytro | epics, stories, the "Finance" role |
| `elicitation/2026-12-09_support_stuck_refunds.md` | 09.12 | Dmytro as Head of Support | operator filters, stuck refunds, reasons, support levels, General manager, 3-day threshold |
| `elicitation/2026-12-09_po_meeting.md` | 09.12 | Dmytro as Product Owner | ticket = order, separate refunds, what the passenger sees, 1-hour limit, after departure, irreversibility, discounts, refund form on the website without an account |
| `elicitation/2026-12-17_ac_review.md` | 17.12 | Dmytro as Product Owner | decisions on the AC validator's edits: time zone, warning, tickets for 5 years, automatic check of terms, ticket search by the operator, reason for the request |
| `elicitation/2026-12-22_open_questions.md` | 22.12 | Dmytro as the client | refund because of illness with and without a certificate, the stop for the individual deadline |
| `elicitation/2026-12-08_wbs_review.md` | 08.12–09.12 | Dmytro as client | T1–T8: trip cancellation, mechanism, 15%, statuses, timeframes. T9–T13: deadline, individual terms, without an account, "cancelled". T14–T21: automatic transition, terms in the ticket, costs, manual processing, monthly settlement. T22–T26: carrier curator, partners, transaction reversal |

## 11. Permissions matrix

| Action | Passenger with an account | Passenger without an account | Support | Finance |
|---|---|---|---|---|
| Start a voluntary refund | yes (T6) | through support or the website form (FR-04) | yes (T6) | TBD |
| Process a refund when a trip is cancelled | no (OOS-01) | no (OOS-01) | yes (T1) | TBD |
| See the status | yes, status and amount (FR-22) | TBD (Q-32) | yes (T5) | TBD |
| Cancel a cancellation request | no (FR-21) | no (FR-21) | no (FR-21) | no (FR-21) |

---

## Open questions

| ID | Question | Blocks | Addressee | Status |
|---|---|---|---|---|
| Q-01 | Up to what point before departure can a ticket be refunded online? | | Product Owner | closed: BR-07, BR-08 |
| Q-02 | 15% of what amount, and who keeps it? | | Finance | closed: BR-05 |
| Q-03 | What does support do if it could not reach the passenger? | | Head of Support | closed: BR-04 |
| Q-04 | Is the refund full when a trip is cancelled? | | Product Owner | closed: BR-03 |
| Q-05 | What mechanism does support use to process a refund? | | Tech Lead | closed: FR-01 |
| Q-06 | Does a self-service refund use the same mechanism? | | Tech Lead | closed: FR-01, BR-05 |
| Q-07 | What refund statuses exist in the database? | | Tech Lead | closed: ST-01, ST-02 |
| Q-08 | Timeframes and notifications | | Finance | closed: BR-06, FR-03 |
| Q-09 | Is the 15% the same for all carriers? | | Carrier curator | closed: BR-08 |
| Q-10 | Can a passenger without an account refund a ticket? | | Product Owner | closed: FR-04 |
| Q-11 | What does "cancelled" mean? What anomalies are there? | | Tech Lead | closed: ST-02 |
| Q-12 | Who moves the request to "cancelled"? | | Tech Lead | closed: FR-05 |
| Q-13 | Where are a carrier's individual terms stored, and who enters them? | | Carrier curator | closed: FR-06, BR-14, FR-10 |
| Q-14 | What does the carrier get on a refund, and who bears the costs on a cancellation? | | Finance | closed: BR-09, BR-10, BR-11 |
| Q-15 | What happens to the request if the terms are breached? | | Product Owner | closed: FR-07 |
| Q-16 | If the terms changed after purchase, do the terms in the ticket apply? | | Carrier curator | closed: BR-12 |
| Q-17 | Who bears the costs on a cancellation? | | Finance | closed: BR-10 |
| Q-18 | What does the operator do with a request where the terms are breached? | | Head of Support | closed: FR-08, FR-09 |
| Q-19 | With whom are debit and credit settled (closed: BR-13), and what goes into the settlement: sales, refunds, withholding, cancellations (the client does not know, ask Accounting)? | EP-04 | Finance | postponed: outside the client's expertise (T23) |
| Q-20 | Are tickets sold through partners refunded through us or through the partner? | | Product Owner | closed: BR-15 |
| Q-21 | A ticket from a partner: who returns the money, and to which card? | | Finance | closed: BR-16, FR-11 |
| Q-22 | Does the transaction reversal apply to all refunds? | | Tech Lead | closed: FR-11 |
| Q-23 | Are "cancellation request" and "refund request" the same status? | | Tech Lead | closed: ST-01 renamed |
| Q-24 | Is the cancellation passed to the carrier automatically, with the black filter catching failures? | | Tech Lead | closed: FR-15 |
| Q-25 | How do Level 1 and Level 2 operators differ? Who creates a cancellation request? | | Head of Support | closed: roles in section 2, FR-16 |
| Q-26 | Who is the manager with access to transactions? | | Head of Support | closed: the "General manager" role |
| Q-27 | After what period is a refund considered stuck? | | Product Owner | closed: BR-19 |
| Q-28 | Is a "request through the website" for a passenger without an account a request to support or a self-service refund? | | Product Owner | closed: FR-04 changed |
| Q-29 | A refund after departure for objective reasons: who decides and processes it, are documents needed? | EP-01 | Head of Support | partly closed: illness is closed (BR-20, FR-28); documents for an accident and other reasons are not named |
| Q-30 | How much is refunded in such an exception: the standard minus 15% or something else? | | Product Owner | closed: BR-20 (illness with a certificate, 100%) |
| Q-31 | Are individual deadlines (24 and 48 hours) also counted from the boarding stop? | | Carrier curator | closed: BR-08 |
| Q-32 | How does a passenger without an account find out the request status? | EP-03 | Head of Support | open |
| Q-33 | What does a Level 1 operator see for a ticket: before the request, whether it can be refunded and what amount; after the request, its status and amount? Filters by status are described only for Level 2, FR-20 describes visibility only for the passenger | EP-01, EP-03 | Head of Support | open (from the EP-01 decomposition, stories C and F) |
| Q-35 | Can a Level 1 operator create a request when the refund terms are breached? Who gives approval? FR-16 only says that without a breach no approval is needed | EP-01 | Head of Support | open (from the EP-01 decomposition, story G) |
