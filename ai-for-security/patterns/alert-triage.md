# Alert triage

> Face: AI for security · Status: draft

## Problem

Alert volume exceeds analyst capacity. Most alerts are false or benign positives, but each needs
enrichment and a decision. The task: decide for each alert whether it needs a human, with evidence.

## When to use / when not to

- **Use** when alerts are numerous, enrichment is repetitive, and data sources have APIs.
- **Do not use** to replace detection tuning: noisy rules should be fixed at the source.
- **Try a non-LLM baseline first.** A gradient-boosting model trained on past analyst actions
  removed 40% of alerts at a 1.5% false-negative rate on one managed SOC's data
  ([AACT](../../references/papers/turcotte-2025-ai-soc.md), level C; deployment figures are self-reported).

## Inputs and data sources

Read-only SIEM queries, threat-intel lookups, asset inventory, identity directory, historical alerts
([CSA guide, §2.1](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).

## Reference flow

Based on Elastic's production design
([Elastic series](../../references/industry/elastic-agentic-soc-series.md), level D):

```mermaid
flowchart LR
  A[Alert] --> W[Workflow orchestrator]
  W --> Q[Deterministic checks]
  Q -- clear false positive --> X[Close with note]
  Q -- unresolved --> E[Enrichment, trimmed fields]
  E --> T[Initial triage agent: structured verdict]
  T --> S[Specialist agents: facts only]
  S --> F[Final review agent: no tools]
  F --> H{Human review}
```

- A workflow, not an agent, orchestrates: deterministic, fast and token-free.
- Deterministic queries close clear false positives before any LLM call.
- Specialist agents (per OS, cloud, identity provider) report facts; only the final reviewer gives a
  verdict, and it has no query tools, so it reasons only over the gathered evidence.

CORTEX, a research system on production SOC traces, uses a similar split: orchestrator, behavior
router, evidence agents and a reasoning agent, with an "escalate on any" rule
([CORTEX](../../references/papers/cortex-triage.md), level C).

## Recommended autonomy level

Read-only and advisory: the agent recommends a disposition, an analyst decides (CSA §2.1). Elastic
auto-closes high-confidence false positives without prior approval and relies on a tagged audit
trail for later review; treat that as a step to earn with measurements, not a default.

## Human approval points

The CSA guide requires escalation or senior review for privileged accounts, critical assets, novel
correlation patterns, "high confidence malicious" verdicts and confidence below a set threshold
(§2.1). Show analysts the full evidence and reasoning, not only the summary.

## Failure modes and circuit breakers

- Silent quality degradation, injection through alert or log content, synthetic alert floods
  (CSA §2.1).
- Circuit breaker: when override rate, low-confidence share or alert volume cross thresholds,
  downgrade to "assisted mode" (enrichment only, no classification) (CSA §2.1).
- If a verdict cites an indicator absent from the evidence, send it to a human instead of closing
  it ([AiSOC](../../references/tools/aisoc-cyble.md)).

## Metrics

Analyst override rate, detection of known test cases injected into the alert stream, share of
low-confidence verdicts, time to triage, cost per alert (CSA §2.1; [metrics](../evaluation/metrics.md)).
Published reference points: CORTEX cut the false-positive rate from 24.9% (single ReAct agent) to
14.2%, at 5.7 times the tokens; Elastic reports manual investigations of about 30 minutes reduced to
under 3 (self-reported, no method given).

## Securing this agent

1. [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md): alerts carry attacker text; the
   worst outcome is a real alert closed as benign.
2. [Unbounded consumption](../../securing-ai/vulnerabilities/unbounded-consumption.md): alert floods become cost attacks.
3. [Memory and context poisoning](../../securing-ai/vulnerabilities/memory-and-context-poisoning.md): learned "benign" patterns
   can be planted; prefer per-alert ephemeral context.
4. [Excessive agency](../../securing-ai/vulnerabilities/excessive-agency.md): auto-closure is the main write path; scope it.
5. [Improper output handling](../../securing-ai/vulnerabilities/improper-output-handling.md): validate verdict schemas.

Minimum controls: [least privilege](../../securing-ai/controls/least-privilege-and-identity.md),
[human in the loop](../../securing-ai/controls/human-in-the-loop.md), [audit logging](../../securing-ai/controls/audit-logging.md),
[circuit breakers](../../securing-ai/controls/circuit-breakers-and-kill-switch.md).

## Implementation examples

- [AiSOC](../../references/tools/aisoc-cyble.md): open source, correlation into incidents, typed tools, replayable
  investigation ledger, human approval by default (AGPL-3.0).
- [Agentic SOC Platform](../../references/tools/agentic-soc-platform.md): SIEM and webhook ingestion, IOC
  extraction, case generation; no documented approval gate for agent actions.
- [Wazuh](../../references/tools/wazuh.md) as a lab SIEM.

## Cases

None yet. See [case studies](../../case-studies/README.md).

## References

- [CSA guide](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
- [Elastic agentic SOC series](../../references/industry/elastic-agentic-soc-series.md) (D)
- [CORTEX](../../references/papers/cortex-triage.md) (C)
- [AACT](../../references/papers/turcotte-2025-ai-soc.md) (C)
- [AiSOC](../../references/tools/aisoc-cyble.md) (D)
