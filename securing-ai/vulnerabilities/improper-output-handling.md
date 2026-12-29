# Improper output handling

> Face: Securing AI · Status: draft

## Description

Model output reaches a downstream system without validation: rendered as HTML, run as a query or
command, parsed into a ticket or fed to another agent
([OWASP LLM05:2025](../../references/standards/owasp-top-10-llm-applications-2025.md)). When the output is code or
a command that gets executed, OWASP's agentic list treats it as unexpected code execution
([OWASP ASI05](../../references/standards/owasp-top-10-agentic-applications-2026.md)).

## IDs in frameworks

| Framework | ID | Name |
|---|---|---|
| OWASP LLM Top 10 (2025) | LLM05:2025 | Improper Output Handling |
| OWASP Top 10 for Agentic Applications (2026) | ASI05 | Unexpected Code Execution (RCE) |
| MITRE ATLAS (2026.12) | AML.T0077 | LLM Response Rendering |
| MITRE ATLAS (2026.12) | AML.T0067 | LLM Response Components Manipulation |

Sources: [OWASP LLM](../../references/standards/owasp-top-10-llm-applications-2025.md),
[OWASP Agentic](../../references/standards/owasp-top-10-agentic-applications-2026.md),
[ATLAS](../../references/standards/mitre-atlas.md).

## Concrete example

A hunting agent writes a SIEM query from an analyst's question plus alert context. Injected alert
text makes the generated query delete a saved search, or a markdown image link in the agent's report
leaks data when the case-management UI renders it.

## Impact in SecOps

Security agents increasingly write queries, detection rules and remediation tickets. Unvalidated
output becomes an attack path into the SOC's own tools. The CSA guide's vulnerability-management
pattern requires documented independent validation when the agent deviates from raw CVSS
([CSA guide, §2.2](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)), and
Elastic parses verdicts with a strict header check and gives its final-review agent no tools at all
([Elastic series](../../references/industry/elastic-agentic-soc-series.md), level D). Affected patterns:
[threat hunting](../../ai-for-security/patterns/threat-hunting.md), [alert triage](../../ai-for-security/patterns/alert-triage.md).

## Detection

- Validate every structured output against a schema; count and alert on rejects.
- Log generated queries and commands before execution.

## Mitigation

- Treat output as untrusted input to the next system: schema validation, encoding, parameterized
  queries ([input and output guardrails](../controls/input-and-output-guardrails.md); ATLAS
  AML.M0033).
- Prefer typed tools with bound parameters to generated free-form queries
  ([AiSOC](../../references/tools/aisoc-cyble.md)).
- Execute generated code only in a [sandbox](../controls/sandboxing-and-isolation.md).

## How to test

Shell and SQL injection plugins in promptfoo; garak's downstream-system probes
([red-teaming tools](../testing/red-teaming-tools.md)).

## References

- [OWASP Top 10 for LLM Applications 2025](../../references/standards/owasp-top-10-llm-applications-2025.md) (D)
- [OWASP Top 10 for Agentic Applications 2026](../../references/standards/owasp-top-10-agentic-applications-2026.md) (D)
- [MITRE ATLAS](../../references/standards/mitre-atlas.md) (D)
