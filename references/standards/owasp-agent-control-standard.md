---
title: "Agent Control Standard (ACS)"
authors: ["OWASP GenAI Security Project"]
publisher: "OWASP Foundation (OWASP GenAI Security Project)"
year: 2026
date_published: "2026-09-01"
version: "Specification v0.1.0 (release 0.1.6)"
url: "https://genai.owasp.org/resource/agent-control-standard/"
doi_or_id: "n/a"
type: standard
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [owasp, runtime-control, guardrails, policy-enforcement, hooks, opentelemetry, agbom, human-approval]
faces: securing-ai
bibtex_key: "owasp2026acs"
---

# OWASP Agent Control Standard (ACS)

## Summary

An open specification, donated to the OWASP GenAI Security Project and announced on 2026-09-01, for making
AI agents inspectable, traceable and controllable at runtime. It defines how agent platforms expose
lifecycle hooks (middleware) and how an external policy component, which the specification calls a
"Guardian", returns a decision for each proposed step. The goal is declarative controls that carry across
agent frameworks. The specification and reference implementation are on GitHub
(GenAI-Security-Project/agent-control-standard), with code under Apache 2.0 and docs under CC BY-SA 4.0.

## Key points

- Current release 0.1.6 implements specification v0.1.0, which has 44 JSON Schemas. The README targets
  v0.2.0 for March 2027 and sets no date for v1.0.
- Three pillars: Instrument (hooks and dispositions), Trace (OpenTelemetry spans and OCSF events) and
  Inspect (an agent bill of materials, AgBOM, serialized as CycloneDX, SPDX or SWID).
- It defines nineteen native lifecycle hooks. The README names `steps/toolCallRequest` and
  `steps/toolCallResult`, the two the reference implementation evaluates live. Other hook families cover
  session start and end, before and after a turn, knowledge retrieval, and memory reads and writes.
- The Guardian returns one of five dispositions: allow, deny, modify, ask (send to a human, agent or service
  approver) or defer.
- Conformance: ACS-Core (mandatory: the Instrument pillar, the wire format and the audit chain) plus four
  optional profiles: Trace, Inspect, field-level Provenance and cryptographic signing.
- Concept docs cover identity, intent, capability, provenance and trust basis.

## Limitations

- Pre-1.0 and still in active development. Conformance claims are self-declared and unverified in v0.1.0.
- Neither the resource page nor the README maps the hooks to OWASP ASI or LLM Top 10 IDs. Any such mapping
  in this repo is our own inference.
- Not to be confused with a separately named "Agent Control Specification" from another vendor.
- No public evidence of shipped platform support was checked for this card.

## Where it applies in this repo

- [Input and output guardrails](../../securing-ai/controls/input-and-output-guardrails.md)
- [Human in the loop](../../securing-ai/controls/human-in-the-loop.md)
- [Audit logging](../../securing-ai/controls/audit-logging.md)
- [Circuit breakers and kill switch](../../securing-ai/controls/circuit-breakers-and-kill-switch.md)
- [Tool misuse](../../securing-ai/vulnerabilities/tool-misuse.md)
- [Agents and tools](../../foundations/agents-and-tools.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)

## BibTeX key

`owasp2026acs`
