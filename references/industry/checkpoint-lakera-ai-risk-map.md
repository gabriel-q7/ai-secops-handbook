---
title: "The AI Risk Map: A Practical Guide to Frameworks, Threats, and AI Lifecycle Risks"
authors: ["Check Point Software Technologies"]
publisher: "Check Point Software Technologies"
year: 2026
date_published: "2026-10"
version: "n/a"
url: "https://www.checkpoint.com/resources/items/ai-risk-map"
doi_or_id: "n/a"
type: industry
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [risk-taxonomy, owasp-llm-top-10, mitre-atlas, nist-ai-rmf, eu-ai-act, crosswalk, ai-lifecycle]
faces: securing-ai
bibtex_key: "checkpoint2026airiskmap"
---

# Check Point AI Risk Map

## Summary

A Check Point white paper (October 2026) that groups AI risks into seven categories
and maps each to OWASP Top 10 for LLM Applications, MITRE ATLAS tactics and NIST AI RMF themes, plus the EU AI
Act for regulatory context. It also maps 25 recurring risks to OWASP/ATLAS identifiers and to six lifecycle
stages. The resource page carried the paper text with a download link; no form was visible to the fetcher, so
gating could not be confirmed either way.

## Key points

- Frameworks chosen because they are maintained, cover LLMs/agents/multimodal systems and are used in practice:
  MITRE ATLAS (release cited as 2026.09, 16 tactics, 120 techniques), OWASP Top 10 for LLM Applications (2026),
  OWASP LLM Security Verification Standard, NIST AI RMF, EU AI Act.
- Seven risk categories: adversarial manipulation; model and data leakage; misuse and overreliance;
  infrastructure and access; observability and response gaps; accountability and governance; bias, harm and
  social impact.
- Example mappings: adversarial manipulation to ATLAS Execution and Defense Evasion; leakage to ATLAS AI Model
  Access and Exfiltration; infrastructure and access to Initial Access and Credential Access; observability gaps
  to NIST AI RMF continuous monitoring.
- 25 risks (e.g., prompt injection, data poisoning, model extraction, RAG poisoning, cost harvesting) mapped to
  six lifecycle stages: Data, Training, Build, Deployment, Monitoring, Governance.
- Usage advice: OWASP for building LLM apps, ATLAS for red teaming and threat modeling, NIST AI RMF or the EU AI
  Act for governance.

## Limitations

- Vendor white paper; no empirical data.
- The OWASP identifiers and names it uses for a "2026" list (e.g., LLM03 Excessive Agency, LLM08 Hidden Context
  Exposure) do not match the OWASP 2025 list numbering; check against the official OWASP list before reusing any
  ID from this paper.
- Gating status not confirmed.

## Where it applies in this repo

- [Threat landscape](../../securing-ai/threat-landscape.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)
- [Testing](../../securing-ai/testing/README.md)

## BibTeX key

`checkpoint2026airiskmap`
