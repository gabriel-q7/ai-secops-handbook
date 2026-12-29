# 03. Minimum security baseline

Seven controls every agent needs on day one. This is the short, practical version of
[securing AI](../securing-ai/README.md).

## 1. Least privilege per agent identity

Give each agent its **own** service identity, with credentials that rotate and expire, fetched at
runtime from a secrets manager ([CSA guide, §3](../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
Never let it run as a human operator. Enforce permissions outside the model: a guardrail or filter
does not grant or deny access, your authorization layer does
([AWS SRA AI security](../references/standards/aws-sra-ai-security.md); ATLAS mitigation AML.M0028,
[MITRE ATLAS](../references/standards/mitre-atlas.md)).

## 2. Read-only by default

OWASP names three root causes of excessive agency: too much functionality, too many permissions,
too much autonomy ([OWASP LLM06:2025](../references/standards/owasp-top-10-llm-applications-2025.md)).
Remove each one: grant only the tools the task needs, read scopes only, and keep a human on any
write. OWASP's agentic list calls this "least agency"
([OWASP Agentic Top 10](../references/standards/owasp-top-10-agentic-applications-2026.md)).

## 3. External content is data, not instructions

Alerts, emails, web pages, advisories and tickets can carry injected instructions, including text a
human would never see ([OWASP LLM01:2025](../references/standards/owasp-top-10-llm-applications-2025.md)).
No current defense fully stops prompt injection
([NIST AI 100-2e2025, §3.4.4](../references/standards/nist-ai-100-2e2025.md)), so limit what an
injected instruction could make the agent do. Restrict tool calls when the agent has just read
untrusted data (ATLAS AML.M0030).

## 4. Tamper-evident audit log outside the agent's reach

Log every prompt, tool call, tool result and output in a structured, tamper-evident store the agent
cannot write to. The CSA guide asks for at least 12 months of retention (36 in highly regulated
sectors) and treats gaps in the log as security signals (§3). CoSAI lists the minimum fields:
identity, prompt, completion, model and version, token use, retrieved documents, tool calls and a
trace ID ([CoSAI AI IR framework, §3](../references/standards/cosai-ai-incident-response-framework.md)).

## 5. Human approval before any external action

Anything that changes a system, contacts a person or leaves the organization waits for a human
(ATLAS AML.M0029; [SAIF](../references/standards/google-saif.md) asks for approval on agent actions
that change user data). For containment, the CSA guide goes further: a time-limited, per-action
token issued out of band, logged with approver identity (§2.4).

## 6. Rate limits and a kill switch

Limit tool calls and spend per session and per day. When a limit trips, suspend the agent and notify
a human (CSA §3). Keep an emergency stop that works outside office hours, and test it.

## 7. No secrets or PII in outputs

Check outputs for credentials and personal data before they are stored or sent
([OWASP LLM02:2025](../references/standards/owasp-top-10-llm-applications-2025.md)). Treat output
that feeds another system (a ticket, a query) as untrusted input to that system
([OWASP LLM05:2025](../references/standards/owasp-top-10-llm-applications-2025.md)).

## Checklist

- [ ] Own identity; short-lived credentials from a secrets manager.
- [ ] Read-only grants; each write grant justified in the use-case card.
- [ ] Tested with an injected instruction in a real input channel.
- [ ] Audit log outside the agent's write access; retention set.
- [ ] Human approval before external actions.
- [ ] Rate limits, kill switch tested.
- [ ] Output checks for secrets and PII.
- [ ] Copyable version: [minimum baseline](checklists/minimum-baseline.md).

## Go deeper

- [OWASP Top 10 for LLM Applications 2025](../references/standards/owasp-top-10-llm-applications-2025.md) (level D)
- [OWASP Top 10 for Agentic Applications 2026](../references/standards/owasp-top-10-agentic-applications-2026.md) (level D)
- [MITRE ATLAS](../references/standards/mitre-atlas.md) (level D)
- [Red-teaming tools](../securing-ai/testing/red-teaming-tools.md)
