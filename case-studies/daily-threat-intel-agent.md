# Case study: daily threat-intel agent

> Organization: a Brazilian fintech · Source: the author's own practice · Evidence: single,
> self-reported case (illustrates, does not prove)

## What it is

A scheduled coding-agent task runs every day. It checks a declared inventory of the company's
technologies against new vulnerabilities and threats, avoids repeating items already reported, and
turns relevant findings into tickets. A human evaluates each ticket and carries out the fix.

## Mapping

| Framework | Mapping |
|---|---|
| CSA patterns | Threat hunting (proactive search over the organization's exposure) and vulnerability management (prioritized findings handed to humans for remediation) ([CSA guide, §2.2, §2.3](../references/standards/csa-agentic-cybersecurity-implementation-guide.md)) |
| Handbook pattern | [Threat intelligence](../ai-for-security/patterns/threat-intelligence.md), with a hand-off to [vulnerability management](../ai-for-security/patterns/vulnerability-management.md) |
| Autonomy | Advisory: the agent files tickets; decisions and fixes are human ([autonomy levels](../foundations/autonomy-levels.md)) |

The design matches the CSA vulnerability-management limits: recommendation only, writes limited to
tickets, human approval before any remediation (§2.2).

## Lessons

1. **The prompt and scope must be versioned.** The inventory, the prompt and the list of sources
   define what the agent looks for; a silent change alters coverage without anyone noticing.
2. **External content is untrusted input.** Advisories and threat reports are written by others and
   can carry injected instructions; see [indirect prompt
   injection](../securing-ai/vulnerabilities/prompt-injection-indirect.md).
3. **The routine itself needs monitoring.** A scheduled agent that stops running, or keeps running
   and finds nothing, looks the same as a quiet day unless someone watches it; see
   [circuit breakers](../securing-ai/controls/circuit-breakers-and-kill-switch.md).

## Related

- [Build your first agent, example 1](../getting-started/04-build-your-first-agent.md)
- [Threat intelligence pattern](../ai-for-security/patterns/threat-intelligence.md)
