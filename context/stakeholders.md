# Stakeholders

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

Fictional roles, no names. Needed so that every open question has an addressee.

## Roles

| Role | Responsible for |
|---|---|
| Product Owner | priorities and decisions on product behaviour |
| Head of Support | passenger experience, stuck refunds, complaints |
| Finance | money, fees, reconciliation with carriers |
| Carrier curator | the carrier's contract and refund terms; drafts and agrees rule changes (before 09.12 the draft called this role "Partner manager") |
| Tech Lead | systems, integrations, constraints |
| General manager | head of support, operations and partly development; investigates stuck refunds, has access to transactions |
| Accounting (part of Finance) | monthly settlement of debit and credit; knows what goes into the settlement (Q-19) |
| Carriers, partners (external) | parties to the monthly settlement; partners are other marketplaces, tour operators and so on |

## RACI

R does the work, A makes the decision, C is consulted, I is kept informed.

| Decision | Product Owner | Head of Support | Finance | Carrier curator | Tech Lead |
|---|---|---|---|---|---|
| When a ticket can be refunded | A | C | I | R | C |
| Withholding rules | A | I | C | R | I |
| Refund of the service fee | C | I | A | I | I |
| Statuses and stuck refunds | A | R | I | I | C |
| Reconciliation with carriers | I | I | A | R | C |

> ⚠️ The RACI split is an `[AI ASSUMPTION]`, check it at stage 1.
