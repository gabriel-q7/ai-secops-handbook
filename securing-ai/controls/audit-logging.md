# Audit logging

> Face: Securing AI · Status: stub (key points sourced; full page pending)

## Objective

Every agent decision can be reconstructed and attributed, from a record the agent cannot alter.

## Threats addressed

All, as the basis for detection and response; specifically
[identity and privilege abuse](../vulnerabilities/identity-and-privilege-abuse.md) and
[tool misuse](../vulnerabilities/tool-misuse.md).

## Implementation guidance

- Structured, tamper-evident, outside the agent's write access; at least 12 months retention (36 in
  highly regulated sectors); log gaps are security indicators
  ([CSA guide, §3](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
- Fields: identity, prompt, completion, model and version, token use, retrieved documents, tool
  calls, trace and session IDs; version system prompts and configuration
  ([CoSAI AI IR framework, §3](../../references/standards/cosai-ai-incident-response-framework.md)).
- Design log lines around the queries you will run; log metadata where content is sensitive
  ([Elastic series](../../references/industry/elastic-agentic-soc-series.md), level D).

## Verification

Reconstruct one random run per week end to end from the log alone.

## Framework mapping

ATLAS AML.M0024 ([ATLAS](../../references/standards/mitre-atlas.md)); AISVS C12 ([AISVS](../../references/standards/owasp-aisvs.md));
OWASP ACS Trace pillar ([ACS](../../references/standards/owasp-agent-control-standard.md)); SAIF "Agent
Observability" ([SAIF](../../references/standards/google-saif.md)).

## Patterns that need it

All; see [incident response](../../ai-for-security/patterns/incident-response.md).

## References

See links above.
