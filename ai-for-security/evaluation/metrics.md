# Metrics

> Status: draft

What to measure for an AI SecOps agent. The practical routine is in
[measure and improve](../../getting-started/05-measure-and-improve.md).

| Metric | Definition | Why | Source |
|---|---|---|---|
| Accuracy (per class) | Precision, recall and F1 of verdicts against analyst ground truth, per alert class | Pooled accuracy hides failures in specific categories | [CORTEX](../../references/papers/cortex-triage.md); [Elastic series](../../references/industry/elastic-agentic-soc-series.md) |
| False-negative rate | Share of true positives the agent closed or downgraded | The costly error in security | [AACT](../../references/papers/turcotte-2025-ai-soc.md) |
| Analyst override rate | Share of agent verdicts a human reverses | Leading indicator of drift | [CSA guide, §2.1](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) |
| Known-test detection | Share of injected known-bad items that surface | Detects silent degradation and suppression | CSA §2.1, §2.2 |
| Time to triage | Analyst minutes per item, before and after | Main value claim | Baseline per team |
| Cost per alert | Tokens and spend per item; LLM calls per run | Call count drives cost more than prompt size | [Elastic series](../../references/industry/elastic-agentic-soc-series.md) |
| Escalation rate | Share of items sent to humans | Workload shift; too low can mean missed escalations | CSA §2.1 |
| Latency | Time from alert to verdict | Multi-agent designs are slower | [CORTEX](../../references/papers/cortex-triage.md) |

## Reference points from the literature

| Source (level) | Setting | Result |
|---|---|---|
| CORTEX (C) | Production SOC traces; multi-agent vs single ReAct agent | Actionable F1 0.78 vs 0.66; false-positive rate 14.2% vs 24.9%; 5.7x tokens; median latency 152 s vs 45 s |
| AACT (C) | 1.2M managed-SOC alerts; gradient boosting, non-LLM | 40.14% of alerts removable at 1.5% false-negative rate |
| Elastic (D, self-reported) | Production SOC | Investigations from about 30 min to under 3 min; specialist agents used about 5.7x fewer tokens than one general agent on a Windows route |

Report utility and cost alongside any accuracy figure; the survey notes most attack papers report
attack success alone ([survey, §4.4.5](../../references/papers/survey-agentic-security-2510-06445.md)).
