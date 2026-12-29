# Unbounded consumption

> Face: Securing AI · Status: draft

## Description

Uncontrolled inference leads to denial of service, runaway cost ("denial of wallet"), model theft
through mass querying, or degraded service
([OWASP LLM10:2025](../../references/standards/owasp-top-10-llm-applications-2025.md)). Agents add their own
version: loops of tool calls and reasoning steps that nobody capped.

## IDs in frameworks

| Framework | ID | Name |
|---|---|---|
| OWASP LLM Top 10 (2025) | LLM10:2025 | Unbounded Consumption |
| MITRE ATLAS (2026.12) | AML.T0029 | Denial of AI Service |
| MITRE ATLAS (2026.12) | AML.T0034 (.002 Agentic Resource Consumption) | Cost Harvesting |
| NIST AI 100-2e2025 | NISTAML.01 | Availability (attacker goal) |

Sources: [OWASP LLM](../../references/standards/owasp-top-10-llm-applications-2025.md),
[ATLAS](../../references/standards/mitre-atlas.md), [NIST](../../references/standards/nist-ai-100-2e2025.md).

## Concrete example

An attacker generates thousands of low-grade alerts. Each triggers a full multi-agent investigation;
the month's LLM budget runs out and the triage pipeline stops, leaving the real attack uninvestigated.

## Impact in SecOps

Alert floods are a classic attacker move, and with agents they also become a cost attack. The CSA
guide lists synthetic alert floods as a SOC automation failure mode and query explosion as a hunting
one, with per-session query budgets as the control
([CSA guide, §2.1, §2.3](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)). Costs grow
fast with design: CORTEX's multi-agent triage used about 5.7 times the tokens of a single agent
([CORTEX](../../references/papers/cortex-triage.md)), and Elastic found a forensics agent with a written budget of
at most 12 rounds actually took 14 to 19 calls until given an ordered stopping checklist
([Elastic series](../../references/industry/elastic-agentic-soc-series.md), level D). Affected pattern:
[alert triage](../../ai-for-security/patterns/alert-triage.md).

## Detection

- Track tokens and cost per run and per day; Elastic suggests alerting at more than 20% above
  baseline (Elastic series).
- Alert on alert-volume spikes against baseline (CSA §2.1).

## Mitigation

- Deterministic filtering and grouping before any LLM call: Elastic closes clear false positives
  with queries first (Elastic series), and AiSOC correlates alerts into incidents before an agent
  investigates ([AiSOC](../../references/tools/aisoc-cyble.md)).
- Rate limits per session, source and volume that suspend the agent and notify a human
  ([CSA guide, §3](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md); ATLAS AML.M0004,
  AML.M0036).
- [Circuit breakers](../controls/circuit-breakers-and-kill-switch.md) and graceful degradation to
  rule-based processing.

## How to test

Replay an alert flood against staging and confirm limits trip and the pipeline degrades rather than
stops ([testing](../testing/README.md)).

## References

- [OWASP Top 10 for LLM Applications 2025](../../references/standards/owasp-top-10-llm-applications-2025.md) (D)
- [MITRE ATLAS](../../references/standards/mitre-atlas.md) (D)
- [CSA guide](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
- [CORTEX](../../references/papers/cortex-triage.md) (C)
- [Elastic agentic SOC series](../../references/industry/elastic-agentic-soc-series.md) (D)
