---
title: "OWASP Top 10 for LLM Applications 2025"
authors: ["OWASP GenAI Security Project", "Steve Wilson", "Ads Dawson"]
publisher: "OWASP Foundation (OWASP GenAI Security Project)"
year: 2024
date_published: "2024-11-18"
version: "Version 2025 (v2.0; PDF build v4.2.0a)"
url: "https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/"
doi_or_id: "n/a"
type: standard
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [owasp, llm, top-10, prompt-injection, excessive-agency, improper-output-handling, rag, unbounded-consumption]
faces: securing-ai
bibtex_key: "owasp2024llmtop10"
---

# OWASP Top 10 for LLM Applications 2025

## Summary

The second major edition of OWASP's community ranking of security risks in applications built on large
language models. The resource page is dated 2024-11-17 and the PDF 2024-11-18 (revision history: v1.0
2023-08-01, v1.1 2023-10-16, Version 2025 2024-11-18). Each entry has a description, common examples,
prevention and mitigation strategies, example attack scenarios, reference links and related frameworks. The
project leads' letter says this edition added System Prompt Leakage and Vector and Embedding Weaknesses,
widened Denial of Service into Unbounded Consumption, and expanded Excessive Agency because of agentic
architectures. A 2026 edition has since replaced it (see Limitations).

## Key points

- The ten entries:
  - LLM01:2025 Prompt Injection
  - LLM02:2025 Sensitive Information Disclosure
  - LLM03:2025 Supply Chain
  - LLM04:2025 Data and Model Poisoning
  - LLM05:2025 Improper Output Handling
  - LLM06:2025 Excessive Agency
  - LLM07:2025 System Prompt Leakage
  - LLM08:2025 Vector and Embedding Weaknesses
  - LLM09:2025 Misinformation
  - LLM10:2025 Unbounded Consumption
- LLM01 separates direct from indirect prompt injection. It notes that injected content does not need to be
  human-readable, only parsed by the model.
- LLM05 covers model output that reaches downstream components without validation or sanitization. Because
  prompts can steer that output, the effect is like giving users indirect access to more functionality.
- LLM06 names three root causes: excessive functionality, excessive permissions and excessive autonomy. Its
  example removes each one: a read-only mail extension, narrow OAuth scopes, and a human pressing "send".
- LLM07 warns that system prompts may hold secrets and should not be treated as confidential controls.
- LLM08 targets RAG: weaknesses in how embeddings are generated, stored or retrieved.
- LLM10 covers resource exhaustion, unexpected cost ("denial of wallet") and model theft through
  inference.
- Appendix 1 gives an LLM application architecture and threat-modeling view.

## Limitations

- Superseded: the OWASP Top 10 for LLM Applications 2026 (resource dated 2026-08-03, 122-page PDF,
  genai.owasp.org/resource/owasp-genai-llm-top-10-2026/) renumbers most entries. Its order: LLM01 Prompt
  Injection, LLM02 Sensitive Information Disclosure, LLM03 Excessive Agency, LLM04 Supply Chain, LLM05 Data
  and Model Poisoning, LLM06 Unbounded Consumption, LLM07 Misinformation, LLM08 Hidden Context Exposure
  (formerly System Prompt Leakage, now broader), LLM09 Vector and Embedding Weaknesses, LLM10 Improper Output
  Handling. Cite 2025 IDs with the ":2025" suffix to avoid ambiguity.
- The ranking rests on community voting and feedback. The 2025 edition publishes no prevalence data.
- Written for LLM applications. Multi-step agent risks are covered in more depth by the Agentic Top 10.

## Where it applies in this repo

- [Threat landscape](../../securing-ai/threat-landscape.md)
- [Direct prompt injection](../../securing-ai/vulnerabilities/prompt-injection-direct.md)
- [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md)
- [Excessive agency](../../securing-ai/vulnerabilities/excessive-agency.md)
- [Sensitive data leakage](../../securing-ai/vulnerabilities/sensitive-data-leakage.md)
- [Improper output handling](../../securing-ai/vulnerabilities/improper-output-handling.md)
- [Unbounded consumption](../../securing-ai/vulnerabilities/unbounded-consumption.md)
- [MCP and supply chain](../../securing-ai/vulnerabilities/mcp-and-supply-chain.md)
- [Memory and context poisoning](../../securing-ai/vulnerabilities/memory-and-context-poisoning.md)
- [Input and output guardrails](../../securing-ai/controls/input-and-output-guardrails.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)

## BibTeX key

`owasp2024llmtop10`
