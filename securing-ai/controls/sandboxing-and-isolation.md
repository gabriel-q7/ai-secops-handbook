# Sandboxing and isolation

> Face: Securing AI · Status: stub (key points sourced; full page pending)

## Objective

Contain what an agent, its tools and any code it runs can touch.

## Threats addressed

[Tool misuse](../vulnerabilities/tool-misuse.md),
[MCP and supply chain](../vulnerabilities/mcp-and-supply-chain.md),
[memory and context poisoning](../vulnerabilities/memory-and-context-poisoning.md),
[improper output handling](../vulnerabilities/improper-output-handling.md).

## Implementation guidance

- Isolated, ephemeral execution environments per pattern; ephemerality limits accumulated state
  ([CSA guide, §4](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
- Example design: no external actions by the agent, API tokens held by the orchestrator, immutable
  images, egress through a proxy, non-root execution with CPU, memory and time limits, short-lived
  VMs ([Elastic series](../../references/industry/elastic-agentic-soc-series.md), level D).

## Verification

Attempt egress, privilege escalation and persistence from inside the sandbox.

## Framework mapping

ATLAS AML.M0032 ([ATLAS](../../references/standards/mitre-atlas.md)); AISVS C4, C9
([AISVS](../../references/standards/owasp-aisvs.md)).

## Patterns that need it

[AppSec review](../../ai-for-security/patterns/appsec-review.md), [threat intelligence](../../ai-for-security/patterns/threat-intelligence.md).

## References

See links above.
