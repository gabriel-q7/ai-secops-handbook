# Layered AI SOC

> Status: draft

A five-layer model for running AI agents in a SOC, from the CSA guide's reference architecture
([CSA guide, §4](../../references/standards/csa-agentic-cybersecurity-implementation-guide.md)).

```mermaid
flowchart TB
  subgraph G[4. Governance and audit layer: audit records, rate limits, credentials, tokens]
    direction TB
    H[3. Human interface layer: evidence chains, alternatives, uncertainty, active confirmation]
    A[2. Agent execution layer: isolated, ephemeral environments per pattern]
    D[1. Data layer: telemetry, immutable where feasible, reached only through defined APIs]
    I[5. Integration layer: ticketing, change management, legal hold, compliance reporting]
  end
  D --> A
  A --> H
  H --> I
  A --> I
```

| Layer | Role (CSA §4) | Key controls |
|---|---|---|
| 1. Data | Telemetry stores; immutable where feasible | Agents read only through defined APIs |
| 2. Agent execution | Runs agents per pattern | Isolated and ephemeral environments limit accumulated state and memory poisoning |
| 3. Human interface | Analyst workspaces | Show evidence, alternative hypotheses and uncertainty; analysts actively confirm review |
| 4. Governance and audit | Orthogonal to all layers | Audit records, rate limits, credentials; administered separately from agent builders |
| 5. Integration | Connects to business processes | Ticketing, change management, legal hold, compliance and executive reporting |

## How it relates to other models

- AWS's three security layers (infrastructure; identity and data; AI application) cut across these
  layers rather than replacing them ([AWS SRA](../../references/standards/aws-sra-ai-security.md)).
- Elastic's production design fits layers 1-3: deterministic workflow and queries over the data
  layer, specialist agents in execution, cases with reports for analysts
  ([Elastic series](../../references/industry/elastic-agentic-soc-series.md), level D).

## Controls per layer

[Least privilege](../../securing-ai/controls/least-privilege-and-identity.md) (1, 2),
[sandboxing](../../securing-ai/controls/sandboxing-and-isolation.md) (2),
[human in the loop](../../securing-ai/controls/human-in-the-loop.md) (3),
[audit logging](../../securing-ai/controls/audit-logging.md) and
[circuit breakers](../../securing-ai/controls/circuit-breakers-and-kill-switch.md) (4).

Comparison with other architectures: [architectures](README.md).
