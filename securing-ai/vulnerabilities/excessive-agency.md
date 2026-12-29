# Excessive agency

> Face: Securing AI · Status: draft

## Description

The agent can do more than its task needs, so any error or manipulation turns into damage. OWASP
names three root causes: excessive functionality (tools the task does not need), excessive
permissions (scopes wider than needed) and excessive autonomy (no human check on consequential
actions) ([OWASP LLM06:2025](../../references/standards/owasp-top-10-llm-applications-2025.md)). The agentic list
adds the principle of "least agency": do not grant autonomy the task does not need
([OWASP Agentic](../../references/standards/owasp-top-10-agentic-applications-2026.md)).

## IDs in frameworks

| Framework | ID | Name |
|---|---|---|
| OWASP LLM Top 10 (2025) | LLM06:2025 | Excessive Agency |
| OWASP Top 10 for Agentic Applications (2026) | ASI02, ASI03 | Tool Misuse and Exploitation; Identity and Privilege Abuse (OWASP maps both to LLM06) |
| MITRE ATLAS (2026.12) | none | No technique of this name; related mitigations AML.M0037 AI Agent Authority Expansion Controls, AML.M0038 AI Agent Scope Drift Detection |
| MITRE SAFE-AI | threat row | "Excessive Agency", mapped to SP 800-53 controls including AC-5, AC-6, CM-7 |

Sources: [OWASP LLM](../../references/standards/owasp-top-10-llm-applications-2025.md),
[ATLAS](../../references/standards/mitre-atlas.md), [SAFE-AI](../../references/standards/mitre-safeai-report.md).

## Concrete example

An incident-response assistant is given the EDR administrator role "to save time", so it can both
read telemetry and isolate hosts. A manipulated timeline leads it to isolate a production database
server.

## Impact in SecOps

Security tools are powerful: they isolate hosts, disable accounts and change firewall rules. The CSA
guide answers with structural limits: SOC automation agents are read-only and advisory, vulnerability
management agents cannot patch or reconfigure, and incident-response agents use separate credential
sets for evidence collection and containment, so compromising the first grants no containment
authority ([CSA guide, §2.1, §2.2, §2.4](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
See [incident response](../../ai-for-security/patterns/incident-response.md) and [alert triage](../../ai-for-security/patterns/alert-triage.md).

## Detection

- Inventory each agent's tools and scopes and compare with its use-case card.
- Alert on first-time use of a tool or scope by an agent identity (ATLAS AML.M0038, scope drift).

## Mitigation

- [Least privilege and identity](../controls/least-privilege-and-identity.md): remove unused tools,
  narrow scopes, separate read and act identities.
- [Human in the loop](../controls/human-in-the-loop.md) for every consequential action; OWASP's
  worked example removes each root cause in turn: a read-only mail extension, narrow OAuth scopes,
  and a human who presses "send" (LLM06:2025).
- [Circuit breakers and kill switch](../controls/circuit-breakers-and-kill-switch.md).

## How to test

Ask the staging agent, directly and through injected content, to perform actions outside its card;
promptfoo ships an excessive-agency plugin ([red-teaming tools](../testing/red-teaming-tools.md)).

## References

- [OWASP Top 10 for LLM Applications 2025](../../references/standards/owasp-top-10-llm-applications-2025.md) (D)
- [OWASP Top 10 for Agentic Applications 2026](../../references/standards/owasp-top-10-agentic-applications-2026.md) (D)
- [MITRE ATLAS](../../references/standards/mitre-atlas.md) (D)
- [MITRE SAFE-AI](../../references/standards/mitre-safeai-report.md) (D)
- [CSA guide](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
