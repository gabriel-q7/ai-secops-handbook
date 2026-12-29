# AppSec review

> Face: AI for security · Status: stub

## Problem

Reviewing code changes and vulnerability reports at volume. Source to use:
[Elastic series](../../references/industry/elastic-agentic-soc-series.md) (bug-bounty report triage post, level D,
self-reported).

## When to use / when not to

## Inputs and data sources

## Reference flow

## Recommended autonomy level

## Human approval points

Elastic keeps a human final call on every bug-bounty report (Elastic series).

## Failure modes and circuit breakers

## Metrics

## Securing this agent

1. [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md): reports and code are attacker text.
2. [Improper output handling](../../securing-ai/vulnerabilities/improper-output-handling.md): reproduction steps executed in
   sandboxes.
3. [Tool misuse](../../securing-ai/vulnerabilities/tool-misuse.md).

Minimum controls: [sandboxing and isolation](../../securing-ai/controls/sandboxing-and-isolation.md),
[human in the loop](../../securing-ai/controls/human-in-the-loop.md).

## Implementation examples

## Cases

## References

- [Elastic agentic SOC series](../../references/industry/elastic-agentic-soc-series.md) (D)
