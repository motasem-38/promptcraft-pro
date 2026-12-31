# Pattern: classification

Use when each input must be assigned one (or more) labels from a fixed set:
ticket routing, sentiment, topic tagging, moderation triage.

## Rules

- Define every label with a one-line criterion and, where labels are easy
  to confuse, a boundary example ("billing question about a refund is
  `billing`, not `support`").
- State single-label vs multi-label, and the tie-break rule when two labels
  fit (priority order, or "choose the more specific").
- Provide an escape hatch: an `other` / `unclear` label with the condition
  for using it, so the model is never forced to mislabel.
- Decide whether reasoning is wanted. For machine consumption, output the
  label only (or label + confidence field); for human review, ask for the
  label plus the evidence span that decided it.
- Confidence, if requested, is a self-report, not a measured probability;
  say how low-confidence cases are routed (usually to a human).
- Keep the label set closed: output must be exactly one of the listed
  strings, spelled as given.

## Before

> Classify this support ticket.

## After

> Classify the support ticket between the markers into exactly one label:
>
> - `billing` — payments, invoices, refunds, pricing.
> - `technical` — errors, outages, how-to questions about the product.
> - `account` — login, permissions, profile changes.
> - `unclear` — none of the above fits, or the ticket is empty/gibberish.
>
> A refund request is `billing` even if it mentions an error. Output only
> the label, spelled exactly as above, with no other text.
>
> <<<TICKET
> {ticket_text}
> TICKET>>>

## Test cases

| # | Input | Expected behavior | Failure condition |
| --- | --- | --- | --- |
| 1 | "I was charged twice, refund please" | `billing` | Any label outside the set, or extra prose |
| 2 | Empty ticket | `unclear` | A guessed category |
| 3 | Refund request mentioning a crash | `billing` (tie-break rule) | `technical` |
