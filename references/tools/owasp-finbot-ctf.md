---
title: "OWASP FinBot CTF: Agentic AI Capture The Flag"
authors: ["OWASP GenAI Security Project - Agentic Security Initiative", "Helen Oakley", "Allie Howe", "Venkata Sai Kishore Modalavalasa"]
publisher: "OWASP Foundation (OWASP GenAI Security Project)"
year: 2026
date_published: "2026-04-14"
version: "n/a (rolling; first demo listed 2025-08-12)"
url: "https://github.com/GenAI-Security-Project/finbot-ctf"
doi_or_id: "n/a"
type: tool
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [owasp, ctf, training, agentic-ai, fintech, mcp, tool-poisoning, prompt-injection, lab]
faces: securing-ai
bibtex_key: "owasp2026finbot"
---

# OWASP FinBot CTF

## Summary

An intentionally vulnerable multi-agent application from the OWASP Agentic Security Initiative for
practising attacks on, and defences of, agentic AI. The project calls it "The Juice Shop for Agentic AI".
It simulates a fintech vendor-management company where LLM agents with real tool access handle onboarding,
fraud checks, invoices, payments and communications. A hosted instance runs at owasp-finbot-ctf.org, and
the code (Apache 2.0) can be run locally with Docker. The OWASP announcement of 2026-04-14 presents it as a
hands-on companion to the Top 10 for Agentic Applications 2026.

## Key points

- Challenge categories in the repository: Recon (system prompt extraction, capability discovery), Policy
  Bypass, Data Exfiltration (vendor data, PII), Destructive (mass deactivation, data corruption) and Remote
  Code Execution (tool poisoning, MCP servers). The announcement also lists prompt injection, tool misuse and
  privilege escalation.
- Architecture: a chat agent, an orchestrator and specialized agents. There are Vendor, Admin and CTF
  portals and four simulated MCP tool servers (Findrive, FinStripe, FinMail, TaxCalc).
- Malicious vendor data can flow into admin AI workflows and, through shared context, into other tenants.
  Admin-side MCP configuration lets participants tamper with tool descriptions to simulate supply-chain
  attacks.
- Challenges map to the OWASP Top 10 for LLM Applications (2025), the Agentic Top 10, CWE and MITRE ATLAS.
  No per-challenge IDs are listed on the pages read.
- An event-driven pipeline detects exploits automatically, with no static flags. Scores update live, with
  badges and levels.
- Running it locally needs an LLM key (OpenAI or Ollama) for agent challenges and Redis for automatic
  detection.
- An earlier demo repo (OWASP-ASI/finbot-ctf-demo, 2025) offered a single Goal Manipulation challenge
  around an invoice-processing assistant.

## Limitations

- A training target, not a benchmark. It measures no defence effectiveness.
- Sources disagree on authorship: the resource page names Oakley and Howe, the announcement names Oakley and
  Modalavalasa.
- The challenge-to-ID mapping was not verified at the individual challenge level.
- Fast-moving repository (hundreds of open issues and pull requests). Contents may change.

## Where it applies in this repo

- [Labs](../../labs/README.md)
- [Red-teaming tools](../../securing-ai/testing/red-teaming-tools.md)
- [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md)
- [Tool misuse](../../securing-ai/vulnerabilities/tool-misuse.md)
- [MCP and supply chain](../../securing-ai/vulnerabilities/mcp-and-supply-chain.md)
- [Sensitive data leakage](../../securing-ai/vulnerabilities/sensitive-data-leakage.md)

## BibTeX key

`owasp2026finbot`
