# Human in the loop

> Face: Securing AI · Status: stub (key points sourced; full page pending)

## Objective

Consequential, irreversible or external actions happen only after an accountable human approves
them, with the evidence in front of them.

## Threats addressed

[Excessive agency](../vulnerabilities/excessive-agency.md),
[indirect prompt injection](../vulnerabilities/prompt-injection-indirect.md),
[tool misuse](../vulnerabilities/tool-misuse.md).

## Implementation guidance

- Per-action, per-target, time-limited approval tokens issued out of band and logged with approver
  identity ([CSA guide, §2.4](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
- Show the full evidence chain, alternative hypotheses and uncertainty; require active confirmation
  of review (CSA §4, human interface layer).
- Approver must hold the right permission tier and differ from the requester
  ([AiSOC](../../references/tools/aisoc-cyble.md)).
- Beware rubber-stamping: OWASP lists over-trust in agent output as its own risk, ASI09 Human-Agent
  Trust Exploitation ([OWASP Agentic](../../references/standards/owasp-top-10-agentic-applications-2026.md)).

## Verification

Audit samples of approvals: time spent, evidence viewed, approval rate.

## Framework mapping

ATLAS AML.M0029 ([ATLAS](../../references/standards/mitre-atlas.md)); AWS Agentic Scoping Matrix Scope 2
"prescribed agency" ([AWS SRA](../../references/standards/aws-sra-ai-security.md)); OWASP ACS "ask" disposition
([ACS](../../references/standards/owasp-agent-control-standard.md)).

## Patterns that need it

[Incident response](../../ai-for-security/patterns/incident-response.md), [threat hunting](../../ai-for-security/patterns/threat-hunting.md),
[alert triage](../../ai-for-security/patterns/alert-triage.md).

## References

See links above.
