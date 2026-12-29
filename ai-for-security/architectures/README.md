# Reference architectures

> Status: draft

How the published reference architectures for AI in security operations compare. The handbook's
own synthesis is the [layered AI SOC](layered-ai-soc.md), based on the CSA guide.

| Architecture (level) | Structure | Where approval sits | Evaluation |
|---|---|---|---|
| [CSA AI-integrated SOC](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D, draft) | 5 layers: data, agent execution, human interface, governance and audit, integration | Human interface layer; destructive-action gates in IR | None (guidance) |
| [AWS SRA AI security](../../references/standards/aws-sra-ai-security.md) (D) | 3 security layers: infrastructure, identity and data, AI application; governance across | Approval and recovery controls for any tool that changes systems | None (guidance) |
| [ACDF post](../../references/industry/microsoft-autonomous-cyber-defense-framework.md) (D, conceptual) | 6 planes incl. a policy decision point outside the LLM that fails closed | Action tiers; tier 2 needs a named analyst, tier 3 never autonomous | Proposed, not run |
| [WWT ARMOR](../../references/industry/wwt-armor.md) (D) | 7 policy enforcement points: input, memory, tool and MCP gateway, sandbox, output, egress, agent-to-agent bus | Humans authorize anything irreversible; analyst "pull cord" | None published |
| [PBSAI](../../references/papers/pbsai-2602-11301.md) (C) | 12 domains; signed, schema-validated output contracts; context envelope per call | Human cosignature for crown-jewel assets | None (hypotheses only) |
| [AgentSOC](../../references/papers/agentsoc-2604-20134.md) (B) | 3 layers: perception, reasoning, action | High-impact playbooks to analysts; dry-run execution | Proof of concept, no accuracy metrics |
| [Elastic production SOC](../../references/industry/elastic-agentic-soc-series.md) (D) | Workflow orchestrator, deterministic checks, specialist agents, tool-less final reviewer | Analyst review of escalated cases; auto-close of high-confidence false positives | Self-reported production numbers |

Common ground across sources: a deterministic layer before or around the LLM, enforcement outside
the model, separate governance of logs and credentials, and humans on irreversible actions.

Recorded, not used as support: the ONUG AI-Enabled SOC architecture (podcast only, level E;
[card](../../references/standards/onug-ai-enabled-soc-reference-architecture.md)) and Microsoft's
MCRA AI update, of which only the announcement was read
([card](../../references/standards/microsoft-mcra-2026.md)).
