---
name: change-impact
description: Change impact analysis in BA-Lab. Input is a new client answer; output is a list of places in the documents to change, what is missing and what to ask. Use when Dmytro writes "the client changed their mind", "what does this change affect", "the client now wants …".
---

# The client changed their mind: what the change affects

> English translation for reading. The lab and the skill test ran on the Ukrainian version: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

> Version 0.2 (22.12). 0.1 found everything, but Dmytro estimated a full check of the answer at half an hour, longer than searching by hand. 0.2 makes the answer short and quick to verify.

## When to call

- The client changed an agreed rule or added a condition to it.
- Not for new topics the context says nothing about: that is `elicitation-analysis`.

The skill only makes the list. Documents change after "apply".

## Input

1. The client's words and the source: who, when, where.
2. All of `context/`, `decomposition/`, `ac/`, `data/`.

## Steps

1. **Take the change apart.** Was, now, under what condition. Separately: what the client did not say.
2. **Find direct matches.** The old value in every form: a number, a word, a derived formula or multiplier, an example, a story title, the glossary. Read every file to the end, do not stop at the first match.
3. **Follow the references.** For every changed ID find everything that refers to it: stories, AC, fields, checks. Repeat for what is found.
4. **Check the data.** Do the sources have everything the new condition needs. If a field is missing, it is a gap.
5. **Check neighbouring rules.** Exceptions, individual terms, boundaries, time, records already created. Does the new condition conflict with them.
6. **Separate what is not affected.** A few nearest places that look similar but stay as they are, and why.

## Rules

1. **Evidence for every row:** an ID or a file and the words of the document that make it affected.
2. **"Change exactly" and "depends on the answer" are separate.** First: the document would otherwise hold an untruth. Second: without the client's answer it is impossible to say whether to change it.
3. **Look for the answer in the context first.** If a rule already answers the question, refer to it instead of asking the client.
4. **Do not invent new behaviour.** What the client did not say is a question.
5. **Search fully, write briefly.** Collect similar places in one row and name each. No explanations of what the quote already shows. The whole answer is up to 3500 characters.
6. **Do not repeat.** Every place is mentioned once, in the section that matters most for it.

## Output format

1. **The change** in one sentence: was, now.
2. **Change exactly.** Table: where | exact quote now | becomes. The quote is short, so that it can be found by search. Dmytro verifies the quote, not the reasoning.
3. **Depends on the answer.** Up to 5 questions to the client, the most blocking first. Under each, one line with the places that change depending on the answer.
4. **Already decided by the rules:** up to 4 lines, what follows from the context and by which ID. Here Dmytro only agrees or objects.
5. **What is missing:** fields, AC, stories. One line each.
6. **Not affected:** one line with IDs.

## Example on another change

"A refund is stuck not after 3 working days, but after 5".
- Change exactly: BR-19 ("within 3 working days"), RC-12 (threshold > 3), the values `stuck` and `in transit` in the mart.
- Depends on the answer: does the term promised to the passenger change? If so, BR-06 ("1–3 working days") too.
- Not affected: BR-18, the passenger is still directed to the bank.
