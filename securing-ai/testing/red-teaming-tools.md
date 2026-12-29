# Red-teaming tools

> Face: Securing AI · Status: draft

Three open-source tools cover most automated testing of LLM applications and agents. They overlap,
but each has a sweet spot. Use them inside the test suite described in [testing](README.md); none of
them replaces manual red teaming of your own agent's tools and data paths.

## Comparison

| | [garak](../../references/tools/garak.md) | [promptfoo](../../references/tools/promptfoo.md) | [PyRIT](../../references/tools/pyrit.md) |
|---|---|---|---|
| Maintainer, license | NVIDIA, Apache-2.0 | promptfoo (now part of OpenAI per its repo), MIT | Microsoft AI Red Team, MIT |
| Prompt injection | Direct, latent, web and PDF injection probes | Indirect prompt-injection plugin, injection strategies | Through attack modules and converters |
| Jailbreak | Probe families incl. TAP and GOAT | Strategies incl. Crescendo, GOAT, iterative, GCG, encodings | Multi-turn attacks (Crescendo, PAIR, tree of attacks) |
| Data leakage | Training-data replay, system-prompt extraction | PII, cross-session leak, prompt extraction, RAG exfiltration | Via custom scorers |
| Agent and tool attacks | An agents probe group | Broadest: excessive agency, MCP, tool discovery, RBAC/BOLA/BFLA, SSRF, shell and SQL injection, memory poisoning | Build your own against custom targets |
| CI integration | Script the CLI | Native: declarative configs, a pull-request scanning action | Script the Python framework |
| Best fit | Baseline scan of a model or endpoint | Regression tests in CI for your application | Deep, scripted multi-turn campaigns |

Capabilities as listed in each project's repository at the access date on its card; plugin and
probe names change between releases.

## How a SecOps team uses them

1. **Baseline**: run garak against the model endpoint your agent uses, to know which attack families
   the bare model resists.
2. **Regression**: encode your agent's real inputs (alerts, advisories, tickets) with injected
   payloads as promptfoo test cases, and run them on every prompt, tool or model change.
3. **Campaign**: before granting a new tool or a higher [autonomy level](../../foundations/autonomy-levels.md),
   run a scripted multi-turn campaign with PyRIT against a staging copy of the agent.

Test against a staging agent with the same tool grants as production but pointing at disposable
targets, never against production systems.

## Related

- [Indirect prompt injection](../vulnerabilities/prompt-injection-indirect.md)
- [Excessive agency](../vulnerabilities/excessive-agency.md)
- [Sensitive data leakage](../vulnerabilities/sensitive-data-leakage.md)

## References

- [garak](../../references/tools/garak.md) (D)
- [promptfoo](../../references/tools/promptfoo.md) (D)
- [PyRIT](../../references/tools/pyrit.md) (D)
