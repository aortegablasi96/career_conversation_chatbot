# Specs

One folder per capability of the chatbot, holding its `spec.md`: what the chatbot should do, and the cases that prove
it. The spec is the source of truth for that behaviour. A story's criteria trace to its requirements, and the Tester
checks what was built against it. Who does what, and when, is in `CLAUDE.md`'s Workflow section.

```text
specs/
  template.md              copy it for a new spec
  <capability>/spec.md     one per capability, such as contact/spec.md
```

A capability is something a visitor would recognise (being put in contact with Andreu, asking in another language), not
a module or an agent. A capability gets its spec when its behaviour is next changed, not before.

## Status

| Status | Meaning |
| --- | --- |
| `Draft` | Being written, or waiting for the owner. Nothing is built from it |
| `Approved` | The owner approved it. Stories may be built from it |
| `Superseded` | Another spec replaced it, and it links to that one. Kept for its history |

Only the owner approves a spec, in words, on its pull request or issue. The Designer then writes `Approved` in the spec
and in the table below, with a link to those words, before the merge. Silence is not approval, and neither is a guess.

## Changing an approved spec

By a pull request the owner approves, before or together with the code that follows it. The change is written into the
requirement itself, and a dated line in "History" says what changed and why. The version on `main` stays `Approved` and
in force until the new one is merged.

If building shows that a spec is wrong, the spec is corrected and approved first, then the code.

## Numbering

Requirements are `R1`, `R2`… and evaluation cases `E1`, `E2`…, each series running through the whole spec. A number is
permanent:

- a reworded requirement keeps its number;
- a new one takes the next free number, wherever it sits in the document;
- a dropped one stays, struck through, with the reason. Its number is never used again.

Issues, pull requests and reports cite them by capability and number: «contact R3», «contact E2».

## The specs

| Capability | Spec | Status | What it covers |
| --- | --- | --- | --- |

None yet. The first is the contact flow's, in #11.
