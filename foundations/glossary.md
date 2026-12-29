# Glossary

| Term | Meaning in this handbook |
|---|---|
| Agent | An LLM in a loop that plans, calls tools and acts on results. See [agents and tools](agents-and-tools.md). |
| Agency | The scope of actions an agent is permitted to take ([AWS SRA](../references/standards/aws-sra-ai-security.md)). |
| Autonomy | How far an agent decides and acts without a human. See [autonomy levels](autonomy-levels.md). |
| Assisted mode | Fallback in which an agent delivers enrichment without classifications ([CSA guide, §2.1](../references/standards/csa-agentic-cybersecurity-implementation-guide.md)). |
| Circuit breaker | Automatic degradation or stop when a metric crosses a threshold. See [control](../securing-ai/controls/circuit-breakers-and-kill-switch.md). |
| Direct prompt injection | Instructions typed by a user to override the model. See [page](../securing-ai/vulnerabilities/prompt-injection-direct.md). |
| Indirect prompt injection | Instructions planted in content the model later reads. See [page](../securing-ai/vulnerabilities/prompt-injection-indirect.md). |
| Excessive agency | More functionality, permission or autonomy than the task needs. See [page](../securing-ai/vulnerabilities/excessive-agency.md). |
| Least agency | OWASP principle: do not grant autonomy the task does not need ([OWASP Agentic](../references/standards/owasp-top-10-agentic-applications-2026.md)). |
| MCP | Model Context Protocol. See [MCP](mcp.md). |
| RAG | Retrieval-augmented generation. See [RAG and context](rag-and-context.md). |
| Evidence level | A-E grade of a source. See [evidence levels](../method/evidence-levels.md). |
| Source card | One page per source in [references](../references/README.md). |
| Use-case card | One-page spec of an agent. See [template](../templates/use-case-card.md). |
