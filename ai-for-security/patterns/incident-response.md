# Incident response

> Face: AI for security · Status: draft

## Problem

During an incident, responders must rebuild what happened, estimate impact and contain, under time
pressure and with evidence that must hold up later. The task: speed up evidence collection and
timeline building while containment and communication stay human.

## When to use / when not to

- **Use** for evidence collection, correlation across sources, timeline drafts and impact estimates.
- **Do not use** for autonomous containment of anything consequential. The survey finds fully
  autonomous response rare because actions like isolating a host carry operational risk
  ([survey, §3.4.1](../../references/papers/survey-agentic-security-2510-06445.md)).

## Inputs and data sources

Forensics APIs, log collection, memory analysis, case management, error tracking, edge and WAF
analytics ([CSA guide, §2.4](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).

## Reference flow

Mapped to the NIST SP 800-61r3 response functions: Detect, Respond, Recover, with Improvement fed
from all of them ([SP 800-61r3](../../references/standards/nist-sp-800-61r3.md)).

```mermaid
flowchart LR
  D[Incident declared] --> E[Agent, read identity: collect evidence and hash it]
  E --> T[Agent: draft timeline and impact]
  T --> H[Human pause: validate timeline]
  H --> C[Agent queues containment proposals]
  C --> A{Human authorizes each action, out-of-band token}
  A --> X[Execution by a separate identity]
  X --> P[Post-incident review, human sign-off]
```

## Recommended autonomy level

Two modes with separate credentials (CSA §2.4):

- **Evidence collection and analysis**: autonomous within read scope.
- **Containment support**: the agent generates and queues commands (isolation, credential
  revocation, service suspension); execution needs human authorization.

A community-proposed tiering gives a finer rule: observing and notifying may be automatic,
low-impact reversible steps automatic only if allowlisted, single-asset containment needs a named
analyst, and high-impact actions are never autonomous
([ACDF post](../../references/industry/microsoft-autonomous-cyber-defense-framework.md), level D, conceptual).

## Human approval points

- Destructive action gates: a human-issued token per action and target, valid for minutes, issued
  out of band, logged with approver and time (CSA §2.4).
- Mandatory pause after each major evidence collection; automated timelines are hypotheses until a
  human validates them (CSA §2.4).
- Severity, external communication and the post-incident review stay human.

## Failure modes and circuit breakers

- Containment scope creep, evidence contamination, timeline hallucination, legal-hold failure
  (CSA §2.4).
- Legal hold as a case attribute checked before every action sequence; once set, it halts anything
  that could modify or delete relevant data (CSA §2.4).
- Chain of custody per artifact: source, precise timestamp, collection method and tool version,
  SHA-256 at collection, agent instance ID, in a store neither the agent nor the IR platform can
  modify (CSA §2.4).
- Keep raw model outputs, since they do not reproduce exactly
  ([CoSAI AI IR framework, §3.3.3.1](../../references/standards/cosai-ai-incident-response-framework.md)).

## Metrics

Timeline accuracy, legal-hold detection, evidence integrity verification (CSA §2.4), time to first
timeline, analyst corrections per timeline.

## Securing this agent

1. [Excessive agency](../../securing-ai/vulnerabilities/excessive-agency.md): containment rights must not live with the analysis
   identity.
2. [Identity and privilege abuse](../../securing-ai/vulnerabilities/identity-and-privilege-abuse.md): agent and operator must not
   share credentials, or the audit trail cannot tell them apart.
3. [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md): attacker-controlled logs shape the
   timeline.
4. [Sensitive data leakage](../../securing-ai/vulnerabilities/sensitive-data-leakage.md): incident data often contains PII.

Minimum controls: [least privilege](../../securing-ai/controls/least-privilege-and-identity.md),
[human in the loop](../../securing-ai/controls/human-in-the-loop.md), [audit logging](../../securing-ai/controls/audit-logging.md),
[circuit breakers and kill switch](../../securing-ai/controls/circuit-breakers-and-kill-switch.md).

## Implementation examples

[AgentSOC](../../references/papers/agentsoc-2604-20134.md) proposes LLM-generated attack hypotheses checked
against a graph model, with responses in dry-run and high-impact playbooks sent to analysts; its
evaluation is a proof of concept without accuracy metrics (level B).

## Cases

- [AI-assisted incident investigation](../../case-studies/ai-assisted-incident-investigation.md)

## References

- [CSA guide](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
- [NIST SP 800-61r3](../../references/standards/nist-sp-800-61r3.md) (A)
- [CoSAI AI Incident Response Framework](../../references/standards/cosai-ai-incident-response-framework.md) (D)
- [A Survey on Agentic Security](../../references/papers/survey-agentic-security-2510-06445.md) (B)
- [AgentSOC](../../references/papers/agentsoc-2604-20134.md) (B)
- [ACDF post](../../references/industry/microsoft-autonomous-cyber-defense-framework.md) (D)
