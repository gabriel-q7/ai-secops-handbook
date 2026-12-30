<div align="center">

<a href="README.md"><img src="assets/banner.webp" alt="AI SecOps Handbook: a friendly robot holding a shield and leaning on a stack of security books" width="100%"></a>

# AI SecOps Handbook

**Use AI to defend. Defend the AI you use.**

An open, evidence-graded knowledge base for teams bringing LLMs and agents into security operations.

[![Version](https://img.shields.io/badge/version-0.1.0-1fe0ac?style=flat-square)](CHANGELOG.md)
[![Status](https://img.shields.io/badge/status-public_draft-ff7a1a?style=flat-square)](#-project-status)
[![Source cards](https://img.shields.io/badge/source_cards-41-0b7a6b?style=flat-square)](references/README.md)
[![Content license](https://img.shields.io/badge/content-CC_BY_4.0-0d2436?style=flat-square)](LICENSE)
[![Code license](https://img.shields.io/badge/code-MIT-0d2436?style=flat-square)](LICENSE-CODE)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-1fe0ac?style=flat-square)](CONTRIBUTING.md)

[**🚀 Get started**](getting-started/README.md) ·
[**🤖 AI for security**](ai-for-security/README.md) ·
[**🔐 Securing AI**](securing-ai/README.md) ·
[**📚 References**](references/README.md) ·
[**🤝 Contribute**](CONTRIBUTING.md)

</div>

## 📑 Contents

- [Why this handbook](#-why-this-handbook)
- [Two faces, one practice](#-two-faces-one-practice)
- [Start here](#-start-here)
- [Security baseline](#-security-baseline)
- [What is inside](#-what-is-inside)
- [Repository map](#-repository-map)
- [How claims are backed](#-how-claims-are-backed)
- [Project status](#-project-status)
- [Contributing](#-contributing)
- [Citation](#-citation)
- [License](#-license)

## 💡 Why this handbook

A security agent reads hostile data by design and often holds privileged access. Advice on using AI
in the SOC and advice on securing AI therefore belong in the same place.

- 🔗 **Linked on purpose.** Agent patterns name the vulnerabilities that apply to them and the
  minimum controls. Vulnerability pages explain what goes wrong when the target is a *security*
  agent.
- 🔬 **Graded evidence.** Sources are graded from A to E, and weak or unverified ones never support
  a claim.
- 🧰 **Tool-agnostic.** Products appear as examples, not as prerequisites.
- ✅ **Practical first.** Short pages and checklists come before the theory, and each stands alone.

## 🧩 Two faces, one practice

```mermaid
flowchart LR
    subgraph A["🤖 AI for security"]
        direction TB
        A1["Patterns"]
        A2["Architectures"]
        A3["Evaluation"]
    end
    subgraph B["🔐 Securing AI"]
        direction TB
        B1["Vulnerabilities"]
        B2["Controls"]
        B3["Testing and response"]
    end
    A -- "which risks apply?" --> B
    B -- "which controls are the minimum?" --> A
    R[("📚 Graded source cards")] --> A
    R --> B
```

| | 🤖 [AI for security](ai-for-security/README.md) | 🔐 [Securing AI](securing-ai/README.md) |
|---|---|---|
| **Question** | How can LLMs and agents help us defend? | How do we keep those AI systems safe? |
| **Covers** | Triage, threat intelligence, hunting, incident response, vulnerability management, detection engineering, AppSec review | Threats, vulnerability classes, controls, testing, incident response for AI |
| **Good first page** | [Alert triage](ai-for-security/patterns/alert-triage.md) | [Threat landscape](securing-ai/threat-landscape.md) |

## 🚀 Start here

| You are... | Start with | Then |
|---|---|---|
| 🔍 **Exploring** whether AI SecOps fits your team | [Readiness check](getting-started/01-readiness-check.md) and [Pick your first use case](getting-started/02-pick-your-first-use-case.md) | [Threat landscape](securing-ai/threat-landscape.md) |
| 🔨 **Building** a first agent this month | [Getting started](getting-started/README.md), pages 01 to 05 | The [pattern page](ai-for-security/patterns/README.md) for your use case |
| 📈 **Scaling** to governed production | [30-60-90 day plan](getting-started/06-30-60-90-day-plan.md) | [Autonomy levels](foundations/autonomy-levels.md), [frameworks crosswalk](crosswalks/frameworks-crosswalk.md) and [controls](securing-ai/controls/README.md) |
| 🎓 **Researching** or architecting | [References](references/README.md) and [evidence levels](method/evidence-levels.md) | [Research protocol](method/research-protocol.md) |

## 🔒 Security baseline

Seven controls every agent needs on day one:

1. Least privilege, with a separate identity for each agent
2. Read-only access by default
3. External content treated as data, not instructions
4. A tamper-evident audit log outside the agent's reach
5. Human approval before any external action
6. Rate limits and a tested kill switch
7. No secrets or PII in outputs

The [minimum security baseline](getting-started/03-minimum-security-baseline.md) explains each one
with its sources. Use the [checklist](getting-started/checklists/minimum-baseline.md) to track your
own agent.

> [!WARNING]
> No current defense fully stops prompt injection
> ([NIST AI 100-2e2025](references/standards/nist-ai-100-2e2025.md)). Design the agent so that an
> injected instruction can do little harm.

## 📖 What is inside

✍️ Draft: written and usable · 🌱 Stub: lists key points or sources, open for contribution

<details open>
<summary><strong>🤖 Agent patterns</strong></summary>

| Pattern | Status |
|---|---|
| [Alert triage](ai-for-security/patterns/alert-triage.md) | ✍️ Draft |
| [Threat intelligence](ai-for-security/patterns/threat-intelligence.md) | ✍️ Draft |
| [Threat hunting](ai-for-security/patterns/threat-hunting.md) | ✍️ Draft |
| [Incident response](ai-for-security/patterns/incident-response.md) | ✍️ Draft |
| [Vulnerability management](ai-for-security/patterns/vulnerability-management.md) | 🌱 Stub |
| [Detection engineering](ai-for-security/patterns/detection-engineering.md) | 🌱 Stub |
| [AppSec review](ai-for-security/patterns/appsec-review.md) | 🌱 Stub |

</details>

<details>
<summary><strong>🐛 Vulnerabilities</strong>, mapped to OWASP</summary>

MITRE ATLAS mappings are in the [vulnerabilities index](securing-ai/vulnerabilities/README.md).

| Vulnerability | OWASP LLM (2025) | OWASP Agentic (2026) |
|---|---|---|
| [Direct prompt injection](securing-ai/vulnerabilities/prompt-injection-direct.md) | LLM01 | ASI01 |
| [Indirect prompt injection](securing-ai/vulnerabilities/prompt-injection-indirect.md) | LLM01 | ASI01 |
| [Excessive agency](securing-ai/vulnerabilities/excessive-agency.md) | LLM06 | ASI02, ASI03 |
| [Tool misuse](securing-ai/vulnerabilities/tool-misuse.md) | LLM06 | ASI02 |
| [Memory and context poisoning](securing-ai/vulnerabilities/memory-and-context-poisoning.md) | LLM04, LLM08 | ASI06 |
| [Sensitive data leakage](securing-ai/vulnerabilities/sensitive-data-leakage.md) | LLM02, LLM07 | ASI03, ASI07, ASI10 |
| [MCP and supply chain](securing-ai/vulnerabilities/mcp-and-supply-chain.md) | LLM03 | ASI04 |
| [Identity and privilege abuse](securing-ai/vulnerabilities/identity-and-privilege-abuse.md) | LLM06, LLM02 | ASI03 |
| [Improper output handling](securing-ai/vulnerabilities/improper-output-handling.md) | LLM05 | ASI05 |
| [Unbounded consumption](securing-ai/vulnerabilities/unbounded-consumption.md) | LLM10 | None mapped |

</details>

<details>
<summary><strong>🔐 Controls, testing and response</strong></summary>

| Page | Status |
|---|---|
| [Least privilege and identity](securing-ai/controls/least-privilege-and-identity.md) | 🌱 Stub |
| [Human in the loop](securing-ai/controls/human-in-the-loop.md) | 🌱 Stub |
| [Audit logging](securing-ai/controls/audit-logging.md) | 🌱 Stub |
| [Circuit breakers and kill switch](securing-ai/controls/circuit-breakers-and-kill-switch.md) | 🌱 Stub |
| [Input and output guardrails](securing-ai/controls/input-and-output-guardrails.md) | 🌱 Stub |
| [Sandboxing and isolation](securing-ai/controls/sandboxing-and-isolation.md) | 🌱 Stub |
| [AI security test suite](securing-ai/testing/README.md) | ✍️ Draft |
| [Red-teaming tools](securing-ai/testing/red-teaming-tools.md) | ✍️ Draft |
| [Incident response for AI](securing-ai/incident-response-for-ai.md) | ✍️ Draft |

</details>

<details>
<summary><strong>🔎 Case studies</strong>, anonymized</summary>

- [Daily threat-intel agent](case-studies/daily-threat-intel-agent.md)
- [AI-assisted incident investigation](case-studies/ai-assisted-incident-investigation.md)

</details>

## 📂 Repository map

| Folder | What is there |
|---|---|
| 🚀 [`getting-started/`](getting-started/README.md) | Short, practical pages and checklists |
| 🤖 [`ai-for-security/`](ai-for-security/README.md) | Patterns, reference architectures, evaluation |
| 🔐 [`securing-ai/`](securing-ai/README.md) | Threat landscape, vulnerabilities, controls, testing, incident response for AI |
| 🧱 [`foundations/`](foundations/README.md) | Agents and tools, RAG, MCP, autonomy levels, glossary |
| 🔀 [`crosswalks/`](crosswalks/README.md) | How the frameworks line up |
| 📚 [`references/`](references/README.md) | One graded source card per standard, paper, report or tool |
| 🔎 [`case-studies/`](case-studies/README.md) | Anonymized cases from practice |
| 🧪 [`labs/`](labs/README.md) | Reproducible exercises on synthetic data (none yet) |
| 📌 [`decisions/`](decisions/README.md) | Positions the handbook takes, ADR style (none yet) |
| 🔬 [`method/`](method/README.md) | Research protocol, evidence levels, review checklist |
| 📝 [`templates/`](templates/README.md) | Templates for contributed pages |

## 🔬 How claims are backed

Claims in synthesis pages link to a **source card** in [`references/`](references/README.md). Each
card has a status (`verified` or `unverified`) and an evidence level:

| Level | Type of source | Cards | Can support a claim? |
|:---:|---|:---:|---|
| **A** | Standard or government body | 3 | ✅ Yes |
| **B** | Peer-reviewed paper | 2 | ✅ Yes |
| **C** | Preprint, thesis or open benchmark | 6 | ✅ Yes, with the level shown |
| **D** | Community framework or industry report with data | 24 | ✅ Yes, with the level shown |
| **E** | Opinion, marketing, social media | 6 | ❌ No, recorded only |

> [!NOTE]
> Unverified cards never support a claim, whatever their level. The full rules are in
> [evidence levels](method/evidence-levels.md).

## 🚧 Project status

Version **0.1.0** is the first public draft. See the [changelog](CHANGELOG.md) for details.

### Available now

- [x] Getting-started pages and checklists
- [x] Threat landscape and ten vulnerability pages
- [x] Four core agent patterns
- [x] Frameworks crosswalk
- [x] Two case studies

### Still open

- [ ] Expand the stubs: three patterns, six controls and three foundations pages
- [ ] Choose a default [autonomy scale](foundations/autonomy-levels.md)
- [ ] Run the first systematic search round from the [research protocol](method/research-protocol.md)
- [ ] Recheck the CSA guide (a draft) and the OWASP LLM Top 10 (now in a 2026 edition)
- [ ] Publish the first [lab](labs/README.md)

## 🤝 Contributing

Contributions are welcome, and the stubs above are a good place to begin.

1. Read [CONTRIBUTING](CONTRIBUTING.md), especially the rules on sources and anonymization.
2. Start from the matching [template](templates/README.md).
3. Check your change against the [review checklist](method/review-checklist.md).
4. Run the checks locally, then open a pull request:

```bash
npx markdownlint-cli2 "**/*.md"
lychee --offline --no-progress "**/*.md"
```

Found an error or a weak source? [Open an issue](https://github.com/gabriel-q7/ai-secops-handbook/issues).

## 📣 Citation

```bibtex
@misc{ai_secops_handbook_2026,
  title        = {AI SecOps Handbook},
  author       = {{The ai-secops-handbook contributors}},
  year         = {2026},
  note         = {Version 0.1.0},
  howpublished = {\url{https://github.com/gabriel-q7/ai-secops-handbook}}
}
```

## 📄 License

- **Content:** [CC BY 4.0](LICENSE)
- **Code in `labs/`:** [MIT](LICENSE-CODE)

<div align="center">

⭐ If this handbook helps your team, star the repository so others can find it.

[Back to top](#ai-secops-handbook)

</div>
