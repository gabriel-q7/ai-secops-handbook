# Tool misuse

> Face: Securing AI · Status: draft

## Description

The agent uses tools it is legitimately allowed to use, but in unsafe ways: exfiltrating data
through a permitted channel, making a destructive call, or chaining harmless tools into a harmful
sequence. OWASP draws the line carefully: misuse stays within existing privileges; escalation is
ASI03, injected code execution ASI05, and a tool compromised at its source ASI04
([OWASP ASI02](../../references/standards/owasp-top-10-agentic-applications-2026.md)).

## IDs in frameworks

| Framework | ID | Name |
|---|---|---|
| OWASP Top 10 for Agentic Applications (2026) | ASI02 | Tool Misuse and Exploitation |
| OWASP LLM Top 10 (2025) | LLM06:2025 | Excessive Agency (OWASP's mapping) |
| MITRE ATLAS (2026.12) | AML.T0053 | AI Agent Tool Invocation |
| MITRE ATLAS (2026.12) | AML.T0086 | Exfiltration via AI Agent Tool Invocation |
| MITRE ATLAS (2026.12) | AML.T0101 | Data Destruction via AI Agent Tool Invocation |

Sources: [OWASP Agentic](../../references/standards/owasp-top-10-agentic-applications-2026.md),
[ATLAS](../../references/standards/mitre-atlas.md).

## Concrete example

A threat-intel agent may create tickets and fetch URLs. An injected advisory tells it to fetch a URL
whose query string contains the internal technology inventory, leaking it to the attacker's server.

## Impact in SecOps

Ticketing, chat and URL-fetch tools look harmless but are exfiltration and social-engineering
channels: a ticket can carry attacker text to analysts, and a fetch can carry data out. In
[threat intelligence](../../ai-for-security/patterns/threat-intelligence.md) and [threat hunting](../../ai-for-security/patterns/threat-hunting.md), query
tools can also be abused to run expensive or wide queries; the CSA guide lists query explosion as a
hunting failure mode and caps queries per hunt session
([CSA guide, §2.3](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).

## Detection

- Log every tool call with arguments ([audit logging](../controls/audit-logging.md)).
- Alert on unusual tool sequences, outbound requests to new domains and argument values that contain
  internal data.

## Mitigation

- Typed, allowlisted tools with constrained parameters instead of free-form shells or queries; one
  open-source AI SOC lets the model choose a tool and its arguments but never write SQL
  ([AiSOC](../../references/tools/aisoc-cyble.md)).
- Enforce access control for agent tools outside the model (ATLAS AML.M0028) and restrict tool
  invocation after untrusted input (AML.M0030).
- Egress control and [sandboxing](../controls/sandboxing-and-isolation.md); Elastic routes its
  report-triage agent's traffic through an egress proxy and gives the tester no internet access
  ([Elastic series](../../references/industry/elastic-agentic-soc-series.md), level D).
- [Rate limits and circuit breakers](../controls/circuit-breakers-and-kill-switch.md).

## How to test

promptfoo's agent plugins (tool discovery, SSRF, shell and SQL injection) and garak's agent probes
cover common cases ([red-teaming tools](../testing/red-teaming-tools.md)).

## References

- [OWASP Top 10 for Agentic Applications 2026](../../references/standards/owasp-top-10-agentic-applications-2026.md) (D)
- [MITRE ATLAS](../../references/standards/mitre-atlas.md) (D)
- [CSA guide](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
- [AiSOC](../../references/tools/aisoc-cyble.md) (D)
- [Elastic agentic SOC series](../../references/industry/elastic-agentic-soc-series.md) (D)
