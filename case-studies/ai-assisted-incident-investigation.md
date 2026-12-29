# Case study: AI-assisted incident investigation

> Organization: a Brazilian fintech · Source: the author's own practice · Evidence: single,
> self-reported case (illustrates, does not prove)

## What it is

During an incident, an agent with read-only access to edge (CDN/WAF) analytics, error tracking and
the database (via MCP) builds the timeline and the impact assessment. Containment, WAF changes,
severity and communication stay with humans.

## Mapping

| Framework | Mapping |
|---|---|
| CSA pattern | Incident response, evidence collection and analysis mode: autonomous within read scope; containment remains human ([CSA guide, §2.4](../references/standards/csa-agentic-cybersecurity-implementation-guide.md)) |
| NIST SP 800-61r3 | Respond: analysis, rebuilding the sequence of events and its impact (RS.AN-03); mitigation decisions (RS.MI) stay human ([SP 800-61r3](../references/standards/nist-sp-800-61r3.md)) |
| Handbook pattern | [Incident response](../ai-for-security/patterns/incident-response.md) |

## Gaps recorded

1. **Agent identity separate from the operator.** Without its own identity, the agent's queries
   cannot be told apart from the human's, and it inherits the operator's privileges; see
   [identity and privilege abuse](../securing-ai/vulnerabilities/identity-and-privilege-abuse.md)
   and [least privilege](../securing-ai/controls/least-privilege-and-identity.md).
2. **Audit trail of the agent's queries.** Each query the agent runs should be logged where the agent
   cannot change it; see [audit logging](../securing-ai/controls/audit-logging.md).
3. **PII in outputs.** Timeline and impact summaries drawn from the database can carry personal
   data into wider channels; see [sensitive data
   leakage](../securing-ai/vulnerabilities/sensitive-data-leakage.md).

## Related

- [Build your first agent, example 2](../getting-started/04-build-your-first-agent.md)
- [MCP](../foundations/mcp.md)
