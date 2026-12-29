---
title: "ARMOR (AI Readiness Model for Operational Resilience): Secure AI Operations, The SOC of the Future; and ARMOR in Practice: A Security Architecture for Foundation Models"
authors: ["Jesse Langdon", "Zach Carnes", "Andrew LeMasters", "Robert Esposito", "World Wide Technology"]
publisher: "World Wide Technology (WWT Research / WWT Blog)"
year: 2026
date_published: "2026-12-03"
version: "ARMOR v2"
url: "https://www.wwt.com/wwt-research/armor-secure-ai-operations-the-soc-of-the-future"
doi_or_id: "n/a"
type: industry
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [ai-soc, graduated-autonomy, circuit-breaker, policy-enforcement-point, nist-csf, zero-trust, rule-of-two]
faces: both
bibtex_key: "wwt2026armor"
---

# WWT ARMOR (SOC of the Future; ARMOR in Practice)

## Summary

Two WWT publications from the ARMOR framework (developed with NVIDIA; v2 has seven domains: Governance, Risk and
Compliance; Secure AI Operations; Model Security/Protection; Secure SDLC; Infrastructure Security; Identity
Security; Data Security; with Resilience as the outcome across them). The SOC chapter (Langdon, Carnes,
LeMasters; dated 2026-12-03) argues autonomy must be earned tier by tier: deterministic containment first, then
confidence-tiered autonomous action with independent verification, a circuit breaker and an analyst pull-cord.
The blog "ARMOR in Practice" (Esposito; dated 2026-08-03,
<https://www.wwt.com/blog/armor-in-practice-a-security-architecture-for-foundation-models>) gives a usage-security
architecture for foundation models, with four deployments ordered by autonomy, seven policy-enforcement points
for agents and a graduated L1-L5 response ladder.

## Key points

- SOC chapter, operating model: detect and contain run automated; investigate and remediate stay human; any
  analyst can halt the system. Four architecture pillars: data pipeline, tiered storage, analytics engine,
  automation and AI.
- SOC chapter, preconditions before autonomy: honest system state (outcome verified from a separate telemetry
  source), asset truth (criticality tiers standard, elevated, crown jewel, unknown; unknown assets get
  scalpel-only actions), an independent watchdog circuit breaker, and an always-on override.
- SOC chapter, confidence-tiered enforcement over six action domains (endpoint, network, identity, cloud,
  application, threat-intel feedback): low confidence alerts only; medium confidence takes scalpel actions on
  non-critical assets and only alerts on crown jewels; full autonomous containment only at high confidence on
  standard assets; humans authorize anything irreversible. Forensic preservation precedes destructive actions.
- SOC chapter, capability-to-framework mapping: each capability is mapped to a NIST CSF 2.0 function, a Zero
  Trust pillar, an enforcement point and an owner (e.g., automated incident response maps to Respond, automation
  and orchestration pillar, SIEM/SOC, incident response lead). Other frames cited: NIST incident response
  lifecycle, MITRE ATT&CK, and Jidoka.
- SOC chapter, KPIs: MTTR, detection quality (false/true positive ratio weekly), automation coverage, share of
  autonomous actions with independently verified outcomes, readiness score gating each expansion of autonomy.
- ARMOR in Practice, deployments ordered by autonomy: chat assistant (low), domain/RAG assistant (low-medium),
  coding assistant (medium-high), multi-step agentic (high); control intensity rises with autonomy.
- ARMOR in Practice, seven PEPs for an agent: input, memory, tool and MCP gateway, sandbox, output, egress, and
  A2A bus. The planner model is the subject of enforcement, never a PEP; each PEP must fail closed and emit
  telemetry. Decisions follow the XACML PEP/PDP/PAP/PIP model.
- ARMOR in Practice, L1-L5 ladder (pick the lowest tier that contains the threat): L1 soft degrade, L2
  human-in-the-loop, L3 session halt, L4 credential revocation, L5 global kill. WWT states it is operational
  shorthand, not a standard, mapped to the circuit-breaker pattern, NIST SP 800-61r3 and SP 800-207.
- ARMOR in Practice applies the lethal trifecta and the Agents Rule of Two: an agent needing all three legs must
  run under HITL or be split.

## Limitations

- Vendor (systems integrator) thought leadership; no measured results; KPI targets left to each organization.
- The SOC chapter's mapping table showed only a few rows in the fetched page; the full table may render
  client-side.
- ARMOR in Practice uses one commercial model family as its worked example.
- Contents are copyrighted; paraphrase only.

## Where it applies in this repo

- [Autonomy levels](../../foundations/autonomy-levels.md)
- [Layered AI SOC](../../ai-for-security/architectures/layered-ai-soc.md)
- [Incident response](../../ai-for-security/patterns/incident-response.md)
- [Circuit breakers and kill switch](../../securing-ai/controls/circuit-breakers-and-kill-switch.md)
- [Input and output guardrails](../../securing-ai/controls/input-and-output-guardrails.md)
- [Sandboxing and isolation](../../securing-ai/controls/sandboxing-and-isolation.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)
- [Metrics](../../ai-for-security/evaluation/metrics.md)

## BibTeX key

`wwt2026armor`
