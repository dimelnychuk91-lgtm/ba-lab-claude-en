# Transcript 09.12: stuck refunds

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

**Format:** chat. Claude asks questions, Dmytro answers as Head of Support.
**Topic:** how support learns about a stuck refund and what it does with it (WBS-03.3).
**Record:** answers are paraphrased, meaning unchanged.

---

**T1. How does support learn that a refund is stuck: does the passenger write in, or do you see it in the admin panel?**
The Level 2 operators' interface has color-coded filters for different ticket statuses:
- green: paid but not passed to the carrier (manual processing);
- red: need to check whether the required number of seats is available;
- black: cancelled, but for some reason still have an external number. The cancellation info needs to be passed to the carrier, or the cause checked.

The "cancellation request" status has no color, there is just a filter for it. Usually the passenger contacts us themselves.

**T2. What does the passenger contact you about most often: the request was not processed, or it was processed but the money did not arrive?**
The request was processed, but the money did not arrive on the card.

**T3. What does the operator do in that case? Do they see anything from the bank in the admin panel?**
The operator does not see the cause. They check the refund rules. If the rules are not violated and the refund did not go through, they pass the case to the manager who has access to transactions.

**T4. What does the manager usually find?**
A bank delay, problems with the passenger's card, or a payment gateway failure.

**T5. If the problem is with the card, for example it has been closed, how do you return the money?**
The passenger needs to contact their bank.

**T6. Who tells the passenger the result of the check, and how long does it take?**
Usually the passenger is sent an email and an SMS. The time varies a lot if it does not depend on us.

---

## Second round (after the skill's analysis)

**T7 (closes Q-23). Are "cancellation request" and "refund request" the same status?**
Yes, one status. The correct name is "Cancellation request".

**T8 (closes Q-24). Is the ticket cancellation passed to the carrier automatically, with the black filter catching failures?**
Yes. Or it holds carriers whose information has to be passed by phone call or email.

**T9 (partly closes Q-25). What is the difference between Level 1 and Level 2 operators?**
Level 1 mostly informs passengers and helps with booking and purchase. Level 2 has more permissions and does operational work with carriers: closing sales manually, passing on tickets, etc.

**T10 (closes Q-26). Who is the manager with access to transactions?**
The General manager, who is above support, operations and even a bit above development.

**T11 (closes Q-27). Is there a time after which a refund is considered stuck?**
3 business days, if no problem is visible on our side.

**T12 (closes Q-25). Who creates the cancellation request?**
Both levels. The operator gives the reason with a link to the email or a short description of the conversation. If the rules are not violated, no extra approval is needed.
