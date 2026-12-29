# Circuit breakers and kill switch

> Face: Securing AI · Status: stub (key points sourced; full page pending)

## Objective

The agent degrades or stops automatically when it misbehaves, and humans can stop it at once.

## Threats addressed

[Unbounded consumption](../vulnerabilities/unbounded-consumption.md),
[excessive agency](../vulnerabilities/excessive-agency.md),
[indirect prompt injection](../vulnerabilities/prompt-injection-indirect.md).

## Implementation guidance

- Rate limits per session, source and volume that suspend the agent and notify a human; immediate,
  scoped pause controls and an emergency shutdown that works off-hours
  ([CSA guide, §3](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
- Quality breakers: downgrade to "assisted mode" when override rate or low-confidence share cross a
  threshold (CSA §2.1).
- A graduated response ladder (soft degrade, pause for approval, session halt, credential
  revocation, fleet-wide kill), which its authors call operational shorthand rather than a standard
  ([WWT ARMOR](../../references/industry/wwt-armor.md), level D).
- Tabletop the override procedure before go-live; the CSA guide makes this a go/no-go criterion
  (§5).

## Verification

Trip each breaker in staging; time the kill switch.

## Framework mapping

ATLAS AML.M0004, AML.M0036 ([ATLAS](../../references/standards/mitre-atlas.md)).

## Patterns that need it

[Alert triage](../../ai-for-security/patterns/alert-triage.md), [threat hunting](../../ai-for-security/patterns/threat-hunting.md).

## References

See links above.
