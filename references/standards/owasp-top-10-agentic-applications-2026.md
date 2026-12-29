---
title: "OWASP Top 10 for Agentic Applications 2026"
authors: ["OWASP GenAI Security Project - Agentic Security Initiative", "John Sotiropoulos", "Keren Katz", "Ron F. Del Rosario"]
publisher: "OWASP Foundation (OWASP GenAI Security Project)"
year: 2025
date_published: "2025-12-09"
version: "Version 2026 (December 2025)"
url: "https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications/"
doi_or_id: "n/a"
type: standard
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [owasp, agentic-ai, top-10, asi, goal-hijack, tool-misuse, memory-poisoning, least-agency, threat-taxonomy]
faces: securing-ai
bibtex_key: "owasp2025agentictop10"
---

# OWASP Top 10 for Agentic Applications 2026

## Summary

A community-built ranking of the ten highest-impact security risks in agentic AI applications, published
by the OWASP GenAI Security Project's Agentic Security Initiative (ASI) on 2025-12-09. The PDF has 57 pages
and is licensed CC BY-SA 4.0. Each entry (ASI01 to ASI10) gives a description, common vulnerabilities,
example attack scenarios and mitigations. Each also says how it differs from neighbouring entries and maps
to the OWASP LLM Top 10 (2025). The leaders' letter introduces "Least-Agency" as an extension of least
privilege, meaning teams should not grant autonomy that is not needed, and calls strong observability
non-negotiable. The list builds on the companion taxonomy "Agentic AI - Threats and Mitigations" (v1.1,
December 2025), which it calls its foundational, more detailed reference.

## Key points

- The ten entries:
  - ASI01 Agent Goal Hijack
  - ASI02 Tool Misuse and Exploitation
  - ASI03 Identity and Privilege Abuse
  - ASI04 Agentic Supply Chain Vulnerabilities
  - ASI05 Unexpected Code Execution (RCE)
  - ASI06 Memory & Context Poisoning
  - ASI07 Insecure Inter-Agent Communication
  - ASI08 Cascading Failures
  - ASI09 Human-Agent Trust Exploitation
  - ASI10 Rogue Agents
- ASI01 differs from LLM01:2025 in scope. LLM01 covers altering a single model response. ASI01 covers
  manipulated inputs that redirect an agent's goals, plans and multi-step behaviour. ASI01 corresponds to
  T06 Goal Manipulation in the Threats and Mitigations guide.
- ASI02 covers misuse of tools the agent is already authorized to use. Escalation beyond granted privilege
  belongs to ASI03, injected code execution to ASI05, and tools compromised at the source to ASI04. ASI02
  extends the LLM06:2025 (Excessive Agency) mitigations to multi-step tool orchestration.
- ASI04 names MCP and A2A interfaces, agent registries and update channels as supply-chain components.
- ASI06 covers persistent context (memory, summaries, embeddings, RAG stores) and excludes one-time prompts,
  which stay under LLM01.
- ASI08 is about how a fault spreads, not its origin. The guide says to classify the root defect under
  ASI04, ASI06 or ASI07. One example scenario is a security-operations compromise in which stolen service
  credentials lead detection to mark real alerts false and IR to purge logs.
- ASI09 covers human over-reliance and authority bias, where people approve agent actions without
  independent validation.
- Appendix A cross-maps each ASI entry to LLM Top 10 (2025) IDs, Threats and Mitigations IDs (T1-T17) and
  OWASP AIVSS core risks. Appendix B covers CycloneDX/AIBOM, Appendix C maps OWASP Non-Human Identities
  NHI1-NHI10, and Appendix D is an exploits and incidents tracker (for example, malicious MCP packages and
  agent IDE RCE cases from 2025).
- Companion taxonomy "Agentic AI - Threats and Mitigations" v1.1 (December 2025, download at
  genai.owasp.org/download/45674/). It now runs T1-T17, past the original T1-T15: T1 Memory Poisoning, T2
  Tool Misuse, T3 Privilege Compromise, T4 Resource Overload, T5 Cascading Hallucination Attacks, T6 Intent
  Breaking & Goal Manipulation, T7 Misaligned & Deceptive Behaviors, T8 Repudiation & Untraceability, T9
  Identity Spoofing & Impersonation, T10 Overwhelming Human-in-the-Loop, T11 Unexpected RCE and Code
  Attacks, T12 Agent Communication Poisoning, T13 Rogue Agents in Multi-Agent Systems, T14 Human Attacks on
  Multi-Agent Systems, T15 Human Manipulation, T16 Insecure Inter-Agent Protocol Abuse, T17 Supply Chain
  Compromise.

## Limitations

- Expert consensus ranking. No quantitative prevalence data supports the ordering.
- Its LLM cross-references use the 2025 LLM Top 10 IDs. The LLM Top 10 2026 (August 2026) renumbers most
  entries, so the Appendix A mapping needs translating (see the LLM 2025 card).
- Entries overlap, and the document admits it, giving boundary rules to separate them.
- Some internal inconsistencies: the text writes "T06" in one place and "T6" in another, and "AS01" for
  "ASI01".

## Where it applies in this repo

- [Threat landscape](../../securing-ai/threat-landscape.md)
- [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md)
- [Excessive agency](../../securing-ai/vulnerabilities/excessive-agency.md)
- [Tool misuse](../../securing-ai/vulnerabilities/tool-misuse.md)
- [Memory and context poisoning](../../securing-ai/vulnerabilities/memory-and-context-poisoning.md)
- [MCP and supply chain](../../securing-ai/vulnerabilities/mcp-and-supply-chain.md)
- [Identity and privilege abuse](../../securing-ai/vulnerabilities/identity-and-privilege-abuse.md)
- [Human in the loop](../../securing-ai/controls/human-in-the-loop.md)
- [Autonomy levels](../../foundations/autonomy-levels.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)

## BibTeX key

`owasp2025agentictop10`
