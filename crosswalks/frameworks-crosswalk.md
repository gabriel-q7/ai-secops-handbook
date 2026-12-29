# Frameworks crosswalk

> Status: draft · Recheck when the CSA guide leaves draft or ATLAS publishes a new release

How the CSA agent patterns line up with OWASP Agentic, MAESTRO, MITRE ATLAS, NIST AI RMF and NIST
CSF 2.0, so one set of controls can answer several frameworks. Each column says where its mapping
comes from; columns marked *handbook* are this handbook's judgment and should be read as proposals.

## Patterns

| CSA pattern | OWASP Agentic (CSA §7) | MAESTRO layers (CSA §7) | NIST AI RMF (CSA §7) | NIST CSF 2.0 (SP 800-61r3) | MITRE ATLAS (*handbook*) |
|---|---|---|---|---|---|
| SOC automation / [alert triage](../ai-for-security/patterns/alert-triage.md) | ASI01, ASI02, ASI06 | L1, L3, L5 | GOVERN, MANAGE, MEASURE | Detect (DE.AE-02, DE.AE-03); Respond (RS.MA triage) | AML.T0051.001, AML.T0080, AML.T0034 |
| [Vulnerability management](../ai-for-security/patterns/vulnerability-management.md) | ASI02, ASI04, ASI09 | L2, L3, L4 | GOVERN, MAP, MANAGE | Identify (function level) | AML.T0010.005, AML.T0080 |
| [Threat hunting](../ai-for-security/patterns/threat-hunting.md) | ASI01, ASI05, ASI06 | L1, L2, L3 | MAP, MEASURE, MANAGE | Detect (function level) | AML.T0051.001, AML.T0053, AML.T0034 |
| [Incident response](../ai-for-security/patterns/incident-response.md) | ASI01, ASI03, ASI08 | L3, L4, L5 | GOVERN, MANAGE, MEASURE | Respond (RS.AN-03, RS.MI), Recover (RC.RP-06), Improve (ID.IM) | AML.T0012, AML.T0101, AML.T0051.001 |
| Cross-cutting | ASI07, ASI08, ASI10 | L5, L6, L7 | GOVERN, MEASURE, MANAGE | Govern (GV.RM-03 names AI among risk types) | AML.T0154 |

MAESTRO layers as named in the CSA guide: L1 Foundation Models, L2 Data Operations, L3 Agent
Frameworks, L4 Deployment & Infrastructure, L5 Evaluation & Observability, L6 Security & Access
Controls, L7 Governance.

Sources: [CSA guide §6-§7](../references/standards/csa-agentic-cybersecurity-implementation-guide.md),
[NIST SP 800-61r3](../references/standards/nist-sp-800-61r3.md),
[NIST AI RMF](../references/standards/nist-ai-rmf.md),
[OWASP Agentic](../references/standards/owasp-top-10-agentic-applications-2026.md),
[MITRE ATLAS](../references/standards/mitre-atlas.md).

## Compliance mapping (from the CSA guide, §6)

| Pattern | SOC 2 | ISO/IEC 27001:2022 | Regulations named |
|---|---|---|---|
| SOC automation | CC7.1, CC7.2, CC4.1 | A.5.7, A.8.15, A.8.16 | HIPAA §164.312(b), PCI DSS 10.6-10.7, NIS2 Art. 21 |
| Vulnerability management | CC7.1, CC7.2, CC4.2 | A.8.8, A.8.19 | PCI DSS 6.3, 12.3.2 |
| Threat hunting | CC7.2, CC7.3, CC4.1 | A.5.28, A.8.16, A.8.15 | GDPR Art. 5, 35; NIS2 Art. 21 |
| Incident response | CC7.4, CC7.3, CC4.2 | A.5.24-A.5.28 | HIPAA breach notification, PCI DSS 12.10, SOX 302/404 |
| All patterns | CC1.1, CC2.1 | A.5.36, A.8.34 | EU AI Act Art. 9, NIST AI RMF |

## Controls

| Handbook control | CSA §3 cross-cutting control | ATLAS mitigation | OWASP AISVS chapter | Google SAIF control | OWASP ACS |
|---|---|---|---|---|---|
| [Least privilege and identity](../securing-ai/controls/least-privilege-and-identity.md) | Agent identity and authentication | AML.M0026, M0027, M0028 | C5 | Agent Permissions | — |
| [Human in the loop](../securing-ai/controls/human-in-the-loop.md) | Human override | AML.M0029 | C9 | Agent User Control | "ask" disposition |
| [Audit logging](../securing-ai/controls/audit-logging.md) | Audit logging | AML.M0024 | C12 | Agent Observability | Trace pillar |
| [Circuit breakers and kill switch](../securing-ai/controls/circuit-breakers-and-kill-switch.md) | Rate limiting; human override | AML.M0004, M0036 | C12 | — | "deny" disposition |
| [Input and output guardrails](../securing-ai/controls/input-and-output-guardrails.md) | — | AML.M0020, M0033 | C2, C7 | — | "modify" disposition |
| [Sandboxing and isolation](../securing-ai/controls/sandboxing-and-isolation.md) | Rollback (partly) | AML.M0032 | C4, C9 | — | — |

Control-to-framework assignments in this table are the handbook's judgment; names and IDs come from
[CSA](../references/standards/csa-agentic-cybersecurity-implementation-guide.md),
[ATLAS](../references/standards/mitre-atlas.md), [AISVS](../references/standards/owasp-aisvs.md),
[SAIF](../references/standards/google-saif.md) and [ACS](../references/standards/owasp-agent-control-standard.md).

## Wider crosswalks

The [OWASP GenAI Security Industry Framework Crosswalk](../references/standards/owasp-genai-framework-crosswalk.md)
maps the OWASP lists to more than 20 frameworks; note that its version 4 uses LLM Top 10 **2026** IDs,
which differ from the 2025 IDs used here. MITRE's SAFE-AI maps AI threats to NIST SP 800-53 controls
and changes only the Prepare, Select and Assess steps of the NIST RMF
([SAFE-AI](../references/standards/mitre-safeai-report.md)).
