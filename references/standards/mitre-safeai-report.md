---
title: "SAFE-AI: A Framework for Securing AI-Enabled Systems"
authors: ["J. Kressel", "R. Perrella", "E. Reed", "N. Naik", "J. Sidhu", "Q. Hu", "L. Booker", "J. Cintron", "L. Huffner"]
publisher: "The MITRE Corporation"
year: 2025
date_published: "2025-04"
version: "n/a"
url: "https://atlas.mitre.org/pdf-files/SAFEAI_Full_Report.pdf"
doi_or_id: "MITRE MP250397; Public Release Case Number 25-1028"
type: industry
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [mitre, safe-ai, nist-rmf, sp-800-53, control-selection, security-assessment, mitre-atlas]
faces: securing-ai
bibtex_key: "kressel2025safeai"
---

# MITRE SAFE-AI

## Summary

SAFE-AI is a MITRE report (April 2025) that helps assessors and system owners pick and assess security controls
for AI-enabled systems within the NIST Risk Management Framework (RMF). It ties ATLAS threats to NIST SP 800-53
Rev. 5 controls across four system elements (Environment, AI Platform, AI Model, AI Data), adding an AI concern,
a residual risk statement and a related ATLAS ID for each threat. It changes only three of the seven RMF steps
(Prepare, Select, Assess), names 100 SP 800-53 controls as potentially AI-affected, and provides interview
question sets for assessors. It targets U.S. federal assessment practice but is usable as a control crosswalk
elsewhere.

## Key points

- Basis (Sec. 2): built on MITRE ATLAS and ATT&CK; also draws on the NIST RMF (SP 800-37) and the NIST AI RMF.
  Controls come from the SP 800-53 Rev. 5 catalog.
- Four system elements (Sec. 1.4.2): Environment (infrastructure, network, compute, storage), AI Platform
  (application software, AI software, OS), AI Model, AI Data (training and tuning data).
- RMF coverage (Sec. 2.1.4): of the seven RMF steps (Prepare, Categorize, Select, Implement, Assess, Authorize,
  Monitor), SAFE-AI addresses Prepare, Select and Assess; the others are described as largely unaffected.
- Prepare (Sec. 2.2): enhances four of the 18 Prepare tasks: risk management roles (name AI SMEs), risk management
  strategy (re-assess AI risk tolerance), organization-wide risk assessment (use SAFE-AI), common control
  identification (check common controls fit AI systems).
- Select (Sec. 2.3): augments control selection, tailoring, allocation and documentation in the System Security
  Plan; Sec. 2.3.1 / Appendix D lists 100 SP 800-53 controls as potentially AI-affected, each marked against the
  four system elements and the NIST baseline.
- Assess (Sec. 2.4): Appendix E question-and-answer sets augment the Security Assessment Plan; reporting (SAR,
  POA&M) is unchanged. Sec. 2.4.1 notes that controls for third-party AI services are usually hybrid, so
  provider vs consumer responsibility must be split explicitly.
- Appendix C threat table includes "Excessive Agency" (AI components with access to APIs, plugins and tools),
  "Indirect Prompt Injection", "Cost Harvesting", supply chain threats and "Robotic Process Automation
  Permissions", each with controls per system element. For Excessive Agency it lists AC-06 (least privilege),
  AC-05 and CM-07 among the controls.
- Control families cited in Appendix D include AC, AT, AU, CA, CM, CP, IA, MA, PE, PL, PM, RA, SA, SC, SI and SR;
  Appendix F lists controls from the CISA High Value Asset overlay.

## Limitations

- Conceptual control mapping; no empirical evaluation of control effectiveness.
- Uses ATLAS names and IDs as of early 2025 (for example "LLM Plugin Compromise" for AML.T0053, "LLM Meta Prompt
  Extraction" AML.T0056, "LLM Data Leakage" AML.T0057), several of which have since been renamed or retired.
- Sec. 2.1.3 presents a list of 12 risks as coming from the NIST AI RMF; that list matches the Generative AI
  Profile (NIST AI 600-1), not AI 100-1 itself.
- Oriented to U.S. federal RMF practice; agentic systems are covered only through a few threat rows.

## Where it applies in this repo

- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)
- [Threat landscape](../../securing-ai/threat-landscape.md)
- [Excessive agency](../../securing-ai/vulnerabilities/excessive-agency.md)
- [Least privilege and identity](../../securing-ai/controls/least-privilege-and-identity.md)
- [Minimum security baseline](../../getting-started/03-minimum-security-baseline.md)

## BibTeX key

`kressel2025safeai`
