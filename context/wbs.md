# WBS: online ticket refund

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Claude's draft of 04.12, corrected after the transcripts of 08.12 and 09.12.

**Status:** agreed by Dmytro on 09.12 (PO transcript 09.12, T10)
**Feature goal:** the passenger refunds a ticket on their own on the website or in the app, without calling support, and gets the money back to their card.

## EP-01. Refund request

| ID | Parent story |
|---|---|
| WBS-01.1 | As a passenger, I want to see whether my ticket can be refunded, so that I do not have to write to support |
| WBS-01.2 | As a passenger, I want to refund one ticket out of several bought together (FR-17, FR-18). ~~From an order for several passengers~~: Claude's assumption refuted, each ticket is a separate order (PO 09.12, T1) |
| WBS-01.3 | As a passenger without an account, I want to refund a ticket through support or on my own on the website, using the ticket number and phone number (FR-04). Claude's initial assumption ("on my own, using the order number and email") was wrongly marked as refuted on 08.12; in fact it is **partly confirmed**: self-service refund exists, but by phone number, not email (PO 09.12, T11) |

## EP-02. Amount calculation

| ID | Parent story |
|---|---|
| WBS-02.1 | As a passenger, I want to see the refund amount and the withholding before I confirm |
| WBS-02.2 | As a marketplace, we want to withhold the standard 15% and take carriers' individual terms into account (BR-05, BR-08). Claude's assumption about carrier rules was partly confirmed: there is a standard, and there are exceptions too (08.12, T6, T11) |
| WBS-02.3 | ~~What amount the 15% is calculated from and who keeps it~~: closed 08.12, T10 (from the ticket price, the service keeps it). Candidate for removal from the WBS |

## EP-03. Money refund

| ID | Parent story |
|---|---|
| WBS-03.1 | As a passenger, I want to get the money back to the same card and know when |
| WBS-03.2 | As a passenger, I want to see the refund status |
| WBS-03.3 | As support, I want to see stuck refunds and the reason |

## EP-04. Reconciliation with carriers

| ID | Parent story |
|---|---|
| WBS-04.1 | As finance, we want to reconcile refunds with each carrier every month |
| WBS-04.2 | As finance, we want to see mismatches with the reason |

> EP-04 is the bridge to stage 5 of the plan (S2T and the reconciliation plan).
