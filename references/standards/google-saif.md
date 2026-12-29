---
title: "Secure AI Framework (SAIF) and SAIF hub"
authors: ["Google", "Royal Hansen", "Phil Venables"]
publisher: "Google"
year: 2023
date_published: "2023-06-08"
version: "n/a (living web resource; SAIF hub lists 15 risks, accessed 2026-12-29)"
url: "https://safety.google/cybersecurity-advancements/saif/"
doi_or_id: "n/a"
type: industry
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [google, saif, ai-security-framework, risk-map, controls, agents, rogue-actions]
faces: both
bibtex_key: "google2023saif"
---

# Google Secure AI Framework (SAIF)

## Summary

SAIF is Google's conceptual framework for securing AI systems, announced on 8 June 2023 by Royal Hansen and Phil
Venables. It has six core elements, two of which (detection and response, automated defenses) point directly at
using AI inside security operations. The SAIF hub (saif.google) adds a map of AI development components, a
catalog of 15 risks with responsible party, a control catalog in six groups, a "Focus on Agents" section and two
self-assessment tools. Google later donated SAIF data to CoSAI, where it seeded the CoSAI Risk Map.

## Key points

- Six core elements (safety.google; launch blog post): (1) expand strong security foundations to the AI
  ecosystem; (2) extend detection and response to bring AI into an organization's threat universe; (3) automate
  defenses to keep pace with existing and new threats; (4) harmonize platform-level controls for consistent
  security; (5) adapt controls to adjust mitigations and create faster feedback loops for AI deployment;
  (6) contextualize AI system risks in surrounding business processes.
- Risks on the SAIF hub (15): Data Poisoning, Unauthorized Training Data, Model Source Tampering, Excessive Data
  Handling, Model Exfiltration, Model Deployment Tampering, Denial of ML Service, Model Reverse Engineering,
  Insecure Integrated Component, Prompt Injection, Model Evasion, Sensitive Data Disclosure, Inferred Sensitive
  Data, Insecure Model Output, Rogue Actions. Each is assigned to the model creator, the model consumer, or both.
- Rogue Actions is the main agent risk: unintended agent actions, accidental or malicious, with severity tied to
  the agent's capabilities. The hub notes prompt injection has a wider blast radius when combined with insecure
  integrated components and rogue actions.
- Controls on the SAIF hub in six groups: Data, Infrastructure, Model (input and output validation and
  sanitization, adversarial training and testing), Application (application access management, user transparency
  and controls, agent user control, agent permissions, agent observability), Assurance (red teaming,
  vulnerability management, threat detection, incident response management), Governance.
- Focus on Agents: a human should approve agent actions that change user data or act on the user's behalf;
  agents get least-privilege, task-scoped permissions; agent actions, tool calls and reasoning are logged for
  audit.
- Tools: a Risk Self Assessment and an Agent Risk Self Assessment on the hub.
- Ecosystem: Google formed CoSAI with industry partners; CoSAI states Google donated SAIF data on 2025-09-16,
  including what became the CoSAI Risk Map.

## Limitations

- Single-vendor framework; conceptual, with no published measurement of control effectiveness.
- The hub footer says content may not reflect Google's current technical implementations.
- Living web content without version numbers; risk and control lists may change. Cite the access date.

## Where it applies in this repo

- [Threat landscape](../../securing-ai/threat-landscape.md)
- [Excessive agency](../../securing-ai/vulnerabilities/excessive-agency.md)
- [Human in the loop](../../securing-ai/controls/human-in-the-loop.md)
- [Least privilege and identity](../../securing-ai/controls/least-privilege-and-identity.md)
- [Audit logging](../../securing-ai/controls/audit-logging.md)
- [Layered AI SOC](../../ai-for-security/architectures/layered-ai-soc.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)

## BibTeX key

`google2023saif`
