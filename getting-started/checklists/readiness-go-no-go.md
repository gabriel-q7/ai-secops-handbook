# Readiness go/no-go checklist

Answer each item before building. Explanation and thresholds: [01 Readiness check](../01-readiness-check.md).

## Organizational readiness

- [ ] A named owner (role) is accountable for the agent's outputs.
- [ ] The process the agent will support is documented today, with a known baseline (time, volume,
      error rate).
- [ ] Analysts who will review the agent's work have time allocated to do so.
- [ ] Leadership accepts that the pilot may show no gain.

## Data sensitivity and access scope

- [ ] You know which data the agent will read, and whether it contains PII, secrets or regulated
      data.
- [ ] The LLM provider's data handling (retention, training use, region) is acceptable for that
      data.
- [ ] The first use case needs read-only access only.

## Adversarial exposure

- [ ] You know which inputs an attacker can influence (emails, alerts, web content, tickets).
- [ ] The agent's worst plausible action under attacker control is tolerable or blocked.

## Integration complexity

- [ ] The data sources have APIs the agent can query with a dedicated identity.
- [ ] You can log every tool call outside the agent's control.
- [ ] You can stop the agent quickly, at any hour.
- [ ] More than five or six integrations? Phase them, one at a time.

## Override and recovery

- [ ] The override and circuit-breaker procedures were exercised in a tabletop.

**Decision:** any empty box → no-go until fixed. The CSA guide's no-go list covers unresolved
readiness gaps, access that cannot be minimized, uncontrolled manipulation vectors, incomplete
integration validation and an unexercised override
([CSA guide, §5](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
All ticked → go, as a monitored pilot with limited scope.
