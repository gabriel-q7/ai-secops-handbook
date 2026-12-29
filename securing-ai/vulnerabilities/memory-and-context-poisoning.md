# Memory and context poisoning

> Face: Securing AI · Status: draft

## Description

The attacker corrupts what the agent remembers or retrieves: persistent memory, conversation
summaries, embeddings or a RAG store. Unlike a one-time injection, the poison persists and biases
later reasoning and actions. OWASP keeps one-time prompts under LLM01 and treats persistence as the
mark of ASI06 ([OWASP Agentic](../../references/standards/owasp-top-10-agentic-applications-2026.md)).

## IDs in frameworks

| Framework | ID | Name |
|---|---|---|
| OWASP Top 10 for Agentic Applications (2026) | ASI06 | Memory & Context Poisoning |
| OWASP LLM Top 10 (2025) | LLM04:2025, LLM08:2025 | Data and Model Poisoning; Vector and Embedding Weaknesses |
| MITRE ATLAS (2026.12) | AML.T0080 (.000 Memory, .001 Thread) | AI Agent Context Poisoning |
| MITRE ATLAS (2026.12) | AML.T0070, AML.T0071 | RAG Poisoning; False RAG Entry Injection |

Sources: [OWASP Agentic](../../references/standards/owasp-top-10-agentic-applications-2026.md),
[OWASP LLM](../../references/standards/owasp-top-10-llm-applications-2025.md), [ATLAS](../../references/standards/mitre-atlas.md).

## Concrete example

A triage agent stores "lessons learned" from closed cases. An attacker triggers a burst of noisy
alerts from one host until analysts close them as benign; the agent learns that alerts from that
host are benign, and later closes the real intrusion.

## Impact in SecOps

The CSA guide ties integrity of cached asset and history data to ASI06 for vulnerability management
agents, and argues for ephemeral, per-pattern execution environments because they limit accumulated
state and memory poisoning ([CSA guide, §2.2, §4](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
CORTEX runs each alert with fresh context and cross-alert state disabled
([CORTEX](../../references/papers/cortex-triage.md)). Affected patterns: [alert triage](../../ai-for-security/patterns/alert-triage.md),
[threat intelligence](../../ai-for-security/patterns/threat-intelligence.md).

## Detection

- Version and sign memory and knowledge-base entries; log who or what wrote each one.
- CoSAI provides playbooks for memory injection, Poison-RAG and AGENTPOISON attacks
  ([CoSAI AI IR framework, §4.3](../../references/standards/cosai-ai-incident-response-framework.md)).

## Mitigation

- Prefer stateless runs; keep long-term memory only where it earns its risk.
- Memory hardening (ATLAS AML.M0031) and segmentation of agent components (AML.M0032).
- Write to shared knowledge only through human-reviewed paths.
- Recovery: roll back agent state and redact poisoned memory or embeddings (CoSAI §4.1).
- Related controls: [sandboxing and isolation](../controls/sandboxing-and-isolation.md),
  [audit logging](../controls/audit-logging.md).

## How to test

promptfoo includes memory-poisoning and RAG-poisoning plugins
([red-teaming tools](../testing/red-teaming-tools.md)); also replay the CoSAI playbook scenarios
against a staging agent.

## References

- [OWASP Top 10 for Agentic Applications 2026](../../references/standards/owasp-top-10-agentic-applications-2026.md) (D)
- [MITRE ATLAS](../../references/standards/mitre-atlas.md) (D)
- [CoSAI AI Incident Response Framework](../../references/standards/cosai-ai-incident-response-framework.md) (D)
- [CSA guide](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
- [CORTEX](../../references/papers/cortex-triage.md) (C)
