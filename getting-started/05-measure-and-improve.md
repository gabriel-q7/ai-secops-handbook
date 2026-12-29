# 05. Measure and improve

An agent you do not measure drifts. Measure quality, speed, cost and safety from day one, and
review weekly.

## Metrics

| Metric | What it tells you | Source |
|---|---|---|
| **Analyst override rate** | How often a human disagrees with the agent's verdict | [CSA guide, §2.1](../references/standards/csa-agentic-cybersecurity-implementation-guide.md) |
| **Detection of known test cases** | Whether injected known-bad items still surface | CSA §2.1, §2.2 |
| **Share of low-confidence outputs** | Whether the agent is out of its depth | CSA §2.1 |
| **Time to triage** | Analyst time per item, before and after | Baseline from [02](02-pick-your-first-use-case.md) |
| **Cost per item** | Tokens and spend per alert, advisory or ticket | [Elastic series](../references/industry/elastic-agentic-soc-series.md) |
| **Escalation rate** | Share of items the agent passes to a human | Your baseline |

The CSA guide adds a circuit breaker: if override rate, low-confidence share or alert volume cross a
threshold, downgrade the agent automatically to "assisted mode", which delivers raw enrichment
without classifications (§2.1).

## Weekly review ritual (30 minutes)

1. Read ten random outputs end to end, including the tool calls in the audit log.
2. Review every override: was the agent wrong, or the analyst?
3. Check the known test cases: did they all surface?
4. Compare cost and token use with last week. Elastic suggests alerting when tokens per run rise
   more than 20% above baseline ([Elastic series](../references/industry/elastic-agentic-soc-series.md),
   level D).
5. Decide one change (prompt, tool, threshold), version it, and note it in the use-case card.

## Lessons from practice

- **Deterministic first.** Resolve with queries and lookups; spend LLM calls only on ambiguous
  cases. In Elastic's pipeline, deterministic checks close clear false positives before any agent
  runs (Elastic series, level D, self-reported).
- **Fewer calls beat shorter prompts.** Elastic found the number of LLM calls drives total tokens
  more than prompt size, and that an ordered step list ending in a verdict stopped runaway agents
  where a written budget did not (same source).
- **Multi-agent designs cost more.** In the CORTEX study, a multi-agent triage pipeline improved F1
  and cut false positives against a single agent, at about 5.7 times the tokens
  ([CORTEX](../references/papers/cortex-triage.md), level C).
- **Compare with a non-LLM baseline.** A gradient-boosting model on past analyst actions already
  removed a large share of alerts at a low false-negative rate
  ([AACT](../references/papers/turcotte-2025-ai-soc.md), level C).

## Checklist

- [ ] Override rate, known-test detection, cost per item and time to triage tracked.
- [ ] Known test cases injected on a schedule.
- [ ] Automatic downgrade to assisted mode on threshold breach.
- [ ] Weekly review held; one change per week, versioned.

## Go deeper

- [CSA guide](../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (level D)
- [CORTEX](../references/papers/cortex-triage.md) and [AACT](../references/papers/turcotte-2025-ai-soc.md) (level C)
- [CyberSOCEval](../references/papers/cybersoceval-2509-20166.md) (level C), for comparing models
