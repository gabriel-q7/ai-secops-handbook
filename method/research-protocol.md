# Research protocol

This protocol says how sources enter the handbook, so that a reader can judge coverage and repeat
the search. It follows a lightweight systematic-review approach: explicit questions, declared
sources and search strings, inclusion criteria, snowballing, and a dated log.

## Research questions

- **RQ1.** Which SecOps tasks do LLM agents measurably improve, and under what controls?
- **RQ2.** Which vulnerabilities are specific to security agents (agents that read hostile data by
  design and hold privileged access to security tooling)?
- **RQ3.** How should autonomy be graded and governed?

## Sources searched

| Kind | Where |
|---|---|
| Preprints | arXiv cs.CR and cs.AI |
| Scholarly indexes | Google Scholar, ACM Digital Library, IEEE Xplore, USENIX proceedings |
| Standards and frameworks | NIST (CSRC, AIRC), OWASP GenAI Security Project, MITRE ATLAS, CSA, CoSAI (OASIS), ENISA |
| Practitioner reports | Engineering blogs that publish method and numbers (graded D; numbers treated as E until reproduced) |

## Search strings

Run each string in every index above, adjusting syntax per index. Record the date and hit count in
the log.

1. `("large language model" OR LLM OR "agentic") AND ("security operations" OR SOC) AND (triage OR alert)`
2. `("LLM agent" OR "AI agent") AND ("threat intelligence" OR "threat hunting" OR "incident response")`
3. `("prompt injection" OR "tool misuse" OR "excessive agency") AND (agent) AND (security OR SOC)`
4. `("autonomy levels" OR "levels of autonomy") AND ("AI agent" OR "security automation")`
5. `("benchmark") AND (LLM) AND ("malware analysis" OR "threat intelligence" OR "SOC")`

## Inclusion criteria

- Addresses at least one research question.
- Published or last updated in 2023 or later (LLM era), except foundational standards.
- Describes a method, an evaluation, a framework or a control in enough detail to be checked.
- For practitioner reports: describes a real deployment with method and numbers.

## Exclusion criteria

- Marketing pages without method (may be recorded as level E, never cited as support).
- Paywalled sources that the author could not read in full (card stays `unverified`).
- Duplicates: keep the most recent version of a preprint and note earlier versions.
- Non-English sources without a reliable translation (revisit later).

## Snowballing

- **Backward**: read the reference lists of the seed sources and screen each cited work against the
  criteria.
- **Forward**: use Google Scholar "Cited by" and Semantic Scholar to find later work citing the
  seeds.
- **Seeds**: the survey [A Survey on Agentic Security](../references/papers/survey-agentic-security-2510-06445.md)
  and [CyberSOCEval](../references/papers/cybersoceval-2509-20166.md).

## Verification rule

A source enters a synthesis page only after its card is `status: verified`: the author opened the
source and wrote the card from it. Framework IDs (OWASP, ATLAS, NIST) are copied from the source or
its data repository, never from memory.

## Review cadence

- **Quarterly**: rerun the search strings, update the log, recheck draft sources.
- **Monthly items**: MITRE ATLAS publishes releases frequently; recheck technique IDs cited in
  `securing-ai/` against the latest data before each quarterly release.
- **Drafts**: the CSA *Agentic Cybersecurity Implementation Guide* is a draft; recheck it every
  quarter and update the card and dependent pages when a final version appears.

## Search log

| Round | Date | Strings | Indexes | Hits screened | Included | Notes |
|---|---|---|---|---|---|---|
| 0 (scoping) | 2026-12-29 | n/a | n/a | n/a | see [references](../references/README.md) | Initial list from the scoping session; each source opened and carded individually. |
| 1 | pending | 1-5 | all | | | First systematic round, plus snowballing from the seeds. |
