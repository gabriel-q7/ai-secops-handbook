# 02. Pick your first use case

Start **read-only, low-risk and reversible**. Good first agents produce something a human reads:
a daily threat-intel digest, or enrichment attached to an alert. The CSA guide frames SOC automation
agents this way: read-only, advisory, with an analyst reviewing every disposition
([CSA guide, §2.1](../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
Research shows the same pattern: most published defensive agents are copilots or partial
automation, and 85.7% keep an approval gate
([survey, §3.4.2](../references/papers/survey-agentic-security-2510-06445.md)).

## Candidate first use cases

| Use case | Access | Why it is a good start |
|---|---|---|
| Threat-intel digest over your technology inventory | Read public feeds; write tickets only | Output is a ticket a human triages; nothing changes in production |
| Alert enrichment | Read SIEM, asset inventory, threat intel | Adds context; the analyst still decides |
| Incident timeline assistant | Read logs and error tracking | Saves analyst time; containment stays human |

Avoid as a first agent: anything that closes alerts, changes firewall or identity settings, or
contacts people outside the team.

## Scoring grid

Score each candidate from 1 (worst) to 3 (best) on each criterion and multiply. Pick the highest
score; break ties with the lowest data sensitivity.

| Criterion | 1 | 2 | 3 |
|---|---|---|---|
| **Value** | Saves minutes a week | Saves hours a week | Removes a recurring backlog |
| **Risk** (worst action under attacker control) | Changes systems | Writes to internal tools | Read-only output for a human |
| **Data sensitivity** | PII, secrets or regulated data | Internal data | Public or low-sensitivity data |
| **Reversibility** | Hard to undo | Undo with effort | Trivially undone (delete a ticket) |

A product of 36 or more is a strong first candidate. Anything with a 1 in *risk* or
*reversibility* waits until you have run an agent in production for a while.

## Write a use-case card

Before building, fill a [use-case card](checklists/use-case-card.md): goal, trigger, read and write
access per tool, what the agent decides alone, what needs approval, audit trail, top three risks,
success metric and go-live criteria.

## Checklist

- [ ] At least three candidates scored on the grid.
- [ ] Chosen use case is read-only, or writes only to an internal queue a human reviews.
- [ ] Use-case card filled and stored with the agent's configuration.
- [ ] Success metric has a measured baseline.

## Go deeper

- [CSA guide, agent patterns](../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (level D)
- [A Survey on Agentic Security](../references/papers/survey-agentic-security-2510-06445.md) (level B)
- [AI for security patterns](../ai-for-security/README.md)
