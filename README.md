# AI SecOps Handbook

An open, evidence-graded knowledge base about **AI SecOps**, with two faces of equal weight:

1. **[AI for security](ai-for-security/README.md)**: using LLMs and agents to defend: alert triage,
   threat intelligence, threat hunting, incident response, vulnerability management, detection
   engineering and AppSec review.
2. **[Securing AI](securing-ai/README.md)**: making those AI systems safe: threats, vulnerability
   classes, controls, testing and incident response for AI.

The faces are linked on purpose. Every agent pattern says which vulnerabilities apply to it and
which controls are the minimum; every vulnerability page says what goes wrong when the vulnerable
agent is a *security* agent, one that reads hostile data by design and holds privileged access.

## Reading paths

| You are... | Start here | Then |
|---|---|---|
| **Exploring**: deciding whether AI SecOps fits your team | [Readiness check](getting-started/01-readiness-check.md), [Pick your first use case](getting-started/02-pick-your-first-use-case.md) | [Threat landscape](securing-ai/threat-landscape.md) |
| **Building a first agent** this month | [Getting started](getting-started/README.md), pages 01 to 05 | The pattern page for your use case in [patterns](ai-for-security/patterns/) |
| **Scaling** to production with governance | [30-60-90 day plan](getting-started/06-30-60-90-day-plan.md) | [Autonomy levels](foundations/autonomy-levels.md), [frameworks crosswalk](crosswalks/frameworks-crosswalk.md), [controls](securing-ai/controls/) |
| **Researching or architecting** | [References](references/README.md) and [evidence levels](method/evidence-levels.md) | [Research protocol](method/research-protocol.md) |

## Map

| Folder | What is there |
|---|---|
| [`getting-started/`](getting-started/README.md) | Short, practical pages and checklists. Readable on their own. |
| [`ai-for-security/`](ai-for-security/README.md) | Patterns, reference architectures, evaluation. |
| [`securing-ai/`](securing-ai/README.md) | Threat landscape, vulnerabilities, controls, testing, IR for AI. |
| [`foundations/`](foundations/README.md) | Agents and tools, RAG, MCP, autonomy levels, glossary. |
| [`crosswalks/`](crosswalks/README.md) | How the frameworks line up. |
| [`references/`](references/README.md) | One source card per standard, paper, report or tool, with evidence level. |
| [`case-studies/`](case-studies/README.md) | Anonymized cases from practice. |
| [`labs/`](labs/README.md) | Reproducible exercises on synthetic data. |
| [`decisions/`](decisions/README.md) | Positions the handbook takes, ADR style. |
| [`method/`](method/README.md) | Research protocol, evidence levels, review checklist. |
| [`templates/`](templates/README.md) | Templates for every page type. |

## How claims are backed

Every claim in a synthesis page links to a **source card** in [`references/`](references/README.md).
Each card carries an **evidence level** from A (standard or government body) to E (opinion or
marketing), and a status (`verified` or `unverified`). Level-E and unverified cards are recorded but
never used as support. See [evidence levels](method/evidence-levels.md).

## Status

Version 0.1.0, first public draft (see [CHANGELOG](CHANGELOG.md)). Getting-started pages, the threat
landscape, the vulnerability pages and four core patterns are written; other pattern and control
pages are stubs that list the sources to use. Contributions are welcome: see
[CONTRIBUTING](CONTRIBUTING.md).

## License

Content: [CC BY 4.0](LICENSE). Code in `labs/`: [MIT](LICENSE-CODE).
