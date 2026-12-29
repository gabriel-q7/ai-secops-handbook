---
title: "AiSOC: open-source, self-hostable AI Security Operations Center"
authors: ["Beenu Arora", "AiSOC contributors"]
publisher: "GitHub (beenuar/AiSOC)"
year: 2026
date_published: "2026-05-02"
version: "v25.1.0 (released 2026-12-27)"
url: "https://github.com/beenuar/AiSOC"
doi_or_id: "n/a"
type: tool
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [ai-soc, open-source, alert-triage, alert-correlation, human-approval, audit-logging, mcp, agpl]
faces: ai-for-security
bibtex_key: "arora2026aisocrepo"
---

# AiSOC (repository)

## Summary

The open-source AiSOC repository, under the creator's personal GitHub account (the Help Net article names Cyble
as funder). It ingests telemetry, runs detection rules, correlates alerts into incidents, has an AI agent
investigate each one with every prompt and tool call recorded in an Investigation Ledger, and proposes responses
that a human approves before any vendor system is touched. Licensed AGPL-3.0, mostly Python with TypeScript and
Go, very active (release v25.1.0 on 2026-12-27; last commit 2026-12-29). The README is unusually explicit about
what is measured and what is not.

## Key points

- License AGPL-3.0; primary language Python (also TypeScript, Go); created 2026-05-02; ships an MCP server.
- Pipeline: ingest and normalize, Kafka, 3,525 executable rules of a 7,409-rule library (a rule counts as
  executable only after a replayed vendor-shaped event makes it fire), correlation into incidents, agent
  investigation, optional playbook.
- Agents read alert context and call typed tools; the model picks the tool and arguments but never writes SQL;
  hunts use a closed schema with bound parameters.
- Investigation Ledger logs prompts, tool calls, citations, verdict and token cost, exportable as a signed
  evidence bundle (OCSF 1.9.0).
- Grounding check: a verdict citing an indicator absent from the evidence is demoted to human review instead of
  auto-closed; prompts with raw logs or secret-shaped values are refused before sending.
- Human approval: no vendor is touched without a human unless a tenant explicitly grants autonomy for that
  verb; each response step is checked against its own capability contract; the approver must hold the required
  permission tier and must not be the requester.
- Alert-triggered playbooks need three switches to agree (deployment, tenant, playbook), all off by default;
  otherwise they run in preview; approval steps are durable pauses that expire with a recorded outcome.
- Default model: a pinned ~2 GB local 3B model on CPU; the README reports usable triage output on 44 of 50
  alerts before JSON-constrained replies and 50 of 50 after; no hosted model provider has been exercised.

## Limitations

- Self-reported project figures; small samples; synthetic demo data.
- AGPL-3.0 has network-use obligations relevant to hosted deployments.
- Very fast release cadence; rule counts and features change between versions (Help Net cited 3,027 executable
  rules two weeks earlier).
- Single-maintainer-led project with vendor funding.

## Where it applies in this repo

- [Alert triage](../../ai-for-security/patterns/alert-triage.md)
- [Human in the loop](../../securing-ai/controls/human-in-the-loop.md)
- [Audit logging](../../securing-ai/controls/audit-logging.md)
- [Build your first agent](../../getting-started/04-build-your-first-agent.md)
- [Labs](../../labs/README.md)

## BibTeX key

`arora2026aisocrepo`
