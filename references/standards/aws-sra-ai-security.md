---
title: "AWS Security Reference Architecture (AWS SRA) – AI security"
authors: ["Avik Mukherjee", "Amazon Web Services"]
publisher: "Amazon Web Services (AWS Prescriptive Guidance)"
year: 2026
date_published: "2026-02-24"
version: "Major content refresh, November 2026 (reorganized 2026-02-24; standalone guide since 2025-12-22)"
url: "https://docs.aws.amazon.com/prescriptive-guidance/latest/security-reference-architecture-generative-ai/introduction.html"
doi_or_id: "n/a"
type: standard
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [reference-architecture, aws, agentic-ai, scoping-matrix, autonomy, least-privilege, human-approval]
faces: securing-ai
bibtex_key: "aws2026sraaisecurity"
---

# AWS SRA: AI security

## Summary

AWS prescriptive guidance that extends the AWS Security Reference Architecture core (accounts, network,
identity, monitoring) to models, knowledge bases, AI applications and agents. It sorts workloads into three
use cases taken from the AWS AI Security Framework: AI that answers, AI that connects, and AI that acts.
Controls are reviewed in three security layers and planned in three implementation phases. For ownership and
agent authority, it points readers to two companion AWS Security Blog frameworks, the Generative AI Security
Scoping Matrix (2023) and the Agentic AI Security Scoping Matrix (2025), which are summarized here because the
guide links them as the tool for that question.

## Key points

- Three use cases (Introduction, "Start with your workload"; References, "Map the workload's behavior"):
  AI that answers (model inference, optional customization), AI that connects (retrieval from enterprise data
  to ground responses), AI that acts (agents that choose tools, delegate tasks or take actions). A workload can
  combine all three, and controls accumulate.
- All agent tool use belongs to "AI that acts", including read-only tools, MCP tools and agent-to-agent (A2A)
  interactions. Read-only and system-changing tools both need authorization; changing tools also need approval
  and recovery controls matched to their consequences.
- Three security layers (References, "Review three security layers"): Layer 1 infrastructure security (where it
  runs, network and execution boundaries); Layer 2 identity and data security (who may access model, data or
  tool); Layer 3 AI application security (constraining and evaluating model-driven behavior, for example
  validating output before a tool call). Governance and compliance span the layers.
- The guide states that authorization must be enforced independently of the model; a content filter does not
  grant permission to read data or perform an action.
- Three implementation phases: Foundational (identity, access, content controls while prototyping), Enhanced
  (threat detection, data classification, AI monitoring before production), Advanced (automated governance,
  compliance and response at scale). Phases do not replace a production risk decision.
- Four-step method (Introduction, "How to use this guide"): establish account boundaries and pick a path; threat
  model the workload with a data-flow diagram; apply controls; verify allowed and denied behavior and record
  decisions, repeating when models, data, tools, permissions or deployment change.
- Each workload section is structured as security considerations, remediations (grouped by the three layers)
  and design considerations.
- Generative AI Security Scoping Matrix (AWS Security Blog, Saner and Lapidakis, 2023-10-19), scopes 1-5 from
  least to greatest ownership: 1 Consumer app (public third-party service; no view of model or data);
  2 Enterprise app (third-party enterprise app with embedded generative AI under a business relationship);
  3 Pre-trained models (own app on a third-party foundation model via API); 4 Fine-tuned models (third-party
  model refined with own data); 5 Self-trained models (model trained from scratch on own data). It lists five
  disciplines: governance and compliance, legal and privacy, risk management, controls, resilience.
- Agentic AI Security Scoping Matrix (AWS Security Blog, Brown and Saner, 2025-11-21) separates agency (scope of
  actions the system is permitted to take) from autonomy (degree of independent decision and action without
  human intervention). Four scopes: 1 No agency (human-initiated, fixed paths, agents effectively read-only);
  2 Prescribed agency (agent can change the environment, but every action of consequence needs explicit human
  approval, i.e. HITL); 3 Supervised agency (human-triggered, then autonomous execution with optional human
  guidance); 4 Full agency (self-initiated from environmental triggers, continuous operation, strategic human
  oversight). Controls escalate across six dimensions: identity context, data/memory/state protection, audit and
  logging, agent and FM controls, agency perimeters and policies, and a sixth dimension (not captured here).

## Limitations

- Vendor reference architecture: remediations are expressed as AWS services (Bedrock, AgentCore, SageMaker AI,
  Continuum); the layer and use-case model is portable, the service mappings are not.
- No empirical evaluation; this is design guidance.
- The guide is living and changed substantially in November 2026; cite the access date.
- Many internal links in the fetched page point to a CloudFront mirror of the guide rather than
  docs.aws.amazon.com; the canonical entry page was used.
- The scoping matrices are separate AWS blog posts, not part of the guide text; their sixth security dimension
  was not fully read.

## Where it applies in this repo

- [Autonomy levels](../../foundations/autonomy-levels.md)
- [Least privilege and identity](../../securing-ai/controls/least-privilege-and-identity.md)
- [Human in the loop](../../securing-ai/controls/human-in-the-loop.md)
- [Excessive agency](../../securing-ai/vulnerabilities/excessive-agency.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)
- [Minimum security baseline](../../getting-started/03-minimum-security-baseline.md)

## BibTeX key

`aws2026sraaisecurity`
