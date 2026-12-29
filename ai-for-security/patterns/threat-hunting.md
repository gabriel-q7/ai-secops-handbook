# Threat hunting

> Face: AI for security · Status: draft

## Problem

Hunting looks for compromise that has not triggered an alert. It is hypothesis-driven, query-heavy
and limited by analyst time. The task: help a hunter test hypotheses faster across many data
sources, without the agent wandering off scope.

## When to use / when not to

- **Use** to translate hypotheses into queries, run them iteratively within an approved scope, and
  summarize findings with evidence.
- **Do not use** for unsupervised, open-ended hunting. Hunting is a small share of published
  defensive agent work (11 of the papers the survey classifies, against 27 for detection)
  ([survey, §3.4.1](../../references/papers/survey-agentic-security-2510-06445.md)).

## Inputs and data sources

EDR, network traffic, identity and authentication logs, DNS, cloud audit trails, deception
technology. Access tiered by sensitivity, with explicit human authorization for sensitive tiers and
credentials scoped to the active hunt
([CSA guide, §2.3](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).

## Reference flow

```mermaid
flowchart LR
  H[Hunter: hypothesis and scope] --> R{Scope review}
  R --> Q[Agent: generate and run queries within scope]
  Q --> M[Milestone review by hunter]
  M -- refine --> Q
  M -- suspected compromise --> T[Immediate human takeover]
  M -- no evidence --> N[Human reviews the negative conclusion]
```

## Recommended autonomy level

Iterative querying inside an approved scope; no autonomous expansion into new data domains or new
hypothesis branches (CSA §2.3). A proof of concept on an open-source SIEM had the analyst confirm
each query before it ran, through two dedicated read-only accounts
([Wazuh](../../references/tools/wazuh.md); the blog reports no accuracy results).

## Human approval points

Hypothesis and scope at the start, structured milestone reviews, immediate takeover on suspected
compromise, and human review of any "no evidence of compromise" conclusion (CSA §2.3).

## Failure modes and circuit breakers

- Hypothesis fixation, query explosion, false-positive saturation, adversary-planted decoy evidence
  (CSA §2.3).
- Controls: a maximum query budget per hunt session, minimum evidence thresholds before escalating,
  immutable log storage, out-of-band validation of key findings (CSA §2.3).
- A written budget alone may not hold: Elastic saw an agent with a 12-round cap take up to 19 calls
  until given an ordered stopping checklist
  ([Elastic series](../../references/industry/elastic-agentic-soc-series.md), level D).

## Metrics

Hunt coverage (CSA §2.3), queries per hunt, findings confirmed by humans, false leads, time per
hypothesis.

## Securing this agent

1. [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md): log content and planted decoys steer
   the hunt.
2. [Improper output handling](../../securing-ai/vulnerabilities/improper-output-handling.md): generated queries run against
   production data stores.
3. [Unbounded consumption](../../securing-ai/vulnerabilities/unbounded-consumption.md): query explosion.
4. [Sensitive data leakage](../../securing-ai/vulnerabilities/sensitive-data-leakage.md): hunts touch employee behavioral data; the
   CSA guide flags a GDPR Art. 35 DPIA.
5. [Tool misuse](../../securing-ai/vulnerabilities/tool-misuse.md): broad query tools used outside the hypothesis.

Minimum controls: [least privilege](../../securing-ai/controls/least-privilege-and-identity.md) (hunt-scoped credentials),
[human in the loop](../../securing-ai/controls/human-in-the-loop.md), [circuit breakers](../../securing-ai/controls/circuit-breakers-and-kill-switch.md),
[audit logging](../../securing-ai/controls/audit-logging.md).

## Implementation examples

[Wazuh](../../references/tools/wazuh.md) with a local model for a lab.

## Cases

None yet.

## References

- [CSA guide](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
- [A Survey on Agentic Security](../../references/papers/survey-agentic-security-2510-06445.md) (B)
- [Wazuh](../../references/tools/wazuh.md) (D)
- [Elastic agentic SOC series](../../references/industry/elastic-agentic-soc-series.md) (D)
