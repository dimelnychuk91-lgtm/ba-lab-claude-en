# Project Context: how we work

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

Conventions that keep all artifacts in one style. Taken from the article and the comments on it.

## Questions

- One question = one decision.
- The most blocking question goes on top.
- Every question has an addressee from `stakeholders.md` and a list of what it blocks.

## Assumptions

- Every assumption is marked TBD and has an open question Q-xx.
- AI assumptions are marked `[AI ASSUMPTION]` and do not go into the Product Context without a check.

## Level of detail

- We write product behaviour and rules: who, what, when, under what condition, what the result is.
- We do not write button placement, colours, interface texts.
- Exception: a UI decision that changes behaviour (for example, a refund is available only from the order card).

## Context and implementation

- The Product Context holds the **agreed** state of the product, not the implemented one.
- Implementation status lives in the task tracker, not here.
- A mismatch between the context and what has been built is either a bug or a change. A change is recorded as an edit with a new source.

## Documents for the client

- Names of the client's people do not go into client documents, only roles.

## AC format

- EARS (templates in `docs/framework.md`) or Given/When/Then. We choose at stage 4.
