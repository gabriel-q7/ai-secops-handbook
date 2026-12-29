# Least privilege and identity

> Face: Securing AI · Status: stub (key points sourced; full page pending)

## Objective

Each agent can reach only what its task needs, under an identity that is its own.

## Threats addressed

[Excessive agency](../vulnerabilities/excessive-agency.md),
[identity and privilege abuse](../vulnerabilities/identity-and-privilege-abuse.md),
[tool misuse](../vulnerabilities/tool-misuse.md),
[sensitive data leakage](../vulnerabilities/sensitive-data-leakage.md).

## Implementation guidance

- Dedicated service identity per agent; rotating, auto-expiring credentials fetched at runtime from
  a secrets manager; mutual authentication between agents
  ([CSA guide, §3](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).
- Separate identities for reading and acting (CSA §2.4).
- Enforce authorization outside the model; a content filter grants no permission
  ([AWS SRA AI security](../../references/standards/aws-sra-ai-security.md)).
- Remove unneeded functionality, permissions and autonomy
  ([OWASP LLM06:2025](../../references/standards/owasp-top-10-llm-applications-2025.md)).

## Verification

Compare granted scopes with the use-case card; attempt out-of-scope calls in staging.

## Framework mapping

ATLAS AML.M0026, AML.M0027, AML.M0028 ([ATLAS](../../references/standards/mitre-atlas.md)); AISVS C5
([AISVS](../../references/standards/owasp-aisvs.md)); SAIF "Agent Permissions" ([SAIF](../../references/standards/google-saif.md));
SP 800-53 AC-6 for excessive agency ([SAFE-AI](../../references/standards/mitre-safeai-report.md)).

## Patterns that need it

All. See [alert triage](../../ai-for-security/patterns/alert-triage.md), [incident response](../../ai-for-security/patterns/incident-response.md).

## References

See links above.
