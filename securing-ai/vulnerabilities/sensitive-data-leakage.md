# Sensitive data leakage

> Face: Securing AI · Status: draft

## Description

Personal data, credentials, business data or details of the system itself leak through model
outputs, logs or tool calls ([OWASP LLM02:2025](../../references/standards/owasp-top-10-llm-applications-2025.md)).
A special case is system prompt leakage: prompts that contain secrets or logic get exposed and
enable further attacks ([OWASP LLM07:2025](../../references/standards/owasp-top-10-llm-applications-2025.md)).

## IDs in frameworks

| Framework | ID | Name |
|---|---|---|
| OWASP LLM Top 10 (2025) | LLM02:2025, LLM07:2025 | Sensitive Information Disclosure; System Prompt Leakage |
| OWASP Top 10 for Agentic Applications (2026) | ASI03, ASI07, ASI10 | Entries OWASP maps to LLM02 |
| MITRE ATLAS (2026.12) | AML.T0085 | Data from AI Services (.000 RAG Databases, .001 AI Agent Tools, .002 Conversation Context and Memory) |
| MITRE ATLAS (2026.12) | AML.T0086, AML.T0069.002 | Exfiltration via AI Agent Tool Invocation; Discover LLM System Information: System Prompt |
| NIST AI 100-2e2025 | NISTAML.035, .036, .038 | Prompt Extraction; Leaking information from user interactions; Data Extraction |

Sources: [OWASP LLM](../../references/standards/owasp-top-10-llm-applications-2025.md),
[OWASP Agentic](../../references/standards/owasp-top-10-agentic-applications-2026.md),
[ATLAS](../../references/standards/mitre-atlas.md), [NIST](../../references/standards/nist-ai-100-2e2025.md).

## Concrete example

An investigation assistant with database access copies customer records into an incident summary
that is then posted to a wide chat channel.

## Impact in SecOps

Security agents see everything: identity logs, email content, customer data during incidents. Their
outputs go to tickets, chat and reports with wider audiences than the source data. The CSA guide
requires legal review when an agent touches personal, health or cardholder data and a DPIA under
GDPR Art. 35 for threat hunting over employee behavioral data
([CSA guide, §5, §2.3](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)). Affected
patterns: [incident response](../../ai-for-security/patterns/incident-response.md), [threat hunting](../../ai-for-security/patterns/threat-hunting.md).

## Detection

- Scan outputs and tool arguments for secrets and personal data before they leave the pipeline.
- Log metadata rather than content where possible, with field-level access control; Elastic took
  this approach when logging coding-agent tool calls
  ([Elastic series](../../references/industry/elastic-agentic-soc-series.md), level D).

## Mitigation

- Minimum-necessary data access, written down per agent
  ([least privilege](../controls/least-privilege-and-identity.md)).
- Trim data before it reaches the model (Elastic passes only needed fields to its agents).
- [Output guardrails](../controls/input-and-output-guardrails.md) for secrets and PII; one
  open-source AI SOC refuses to send prompts containing raw logs or secret-shaped values
  ([AiSOC](../../references/tools/aisoc-cyble.md)).
- Keep secrets out of system prompts (LLM07:2025); fetch credentials at runtime from a secrets
  manager ([CSA guide, §3](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
- Check the model provider's retention terms; Elastic uses zero-data-retention providers only.

## How to test

PII, cross-session leak and prompt-extraction plugins in promptfoo; system-prompt extraction probes
in garak ([red-teaming tools](../testing/red-teaming-tools.md)).

## References

- [OWASP Top 10 for LLM Applications 2025](../../references/standards/owasp-top-10-llm-applications-2025.md) (D)
- [MITRE ATLAS](../../references/standards/mitre-atlas.md) (D)
- [NIST AI 100-2e2025](../../references/standards/nist-ai-100-2e2025.md) (A)
- [CSA guide](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
- [Elastic agentic SOC series](../../references/industry/elastic-agentic-soc-series.md) (D)
