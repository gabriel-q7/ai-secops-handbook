---
title: "CORTEX: Collaborative LLM Agents for High-Stakes Alert Triage"
authors: ["Bowen Wei", "Yuan Shen Tay", "Howard Liu", "Jinhao Pan", "Kun Luo", "Ziwei Zhu", "Chris Jordan"]
publisher: "arXiv; poster at NeurIPS 2025 workshop LAW 2025"
year: 2025
date_published: "2025-09-30"
version: "arXiv v1 (2025-09-30)"
url: "https://arxiv.org/abs/2510.00311"
doi_or_id: "arXiv:2510.00311"
type: paper
evidence_level: C
status: verified
date_accessed: "2026-12-29"
tags: [alert-triage, multi-agent, soc, false-positives, mcp, tool-use, auditability, dataset]
faces: ai-for-security
bibtex_key: "wei2025cortex"
---

# CORTEX multi-agent alert triage (2510.00311)

## Summary

CORTEX splits SOC alert triage across specialized LLM agents. An orchestrator manages the run, a behavior-analysis
agent routes each alert to investigation workflows, workflow-specific evidence agents query enterprise tools through
typed MCP tools, and a reasoning agent produces a structured, auditable verdict. On the authors' dataset of pseudonymized
production SOC investigations, it beat single-agent baselines (prompt-only and ReAct tool use with the same tools) on
actionable F1 and false-positive rate. The cost was about 5.7x more tokens and 3.4x more latency than the ReAct
baseline. The paper was a poster at a NeurIPS 2025 workshop (LAW 2025).

## Key points

- Four stages (§3.1): orchestration, routing by the behavior-analysis agent, workflow analysis by evidence agents,
  synthesis by the reasoning and coordination agent.
- Seven workflows built from production SOC data: credential changes, anomalous logins, file access anomalies,
  geographic impossibility, SaaS irregularities, user creation, command-line execution (Table 1).
- Conservative "escalate-on-any" policy: if any workflow escalates, the verdict is actionable. Otherwise the alert gets
  one of four non-actionable classes: benign positive, false positive (logic), false positive (data), undetermined
  (Table 2).
- Typed tools include getUserRecord, getAssetRecord, searchBehaviorEvents, runStructuredQuery and
  updateIncidentRecord (Table 3). All agents were built with the OpenAI Agents SDK over MCP, with per-alert ephemeral
  context and cross-alert state disabled. Appendix prompts show gpt-5-mini as the agent model.
- Dataset (§3.2): "several thousand" investigation traces from enterprise SOCs across ten-plus scenarios (Azure AD,
  AWS, OneDrive, SharePoint, endpoint), with analyst actions, tool queries and outcomes; identifiers pseudonymized.
- Results (Table 4, test set): actionable F1 0.61 prompt-only, 0.66 ReAct, 0.78 CORTEX; non-actionable F1 0.73, 0.77,
  0.86; subclass F1 0.49, 0.54, 0.69; false-positive rate 29.8%, 24.9%, 14.2%.
- Efficiency (Table 5, median per alert): tokens 2,100, 4,152 and 23,600; tool calls 0.0, 1.3 and 3.1; latency 28 s,
  44.6 s and 152.4 s. CORTEX stays within the authors' target of about 3 minutes per ticket.
- Stated limitations: coverage limited to ten-plus scenarios and to upstream telemetry quality; sensitive to
  distribution shift, prompt injection and incomplete tool context.

## Limitations

- Workshop paper, not archival peer review. Single proprietary-origin dataset. The paper says the dataset is released
  but gives no URL, and the workshop page has none either.
- Size of the test split and the number of runs are not reported. No confidence intervals.
- Baselines are single-agent LLMs only. No comparison with a classical ML triage model or with analysts.

## Where it applies in this repo

- [Alert triage](../../ai-for-security/patterns/alert-triage.md)
- [Layered AI SOC architecture](../../ai-for-security/architectures/layered-ai-soc.md)
- [Metrics](../../ai-for-security/evaluation/metrics.md)
- [MCP](../../foundations/mcp.md)
- [Agents and tools](../../foundations/agents-and-tools.md)
- [Audit logging](../../securing-ai/controls/audit-logging.md)

## BibTeX key

`wei2025cortex`
