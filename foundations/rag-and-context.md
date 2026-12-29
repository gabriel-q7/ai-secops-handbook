# RAG and context

> Status: stub

**Retrieval-augmented generation (RAG)** adds retrieved documents to the model's context at query
time. In SecOps it grounds answers in threat reports or case history; Tellache et al. retrieve public
threat reports to enrich SIEM alerts ([Tellache et al.](../references/papers/tellache-2025-rag-cti.md)).

To write: retrieval quality, context trimming, and why retrieved content is untrusted input
([memory and context poisoning](../securing-ai/vulnerabilities/memory-and-context-poisoning.md),
[indirect prompt injection](../securing-ai/vulnerabilities/prompt-injection-indirect.md)).

Related: [agents and tools](agents-and-tools.md), [glossary](glossary.md).
