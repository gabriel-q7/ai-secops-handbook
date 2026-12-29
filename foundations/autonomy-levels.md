# Autonomy levels

> Status: draft · Open question: which scale the handbook adopts as default (see
> [decisions](../decisions/README.md))

"How autonomous is this agent?" needs a shared answer before anyone can approve it. Several scales
exist; they do not measure the same thing, and some reuse the same labels for different ideas.

## Two axes, not one

AWS separates **agency** (the scope of actions an agent is permitted to take) from **autonomy** (how
far it decides and acts without a human)
([AWS SRA AI security](../references/standards/aws-sra-ai-security.md)). The distinction matters in
SecOps: a read-only triage agent can run fully unattended (high autonomy, low agency), while a
containment agent should have high agency only with low autonomy.

## Scales compared

| Source (level) | Levels | What it grades |
|---|---|---|
| Survey on agentic security (B) | L0 recommends only · L1 copilot · L2 runs parts of a workflow with approval at critical points · L3 plans and acts end to end with minimal or no human input | Autonomy of published security agents |
| AWS Agentic AI Security Scoping Matrix (D) | Scope 1 no agency · Scope 2 prescribed agency (human approves every consequential action) · Scope 3 supervised agency (human starts the task, agent acts) · Scope 4 full agency (self-initiated, human oversight and intervention) | Agency and autonomy together, to scope security controls |
| ACDF community post (D, conceptual) | Action tier 0 observe (automatic) · 1 low-impact (automatic if allowlisted and reversible) · 2 contain (named analyst approves) · 3 high-impact (never autonomous) | Which *actions* may run without approval |
| CSA guide (D) | No numbered scale; "assisted mode" fallback, separate evidence and containment modes for IR | Per-pattern limits |

Sources: [survey §3.4.2](../references/papers/survey-agentic-security-2510-06445.md),
[AWS SRA](../references/standards/aws-sra-ai-security.md),
[ACDF post](../references/industry/microsoft-autonomous-cyber-defense-framework.md),
[CSA guide](../references/standards/csa-agentic-cybersecurity-implementation-guide.md).

Recorded but not used as support: the ONUG AI-Enabled SOC working group describes L0 (observe) to
L3 (broad autonomy) in a podcast, with no written publication yet
([ONUG card](../references/standards/onug-ai-enabled-soc-reference-architecture.md), level E).
Do not confuse any of these with WWT's L1-L5 ladder, which is a *containment response* ladder
(soft degrade to global kill), not an autonomy scale
([WWT ARMOR](../references/industry/wwt-armor.md)).

## Where security agents sit today

Defensive agents are far less autonomous than offensive ones in research: of 35 defensive systems,
5 are at L3 against 39 of 47 offensive systems, and 85.7% of defensive systems keep an approval gate
against 17.0% of offensive ones ([survey, §3.4.2](../references/papers/survey-agentic-security-2510-06445.md)).

## Working default for this handbook

Until a decision record settles it, pages use:

- the **survey's L0-L3** for autonomy, because it is the only peer-reviewed scale and was built from
  security agents; and
- the **ACDF action tiers** to decide which individual actions may skip approval: only observing,
  and allowlisted reversible low-impact steps.

Rules that hold whatever the scale:

1. Raise autonomy one level at a time, only with measured evidence
   ([30-60-90 plan](../getting-started/06-30-60-90-day-plan.md)).
2. Containment and anything irreversible stay human-authorized
   ([CSA guide, §2.4](../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
3. Record each agent's level in its use-case card.

## References

- [A Survey on Agentic Security](../references/papers/survey-agentic-security-2510-06445.md) (B)
- [AWS SRA AI security](../references/standards/aws-sra-ai-security.md) (D)
- [ACDF post](../references/industry/microsoft-autonomous-cyber-defense-framework.md) (D)
- [CSA guide](../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (D)
