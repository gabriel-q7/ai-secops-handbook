---
title: "OWASP Artificial Intelligence Security Verification Standard (AISVS)"
authors: ["OWASP Foundation", "Jim Manico", "Otto Sulin", "Rico Komenda", "Russ Memisyazici"]
publisher: "OWASP Foundation"
year: 2026
date_published: "2026-10-16"
version: "1.01 (latest tagged release on GitHub; 1.0 also released)"
url: "https://github.com/OWASP/AISVS"
doi_or_id: "n/a"
type: standard
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [owasp, verification-standard, requirements, mcp, agentic-security, vector-database, monitoring, procurement]
faces: securing-ai
bibtex_key: "owasp2026aisvs"
---

# OWASP AISVS

## Summary

A community-driven set of testable security requirements for AI-enabled systems, modeled on OWASP ASVS.
It covers the lifecycle from data collection and training through deployment, monitoring and retirement.
Each requirement is assigned verification level 1, 2 or 3, and the project page recommends that most
production systems aim for at least Level 2. It can be used for design, development, security assessment
and vendor procurement. It is an OWASP Incubator project classified as a Standard, licensed CC BY-SA 4.0.

## Key points

- Twelve requirement chapters: C1 Training Data Integrity & Traceability; C2 Input Validation; C3 Model
  Lifecycle Management & Change Control; C4 Infrastructure, Configuration & Deployment Security; C5 Access
  Control & Identity for AI Components & Users; C6 Supply Chain Security for Models; C7 Model Behavior,
  Output Control & Safety Assurance; C8 Memory, Embeddings & Vector Database Security; C9 Orchestration &
  Agentic Security; C10 Model Context Protocol (MCP) Security; C11 Adversarial Robustness; C12 Monitoring,
  Logging & Anomaly Detection.
- Appendices: A Glossary; B AI Security Controls Inventory; C AI-Assisted Secure Coding.
- Level 1 is essential baseline controls for every AI system. Level 2 is standard controls for systems that
  handle sensitive data or make consequential decisions. Level 3 is advanced controls for high-assurance
  environments facing sophisticated attackers.
- GitHub releases v1.0 and v1.01 are both dated 16 October (GitHub omits the year for current-year dates,
  so 2026 is inferred). v1.01 is marked "Latest", stable folders are locked, and 1.02-dev is in progress.
- The OWASP GenAI crosswalk maps to AISVS 1.01.

## Limitations

- Sources disagree on the current version: the OWASP project page still calls 1.0 the latest stable release
  with 1.01 in development, while GitHub marks 1.01 as latest. Cite the version you use.
- Incubator maturity. No published evidence on adoption or effectiveness.
- Third-party summaries list differing chapter counts (12 or 13). This card follows the GitHub README
  (12 chapters).
- Release year inferred, as above.

## Where it applies in this repo

- [Minimum security baseline](../../getting-started/03-minimum-security-baseline.md)
- [Least privilege and identity](../../securing-ai/controls/least-privilege-and-identity.md)
- [Audit logging](../../securing-ai/controls/audit-logging.md)
- [Input and output guardrails](../../securing-ai/controls/input-and-output-guardrails.md)
- [MCP and supply chain](../../securing-ai/vulnerabilities/mcp-and-supply-chain.md)
- [Memory and context poisoning](../../securing-ai/vulnerabilities/memory-and-context-poisoning.md)
- [Testing overview](../../securing-ai/testing/README.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)

## BibTeX key

`owasp2026aisvs`
