# Vulnerabilities

Vulnerability classes for LLM applications and agents, with framework IDs, an **Impact in SecOps**
section, detection, mitigation and test guidance. Overview and full mapping:
[threat landscape](../threat-landscape.md).

| Page | OWASP LLM (2025) | OWASP Agentic (2026) | MITRE ATLAS (main) |
|---|---|---|---|
| [Direct prompt injection](prompt-injection-direct.md) | LLM01 | ASI01 | AML.T0051.000 |
| [Indirect prompt injection](prompt-injection-indirect.md) | LLM01 | ASI01 | AML.T0051.001 |
| [Excessive agency](excessive-agency.md) | LLM06 | ASI02, ASI03 | none (AML.M0037, AML.M0038) |
| [Tool misuse](tool-misuse.md) | LLM06 | ASI02 | AML.T0053 |
| [Memory and context poisoning](memory-and-context-poisoning.md) | LLM04, LLM08 | ASI06 | AML.T0080 |
| [Sensitive data leakage](sensitive-data-leakage.md) | LLM02, LLM07 | ASI03, ASI07, ASI10 | AML.T0085 |
| [MCP and supply chain](mcp-and-supply-chain.md) | LLM03 | ASI04 | AML.T0110 |
| [Identity and privilege abuse](identity-and-privilege-abuse.md) | LLM06, LLM02 | ASI03 | AML.T0012 |
| [Improper output handling](improper-output-handling.md) | LLM05 | ASI05 | AML.T0077 |
| [Unbounded consumption](unbounded-consumption.md) | LLM10 | none mapped | AML.T0034 |
