# 04. Build your first agent

Tool-agnostic steps, then two worked examples. Any agent framework, scheduler or coding agent works;
the shape matters more than the product.

## Steps

1. **Fill the use-case card** ([template](checklists/use-case-card.md)). It is the agent's spec.
2. **Put a workflow in charge, not the agent.** A deterministic workflow triggers the run, calls
   the agent for the steps that need judgment, and handles outputs. Elastic's production SOC uses a
   workflow as orchestrator because it is deterministic, fast and costs no tokens
   ([Elastic agentic SOC series](../references/industry/elastic-agentic-soc-series.md), level D,
   self-reported).
3. **Resolve with queries first.** If a deterministic query or lookup can answer a check, do not
   spend an LLM call on it (same source).
4. **Create the agent's identity and grants**: read-only, scoped, short-lived
   ([baseline](03-minimum-security-baseline.md)).
5. **Version the prompt and scope** with the code. A change of prompt, tool or model is a change
   that needs review.
6. **Ask for structured output** (a fixed schema) and validate it before using it.
7. **Log everything** to a store the agent cannot write to.
8. **Test with hostile input** before go-live: put an injected instruction in each input channel and
   check that nothing outside the card's scope happens.

## Example 1: daily threat-intel agent

**Goal:** every morning, check a declared inventory of your technologies against new
vulnerabilities and threats, and file tickets for a human to triage.

```mermaid
flowchart LR
  S[Scheduler, daily] --> I[Load technology inventory]
  I --> F[Fetch new advisories and feeds]
  F --> D[Deduplicate against previous days]
  D --> A[Agent: relevance and summary]
  A --> V[Validate output schema]
  V --> T[File ticket in triage queue]
  T --> H[Human triages and fixes]
```

- **Inventory**: a versioned file listing products and versions. The agent checks only what is
  declared.
- **Deduplication**: keep a record of items already reported (advisory ID plus product) and skip
  them before the LLM sees anything. This is a query, not a judgment.
- **Agent step**: given one advisory and the matching inventory entry, decide relevance and write a
  short summary with the source link. Advisory text is untrusted data.
- **Access**: read public feeds; create tickets in one queue. No other write access.
- **Human**: triages each ticket and decides on the fix.
- **Monitor the routine itself**: alert if a day's run fails or files nothing for a long period.

## Example 2: incident investigation assistant

**Goal:** during an incident, build the timeline and impact estimate faster.

- **Access**: read-only to logs and error tracking, through a dedicated identity.
- **Agent does**: query, correlate, propose a timeline with evidence links.
- **Humans do**: containment, severity, communication.

The CSA guide separates evidence collection (autonomous within read scope) from containment support
(queued for human authorization), with separate credentials so that compromising one grants nothing
in the other. It also says to treat an automated timeline as a hypothesis until a human validates
it ([CSA guide, §2.4](../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).

## Checklist

- [ ] Use-case card filled and versioned.
- [ ] Workflow orchestrates; the agent only handles judgment steps.
- [ ] Deterministic checks run before any LLM call.
- [ ] Own identity, read-only grants.
- [ ] Prompt, scope and tool list versioned.
- [ ] Output schema validated.
- [ ] Every call logged outside the agent's reach.
- [ ] Injection test run on every input channel.

## Go deeper

- [Elastic agentic SOC series](../references/industry/elastic-agentic-soc-series.md) (level D, numbers self-reported)
- [CSA guide](../references/standards/csa-agentic-cybersecurity-implementation-guide.md) (level D, draft)
- [Red-teaming tools](../securing-ai/testing/red-teaming-tools.md)
