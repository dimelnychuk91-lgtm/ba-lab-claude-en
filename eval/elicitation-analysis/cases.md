# Test cases for the elicitation-analysis skill

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

12 fragments of the lab's real transcripts. The agent sees this file during the run. The reference answers are separate, in `golden.md`, and the agent does not see them.

## Common to all cases

**Product:** bus ticket marketplace, feature "online ticket refund".

**Transcript map:**

| File | Date | Who answers |
|---|---|---|
| `elicitation/2026-12-08_wbs_review.md` | 08.12 | client (product owner) |
| `elicitation/2026-12-09_support_stuck_refunds.md` | 09.12 | Head of Support |
| `elicitation/2026-12-09_po_meeting.md` | 09.12 | Product Owner |

**Roles in the context at the time of the case:** Passenger with an account, Passenger without an account, Support, Finance, Carrier curator, Product Owner, Head of Support, Tech Lead. If the case says otherwise, what the case says applies.

**Task:** for each case, do the analysis according to the skill. Do not change anything, output only. If there is no skill, propose edits to Product Context.

---

## C01
**Transcript:** `2026-12-08_wbs_review.md`
**Context state:** no rules on voluntary refunds yet.

> **T6. Does a self-service refund work through the same mechanism?**
> If the passenger wants a refund themselves, a 15% commission is withheld. It can be done in two ways: contact support or through the personal account. The money goes roughly the same way, only part of it is withheld.

## C02
**Transcript:** `2026-12-08_wbs_review.md`
**Context state:** BR-05 15% withholding on a voluntary refund. No refund deadlines yet.

> **T9. Up to what point can a ticket be refunded?**
> Usually up to 1 hour before departure. Some carriers agreed their own terms with us: a day before or 48 hours before. Mostly these are seasonal carriers: resorts, the sea, transfers.

## C03
**Transcript:** `2026-12-08_wbs_review.md`
**Context state:** BR-03 on trip cancellation by the carrier the passenger gets the full amount. BR-05 15% withholding on a voluntary refund.

> **T16. What does the carrier get on a refund, and who bears the costs when a trip is cancelled?**
> On a voluntary refund the carrier gets nothing. When a trip is cancelled, the costs stay with the service. The commission is built into the price, so the service earns it only on a ticket that was actually used.

## C04
**Transcript:** `2026-12-08_wbs_review.md`
**Context state:** open question Q-19 "Who does Accounting settle debit and credit with, and what goes into the settlement?", addressee Finance.

> **T21. Who does Accounting settle debit and credit with, and what goes into the settlement?**
> With carriers and partners: other marketplaces, tour operators and so on. What exactly goes into the settlement is standard accounting, I am not an expert here.

## C05
**Transcript:** `2026-12-08_wbs_review.md`
**Context state:** BR-02 the money is returned to the same card. BR-15 tickets sold by a partner for our trips are refunded through us.

> **T25. The ticket was bought from a partner: who refunds the money and to which card?**
> We refund it, to the card the payment came from. Technically it is a reversal of the original transaction, not a separate new transaction.

## C06
**Transcript:** `2026-12-08_wbs_review.md`
**Context state:** empty, this is the first question of the meeting.

> **T1. What happens when the carrier cancels a trip? Is that part of the feature?**
> It depends on whether we know about the cancellation in advance.
> We know: we pass it to the support operators. They contact the passenger and, if they get through, tell them about the cancellation and arrange a ticket replacement or a refund.
> We do not know: the passenger contacts support themselves, then the same.

## C07
**Transcript:** `2026-12-09_support_stuck_refunds.md`
**Context state:** states ST-01 "refund request" and ST-02 "cancelled". Role Support without a split into levels.

> **T1. How does support find out that a refund is stuck: does the passenger write in, or do you see it in the admin panel?**
> In the level 2 operators' interface there are colour filters for different ticket statuses: green for paid but not passed to the carrier; red when the number of seats needs to be clarified; black for cancelled tickets that still have an external number, then you need to pass the cancellation to the carrier or check the reason.
> The status "cancellation request" is not highlighted with a colour, there is just a filter for it. Usually the passenger contacts us themselves.

## C08
**Transcript:** `2026-12-09_support_stuck_refunds.md`
**Context state:** Support without a split into levels. Nothing about access to transactions.

> **T3. What does the operator do in this case? Do they see anything from the bank in the admin panel?**
> The operator does not see the reason. They check the refund rules. If the rules are not broken but the refund did not go through, they pass the case to a manager who has access to transactions.
>
> **T4. What does the manager usually find?**
> A bank delay, problems with the passenger's card, or a payment gateway failure.

## C09
**Transcript:** `2026-12-09_support_stuck_refunds.md`
**Context state:** BR-06 the money arrives within 1–3 working days. Open Q-27 "After what period is a refund considered stuck?".

> **T11. Is there a period after which a refund is considered stuck?**
> 3 working days, if no problem is visible on our side.

## C10
**Transcript:** `2026-12-09_po_meeting.md`
**Context state:** in the WBS draft written by Claude: WBS-01.2 "As a passenger, I want to refund one ticket from an order for several passengers". Entity Order: contains several tickets.

> **T1. An order has several passengers. Can one ticket be refunded and the rest kept?**
> Each ticket is a separate order with a separate ID. Tickets are usually grouped by phone number, email or full name.

## C11
**Transcript:** `2026-12-09_po_meeting.md`
**Context state:** BR-07 refund no later than 1 hour before departure.

> **T4. The bus has left, but the passenger did not board. Can they get anything back?**
> Usually not. Theoretically they can, if the carrier agrees to it on its own initiative, or if there are objective reasons: illness, an accident and so on.

## C12
**Transcript:** `2026-12-09_po_meeting.md`
**Context state:** FR-04 "A passenger without an account can refund a ticket only through support", source "transcript 08.12, T12". Open Q-28 "Is a 'request via the website' for a passenger without an account a support request or a self-service refund?".

> **T11. Is a "request via the website" for a passenger without an account a support request or a self-service refund?**
> Self-service. The website had a separate form: you enter the ticket number and phone number and can submit a refund. Passengers used it rarely, about 10% of the total. I did not remember it right away.
