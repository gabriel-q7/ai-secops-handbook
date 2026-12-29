# Threat intelligence

> Face: AI for security · Status: draft

## Problem

Advisories, vulnerability feeds and threat reports arrive faster than anyone can read them, and
most are irrelevant to a given organization. The task: find what applies to *your* technology and
threats, summarize it, and hand it to a human with sources.

## When to use / when not to

- **Use** for relevance filtering against a declared inventory, summarization, and enrichment of
  alerts with CTI.
- **Do not use** as the only source of truth for severity or exploitation status; verify with the
  original advisory.

## Inputs and data sources

Public advisories and feeds, vendor bulletins, internal technology inventory, previous findings (for
deduplication), CTI report collections. One research design combines IOC lookups in a reputation
service with similarity search over a collection of public threat reports
([Tellache et al.](../../references/papers/tellache-2025-rag-cti.md), level C).

## Reference flow

```mermaid
flowchart LR
  S[Schedule or alert] --> I[Inventory and IOC extraction]
  I --> L[Deterministic lookups and dedup]
  L --> R[Retrieve CTI reports]
  R --> A[Agent: relevance, summary, sources]
  A --> V[Schema validation]
  V --> T[Ticket or alert note]
  T --> H[Human decides]
```

## Recommended autonomy level

Advisory. The agent writes to one internal queue (tickets or notes); humans decide what to do. This
matches the CSA guide's threat-intel enrichment use as a defender task feeding analysts
([CSA guide, §1, §2.1](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).

## Human approval points

- Every ticket is triaged by a human.
- Any change to the inventory or to the agent's sources goes through review.

## Failure modes and circuit breakers

- Contradictions and hallucinated facts in CTI pipelines are recurring failure modes
  ([survey, §3.2](../../references/papers/survey-agentic-security-2510-06445.md)).
- Weak retrieval: in Tellache et al., the retrieved context scored lowest of the three quality
  dimensions, which the authors attribute to false-positive alerts and indicators unknown to the
  reputation service; the 100 real alerts were scored only by LLM judges.
- Circuit breaker: alarm when a daily run fails or files nothing for an unusual period; inject a
  known relevant advisory periodically and check it surfaces.

## Metrics

Precision of filed tickets (share a human keeps), missed relevant items found later, duplicates
filed, cost per run. For model choice, CyberSOCEval measures threat-intelligence reasoning: models
answered 43-53% of questions exactly, far above chance but far from reliable
([CyberSOCEval](../../references/papers/cybersoceval-2509-20166.md), level C).

## Securing this agent

1. [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md): advisories and reports are external
   text; a poisoned one can suppress a real finding.
2. [Tool misuse](../../securing-ai/vulnerabilities/tool-misuse.md): URL fetching and ticket creation are exfiltration and
   social-engineering channels.
3. [MCP and supply chain](../../securing-ai/vulnerabilities/mcp-and-supply-chain.md): third-party CTI connectors see your inventory.
4. [Sensitive data leakage](../../securing-ai/vulnerabilities/sensitive-data-leakage.md): the inventory itself is sensitive.

Minimum controls: [least privilege](../../securing-ai/controls/least-privilege-and-identity.md),
[input and output guardrails](../../securing-ai/controls/input-and-output-guardrails.md),
[audit logging](../../securing-ai/controls/audit-logging.md), [sandboxing](../../securing-ai/controls/sandboxing-and-isolation.md) (egress control).

## Implementation examples

A scheduled coding agent or workflow tool, an inventory file under version control, a ticketing
system. See [build your first agent](../../getting-started/04-build-your-first-agent.md).

## Cases

- [Daily threat-intel agent](../../case-studies/daily-threat-intel-agent.md)

## References

- [Tellache et al. 2025](../../references/papers/tellache-2025-rag-cti.md) (C)
- [CyberSOCEval](../../references/papers/cybersoceval-2509-20166.md) (C)
- [A Survey on Agentic Security](../../references/papers/survey-agentic-security-2510-06445.md) (B)
- [CSA guide](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
