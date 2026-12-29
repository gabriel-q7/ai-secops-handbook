# Minimum baseline checklist

Copy this list into the agent's go-live review. Every box must be ticked before the agent runs
unattended. Explanation: [03 Minimum security baseline](../03-minimum-security-baseline.md).

## Identity and access

- [ ] The agent has its **own identity** (service account, API key or token), separate from any
      human operator.
- [ ] Each tool grant is listed in the use-case card with read or write; **read-only by default**.
- [ ] Credentials are scoped to the minimum data and systems; short-lived where the platform allows.

## Untrusted input

- [ ] Every external input (alerts, emails, web pages, advisories, tickets, logs) is treated as
      **data, not instructions**.
- [ ] The agent has been tested with at least one indirect prompt-injection payload placed in a real
      input channel.

## Audit

- [ ] Every prompt, tool call, tool result and output is logged.
- [ ] The log is **tamper-evident and outside the agent's write access**.
- [ ] Someone reviews the log on a schedule (see [05 Measure and improve](../05-measure-and-improve.md)).

## Actions

- [ ] **Human approval before any external action**: anything that changes a system, contacts a
      person, or leaves the organization.
- [ ] Rate limits on tool calls and LLM spend per run and per day.
- [ ] A **kill switch** exists, is documented, and was tested.

## Outputs

- [ ] Outputs are checked for **secrets and PII** before they are stored or sent.
- [ ] Outputs that feed another system (tickets, queries, code) are validated, not executed blindly.
