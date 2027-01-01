# Spec: Capability

Status: Draft

Date: YYYY-MM-DD

Follows: the ADRs this capability must respect, by number, or "none".

<!-- Numbering, statuses and approval: specs/README.md. Write each requirement so that a Tester can say met or not met
from a conversation or a response. Say what the chatbot does, not how the code does it. A section that doesn't apply
says "None" in one line. Everyone named in an example is fictional: this repository is public. -->

## 1. The Visitor and the Need

Who uses this, what they want, and what goes wrong today.

## 2. Behaviour

What the chatbot does, in the order a visitor meets it.

- **R1.** …
- **R2.** …

## 3. What It Never Does

What it refuses, and what it says or does instead. Include any statement about Andreu it must not make.

- **R3.** …

## 4. When Something Is Missing or Fails

The visitor leaves something out, the knowledge base has no answer, an outside service fails: what the visitor sees.

- **R4.** …

## 5. Languages and Follow-ups

What must hold in English, Spanish, Italian and Catalan, and when a question depends on the one before.

- **R5.** …

## 6. Where It Applies

Any difference between the web chat, the career site, Telegram and the API, or "the same everywhere".

## 7. Data

What the visitor gives, what is kept and for how long, and which outside service receives it, under which ADR.

## 8. Evaluation Cases

What the Tester runs. Each requirement is covered by at least one case. Model output varies, so the expected result is
what must be true of the reply, not its exact words. Mark a case that sends a real notification.

| Case | Covers | The conversation, word for word | Expected |
| --- | --- | --- | --- |
| **E1** | R1 | | |
| **E2** | R3 | | |

## 9. Not Included

What this spec leaves out on purpose.

## 10. Open Questions

Numbered, each with its options and a recommendation. An answered one keeps its number and gains the answer, with its
date and link. The spec can't be `Approved` while one is open. "None" when there are none.

## History

Dated, oldest first: written, approved (with the link), and each change since.

- **YYYY-MM-DD.** Written as `Draft`, for #…
