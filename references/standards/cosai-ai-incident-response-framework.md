---
title: "AI Incident Response Framework, V1.0"
authors: ["Coalition for Secure AI (CoSAI) Workstream 2: Preparing Defenders for a Changing Cybersecurity Landscape"]
publisher: "Coalition for Secure AI (OASIS Open Project)"
year: 2025
date_published: "2025-10-27"
version: "V1.0 (document version 24fecc8c5c0b102456eb748cdae00f18f70bdc7a)"
url: "https://www.coalitionforsecureai.org/wp-content/uploads/2026/03/AI-Incident-Response-1.pdf"
doi_or_id: "n/a"
type: industry
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [cosai, oasis, incident-response, ai-incidents, playbooks, telemetry, forensics, cacao, agentic-ai]
faces: securing-ai
bibtex_key: "cosai2025airesponse"
---

# CoSAI AI Incident Response Framework V1.0

## Summary

A framework from CoSAI Workstream 2 that adapts incident response to AI systems (LLMs, RAG, agentic
architectures). It explicitly builds on the NIST SP 800-61r3 life cycle (with a mapping to SANS PICERL) and adds
AI-specific incident categories, baseline telemetry, forensic requirements, a RACI, OASIS CACAO playbook
structure, six sample playbooks and five case studies. It also maps common AI architecture patterns (basic LLM,
LLM with memory, RAG, agentic, agentic RAG) to threats and mitigations. It is guidance written by an industry
consortium, not a measured study.

## Key points

- Incident taxonomy (Sec. 2): five domains: Data (poisoning, leakage, integrity violations), Model
  (theft/extraction, inversion, backdoor, model fooling), Deployment (prompt injection, indirect prompt
  injection, jailbreaking, abuse generation, rogue agentic AI), Infrastructure (unauthorized access, API/service
  abuse, dependency exploitation), User Interaction (malicious code generation, phishing content, output
  manipulation, hallucination exploitation, regional or cultural bias).
- Executive summary (Sec. 1.3.1) adds a shorter grouping: performance and robustness failures; security
  vulnerabilities; ethics, fairness and bias; misuse and abuse.
- Plan phases (Sec. 1.3.2): Preparation; Detection and Analysis; Containment (disable tools or roll back the
  model, gate high-risk features, temporary stricter guardrails and human-in-the-loop); Eradication and Recovery
  (root cause, retrain or patch, rotate keys); Post-Incident Activities. Sec. 3.3 workflow uses Preparation,
  Detection and Analysis, Containment-Eradication-Recovery, and Post-Incident Activity.
- Baseline telemetry (Sec. 3.1, 3.2): input/output logging, system prompt and configuration versioning, tool usage
  tracking for agents, authn/authz events, vector database query patterns, resource metrics. Suggested attributes
  include timestamp, identity, prompt_text, completion_text, model_name/version, token_usage, retrieved_docs,
  tool_calls and trace_id/session_id. Telemetry types include agentic workflow execution and MCP message activity.
- Forensics (Sec. 3.3.3.1): keep system and user prompts, parameters and raw outputs, because the same input may
  not reproduce the same output; keep logs of external function calls such as MCP servers; treat AI-based
  forensic tools as possible attack targets and run them sandboxed.
- NIST alignment (Sec. 4.1): maps each CSF 2.0 Function to AI considerations (for example Recover: roll back
  models or agent state, redact unsafe memory or embeddings) and translates SP 800-61r3 recommendations into AI
  implications (log prompt/response pairs and tool traces; define vendor disclosure rules in contracts).
- Playbooks (Sec. 4.3), in CACAO format: Detect AI Model Training Data Poisoning; Multi-Channel Prompt Injection
  Detection and Response; Memory Injection Attack (MINJA) Detection and Response; Poison-RAG Detection and
  Response; SSRF-Based Metadata Credential Abuse in Cloud Infrastructure; AGENTPOISON Memory and RAG Injection
  Detection and Response.
- Case studies (Sec. 5): Breaking the Prompt Wall, MINJA, Poison-RAG, Capital One data breach, AGENTPOISON.

## Limitations

- Consortium guidance with no empirical evaluation of the playbooks.
- Date inconsistency: the cover says 27 October 2025, the next page says approved by the Project Governing Board
  on 27 October 2026, and the PDF sits in a 2026/03 upload folder. This card uses the cover date.
- Section 6 tables cite ATLAS-style IDs such as "AT1010" and "TA1001" that do not match real ATLAS IDs
  (AML.Txxxx / AML.TAxxxx); do not cite those IDs.
- Contains drafting typos and some uneven sections; treat details as guidance, not specification.
- Related CoSAI work (not part of this document): the CoSAI Risk Map (CoSAI-RM) in the `cosai-oasis/secure-ai-tooling`
  repository, seeded by Google's SAIF data donation (announced 2025-09-16), and the Workstream 4 white paper
  "Model Context Protocol (MCP) Security" (released 2026-01-27; 12 threat categories, nearly 40 threats).

## Where it applies in this repo

- [Incident response for AI](../../securing-ai/incident-response-for-ai.md)
- [Incident response pattern](../../ai-for-security/patterns/incident-response.md)
- [Audit logging](../../securing-ai/controls/audit-logging.md)
- [Memory and context poisoning](../../securing-ai/vulnerabilities/memory-and-context-poisoning.md)
- [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md)
- [Circuit breakers and kill switch](../../securing-ai/controls/circuit-breakers-and-kill-switch.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)

## BibTeX key

`cosai2025airesponse`
