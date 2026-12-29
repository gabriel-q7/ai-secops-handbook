---
title: "MITRE ATLAS: Adversarial Threat Landscape for AI Systems"
authors: ["The MITRE Corporation"]
publisher: "The MITRE Corporation"
year: 2026
date_published: "2026-12-23"
version: "Content 2026.12 (format 6.2.0)"
url: "https://atlas.mitre.org/"
doi_or_id: "ATLAS 2026.12; data: https://github.com/mitre-atlas/atlas-data (dist/v6/ATLAS-2026.12.yaml)"
type: standard
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [mitre-atlas, threat-taxonomy, ttp, agentic-ai, prompt-injection, mitigations, case-studies]
faces: securing-ai
bibtex_key: "mitre2026atlas"
---

# MITRE ATLAS

## Summary

ATLAS is MITRE's public knowledge base of adversary tactics, techniques and case studies against AI systems,
built in the style of MITRE ATT&CK. The authoritative data is a YAML distribution in the `mitre-atlas/atlas-data`
GitHub repository; the website renders it. Release 2026.12 (2026-12-23) holds 17 tactics, 141 techniques, 99
sub-techniques, 44 mitigations, 85 case studies, 50 entities and 41 software records. Techniques carry a
platform tag (Predictive AI, Generative AI, Agentic AI, Cyber, Hardware) and a maturity rating (Feasible,
Demonstrated, Realized). For this repo it is the shared ID vocabulary for agent threats such as prompt injection,
tool poisoning, context poisoning and exfiltration through agent tool calls.

## Key points

- Versioning (data repo README): monthly content releases numbered `YYYY.MM`; format version is separate
  semver. Content/format separation started with 2026.05 / 6.0.0. `dist/ATLAS.yaml` is deprecated; use
  `dist/ATLAS-latest.yaml` (currently pointing to `dist/v6/ATLAS-2026.12.yaml`).
- Counts for 2026.12 (CHANGELOG): 17 tactics, 141 techniques, 99 sub-techniques, 44 mitigations, 85 case studies.
- 2026.12 renamed tactic AML.TA0007 from "Defense Evasion" to "Stealth" and added AML.TA0016 "Defense
  Impairment"; it split LLM Jailbreak into AML.T0054.000 Prompting and AML.T0054.001 Model Modification, and
  added AML.T0157 AI Agent Activation (previously "Prompt Injection: Triggered").
- Prompt injection: AML.T0051 LLM Prompt Injection, with AML.T0051.000 Direct and AML.T0051.001 Indirect. The
  indirect sub-technique names tool descriptions and tool responses as delivery sources, alongside web pages,
  documents and retrieved passages.
- Agent tool abuse: AML.T0053 AI Agent Tool Invocation; AML.T0086 Exfiltration via AI Agent Tool Invocation
  (sensitive data encoded into write-capable tool parameters); AML.T0101 Data Destruction via AI Agent Tool
  Invocation; AML.T0110 AI Agent Tool Poisoning (.000 Definition and Instructions, .001 Implementation, .002
  Runtime Response), which explicitly covers MCP servers and agent skills.
- Context and memory: AML.T0080 AI Agent Context Poisoning (.000 Memory, .001 Thread); AML.T0070 RAG Poisoning;
  AML.T0071 False RAG Entry Injection; AML.T0092 Manipulate User LLM Chat History.
- Agent-specific mitigations include AML.M0026 Manage AI Agent Service Access, AML.M0027 Manage User-Delegated
  AI Agent Access, AML.M0028 Enforce Access Controls for AI Agent Tools (enforced outside the model),
  AML.M0029 Human In-the-Loop for AI Agent Actions, AML.M0030 Restrict AI Agent Tool Invocation on Untrusted
  Data, AML.M0031 Memory Hardening, AML.M0032 Segmentation of AI Agent Components, AML.M0033 Input and Output
  Validation for AI Agent Components, AML.M0037 AI Agent Authority Expansion Controls, AML.M0038 AI Agent Scope
  Drift Detection.
- Monitoring of the agent itself is an attack target: AML.T0154 Tamper with AI Agent Monitoring (added 2026.12);
  the matching defensive entry is AML.M0024 AI Telemetry Logging and Monitoring.

## Limitations

- Community knowledge base maintained by one organization; maturity ratings are MITRE's own assessment.
- IDs and names change between monthly releases (renames, splits, deprecations). Cite the content version.
- Older documents use retired names (for example "LLM Plugin Compromise", "LLM Meta Prompt Extraction",
  "LLM Data Leakage"); those names and the IDs AML.T0056 and AML.T0057 do not appear in 2026.12.
- The website is a JavaScript app; facts on this card come from the YAML data and CHANGELOG in the data repo.

## Where it applies in this repo

- [Threat landscape](../../securing-ai/threat-landscape.md)
- [Direct prompt injection](../../securing-ai/vulnerabilities/prompt-injection-direct.md)
- [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md)
- [Tool misuse](../../securing-ai/vulnerabilities/tool-misuse.md)
- [Memory and context poisoning](../../securing-ai/vulnerabilities/memory-and-context-poisoning.md)
- [MCP and supply chain](../../securing-ai/vulnerabilities/mcp-and-supply-chain.md)
- [Unbounded consumption](../../securing-ai/vulnerabilities/unbounded-consumption.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)
- [Red-teaming tools](../../securing-ai/testing/red-teaming-tools.md)

## BibTeX key

`mitre2026atlas`
