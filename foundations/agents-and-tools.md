# Agents and tools

> Status: stub

An **agent** is an LLM in a loop that plans, calls **tools** (functions, APIs, MCP servers) and acts
on the results. AWS distinguishes AI that answers, AI that connects (retrieval) and AI that acts
(chooses tools, delegates, takes actions), and counts all tool use, even read-only, as acting
([AWS SRA AI security](../references/standards/aws-sra-ai-security.md)).

To write: orchestration (workflow versus agent as orchestrator, see
[alert triage](../ai-for-security/patterns/alert-triage.md)); single versus multi-agent trade-offs
([Elastic series](../references/industry/elastic-agentic-soc-series.md),
[CORTEX](../references/papers/cortex-triage.md)); typed tools.

Related: [autonomy levels](autonomy-levels.md), [MCP](mcp.md), [glossary](glossary.md).
