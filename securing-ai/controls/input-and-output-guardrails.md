# Input and output guardrails

> Face: Securing AI · Status: stub (key points sourced; full page pending)

## Objective

Reduce the chance that hostile input changes behavior and that harmful or malformed output reaches
people or systems. A layer, never the only control.

## Threats addressed

[Direct](../vulnerabilities/prompt-injection-direct.md) and
[indirect prompt injection](../vulnerabilities/prompt-injection-indirect.md),
[improper output handling](../vulnerabilities/improper-output-handling.md),
[sensitive data leakage](../vulnerabilities/sensitive-data-leakage.md).

## Implementation guidance

- Input processing such as spotlighting helps but no defense fully prevents prompt injection
  ([NIST AI 100-2e2025, §3.4.4](../../references/standards/nist-ai-100-2e2025.md)).
- Validate outputs against schemas; treat them as untrusted input downstream
  ([OWASP LLM05:2025](../../references/standards/owasp-top-10-llm-applications-2025.md)).
- Demote verdicts that cite evidence not present in the case
  ([AiSOC](../../references/tools/aisoc-cyble.md)).

## Verification

Run injection and leakage suites on every change ([red-teaming tools](../testing/red-teaming-tools.md)).

## Framework mapping

ATLAS AML.M0020, AML.M0033 ([ATLAS](../../references/standards/mitre-atlas.md)); AISVS C2, C7
([AISVS](../../references/standards/owasp-aisvs.md)).

## Patterns that need it

[Threat intelligence](../../ai-for-security/patterns/threat-intelligence.md), [alert triage](../../ai-for-security/patterns/alert-triage.md).

## References

See links above.
