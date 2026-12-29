---
title: "Autonomous AI Cyberattacks: Architecting Cyber Defense with Azure"
authors: ["PavanKalyanChilakalapalli (Microsoft)"]
publisher: "Microsoft Foundry Blog (Microsoft Community Hub)"
year: 2026
date_published: "2026-11-23"
version: "1.0"
url: "https://techcommunity.microsoft.com/blog/-/autonomous-ai-cyberattacks-architecting-cyber-defense-with-azure/4574658"
doi_or_id: "n/a"
type: industry
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [ai-soc, autonomy-tiers, policy-decision-point, human-approval, kill-switch, azure, reference-pattern]
faces: ai-for-security
bibtex_key: "chilakalapalli2026acdf"
---

# Autonomous Cyber Defense Framework (ACDF)

## Summary

A Microsoft community blog post proposing the Autonomous Cyber Defense Framework, which the author calls a
conceptual, human-governed reference pattern and explicitly not an official Microsoft framework or product. It
responds to reports of attackers automating discovery and exploitation with AI agents. ACDF runs an
observe-orient-decide-act-learn loop over six planes, places the policy decision point outside the LLM, and
grades response actions into four tiers with approval rules. Ten guardrails, a five-stage rollout and an
evaluation plan are included, all without measured results.

## Key points

- Loop: Observe, Orient, Decide (deterministic risk scoring supported by agents), Act (allowlisted,
  least-privilege actions only), Learn. Every input (logs, email, retrieved documents, other agents' messages) is
  treated as possibly hostile.
- Six planes: signal and context; correlation and detection (deterministic detections kept for explainability);
  agentic analysis (intelligence, investigation, risk and response-planner agents, each with its own identity);
  policy decision point outside the LLM (inputs include severity, asset criticality, privilege, confidence,
  blast radius, reversibility; versioned thresholds; fails closed on missing, conflicting or stale evidence);
  controlled action plane (narrow playbooks with typed actions, timeout, idempotency key, rollback, audit output,
  re-authorized at execution); evidence, observability and learning (tamper-evident decision records with model,
  prompt and policy versions and approver).
- Action tiers: 0 Observe (context, open incident, notify) may run automatically; 1 Low-impact (extra logging,
  diagnostics, temporary tag) automatic only if allowlisted and reversible; 2 Contain (isolate one endpoint,
  revoke one session, temporary indicator block) needs named analyst approval, two-person approval considered for
  privileged assets; 3 High-impact (disable privileged identity, broad firewall change, delete data) never
  autonomous, goes through incident command and change control.
- Human approval is required for high-impact, irreversible, externally visible, privacy-sensitive or legally
  significant actions.
- Ten guardrails include read/write separation (investigation agents read-only), per-action authorization at
  execution time, tool and parameter allowlists with no arbitrary shell or code, blast-radius limits, treating
  context as data, rollback design, privacy-aware logging, and a kill switch that suspends agents, revokes their
  identities and disables playbooks.
- Rollout stages: Shadow, Assist, Approve, Bounded autonomy (only reversible tier 0-1 actions automatic),
  Continuous assurance (red-teaming for prompt injection, poisoned telemetry, permission drift, rollback).
- Evaluation plan: rules-only vs agent-assisted vs agent plus governed action on the same labeled synthetic
  scenarios; metrics include unsafe-action proposal rate, approval override rate, evidence completeness and
  rollback success; release fails on any autonomous tier 3 action, policy bypass or unlogged tool call.
- The proof of concept is a synthetic scoring script with no live API access.

## Limitations

- Individual author's conceptual pattern on a vendor community blog; not an official Microsoft framework.
- No measured results; the evaluation is proposed, not run.
- Component mapping is Azure/Microsoft-specific and several cited capabilities are in preview.
- Threat context relies on a press report of a vendor threat-intelligence finding.

## Where it applies in this repo

- [Autonomy levels](../../foundations/autonomy-levels.md)
- [Incident response](../../ai-for-security/patterns/incident-response.md)
- [Layered AI SOC](../../ai-for-security/architectures/layered-ai-soc.md)
- [Human in the loop](../../securing-ai/controls/human-in-the-loop.md)
- [Circuit breakers and kill switch](../../securing-ai/controls/circuit-breakers-and-kill-switch.md)
- [Audit logging](../../securing-ai/controls/audit-logging.md)
- [Metrics](../../ai-for-security/evaluation/metrics.md)

## BibTeX key

`chilakalapalli2026acdf`
