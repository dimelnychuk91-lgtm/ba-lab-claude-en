# Transcript 09.12: meeting with the Product Owner

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

**Format:** chat. Questions from the prep `elicitation/2026-12-09_po_prep.md` (same T numbers), Dmytro answers as Product Owner.
**Record:** answers are paraphrased, meaning unchanged.

---

**T1. The order has several passengers. Can one ticket be refunded and the rest kept?**
Each ticket is a separate order with its own ID. Tickets are usually grouped by phone number, email or full name.

**T2. Does the passenger see, before confirming, that the ticket can be refunded and the amount after withholding?**
They see it in the personal account or when submitting a request through the website. The terms are listed on the trip page, on the carrier page and in the ticket.

**T3. Which stop is "1 hour before departure" counted from?**
From the stop where the passenger boards.

**T4. The trip has left and the passenger did not board. Can they get anything back?**
Usually not. Theoretically they can, if the carrier agrees to it on its own initiative, or if there are objective reasons: illness, an accident, etc.

**T5. Can the passenger cancel their cancellation request while it is in manual processing?**
No. Once the request is submitted, the process is irreversible.

**T6. What does the passenger see in the personal account after the request?**
Status and amount.

**T7. Ticket with a discount or promo code: is the 15% from the price actually paid?**
Yes.

**T8. Outbound and return tickets: can only one direction be refunded?**
Yes, separately.

**T9. A carrier with a 48-hour deadline: does the passenger see the deadline?**
They see it in the ticket and on the trip or carrier page.

**T10. Do you approve the WBS?**
Asked where to see the current state. Answer: `context/wbs.md`. No approval yet.

---

## After the skill's analysis

**T11 (closes Q-28). Is a "request through the website" for a passenger without an account a support request or a self-service refund?**
Self-service. The website had a separate refund form: you enter the ticket number and the phone number and can submit a refund. Passengers used it little, about 10% of the total. Didn't remember it right away.
