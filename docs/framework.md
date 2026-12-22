# Where the inspiration came from and what the lab added

> English translation. The lab worked in Ukrainian; original: https://github.com/dimelnychuk91-lgtm/ba-lab-claude

**Source:** DOU article «Від однієї юзер сторі до всього проєкту: фреймворк бізнес-аналітика на делівері-проектах із Claude» ("From a single user story to the whole project: a business analyst's framework for delivery projects with Claude"), by Volodymyr Kuzniar: https://dou.ua/forums/topic/62203/

Here is only what the lab took from the approach, in my own words, and what was added on top. Details are in the original.

## The idea in one paragraph

AI does not write requirements from scratch. It works with context files where every statement has a source. For each recurring BA activity there is a separate skill: an instruction with rules, an output format and examples. A skill is first done by hand on a real example, then written down and edited after every run. Decisions stay with the human: AI proposes edits, the human applies them.

## Context files

| File | What it holds | In the lab |
|---|---|---|
| Product Context | product rules with ID, status and source | `context/product_context.md` |
| Project Context | how the team works: formats, level of detail | `context/project_context.md` |
| Tech Context | systems, integrations, entities | `context/tech_context.md` |
| Stakeholders | roles and who decides what | `context/stakeholders.md` |
| Data Context | data sources, keys, quality rules | `context/data_context.md`, **added in the lab** |

## Activities and skills

| Activity | Input | Skill output | What the human does | Skill in the lab |
|---|---|---|---|---|
| Elicitation prep | context, epic | questions ordered by what they block, with an addressee | runs the meeting | `elicitation-prep` |
| Elicitation analysis | transcript | edits to the context with a source | checks and applies | `elicitation-analysis` |
| Epic decomposition | epic, context | stories with a split pattern, and gaps | checks | `decomposition` |
| AC | story, context | AC in EARS, open questions separately | checks one story at a time | `ac-ears` |
| AC validation | story with AC | a list of edits, not rewritten text | decides what to accept | `ac-validation` |
| S2T | description of sources | field → field with a rule and the rule's source | checks | `s2t`, **added in the lab** |
| Reconciliation plan | S2T, keys | checks at 5 levels with thresholds and SQL | checks | `recon-plan`, **added in the lab** |
| Change impact analysis | a new client answer | what to change, what to ask, what is missing | decides what to apply | `change-impact`, **added in the lab** |

Why the validator returns a list of edits: otherwise the human does not see what exactly changed and stops checking.

## EARS

Easy Approach to Requirements Syntax: a few sentence templates, each for its own type of situation.

| Template | How it reads |
|---|---|
| Ubiquitous | The system shall … |
| Event-driven | When …, the system shall … |
| State-driven | While …, the system shall … |
| Unwanted behaviour | If …, then the system shall … |
| Optional feature | Where …, the system shall … |

## Lab stages

1. **Scaffold:** system prompt, context files, WBS, IDs and statuses on rules, git from day one.
2. **Elicitation:** transcript, manual analysis, a skill built from it, a run on the next transcript.
3. **Meeting prep:** a skill that takes questions from the context, not from a generic checklist.
4. **Decomposition and AC:** manual decomposition of one epic, a skill built from it; AC in EARS and a validator.
5. **Data BA (added):** Data Context, S2T, reconciliation plan.
6. **Agent control (added):** a "mistake → rule" log and a skill test with a reference answer, see `eval/`.
