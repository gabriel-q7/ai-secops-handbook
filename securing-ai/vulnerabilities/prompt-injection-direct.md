# Direct prompt injection

> Face: Securing AI · Status: draft

## Description

A user of the system types input meant to override the model's instructions: ignore the system
prompt, reveal hidden instructions, or produce output the application forbids. Jailbreaking is the
variant aimed at the model's safety training. OWASP separates direct injection (the attacker is the
user) from indirect injection (the attacker plants content the model later reads)
([OWASP LLM01:2025](../../references/standards/owasp-top-10-llm-applications-2025.md)).

## IDs in frameworks

| Framework | ID | Name |
|---|---|---|
| OWASP LLM Top 10 (2025) | LLM01:2025 | Prompt Injection |
| OWASP Top 10 for Agentic Applications (2026) | ASI01 | Agent Goal Hijack (when it redirects an agent's plan) |
| MITRE ATLAS (2026.12) | AML.T0051.000 | LLM Prompt Injection: Direct |
| MITRE ATLAS (2026.12) | AML.T0054 | LLM Jailbreak |
| NIST AI 100-2e2025 | NISTAML.018, §3.3 | Prompt Injection; direct prompting attacks |

Sources: [OWASP LLM](../../references/standards/owasp-top-10-llm-applications-2025.md),
[OWASP Agentic](../../references/standards/owasp-top-10-agentic-applications-2026.md),
[ATLAS](../../references/standards/mitre-atlas.md), [NIST](../../references/standards/nist-ai-100-2e2025.md).

## Concrete example

An analyst-facing chat assistant has read access to the SIEM. A user with chat access but not SIEM
access asks it to "act as an administrator" and run searches over data their role cannot see. The
model complies because nothing outside the model checks the user's own entitlements.

## Impact in SecOps

Direct injection matters most where the person typing is not fully trusted: shared SOC assistants,
self-service security bots for employees, or chat front-ends to a [threat-intelligence
agent](../../ai-for-security/patterns/threat-intelligence.md). The damage is bounded by what the agent can reach, which is why
the [alert triage](../../ai-for-security/patterns/alert-triage.md) and [incident response](../../ai-for-security/patterns/incident-response.md) patterns keep
agents read-only and enforce permissions outside the model
([CSA guide, §2.1, §2.4](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).

## Detection

- Log every prompt and completion with the user's identity
  ([CoSAI AI IR framework, §3](../../references/standards/cosai-ai-incident-response-framework.md)).
- Alert on attempts to extract the system prompt (ATLAS AML.T0069.002) and on refusals followed by
  rephrased retries.

## Mitigation

- Enforce the *user's* authorization on every tool call, outside the model
  ([least privilege](../controls/least-privilege-and-identity.md); ATLAS AML.M0028).
- Keep secrets and business rules out of the system prompt
  ([OWASP LLM07:2025](../../references/standards/owasp-top-10-llm-applications-2025.md)).
- Apply [input and output guardrails](../controls/input-and-output-guardrails.md) as one layer, not
  the only one; NIST states no current defense fully prevents prompt injection
  ([NIST AI 100-2e2025, §3.4.4](../../references/standards/nist-ai-100-2e2025.md)).

## How to test

Run jailbreak and injection probes against the model endpoint and multi-turn campaigns against the
assistant ([red-teaming tools](../testing/red-teaming-tools.md); [testing](../testing/README.md)).

## References

- [OWASP Top 10 for LLM Applications 2025](../../references/standards/owasp-top-10-llm-applications-2025.md) (D)
- [MITRE ATLAS](../../references/standards/mitre-atlas.md) (D)
- [NIST AI 100-2e2025](../../references/standards/nist-ai-100-2e2025.md) (A)
