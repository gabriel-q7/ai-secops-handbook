---
title: "AiSOC: Open-source AI security operations center"
authors: ["Mirko Zorz"]
publisher: "Help Net Security"
year: 2026
date_published: "2026-12-14"
version: "n/a"
url: "https://helpnetsecurity.com/2026/12/14/aisoc-open-source-ai-soc"
doi_or_id: "n/a"
type: industry
evidence_level: E
status: verified
date_accessed: "2026-12-29"
tags: [ai-soc, open-source, alert-triage, alert-grouping, human-approval, audit-logging]
faces: ai-for-security
bibtex_key: "zorz2026aisoc"
---

# Help Net Security: AiSOC

## Summary

A trade-press article introducing AiSOC, an open-source, self-hostable AI SOC platform created by Cyble's CEO and
funded by Cyble but kept separate from its commercial products. AI agents group alerts into incidents,
investigate each incident, propose a response, and log every step in a replayable ledger. By default a person
must approve a response before it touches any other system, which confirms the claim in the brief. Its numbers
come from the project itself and a synthetic test.

## Key points

- Pipeline: ingest from existing tools, match detection rules, group alerts into incidents, assign each incident
  to an AI agent that gathers context and proposes a response.
- Every prompt, tool call and verdict is written to an investigation ledger that can be replayed step by step.
- Human approval: by default a person approves the response before it reaches another system ("The AI
  investigates, a person decides" is the section framing).
- Bundles a small CPU-run language model; no API keys or cloud account needed.
- Rule library of 7,409 rules, 3,027 cleared to run (at article time).
- Synthetic test: 1,000 alerts grouped into 755 incidents (24.5% fewer) without merging unrelated rules.
- The article notes no deployment telemetry and no validation of the rule library against simulated attacks.
- Repository: <https://github.com/beenuar/AiSOC>.

## Limitations

- Trade press relaying project-supplied claims; numbers are self-reported and synthetic (E-grade).
- No production performance data.

## Where it applies in this repo

- [Alert triage](../../ai-for-security/patterns/alert-triage.md)
- [Human in the loop](../../securing-ai/controls/human-in-the-loop.md)
- [Audit logging](../../securing-ai/controls/audit-logging.md)
- [Labs](../../labs/README.md)

## BibTeX key

`zorz2026aisoc`
