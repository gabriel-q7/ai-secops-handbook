# 01. Readiness check

Decide go or no-go **before** you build. Agents with access to security tooling read
attacker-controlled content by design (emails, logs, feeds), so they must be built on the assumption
that adversaries know they exist ([CSA guide, §1](../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
This page follows the four risk dimensions of the CSA guide's risk-assessment framework (§5).

## 1. Organizational readiness

You need the basics in place first: a reasonably tuned SIEM, a documented incident-response plan
with owners, and someone with authority over AI use (CSA §5). Add two practical checks:

- A named owner (a role, not a tool) answers for the agent's outputs.
- The process you want to help is measured today (volume, time, error rate). Without a baseline,
  you cannot tell whether the agent helps.

## 2. Data sensitivity and access scope

Write down the minimum data the agent needs. If it would touch personal data, health data,
cardholder data or privileged communications, get legal review first (CSA §5). Check the LLM
provider's retention and training terms against that data.

## 3. Adversarial exposure

List every input an attacker can influence: alert fields, email bodies, web pages, advisories,
ticket comments. Prompt injection has no complete defense today, so design as if it will happen
([NIST AI 100-2e2025, §3.4.4](../references/standards/nist-ai-100-2e2025.md)). For each input, name
the control that limits the damage (CSA §5 asks whether each manipulation vector is covered).

## 4. Integration complexity

Each integration is a new identity, permission set and failure point. If the agent would connect to
more than five or six systems, phase them in and validate one at a time (CSA §5).

## Decision rule

The CSA guide says **no-go** if any of these holds (§5):

- readiness gaps are unresolved;
- access cannot be cut to a minimum without losing the agent's purpose;
- a manipulation vector has no control;
- integration validation is incomplete;
- nobody has run a successful tabletop exercise of the override and circuit-breaker procedures.

If you pass, start with a **monitored pilot**: limited scope, extra logging and defined success
metrics, then scale (CSA §5).

## Checklist

- [ ] Owner named; baseline measured.
- [ ] Minimum-necessary data written down; legal review done if sensitive data is involved.
- [ ] Attacker-influenced inputs listed, each with a control.
- [ ] Integrations limited, or phased if more than five or six.
- [ ] Override and kill switch exercised in a tabletop.
- [ ] Full checklist: [readiness go/no-go](checklists/readiness-go-no-go.md).

## Go deeper

- [CSA Agentic Cybersecurity Implementation Guide](../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (level D, draft)
- [NIST AI 100-2e2025](../references/standards/nist-ai-100-2e2025.md) (level A)
- [Securing AI](../securing-ai/README.md)
