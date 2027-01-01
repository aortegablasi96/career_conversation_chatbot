# ADR-001: Each role is a skill, and behaviour is built from an approved spec

Status: Accepted

Date: 2027-01-01

## Context

The chatbot speaks as a real person to recruiters and employers. Most of its behaviour is set by prompts, models and
retrieval, and the intended behaviour isn't written down anywhere else, so nobody can tell a bug from a choice. There is
no test suite, evaluation set or CI, and a push to `main` deploys.

It is built by one owner working through Claude Code sessions. Without written roles, each session decides again what it
may change, what needs the owner, and what counts as checked.

The owner's other repositories work through role skills. Two things learned there apply here: Claude Code doesn't find
skills inside category folders, so the category has to go in the folder's name; and a large set of roles is too heavy
for one person's project.

## Decision

1. Each role is one Claude Code skill, at `.claude/skills/<category>-<role>/SKILL.md`. The categories are `workflow`,
   `execution`, `project-management` and `governance`.
2. A skill's `name` is the role alone, so the Architect starts with `/architect`.
3. There are eight roles:
   - `workflow`: **Designer**, **Architect**, **Tester**;
   - `execution`: **Backend Builder**, **Frontend Builder**;
   - `project-management`: **Issue Writer**, **Release Manager**;
   - `governance`: **Reviewer**, for both truth about Andreu and visitors' privacy.
4. The flow, Ready and Done are written only in `CLAUDE.md`, which names every role. A role skill points there and
   doesn't repeat them.
5. What the chatbot should do is written in `specs/<capability>/spec.md`. A change to behaviour is built only from an
   `Approved` spec, and only the owner approves one. `CLAUDE.md` says which changes need no spec.
6. Requirements, evaluation cases, acceptance criteria and the rules of a record are numbered for good. Each acceptance
   criterion names its source.
7. A capability gets its spec when its behaviour is next changed. Existing behaviour isn't specified in advance.
8. Adding, removing or merging a role, or moving the specs, changes this record.

## Visitors' Data

None. This record is about how the work is done. The repository is public, so specs, issues and reports use fictional
people only.

## Alternatives Considered

### A fuller set of roles

A separate ADR Writer, Design Recorder, Refactoring Reviewer and Privacy Reviewer. More hand-offs than a one-person
project can use. The Architect takes the first and third, the Designer the second, and the Reviewer the fourth. Not
chosen by the owner.

### Fewer roles, with one Builder

Lighter, but the Python backend and the Next.js frontend are built, run and deployed differently, and one skill would
have to carry both.

### Specs as comments on the issues

They aren't versioned with the code, a pull request can't change them, and a capability's behaviour ends up spread over
several issues. Not chosen by the owner.

## Consequences

- A session can tell what it may decide, what it must hand over, and what it checks against.
- The first change to any capability costs more, since its spec is written first. Later ones cost less.
- There are eight skills to keep in step with `CLAUDE.md`. Rule 4 keeps that to one place for the flow.
- Nothing enforces the flow: there is no CI or branch protection, so it holds only as far as each session and the owner
  follow it.
- Cases are run by hand until an evaluation suite exists.

## Related Work

- #5, the Epic, with the owner's answers of 2027-01-01: eight roles (1A) and specs as files (2A).
- #6, which adds this record, the flow and the templates. #7 to #10 write the skills. #11 tries the flow and corrects it.

## History

- **2027-01-01.** Written as `Proposed`, for #6.
- **2027-01-02.** [Accepted by the owner](https://github.com/aortegablasi96/career_conversation_chatbot/pull/12#issuecomment-8293056756), on #12.
