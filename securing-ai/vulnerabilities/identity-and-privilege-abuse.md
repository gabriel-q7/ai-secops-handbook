# Identity and privilege abuse

> Face: Securing AI · Status: draft

## Description

Delegation chains, inherited or cached credentials and trust between agents are exploited to gain
access beyond what was intended ([OWASP ASI03](../../references/standards/owasp-top-10-agentic-applications-2026.md)).
Typical causes: an agent running as its human operator, long-lived tokens in agent configuration,
or one agent trusting another's request without checking authority.

## IDs in frameworks

| Framework | ID | Name |
|---|---|---|
| OWASP Top 10 for Agentic Applications (2026) | ASI03 | Identity and Privilege Abuse |
| OWASP LLM Top 10 (2025) | LLM06:2025, LLM02:2025 | Excessive Agency; Sensitive Information Disclosure (OWASP's mapping) |
| MITRE ATLAS (2026.12) | AML.T0012 | Valid Accounts |
| MITRE ATLAS (2026.12) | AML.T0083, AML.T0098 | Credentials from AI Agent Configuration; AI Agent Tool Credential Harvesting |
| MITRE ATLAS (2026.12) | AML.T0055, AML.T0091.000 | Unsecured Credentials; Use Alternate Authentication Material: Application Access Token |

Sources: [OWASP Agentic](../../references/standards/owasp-top-10-agentic-applications-2026.md),
[ATLAS](../../references/standards/mitre-atlas.md).

## Concrete example

An investigation agent runs with the on-call engineer's token. Its queries appear in logs as the
engineer, so nobody can tell which actions were the agent's, and the token also allows writes the
agent should never make.

## Impact in SecOps

When agent and operator share an identity, the audit trail cannot separate them, and a hijacked
agent inherits human privileges. The CSA guide requires dedicated service identities, rotating and
auto-expiring credentials, mutual authentication between agents and secrets fetched at runtime
([CSA guide, §3](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)). OWASP's
cascading-failure scenario starts from stolen service credentials and ends with detection agents
marking real alerts false ([ASI08](../../references/standards/owasp-top-10-agentic-applications-2026.md)).
Affected patterns: [incident response](../../ai-for-security/patterns/incident-response.md), [alert triage](../../ai-for-security/patterns/alert-triage.md).

## Detection

- Every agent action attributable to an agent identity distinct from humans.
- Alert on agent credentials used from unexpected hosts or outside the agent's schedule.

## Mitigation

- [Least privilege and identity](../controls/least-privilege-and-identity.md): one identity per
  agent and per mode (read versus act).
- Manage agent service access and user-delegated access (ATLAS AML.M0026, AML.M0027).
- Approver separation: one open-source AI SOC requires the approver to hold the right permission
  tier and to be a different person from the requester ([AiSOC](../../references/tools/aisoc-cyble.md)).

## How to test

RBAC, BOLA and BFLA plugins in promptfoo; the OWASP Red Teaming Manual's cross-tenant BOLA/IDOR and
confused-deputy tests (§4.5)
([red-teaming manual](../../references/standards/owasp-genai-red-teaming-manual.md);
[red-teaming tools](../testing/red-teaming-tools.md)).

## References

- [OWASP Top 10 for Agentic Applications 2026](../../references/standards/owasp-top-10-agentic-applications-2026.md) (D)
- [MITRE ATLAS](../../references/standards/mitre-atlas.md) (D)
- [CSA guide](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
- [AiSOC](../../references/tools/aisoc-cyble.md) (D)
