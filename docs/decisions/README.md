# Decision records

An ADR records a decision that later work must follow and that the code alone wouldn't explain: the graph, agents and
models, retrieval, the API contract, dependencies, hosting, where visitors' data goes, or how the work itself is done.
What the chatbot should do is a spec, in [`specs/`](../../specs/README.md), not an ADR.

The Architect writes them, from [`template.md`](template.md), as `ADR-NNN-the-decision-in-a-few-words.md`, numbered in
order.

| Status | Meaning |
| --- | --- |
| `Proposed` | Written, waiting for the owner |
| `Accepted` | The owner accepted it. It is in force |
| `Superseded` | Another ADR replaced it, and it links to that one |

Only the owner accepts a record, in words, on its pull request or issue. The Architect then writes `Accepted` in the
record and in the table below, with a link to those words, before the merge.

A rule keeps its number for good. To change one, edit the rule and add a dated line to the record's "History", in a pull
request the owner accepts. When the decision itself is replaced, write a new record and mark the old one `Superseded`.

The decisions made before these records are in `CLAUDE.md`, under "Key Design Decisions". Each gets an ADR when it is
next reconsidered, not before.

## The records

| Record | Status | Decision |
| --- | --- | --- |
| [ADR-001](ADR-001-each-role-is-a-skill-and-behaviour-is-built-from-a-spec.md) | [Accepted](https://github.com/aortegablasi96/career_conversation_chatbot/pull/12#issuecomment-8293056756) | Eight roles in four categories, one skill each in `.claude/skills/<category>-<role>/`; the flow is written only in `CLAUDE.md`; behaviour is built from an approved spec in `specs/` |
| [ADR-002](ADR-002-the-agents-use-gpt-6-luna-without-reasoning.md) | Proposed | The agents use `gpt-6-luna` with no reasoning: the filter and the query normalizer now, the contact and conversation agents before 2027-01-14 |
