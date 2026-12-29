# Incident response for AI

> Face: Securing AI · Status: draft

What to do when the AI system itself is the incident: a manipulated security agent, a poisoned
knowledge base, a leaking assistant. NIST SP 800-61r3 gives the general lifecycle but contains almost
no AI-specific guidance ([SP 800-61r3](../references/standards/nist-sp-800-61r3.md)); the CoSAI AI
Incident Response Framework fills that gap on top of it
([CoSAI](../references/standards/cosai-ai-incident-response-framework.md)).

## Incident categories

CoSAI groups AI incidents by where they occur (§2): data (poisoning, leakage), model (theft,
inversion, backdoor), deployment (direct and indirect prompt injection, jailbreak, rogue agentic AI),
infrastructure (unauthorized access, API abuse, dependencies) and user interaction (malicious code
generation, output manipulation, hallucination exploitation).

## Preparation

- Baseline telemetry: prompt and output logs, versioned system prompts and configuration, agent tool
  usage, vector database queries, MCP message activity (CoSAI §3.1-3.2; see
  [audit logging](controls/audit-logging.md)).
- Roles: incident commander, AI/ML engineer, legal and compliance, communications (CoSAI §1.3.3).
- Playbooks with incident type, detection, triage and severity, containment, eradication and
  recovery, and communication plan (CoSAI §1.3.4).

## Containment, eradication, recovery

- Contain: disable tools or roll back the model, gate high-risk features, tighten guardrails, add
  human approval temporarily (CoSAI §1.3.2).
- Eradicate: find the root cause, patch or retrain, rotate keys.
- Recover: roll back models or agent state; redact unsafe memory or embeddings (CoSAI §4.1).
- Use the [kill switch](controls/circuit-breakers-and-kill-switch.md) first if the agent can act.

## Forensics specific to AI

Keep raw outputs, because model outputs do not reproduce exactly; keep logs of external calls such as
MCP servers; run AI-based forensic tools sandboxed, because they can be attacked too (CoSAI §3.3.3.1).

## Ready-made playbooks

CoSAI provides playbooks (§4.3) for training data poisoning, multi-channel prompt injection, memory
injection, RAG poisoning, SSRF-based metadata credential abuse and memory/RAG injection in agents.
Related vulnerability pages: [indirect prompt injection](vulnerabilities/prompt-injection-indirect.md),
[memory and context poisoning](vulnerabilities/memory-and-context-poisoning.md).

Caution: section 6 of the CoSAI document uses ATLAS-style IDs that do not exist in ATLAS; use the IDs
in this handbook's [threat landscape](threat-landscape.md) instead.

## References

- [CoSAI AI Incident Response Framework](../references/standards/cosai-ai-incident-response-framework.md) (D)
- [NIST SP 800-61r3](../references/standards/nist-sp-800-61r3.md) (A)
