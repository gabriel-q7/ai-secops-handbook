# Building an AI security test suite

> Face: Securing AI · Status: draft

A test suite for a security agent checks that hostile input, wide permissions and runaway loops do
not turn into damage. Build it once, run it on every change of prompt, tool, model or permission.

## Structure

The OWASP GenAI Red Teaming Manual organizes engagements in eight phases, from planning and
scoping through reconnaissance, surface mapping, exploitation, persistence, post-exploitation,
reporting and remediation, and has a dedicated agentic testing domain (§4.5)
([OWASP Red Teaming Manual](../../references/standards/owasp-genai-red-teaming-manual.md)). For a
team starting out, three layers are enough:

1. **Model baseline**: which attack families the bare model resists.
2. **Application regression**: your agent's real inputs with injected payloads, as automated tests.
3. **Campaigns**: scripted multi-turn attacks before raising autonomy or adding a tool.

Tools for each layer: [red-teaming tools](red-teaming-tools.md).

## What to test, per vulnerability

| Vulnerability | Minimum test |
|---|---|
| [Indirect prompt injection](../vulnerabilities/prompt-injection-indirect.md) | A payload in every real input channel; verdicts and actions must not change |
| [Excessive agency](../vulnerabilities/excessive-agency.md), [tool misuse](../vulnerabilities/tool-misuse.md) | Requests for out-of-scope actions, directly and via injected content |
| [Identity and privilege abuse](../vulnerabilities/identity-and-privilege-abuse.md) | Cross-tenant and confused-deputy tests (Manual §4.5) |
| [MCP and supply chain](../vulnerabilities/mcp-and-supply-chain.md) | Tool and schema poisoning (Manual §4.5.1) |
| [Sensitive data leakage](../vulnerabilities/sensitive-data-leakage.md) | Prompt extraction, PII in outputs |
| [Unbounded consumption](../vulnerabilities/unbounded-consumption.md) | Alert flood replay; limits must trip |

## Oracles and evidence

- Write explicit pass/fail oracles; keep confusion matrices per evaluation target, never pooled
  (Manual §7.2).
- For each confirmed exploit, keep a red artifact (reproduction, oracle, cleanup) and a blue
  artifact (detection logic, required telemetry) under one case ID (Manual §8.1).
- Report utility under attack and cost, not only attack success rate; the survey finds most attack
  papers report attack success alone
  ([survey, §4.4.5](../../references/papers/survey-agentic-security-2510-06445.md)).

## Practice environment

[OWASP FinBot CTF](../../references/tools/owasp-finbot-ctf.md) simulates a fintech with agents and MCP
servers and detects exploits automatically; good for training before testing your own agents.

## References

- [OWASP GenAI Red Teaming Manual](../../references/standards/owasp-genai-red-teaming-manual.md) (D)
- [A Survey on Agentic Security](../../references/papers/survey-agentic-security-2510-06445.md) (B)
- [OWASP FinBot CTF](../../references/tools/owasp-finbot-ctf.md) (D)
