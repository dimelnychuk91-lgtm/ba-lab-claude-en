# Data Context: data for refund reconciliation

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Stage 5 of the lab (17.12). The data part of the feature: reconciliation of our refund requests with the bank's register (EP-04, WBS-04.1, WBS-04.2).
> **Product rules** come from `product_context.md` and have a status and source there.
> **Fields, formats and quality rules** were invented by Claude for learning and are marked `[AI ASSUMPTION]`. The client has not confirmed them.

## 1. Sources

| ID | Source | What it holds | Frequency | Owner | Status |
|---|---|---|---|---|---|
| SRC-01 | Database, refund requests | one request = one ticket (FR-17), status ST-01 / ST-02 | online | Tech Lead | agreed as a system (Tech Context); field list `[AI ASSUMPTION]` |
| SRC-02 | Database, payments | the ticket payment; its reversal is the refund (FR-11) | online | Tech Lead | `[AI ASSUMPTION]`: a separate payments table is not mentioned in the context |
| SRC-03 | Refund register from the bank | transaction reversals the bank has performed | daily, CSV file | Bank (external), received by Finance | `[AI ASSUMPTION]` entirely |

## 2. Source fields `[AI ASSUMPTION]`

**SRC-01, refund requests**

| Field | Type | Meaning | Class | Link to rule |
|---|---|---|---|---|
| order_id | string | order ID = ticket ID | key | FR-17 |
| status | string | `cancel_request` / `cancelled` | operational | ST-01, ST-02 |
| channel | string | `cabinet` / `site_point` / `support` | operational | FR-02, FR-04, FR-16 |
| created_by | string | operator ID, empty for the passenger | personal (employee) | FR-16 |
| reason | text | reason given by the operator | operational | FR-16 |
| refund_type | string | `voluntary` / `carrier_cancel` / `manual` | operational | BR-03, BR-05, FR-08 |
| withheld_pct | decimal | withholding percentage of the ticket | financial | BR-05, BR-08, BR-12 |
| refund_amount | decimal(12,2) | amount to refund | financial | BR-05, BR-03, FR-08 |
| created_at | timestamp | when the request was created | operational | |
| cancelled_at | timestamp | when it was moved to "cancelled" | operational | FR-05 |

**SRC-02, payments**

| Field | Type | Meaning | Class | Link to rule |
|---|---|---|---|---|
| order_id | string | order ID | key | FR-17 |
| payment_txn_id | string | ID of the payment transaction in the gateway | key | FR-11 |
| paid_amount | decimal(12,2) | amount actually paid, after discount | financial | BR-05 |
| currency | char(3) | payment currency | financial | |
| partner_id | string | partner, if the ticket was sold by a partner | operational | BR-15, BR-16 |
| passenger_phone, passenger_email, passenger_name | string | contacts by which tickets are grouped | PII | FR-17 |

**SRC-03, bank register**

| Field | Type | Meaning | Class |
|---|---|---|---|
| bank_ref | string | operation ID in the bank | bank key |
| original_txn_id | string | ID of the payment that was reversed | join key |
| reversal_type | string | `FULL` / `PARTIAL` | financial |
| amount | string, comma as decimal separator | reversal amount | financial |
| currency | char(3) | currency | financial |
| card_mask | string | card mask `4441********1234` | PII |
| bank_status | string | `DONE` / `REJECTED` / `PENDING` | operational |
| processed_at | string `DD.MM.YYYY HH:MM`, bank time | when it was performed | operational |

## 3. Keys and joins

| Join | How | Status |
|---|---|---|
| Request → payment | SRC-01.order_id = SRC-02.order_id, 1:1 | `[AI ASSUMPTION]` based on FR-17 |
| Payment → bank row | SRC-02.payment_txn_id = SRC-03.original_txn_id, 1:0..1 | `[AI ASSUMPTION]` based on FR-11; Q-45 |

## 4. Quality rules

| ID | Rule | From | Status |
|---|---|---|---|
| DQ-01 | order_id is unique among requests | FR-17, FR-21 (one request, irreversible) | product rule agreed; check `[AI ASSUMPTION]` |
| DQ-02 | refund_amount ≤ paid_amount | BR-05, BR-03 | same |
| DQ-03 | voluntary without individual terms: refund_amount = paid_amount × 0.85 (rounded to 0.01) | BR-05 | same; rounding rule Q-46 |
| DQ-04 | carrier_cancel: refund_amount = paid_amount | BR-03 | same |
| DQ-05 | a request in "cancelled" has a bank row `DONE` within 3 working days | BR-06, BR-19 | same |
| DQ-06 | bank currency = payment currency | `[AI ASSUMPTION]` | Q-47 |
| DQ-07 | card_mask does not contain the full card number | `[AI ASSUMPTION]` | |

## 5. Field classification

| Class | Fields | Access rule `[AI ASSUMPTION]` |
|---|---|---|
| PII | passenger_phone, passenger_email, passenger_name, card_mask | not taken into the reconciliation mart, except the mask; access for Finance and General manager |
| Financial | paid_amount, refund_amount, withheld_pct, amount, currency | Finance, General manager |
| Operational | statuses, channels, dates, reason | Level 2 support, Finance |

## Open data questions

| ID | Question | Blocks | Addressee |
|---|---|---|---|
| Q-45 | By which key does the bank return rows in the register: the payment ID, our order_id or its own? | join SRC-02 → SRC-03 | Tech Lead |
| Q-46 | How is the amount rounded after the 15% withholding? | DQ-03 | Finance |
| Q-47 | Are payment and refund always in the same currency? | DQ-06 | Finance |
| Q-48 | Is the bank register daily and complete, or only changes? Does it repeat `PENDING` rows? | reconciliation plan | Tech Lead |
