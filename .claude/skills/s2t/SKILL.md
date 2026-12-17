---
name: s2t
description: Source-to-target mapping (S2T) from the source description in BA-Lab: a field → field table with a transformation rule, nullable, rule source and TBD where unknown. Use when Dmytro writes "make an S2T", "mapping for …", "source to target".
---

# S2T from the source description

> English translation for reading. The lab and the skill test ran on the Ukrainian version: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Version 0.1 (17.12). Stage 5 of the plan: the data part, which the article does not have.

## When to call

- There is a description of sources in `context/data_context.md` (fields, types, keys) and it is clear what the target is for: reconciliation, report, mart.

## Input

1. `context/data_context.md`: sources, fields, keys, quality rules, classification.
2. `context/product_context.md`: business rules that the transformations grow from.
3. From Dmytro: the target (table or mart) and its grain. If not stated, propose a grain and wait for "yes".

## Rules

1. **Grain in the first line:** one row of the target = what exactly. Without the grain, the mapping cannot be checked.
2. **Every target field has a source or the mark "calculated".** A field without a source is TBD with a question.
3. **Explicit transformation rule:** type cast, date format, separator, time zone, value dictionary. "As is" is also a rule, write it down.
4. **Nullable with a reason.** An empty field has a business meaning (there is no bank row yet), not "it just happened".
5. **Rule source:** an ID from the Product Context (BR, FR) or DQ from the Data Context. Without a source, `[AI ASSUMPTION]`.
6. **PII:** do not take PII-class fields into the target without need. If we take them, explain why.
7. **Value dictionaries** of different systems are brought to one target language and shown as a table.
8. **Do not decide silently.** Where there are two options, pick one, mark it `[AI ASSUMPTION]` and give a question with an addressee.

## Output format

File `data/s2t_<target>.md`:

1. Target, grain, sources and how they join.
2. **Mapping.** Table: target field | type | source.field | transformation rule | nullable (why) | rule source.
3. **Value dictionaries.**
4. **What we do not take and why** (PII, technical fields).
5. **Open questions:** existing Q-xx and new ones (proposal, with an addressee).
