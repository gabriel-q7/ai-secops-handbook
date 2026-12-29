# Pattern name

> Face: AI for security · Status: draft | stable | stub

## Problem

## When to use / when not to

## Inputs and data sources

## Reference flow

```mermaid
flowchart LR
  A[Trigger] --> B[Deterministic enrichment]
  B --> C{Ambiguous?}
  C -- no --> D[Rule-based outcome]
  C -- yes --> E[LLM reasoning]
  E --> F[Human approval]
```

## Recommended autonomy level

## Human approval points

## Failure modes and circuit breakers

## Metrics

## Securing this agent

Rank the vulnerability pages that apply (at least two), then list the minimum controls.

1. `[Vulnerability](../../securing-ai/vulnerabilities/<page>.md)`: why it matters here.

Minimum controls: `[control](../../securing-ai/controls/<page>.md)`.

## Implementation examples

Tools appear here as examples only.

## Cases

## References

- `[Source card](../../references/<folder>/<card>.md)`
