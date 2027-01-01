# ADR-002: The agents use `gpt-6-luna`, without reasoning

Status: Proposed

Date: 2027-01-02

## Context

OpenAI shut down `gpt-4.1-nano` on 2026-10-23. The filter agent used it on every message and the query normalizer on
every question about Andreu, so production chat fails (#14). `gpt-4o-mini`, used by the contact and conversation
agents, shuts down on 2027-01-14.

## Decision

1. The filter agent and the query normalizer use `gpt-6-luna` now, in #14.
2. The contact and conversation agents move to `gpt-6-luna` before 2027-01-14, in their own pull request, once their
   conversations have been compared on both models. If the comparison fails, this rule is reconsidered.
3. Each sets `reasoning.effort` to `none`. The model's default is `medium`, which adds waiting time and would use up
   the 500 output tokens the filter and the normalizer are allowed.
4. None sets `temperature` or `prompt_cache_retention`. OpenAI's pages for this model don't say it accepts the first,
   and describe the second as a setting of older models.

## Visitors' Data

No change: the same messages go to the same provider, OpenAI.

## Alternatives Considered

### `gpt-5.6-luna`

The replacement OpenAI lists for `gpt-4.1-nano`. It is an older generation and costs twice as much for input ($0.20
against $0.10 per million tokens) and more for output ($1.20 against $0.50). OpenAI lists `gpt-6-luna` as the
replacement for `gpt-4o-mini` and `gpt-5-nano`.

### `gpt-5.4-nano`

Already deprecated, with its shutdown on 2027-04-01.

### Moving all four agents at once

One change instead of two, but the conversation agent writes what is said as Andreu, and comparing it first would keep
production down for longer.

## Consequences

- One model to follow once rule 2 is done, and cheaper than `gpt-4o-mini` ($0.15 input, $0.60 output).
- Without `temperature` 0, the filter may vary more between identical messages. The Tester's repeated runs watch for it.
- A retired model stops the chat with no warning in `/health` or `/warmup`. Nobody is watching OpenAI's notices yet.

## Related Work

- #14, the bug.
- Read on 2027-01-02: [deprecations](https://developers.openai.com/api/docs/deprecations),
  [`gpt-6-luna`](https://developers.openai.com/api/docs/models/gpt-6-luna),
  [pricing](https://developers.openai.com/api/docs/pricing),
  [prompt caching](https://developers.openai.com/api/docs/guides/prompt-caching).

## History

- **2027-01-02.** Written as `Proposed`, for #14.
