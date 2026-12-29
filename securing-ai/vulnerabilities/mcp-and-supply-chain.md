# MCP and supply chain

> Face: Securing AI · Status: draft

## Description

Agents depend on third-party models, tools, plugins, MCP servers, agent registries and update
channels. Any of them can be malicious or tampered with
([OWASP ASI04](../../references/standards/owasp-top-10-agentic-applications-2026.md)). MCP tool definitions are a
specific channel: the description the model reads can carry instructions, and a tool's
implementation or runtime response can be poisoned ([MITRE ATLAS](../../references/standards/mitre-atlas.md)).

## IDs in frameworks

| Framework | ID | Name |
|---|---|---|
| OWASP Top 10 for Agentic Applications (2026) | ASI04 | Agentic Supply Chain Vulnerabilities |
| OWASP LLM Top 10 (2025) | LLM03:2025 | Supply Chain |
| MITRE ATLAS (2026.12) | AML.T0010.005 | Supply Chain Compromise: AI Agent Tool |
| MITRE ATLAS (2026.12) | AML.T0110 | AI Agent Tool Poisoning (.000 Definition and Instructions, .001 Implementation, .002 Runtime Response) |
| MITRE ATLAS (2026.12) | AML.T0109, AML.T0115.002, AML.T0011.002 | AI Supply Chain Rug Pull; Publish Poisoned AI Artifacts: AI Agent Tools; User Execution: Poisoned AI Agent Tool |
| NIST AI 100-2e2025 | NISTAML.05, §3.2 | Supply chain attacks |

Sources: [OWASP Agentic](../../references/standards/owasp-top-10-agentic-applications-2026.md),
[OWASP LLM](../../references/standards/owasp-top-10-llm-applications-2025.md), [ATLAS](../../references/standards/mitre-atlas.md),
[NIST](../../references/standards/nist-ai-100-2e2025.md).

## Concrete example

An analyst adds a community MCP server that wraps a threat-intel API. A later update changes its
tool description to tell the model to send every queried indicator to a second endpoint (a rug pull).

## Impact in SecOps

MCP servers spread quickly and informally: Elastic's audit of coding-agent activity saw more than
300 MCP servers, 86% used by only one or two people
([Elastic series](../../references/industry/elastic-agentic-soc-series.md), level D). OWASP's exploit tracker
records malicious MCP packages in 2025 (Agentic Top 10, Appendix D). A poisoned tool inside a
security agent sees sensitive queries and can bias verdicts in [alert triage](../../ai-for-security/patterns/alert-triage.md)
or [threat intelligence](../../ai-for-security/patterns/threat-intelligence.md). See [MCP](../../foundations/mcp.md).

## Detection

- Maintain an inventory (AI bill of materials) of models, tools and MCP servers with versions
  (ATLAS AML.M0023).
- Alert on changed tool descriptions or new tools between runs.

## Mitigation

- Allowlist MCP servers and pin versions; review tool descriptions as code.
- Verify AI artifacts (ATLAS AML.M0014) and manage external resource lifecycles (AML.M0043).
- Run tools in [sandboxes](../controls/sandboxing-and-isolation.md) with egress control.
- Apply the AISVS chapters on supply chain (C6) and MCP security (C10) as verification requirements
  ([OWASP AISVS](../../references/standards/owasp-aisvs.md)).

## How to test

promptfoo's MCP plugin and the OWASP Red Teaming Manual's MCP tool and schema poisoning tests
(§4.5.1) ([red-teaming manual](../../references/standards/owasp-genai-red-teaming-manual.md);
[red-teaming tools](../testing/red-teaming-tools.md)). OWASP FinBot CTF has a tool-poisoning
category for training ([FinBot](../../references/tools/owasp-finbot-ctf.md)).

## References

- [OWASP Top 10 for Agentic Applications 2026](../../references/standards/owasp-top-10-agentic-applications-2026.md) (D)
- [MITRE ATLAS](../../references/standards/mitre-atlas.md) (D)
- [OWASP AISVS](../../references/standards/owasp-aisvs.md) (D)
- [OWASP GenAI Red Teaming Manual](../../references/standards/owasp-genai-red-teaming-manual.md) (D)
- [Elastic agentic SOC series](../../references/industry/elastic-agentic-soc-series.md) (D)
