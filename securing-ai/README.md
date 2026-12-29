# Securing AI

Making AI systems, and security agents in particular, safe. Start with the
[threat landscape](threat-landscape.md), which lines up the main taxonomies.

## Vulnerabilities

Each page follows [`templates/vulnerability-page.md`](../templates/vulnerability-page.md) and has an
**Impact in SecOps** section. Index: [`vulnerabilities/`](vulnerabilities/README.md).

- [Direct prompt injection](vulnerabilities/prompt-injection-direct.md)
- [Indirect prompt injection](vulnerabilities/prompt-injection-indirect.md)
- [Excessive agency](vulnerabilities/excessive-agency.md)
- [Tool misuse](vulnerabilities/tool-misuse.md)
- [Memory and context poisoning](vulnerabilities/memory-and-context-poisoning.md)
- [Sensitive data leakage](vulnerabilities/sensitive-data-leakage.md)
- [MCP and supply chain](vulnerabilities/mcp-and-supply-chain.md)
- [Identity and privilege abuse](vulnerabilities/identity-and-privilege-abuse.md)
- [Improper output handling](vulnerabilities/improper-output-handling.md)
- [Unbounded consumption](vulnerabilities/unbounded-consumption.md)

## Controls

Index: [`controls/`](controls/README.md).

- [Least privilege and identity](controls/least-privilege-and-identity.md)
- [Human in the loop](controls/human-in-the-loop.md)
- [Audit logging](controls/audit-logging.md)
- [Circuit breakers and kill switch](controls/circuit-breakers-and-kill-switch.md)
- [Input and output guardrails](controls/input-and-output-guardrails.md)
- [Sandboxing and isolation](controls/sandboxing-and-isolation.md)

## Testing and response

- [Building an AI security test suite](testing/README.md)
- [Red-teaming tools](testing/red-teaming-tools.md)
- [Incident response for AI](incident-response-for-ai.md)
