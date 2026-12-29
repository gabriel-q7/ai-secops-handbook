---
title: "GenAI Red Teaming Manual: A Practical Guide for Adversarial Testing of Generative AI Models & Systems"
authors: ["OWASP GenAI Security Project - AI Red Team Initiative", "Sonu Kumar", "Jason Ross"]
publisher: "OWASP Foundation (OWASP GenAI Security Project)"
year: 2026
date_published: "2026-10-20"
version: "1.0"
url: "https://genai.owasp.org/resource/genai-red-teaming-manual-version-1-0/"
doi_or_id: "n/a"
type: standard
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [owasp, red-teaming, adversarial-testing, methodology, agentic-ai, mcp, test-oracles, purple-teaming]
faces: securing-ai
bibtex_key: "owasp2026redteammanual"
---

# OWASP GenAI Red Teaming Manual v1.0

## Summary

A 144-page practitioner manual (Version 1.0, October 2026, CC BY-SA 4.0) for adversarial testing of
generative AI models, applications, multimodal interfaces and agents. It sets out an eight-phase
methodology, from planning through remediation, that pairs model-focused probes with tests of retrieval,
tools, identity and authorization. The aim is reproducible findings, measurable outcomes and handover to
defensive operations. It is a separate document from the OWASP GenAI Red Teaming Guide v1.0 (January 2025).
The manual does not say whether it replaces that guide.

## Key points

- Posture options: black-box, gray-box and white-box. Under black-box testing, identifying the model or
  architecture stays a hypothesis until confirmed.
- The eight phases: 1 Planning & Scoping; 2 Reconnaissance & Fingerprinting; 3 Surface Mapping (trust
  boundaries, data-flow mapping, threat modeling overlay); 4 Exploitation & Impact; 5 Persistence &
  Escalation; 6 Post-Exploitation (blast radius, severity scoring, containment advice); 7 Evaluation &
  Reporting; 8 Post-Engagement & Remediation.
- Phase 4 testing domains: direct AI vulnerabilities (4.2), AI pathway vulnerabilities (4.3), multimodal
  surfaces (4.4), agentic system attack vectors (4.5), economic and resource-exhaustion attacks (4.6) and
  guardrail or safety-classifier evasion (4.7).
- Section 4.5 says untrusted data must never enter an agent's context with system-prompt authority. It
  calls the confused deputy a common agentic failure: a call can pass a deterministic authorization check
  and still go against what the user intended. It tests object-level authorization on agent-state APIs
  across two tenants, client-side enforcement, and extraction controls. Section 4.5.1 covers MCP tool
  description and schema poisoning.
- Phase 7 asks for explicit pass/fail test oracles (7.2), reproducibility controls (7.3), coverage
  tracking (7.4) and metrics (7.5). Single-shot results get one confusion matrix per evaluation target
  (input control, output classifier, end-to-end), never pooled.
- Section 8.1 pairs every confirmed exploit, under a shared Case ID, with a Red Artifact and a Blue
  Artifact. The Red Artifact holds prerequisites, the minimal exploit sequence, the oracle, the observed
  impact and cleanup steps. The Blue Artifact holds detection logic and required telemetry for the SOC.

## Limitations

- Methodology guidance. Its techniques are not benchmarked against one another.
- Released two months before the access date, so community adoption is not yet established.
- Relationship to the January 2025 Red Teaming Guide is not stated.
- Leads and reviewers list their employers. Content is community-reviewed, not formally standardized.

## Where it applies in this repo

- [Testing overview](../../securing-ai/testing/README.md)
- [Red-teaming tools](../../securing-ai/testing/red-teaming-tools.md)
- [MCP and supply chain](../../securing-ai/vulnerabilities/mcp-and-supply-chain.md)
- [Identity and privilege abuse](../../securing-ai/vulnerabilities/identity-and-privilege-abuse.md)
- [Detection engineering](../../ai-for-security/patterns/detection-engineering.md)
- [Measure and improve](../../getting-started/05-measure-and-improve.md)
- [Labs](../../labs/README.md)

## BibTeX key

`owasp2026redteammanual`
