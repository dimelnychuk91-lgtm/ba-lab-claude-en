# Tech Context

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

So that the AI does not invent entities and systems that do not exist.

## Stack

TBD

## Systems and integrations

| System | Role | Owner | Status | Source |
|---|---|---|---|---|
| Website: personal account | the passenger submits a voluntary refund request | TBD | agreed | transcript 08.12, T6 |
| Website: refund form without an account | the passenger enters the ticket number and phone number and makes the refund | TBD | agreed | PO transcript 09.12, T11 |
| Website: admin panel | support changes the refund status in the database | TBD | agreed | transcript 08.12, T5 |
| Database | stores the refund status | TBD | agreed | transcript 08.12, T5, T7 |
| Website: carrier and trip pages | refund terms are set there and carried over into the ticket | TBD | agreed | transcript 08.12, T15 |
| System: automatic status transition | moves the request to "cancelled" if the terms are not broken | TBD | agreed | transcript 08.12, T14 |
| Level 2 operator interface | filters by ticket status, including cancellation requests | TBD | agreed | support transcript 09.12, T1 |
| Payment gateway | performs the payment reversal | TBD | agreed | support transcript 09.12, T4 |
| Bank | performs the refund transaction to the card, sends the passenger its own notification | external | agreed | transcript 08.12, T5, T8 |

## Architecture decisions

| ID | Decision | Why | Status | Source |
|---|---|---|---|---|

## Entities

Must match section 4 of the Product Context.

| Entity | Key | Where it lives | Status | Source |
|---|---|---|---|---|
| Ticket | order ID (each ticket is a separate order) | database | agreed | transcript 08.12, T1; PO transcript 09.12, T1 |
| Carrier | TBD | database | agreed | transcript 08.12, T15 |
| Trip | TBD | database | agreed | transcript 08.12, T15 |
| Refund | TBD | database | agreed | transcript 08.12, T5, T7 |
| Reversal of the payment transaction | TBD | bank | agreed | transcript 08.12, T5, T25, T26 |
