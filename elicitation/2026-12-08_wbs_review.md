# Transcript 08.12: WBS review

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

**Format:** chat. Claude asks questions, Dmytro answers as the client (product owner).
**Topic:** what from real-life refunds is not covered by the WBS draft.
**Timecodes:** question numbers T1–T26 are used instead (until 09.12 they were Q1–Q26, renumbered so they do not clash with open questions Q-xx). In the Product Context, references look like "transcript 08.12, T3".
**Record:** answers are paraphrased, meaning unchanged (with Dmytro's permission).

---

**T1. What happens when the carrier cancels a trip? Is that part of the feature?**
It depends on whether we know about the cancellation in advance.
- We know: we pass it to the support operators. They contact the passenger and, if they get through, inform them of the cancellation and arrange a ticket replacement or a refund.
- We don't know: the passenger contacts support themselves, then the same.

**T2 (= Q-05). When an operator processes a refund, does the money go the same way as with a self-service refund?**
See T5.

**T3. What does support do if they could not reach the passenger?**
Sends an email and processes a full refund to the card used for payment.

**T4. Is the refund on carrier cancellation full, with no withholding?**
Yes, the whole amount.

**T5. What mechanism does support use to process a refund?**
The operator changes the status in the database through the website admin panel. Then the bank carries out the transaction.

**T6. Does a self-service refund work through the same mechanism?**
If the passenger wants a refund on their own, a 15% fee is withheld. It can be done two ways: contact support or use the personal account. The money goes roughly the same way, only part of it is withheld.

**T7. What refund statuses exist in the database?**
Leaving anomalies aside, two: "refund request" and "cancelled".

**T8. How many days does the bank take to credit the money, and who notifies the passenger?**
1–3 business days, but usually almost immediately. The passenger gets a notification from the marketplace and from the bank.

---

## Second round (same day)

**T9 (closes Q-01). Up to what point can a ticket be refunded?**
Usually up to 1 hour before departure. Some carriers agreed their own terms with us: a day before or 48 hours before. Mostly these are seasonal carriers: resorts, seaside, transfers.

**T10 (closes Q-02). 15% of what amount, and who keeps it?**
The ticket price is final for the passenger, the service fee is already included. So the 15% is calculated from the ticket price. The withheld amount stays with the service.

**T11 (closes Q-09). Is the 15% the same for all carriers?**
It is the standard, but there are exceptions, as in T9: separate agreements with carriers.

**T12 (closes Q-10). Can a passenger without an account refund a ticket?**
Only through support.

**T13 (partly closes Q-11). What does "cancelled" mean? What anomalies are there?**
The refund has been processed, and the money has already been passed to the bank or is already on the passenger's card. Anomalies are usually related to a wrong status or a bank delay.

---

## Third round (same day)

**T14 (closes Q-12). Who moves the request to "cancelled"?**
The system. The operator only creates the request. If the refund terms are not violated, the system moves the request to "cancelled" on its own.

**T15 (partly closes Q-13). Where are the carrier's individual terms stored?**
On the carrier page and the trip page, and then in the ticket.

**T16 (closes Q-14). What does the carrier get on a refund, and who bears the costs when a trip is cancelled?**
On a voluntary refund the carrier gets nothing. When a trip is cancelled, the costs stay with the service. The fee is built into the price, so the service only earns it on a ticket that was actually used.

---

## Fourth round (same day)

**T17 (closes Q-15). What happens to the request if the refund terms are violated?**
The request stays for manual processing by an operator.

**T18 (closes Q-16). If the carrier changed the terms after the purchase, do the terms from the ticket apply?**
Yes.

**T19 (closes Q-17). What does "the costs of a cancellation stay with the service" mean?**
It means the costs of operational work, advertising and the transaction fee. The passenger gets back their own money. At the end of the month accounting reconciles debit and credit as standard, and that is when the service gets its 15%.

---

## Fifth round (same day)

**T20 (closes Q-18). What does the operator do with a request where the terms are violated? What does the passenger see?**
It depends on the specific situation. The operator can process a full refund, a partial one, or reject the request. The passenger just waits.

**T21 (partly closes Q-19). Who does accounting reconcile debit and credit with, and what goes into the settlement?**
With carriers and partners: other marketplaces, tour operators, etc. What exactly goes into the settlement is standard accounting, the client is not an expert here. A question for accounting.

---

## Sixth round (09.12)

**T22 (closes Q-13). Who enters the carrier's individual terms?**
We write the terms into the contract with the carrier, with the carrier's agreement. If the rules change, the carrier curator drafts the change, gets it agreed and hands over the task to change the rules.

**T23 (on Q-19). What goes into the monthly settlement?**
Discussed earlier (T21): this is standard accounting, the client is not an expert here.

**T24 (closes Q-20). Are tickets sold through partners refunded through us or through the partner?**
If a partner sells our trips, the refund goes through us.

**T25 (closes Q-21). The ticket was bought from a partner: who returns the money, and to which card?**
We do, to the card used for payment. Technically it is a reversal of the original transaction, not a separate new transaction.

**T26 (closes Q-22). Does the transaction reversal apply to all refunds, including partial ones?**
Yes. These situations are not a separate money transfer, they are a refund.
