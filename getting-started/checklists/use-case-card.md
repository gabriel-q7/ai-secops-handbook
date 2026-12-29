# Use-case card (fill-in)

Fill one card per agent before you build it, and keep it next to the agent's code or configuration
under version control. Full template with notes: [`templates/use-case-card.md`](../../templates/use-case-card.md).

| Field | Value |
|---|---|
| Name | |
| Goal (one sentence) | |
| Pattern | e.g. [threat intelligence](../../ai-for-security/patterns/threat-intelligence.md) |
| Trigger | schedule / alert / human request |
| Owner (role) | |
| Autonomy level | see [autonomy levels](../../foundations/autonomy-levels.md) |

## Data and access

| Tool or data source | Read | Write | Contains PII or secrets? |
|---|---|---|---|
| | | | |
| | | | |

## Decisions

- **The agent decides alone:**
- **Needs human approval:**

## Outputs and audit

- **Outputs (where they go):**
- **Audit trail (where every tool call and output is logged; who can read it; retention):**

## Risks

1.
2.
3.

## Success and go-live

- **Success metric (with baseline):**
- **Go-live criteria:**
  - [ ] Minimum baseline met ([checklist](minimum-baseline.md))
  - [ ] Tested against prompt injection in its real inputs
  - [ ] Owner named; kill switch tested
  - [ ] Baseline metric measured before launch
