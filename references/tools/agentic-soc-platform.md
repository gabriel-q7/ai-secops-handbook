---
title: "Agentic SOC Platform (ASP)"
authors: ["FunnyWolf"]
publisher: "GitHub"
year: 2026
date_published: "2026-09-29"
version: "v0.6.0"
url: "https://github.com/FunnyWolf/agentic-soc-platform"
doi_or_id: "n/a"
type: tool
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [open-source, ai-soc, alert-triage, soar, case-management, splunk, elk]
faces: ai-for-security
bibtex_key: "funnywolf2026agenticsoc"
---

# Agentic SOC Platform

## Summary

An open-source, self-hostable security operations platform that puts LLM agents into alert
handling. It ingests SIEM and webhook alerts, extracts IOCs, groups signals into cases, and runs AI
investigations that output severity, confidence, verdicts and structured reports. Playbooks mix LLM
analysis with classic SOAR actions, and external agent harnesses (Claude Code, Codex, OpenCode) can
operate cases and write modules. A SecOps team could use it as a lab or reference implementation of
an AI-assisted triage pipeline on top of Splunk or ELK.

## Key points

- License: the README states MIT; GitHub's API detects no license file in the repository root
  (checked 2026-12-29), so confirm before reuse.
- Languages: Python (primary per GitHub) and TypeScript. Maintainer: GitHub user FunnyWolf.
- Latest release: v0.6.0, published 2026-09-29. About 1.3k stars at access.
- Features: alert streaming from SIEM and webhooks, IOC extraction and correlation into cases,
  alerts and artifacts; AI investigation with severity, confidence, impact, priority and verdict;
  threat-intel and CMDB enrichment; knowledge extraction from closed cases.
- Integrations: Splunk and ELK, webhook ingestion; repository topics mention LangChain, LangGraph and
  Dify; agent harnesses via CLI and plugins.
- Access controls: local and LDAP login, roles, API keys and an audit log; supports fully local
  deployment so data stays in the network.
- The README does not describe a human approval gate for agent actions, nor sandboxing for agents
  that write modules and playbooks.

## Limitations

- Small community project, pre-1.0; no published evaluation of triage quality.
- License signal is inconsistent (README vs missing LICENSE file).
- Security of the agent layer (approval, sandboxing of generated code) is not documented.

## Where it applies in this repo

- [../../ai-for-security/patterns/alert-triage.md](../../ai-for-security/patterns/alert-triage.md)
- [../../ai-for-security/architectures/layered-ai-soc.md](../../ai-for-security/architectures/layered-ai-soc.md)
- [../../labs/README.md](../../labs/README.md)
- [../../securing-ai/vulnerabilities/excessive-agency.md](../../securing-ai/vulnerabilities/excessive-agency.md)

## BibTeX key

`funnywolf2026agenticsoc`
