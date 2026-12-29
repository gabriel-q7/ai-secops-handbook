# Threat landscape

> Face: Securing AI · Status: draft

Four taxonomies dominate. They overlap but answer different questions, and a security agent team
needs all four: OWASP to build, ATLAS to emulate adversaries, NIST for shared vocabulary, and the
agentic lists for the risks that only appear once a model can act.

| Taxonomy | Answers | Unit | Version used here |
|---|---|---|---|
| [OWASP Top 10 for LLM Applications](../references/standards/owasp-top-10-llm-applications-2025.md) | What goes wrong in an LLM application? | 10 risks, LLM01-LLM10 | 2025 (a 2026 edition renumbers most entries) |
| [OWASP Top 10 for Agentic Applications](../references/standards/owasp-top-10-agentic-applications-2026.md) | What goes wrong once the LLM plans and acts? | 10 risks, ASI01-ASI10 | 2026 (published Dec 2025) |
| [MITRE ATLAS](../references/standards/mitre-atlas.md) | How do adversaries attack AI systems, step by step? | Tactics, techniques (AML.Txxxx), mitigations (AML.Mxxxx), case studies | Data release 2026.12 |
| [NIST AI 100-2e2025](../references/standards/nist-ai-100-2e2025.md) | What do we call each attack class? | Attack classes by system type, life-cycle stage and attacker goal | March 2025 |

Supporting frameworks: [Google SAIF](../references/standards/google-saif.md) (15 risks, including
"Rogue Actions" for agents), the [CoSAI AI incident categories](../references/standards/cosai-ai-incident-response-framework.md)
and the [OWASP crosswalk](../references/standards/owasp-genai-framework-crosswalk.md), which maps the OWASP lists
to many other frameworks.

## Side by side

How the handbook's vulnerability pages line up. The pairing of OWASP LLM and Agentic IDs follows
OWASP's own mapping (Agentic Top 10, Appendix A). ATLAS IDs exist in the 2026.12 data and NIST IDs in
AI 100-2e2025, but assigning them to each page is this handbook's judgment.

| Handbook page | OWASP LLM (2025) | OWASP Agentic (2026) | MITRE ATLAS | NIST AI 100-2e2025 |
|---|---|---|---|---|
| [Direct prompt injection](vulnerabilities/prompt-injection-direct.md) | LLM01 | ASI01 | AML.T0051.000, AML.T0054 | NISTAML.018, §3.3 |
| [Indirect prompt injection](vulnerabilities/prompt-injection-indirect.md) | LLM01 | ASI01 | AML.T0051.001 | NISTAML.015, §3.4 |
| [Excessive agency](vulnerabilities/excessive-agency.md) | LLM06 | ASI02, ASI03 | no single technique; mitigations AML.M0037, AML.M0038 | §3.5 (agents) |
| [Tool misuse](vulnerabilities/tool-misuse.md) | LLM06 | ASI02 | AML.T0053, AML.T0086, AML.T0101 | NISTAML.039, §3.5 |
| [Memory and context poisoning](vulnerabilities/memory-and-context-poisoning.md) | LLM04, LLM08 | ASI06 | AML.T0080, AML.T0070, AML.T0071 | §3.4 |
| [Sensitive data leakage](vulnerabilities/sensitive-data-leakage.md) | LLM02, LLM07 | ASI03, ASI07, ASI10 | AML.T0085, AML.T0086, AML.T0069.002 | NISTAML.035, .036, .038 |
| [MCP and supply chain](vulnerabilities/mcp-and-supply-chain.md) | LLM03 | ASI04 | AML.T0010.005, AML.T0110, AML.T0109 | NISTAML.05, §3.2 |
| [Identity and privilege abuse](vulnerabilities/identity-and-privilege-abuse.md) | LLM06, LLM02 | ASI03 | AML.T0012, AML.T0083, AML.T0098 | §3.5 |
| [Improper output handling](vulnerabilities/improper-output-handling.md) | LLM05 | ASI05 | AML.T0077, AML.T0067 | §3.4 (integrity) |
| [Unbounded consumption](vulnerabilities/unbounded-consumption.md) | LLM10 | none mapped by OWASP | AML.T0029, AML.T0034 | NISTAML.01 (availability) |

ATLAS has no technique named "excessive agency"; MITRE's SAFE-AI report does list it as a threat,
mapped to SP 800-53 controls such as AC-6 and CM-7 ([SAFE-AI](../references/standards/mitre-safeai-report.md)).

## What changes when the agent is a security agent

Security agents are a hard case for three reasons:

1. **They read hostile input by design.** Alerts, logs, phishing emails and threat feeds are
   attacker-influenced. The CSA guide says defensive agents must be designed assuming adversaries
   know they exist ([CSA guide, §1](../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
2. **They hold privileged access.** SIEM, EDR, identity and ticketing access make a hijacked agent
   valuable. Research on agent attacks finds the most common attacker goal is an unauthorized action
   (65.8% of threat papers), then data exfiltration (46.8%)
   ([survey, §4.4.4](../references/papers/survey-agentic-security-2510-06445.md)).
3. **Their errors look like success.** A real alert closed as a false positive produces no signal.
   OWASP's cascading-failures entry gives this exact scenario: stolen credentials lead a detection
   agent to mark real alerts false and an IR agent to purge logs
   ([OWASP ASI08](../references/standards/owasp-top-10-agentic-applications-2026.md)).

Attack research also documents injection through telemetry itself: the survey cites work that
manipulated LLM-driven operations agents through the logs they read
([survey, §4.1.4](../references/papers/survey-agentic-security-2510-06445.md)).

## Defense research at a glance

Among 92 defense papers, the survey finds LLM-based monitoring most common (53.3%), followed by
capability-scoped execution (32.6%), input sanitization (31.5%) and sandboxing or formal
verification (27.2%). It also warns that most threat papers report only attack success rate, and
three in four benchmarks are used by a single paper
([survey, §4.4.5, §5.3.1](../references/papers/survey-agentic-security-2510-06445.md)). NIST states that no
current defense fully stops prompt injection ([NIST AI 100-2e2025, §3.4.4](../references/standards/nist-ai-100-2e2025.md)).

## References

- [OWASP Top 10 for LLM Applications 2025](../references/standards/owasp-top-10-llm-applications-2025.md) (D)
- [OWASP Top 10 for Agentic Applications 2026](../references/standards/owasp-top-10-agentic-applications-2026.md) (D)
- [MITRE ATLAS](../references/standards/mitre-atlas.md) (D)
- [NIST AI 100-2e2025](../references/standards/nist-ai-100-2e2025.md) (A)
- [MITRE SAFE-AI](../references/standards/mitre-safeai-report.md) (D)
- [Google SAIF](../references/standards/google-saif.md) (D)
- [A Survey on Agentic Security](../references/papers/survey-agentic-security-2510-06445.md) (B)
- [CSA guide](../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
