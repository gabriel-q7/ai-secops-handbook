# Detection engineering

> Face: AI for security · Status: stub

## Problem

Writing, testing and tuning detection rules. Sources to evaluate: the snowballing candidates in the
[research protocol](../../method/research-protocol.md) (detection-rule generation benchmarks), and
[Elastic's agentic frameworks summary](../../references/industry/elastic-agentic-frameworks-summary.md) (level E,
context only).

## When to use / when not to

## Inputs and data sources

## Reference flow

## Recommended autonomy level

## Human approval points

## Failure modes and circuit breakers

## Metrics

## Securing this agent

1. [Improper output handling](../../securing-ai/vulnerabilities/improper-output-handling.md): generated rules and queries.
2. [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md): sample logs used for tuning.

Minimum controls: [human in the loop](../../securing-ai/controls/human-in-the-loop.md) (rule changes reviewed like code),
[audit logging](../../securing-ai/controls/audit-logging.md).

## Implementation examples

## Cases

## References

- To be added after the first research round.
