# MCP

> Status: stub

The **Model Context Protocol (MCP)** is a protocol through which agents discover and call tools and
data sources exposed by MCP servers. Tool descriptions are read by the model, so they are an
injection channel; ATLAS covers poisoning of tool definitions, implementations and runtime
responses, explicitly including MCP servers ([MITRE ATLAS](../references/standards/mitre-atlas.md)).
AISVS has a dedicated chapter on MCP security (C10) ([OWASP AISVS](../references/standards/owasp-aisvs.md)).

To write: server allowlisting and pinning, authentication, the CoSAI MCP security paper (not yet
carded; see [references](../references/README.md)).

Related: [MCP and supply chain](../securing-ai/vulnerabilities/mcp-and-supply-chain.md),
[glossary](glossary.md).
