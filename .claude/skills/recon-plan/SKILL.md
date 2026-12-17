---
name: recon-plan
description: A plan for reconciling a source with our side in BA-Lab on five levels: count, amounts, keys, values, business rules. For each check: what, how, threshold, what a mismatch means, who investigates. Use when Dmytro writes "reconciliation plan", "reconciliation plan for …".
---

# Reconciliation plan

> English translation for reading. The lab and the skill test ran on the Ukrainian version: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Version 0.1 (17.12). Stage 5 of the plan.

## When to call

- There is an S2T (`data/s2t_*.md`) or at least the keys between sources in `context/data_context.md`.

## Input

1. `context/data_context.md`: sources, keys, DQ rules.
2. `data/s2t_*.md`: target and grain.
3. `context/product_context.md`: business rules, failure causes, who investigates what (roles).

## Five levels (from coarse to fine)

1. **Count:** rows on both sides for the period, taking into account what should exist on one side only.
2. **Amounts:** total amount and by breakdown (refund type, currency, day).
3. **Keys:** what is on one side and missing on the other, duplicate keys.
4. **Values:** field by field on joined rows (amount, currency, cancellation type, status).
5. **Business rules:** whether the data matches the product rules (withholding, deadlines, completeness on cancellation).

## Rules

1. **Every check has an anchor:** DQ, BR or FR. Without an anchor, it is a generic checklist.
2. **Explicit threshold:** zero mismatches or a tolerance (0.01 on rounding). A tolerance without a source is `[AI ASSUMPTION]` and a question.
3. **What a mismatch means:** name the likely causes from the context (BR-17: bank, card, gateway), do not invent new ones.
4. **Who investigates:** a role from the Product Context or `stakeholders.md`.
5. **Period and time cut:** which date field selects rows on each side, and what we do with rows on the period boundary.
6. **SQL sketch** for levels 1–3, so the check is reproducible. Field names from the S2T.
7. **Do not skip levels:** if the count did not match, still run the finer levels, but read them with that in mind.

## Output format

File `data/recon_plan_<target>.md`:

1. What we reconcile, period, time cut.
2. **Checks.** Table: ID | level | check | threshold | if it does not match | who investigates | anchor.
3. **SQL sketch** for levels 1–3.
4. **recon_result values** for the mart: dictionary of results.
5. **Open questions.**
