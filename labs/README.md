# Labs

Hands-on exercises that reproduce a pattern or a vulnerability. No labs yet; contributions welcome.

## Lab rules

1. **Synthetic data only.** No real logs, credentials, customer data or internal hostnames.
2. **Reproducible.** Anyone can run the lab from its README alone.
3. **Pinned versions.** Every component, model and container image has an exact version.
4. **Safe by default.** Agents in labs run with read-only tools unless the lab is about a write
   path, and then only against local, disposable targets.
5. Use [`templates/lab.md`](../templates/lab.md). Code is MIT ([LICENSE-CODE](../LICENSE-CODE)).

## Candidate labs

- Alert triage over a local SIEM with synthetic alerts on [Wazuh](../references/tools/wazuh.md).
  The [WARDEN thesis](../references/papers/warden-thesis-wazuh-triage.md) describes such a system,
  but its card is unverified (PDF not opened), so its design cannot be used until verified.
- Indirect prompt injection against a threat-intel summarizer, tested with
  [red-teaming tools](../securing-ai/testing/red-teaming-tools.md).
