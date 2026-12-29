---
title: "Agentic Frameworks Summary"
authors: ["Mika Ayenson"]
publisher: "Elastic Security Labs"
year: 2025
date_published: "2025-08-12"
version: "n/a"
url: "https://www.elastic.co/security-labs/blog/agentic-ai-summary"
doi_or_id: "n/a"
type: industry
evidence_level: E
status: verified
date_accessed: "2026-12-29"
tags: [agentic-ai, agent-design, alert-triage, guardrails, human-in-the-loop, llm-cost]
faces: both
bibtex_key: "ayenson2025agenticframeworks"
---

# Elastic: Agentic Frameworks Summary

## Summary

A short Elastic Security Labs post summarising a longer Elastic whitepaper, "Agentic Frameworks:
Practical Considerations for Building AI-Augmented Security Systems" (linked from the page, not
opened for this card). It argues that agents that gather context and adapt can help with old tier-1
SOC problems such as alert volume, but that production use needs more than plugging in an LLM. It
lists design concerns (specialist versus generalist agents, structured messages between agents,
tool integration), trust, cost, and human collaboration. It names no specific framework and gives
no data.

## Key points

- Contrasts agents that analyse alerts, collect context and adjust their next step with static
  playbooks that follow fixed scripts.
- Use cases named: alert triage, threat-intel enrichment, and continuous tuning of detection rules.
- Design choices called out: focused specialist agents versus versatile generalists, and reliable
  structured input/output schemas for agent-to-agent communication.
- Recommends quality checks such as critique loops, and guardrails against hallucination and prompt
  injection.
- Flags cost: investigations can make many API calls and consume many tokens.
- Frames agents as augmenting analysts, with humans kept in the loop for consequential decisions.

## Limitations

- Conceptual summary only: no measurements, no evaluation, no named frameworks.
- Vendor-authored; the full whitepaper was not reviewed for this card.

## Where it applies in this repo

- [../../foundations/agents-and-tools.md](../../foundations/agents-and-tools.md)
- [../../ai-for-security/architectures/layered-ai-soc.md](../../ai-for-security/architectures/layered-ai-soc.md)
- [../../ai-for-security/patterns/alert-triage.md](../../ai-for-security/patterns/alert-triage.md)
- [../../securing-ai/controls/human-in-the-loop.md](../../securing-ai/controls/human-in-the-loop.md)

## BibTeX key

`ayenson2025agenticframeworks`
