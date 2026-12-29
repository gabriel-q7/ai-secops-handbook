# References

One source card per standard, paper, report or tool. Every card has YAML frontmatter with an
[evidence level](../method/evidence-levels.md) (A to E) and a status. BibTeX for all cards:
[`bibliography.bib`](bibliography.bib) (keys match each card's `bibtex_key`).

Rules: level-E and `unverified` cards are recorded but never used to support a claim. All cards were
written from the opened source on 2026-12-29 except where marked `unverified`.

Folders: [standards](standards/README.md) · [papers](papers/README.md) ·
[industry](industry/README.md) · [tools](tools/README.md).

## Summary

| Level | Cards |
|---|---|
| A | 3 (NIST) |
| B | 2 (peer-reviewed: survey in TMLR, AgentSOC at IEEE ICAIC) |
| C | 6 |
| D | 24 |
| E | 6 (recorded, never used as support) |

Unverified: 2. The WARDEN thesis PDF is behind a bot check, and the LinkedIn post is blocked for
automated access. Neither supports any claim.

## Notes from verification

- **OWASP LLM Top 10**: a 2026 edition renumbers most entries. This handbook cites 2025 IDs with the
  `:2025` suffix; the [crosswalk card](standards/owasp-genai-framework-crosswalk.md) lists the
  renumbering.
- **MITRE ATLAS**: IDs come from the 2026.12 data release. Older names (LLM Plugin Compromise,
  LLM Meta Prompt Extraction, LLM Data Leakage) are retired and are not cited.
- **Check Point AI Risk Map** uses OWASP IDs that do not match OWASP's numbering; do not reuse them.
- **CoSAI IR framework**, section 6, uses ATLAS-like IDs that do not exist in ATLAS; do not reuse them.
- **The survey (2510.06445) misdescribes Turcotte et al.** (AACT uses gradient boosting, not
  isolation forests); cite the AACT card for its method.
- **CSA guide** is still a draft (2026-03-27); its market figures come from analyst and vendor
  sources and are treated as level E.

## Standards, frameworks and reference architectures

| Card | Year | Level | Status | Faces |
|---|---|---|---|---|
| [AWS Security Reference Architecture (AWS SRA) – AI security](standards/aws-sra-ai-security.md) | 2026 | D | verified | securing-ai |
| [AI Incident Response Framework, V1.0](standards/cosai-ai-incident-response-framework.md) | 2025 | D | verified | securing-ai |
| [Agentic Cybersecurity Implementation Guide](standards/csa-agentic-cybersecurity-implementation-guide.md) | 2026 | D | verified | both |
| [Secure AI Framework (SAIF) and SAIF hub](standards/google-saif.md) | 2023 | D | verified | both |
| [Microsoft Cybersecurity Reference Architectures (MCRA)](standards/microsoft-mcra-2026.md) | 2026 | D | verified | both |
| [MITRE ATLAS: Adversarial Threat Landscape for AI Systems](standards/mitre-atlas.md) | 2026 | D | verified | securing-ai |
| [SAFE-AI: A Framework for Securing AI-Enabled Systems](standards/mitre-safeai-report.md) | 2025 | D | verified | securing-ai |
| [Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations (NIST AI 100-2 E2025)](standards/nist-ai-100-2e2025.md) | 2025 | A | verified | securing-ai |
| [Artificial Intelligence Risk Management Framework (AI RMF 1.0)](standards/nist-ai-rmf.md) | 2023 | A | verified | both |
| [Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile (NIST SP 800-61r3)](standards/nist-sp-800-61r3.md) | 2025 | A | verified | ai-for-security |
| [Building the Reference Architecture for AI-Enabled Security Operations (Built for Trust podcast, episode 111)](standards/onug-ai-enabled-soc-reference-architecture.md) | 2026 | E | verified | ai-for-security |
| [Agent Control Standard (ACS)](standards/owasp-agent-control-standard.md) | 2026 | D | verified | securing-ai |
| [OWASP Artificial Intelligence Security Verification Standard (AISVS)](standards/owasp-aisvs.md) | 2026 | D | verified | securing-ai |
| [GenAI Security Industry Framework Crosswalk](standards/owasp-genai-framework-crosswalk.md) | 2026 | D | verified | both |
| [GenAI Red Teaming Manual: A Practical Guide for Adversarial Testing of Generative AI Models & Systems](standards/owasp-genai-red-teaming-manual.md) | 2026 | D | verified | securing-ai |
| [OWASP Top 10 for Agentic Applications 2026](standards/owasp-top-10-agentic-applications-2026.md) | 2025 | D | verified | securing-ai |
| [OWASP Top 10 for LLM Applications 2025](standards/owasp-top-10-llm-applications-2025.md) | 2024 | D | verified | securing-ai |

## Papers, preprints and theses

| Card | Year | Level | Status | Faces |
|---|---|---|---|---|
| [AgentSOC: A Multi-Layer Agentic AI Framework for Security Operations Automation](papers/agentsoc-2604-20134.md) | 2026 | B | verified | ai-for-security |
| [CORTEX: Collaborative LLM Agents for High-Stakes Alert Triage](papers/cortex-triage.md) | 2025 | C | verified | ai-for-security |
| [CyberSOCEval: Benchmarking LLMs Capabilities for Malware Analysis and Threat Intelligence Reasoning](papers/cybersoceval-2509-20166.md) | 2025 | C | verified | ai-for-security |
| [The PBSAI Governance Ecosystem: A Multi-Agent AI Reference Architecture for Securing Enterprise AI Estates](papers/pbsai-2602-11301.md) | 2026 | C | verified | both |
| [A Survey on Agentic Security: Applications, Threats and Defenses](papers/survey-agentic-security-2510-06445.md) | 2026 | B | verified | both |
| [Advancing Autonomous Incident Response: Leveraging LLMs and Cyber Threat Intelligence](papers/tellache-2025-rag-cti.md) | 2025 | C | verified | ai-for-security |
| [Automated Alert Classification and Triage (AACT): An Intelligent System for the Prioritisation of Cybersecurity Alerts](papers/turcotte-2025-ai-soc.md) | 2025 | C | verified | ai-for-security |
| [WARDEN: Design and Evaluation of an Agentic AI System for Autonomous SOC Alert Triage](papers/warden-thesis-wazuh-triage.md) | unknown | C | unverified | ai-for-security |

## Industry reports and practitioner write-ups

| Card | Year | Level | Status | Faces |
|---|---|---|---|---|
| [The AI Risk Map: A Practical Guide to Frameworks, Threats, and AI Lifecycle Risks](industry/checkpoint-lakera-ai-risk-map.md) | 2026 | D | verified | securing-ai |
| [Agentic Frameworks Summary](industry/elastic-agentic-frameworks-summary.md) | 2025 | E | verified | both |
| [Inside Elastic InfoSec's Agentic SOC (parts 1-3), with related Customer Zero posts on HackerOne report triage and auditing AI coding agent tool calls](industry/elastic-agentic-soc-series.md) | 2026 | D | verified | both |
| [AiSOC: Open-source AI security operations center](industry/helpnet-aisoc.md) | 2026 | E | verified | ai-for-security |
| [AI SOC Agent for Microsoft Sentinel (LinkedIn post announcing an open-source tool)](industry/linkedin-ai-soc-agent-sentinel-claim.md) | 2026 | E | unverified | ai-for-security |
| [Autonomous AI Cyberattacks: Architecting Cyber Defense with Azure](industry/microsoft-autonomous-cyber-defense-framework.md) | 2026 | D | verified | ai-for-security |
| [Harden your AI systems: Applying industry standards in the real world](industry/redhat-harden-ai-systems.md) | 2025 | E | verified | securing-ai |
| [The Two Bottlenecks of Modern SecOps. Part 1: The Data Problem](industry/stojkovski-ai-soc-architecture.md) | 2026 | E | verified | ai-for-security |
| [ARMOR (AI Readiness Model for Operational Resilience): Secure AI Operations, The SOC of the Future; and ARMOR in Practice: A Security Architecture for Foundation Models](industry/wwt-armor.md) | 2026 | D | verified | both |

## Open-source tools and projects

| Card | Year | Level | Status | Faces |
|---|---|---|---|---|
| [Agentic SOC Platform (ASP)](tools/agentic-soc-platform.md) | 2026 | D | verified | ai-for-security |
| [AiSOC: open-source, self-hostable AI Security Operations Center](tools/aisoc-cyble.md) | 2026 | D | verified | ai-for-security |
| [garak: the LLM vulnerability scanner (Generative AI Red-teaming and Assessment Kit)](tools/garak.md) | 2026 | D | verified | securing-ai |
| [OWASP FinBot CTF: Agentic AI Capture The Flag](tools/owasp-finbot-ctf.md) | 2026 | D | verified | securing-ai |
| [promptfoo: LLM evaluation and red-teaming CLI and library](tools/promptfoo.md) | 2026 | D | verified | securing-ai |
| [PyRIT: Python Risk Identification Tool for generative AI](tools/pyrit.md) | 2026 | D | verified | securing-ai |
| [Wazuh: open-source security platform (unified XDR and SIEM)](tools/wazuh.md) | 2026 | D | verified | ai-for-security |

