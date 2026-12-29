---
title: "The Two Bottlenecks of Modern SecOps. Part 1: The Data Problem"
authors: ["Filip Stojkovski"]
publisher: "SecOps Unpacked (Substack)"
year: 2026
date_published: "2026-12-10"
version: "n/a"
url: "https://blog.secops-unpacked.ai/p/the-two-bottlenecks-of-modern-secops"
doi_or_id: "n/a"
type: industry
evidence_level: E
status: verified
date_accessed: "2026-12-29"
tags: [ai-soc, soc-architecture, data-pipeline, knowledge-layer, practitioner-opinion]
faces: ai-for-security
bibtex_key: "stojkovski2026twobottlenecks"
---

# Stojkovski: data layer of an AI-ready SOC

## Summary

A practitioner essay by Filip Stojkovski (founder of SecOps Unpacked, formerly the blog
cybersec-automation.com, which now redirects there). It argues that data is one of the two main
bottlenecks of modern SecOps and lays out the data-layer architecture an AI-assisted SOC needs:
a pipeline control layer, hot and cold storage, detection engines, enrichment, a feedback loop, a
shared knowledge layer and an agent-facing data layer. It is the most structured architecture
writing by this author that could be located; it covers the data side, not a full AI SOC reference
architecture, and human approval is deferred to Part 2. Evidence is conceptual plus cited third-party
figures.

## Key points

- Components described: data pipeline as control layer (parse, normalise, deduplicate, drop fields,
  route); hot storage for low-latency detection and correlation; cold storage or data lake for
  hunting, DFIR and retrospective work; detection engines (in-stream, scheduled, historical query)
  that need not be one product; in-stream asset and identity enrichment; a feedback loop from
  detection, investigation and response teams back to the data layer; telemetry quality monitoring.
- Proposes a portable knowledge layer (exceptions, meaning of data sources, incident history) and an
  agent-facing layer (precomputed aggregates, entity-centric data, caching, fewer and denser
  responses) so agents make fewer tool calls.
- States that detection placement and storage placement are independent decisions.
- Notes that LLMs can help write parsers but deterministic parsing is a separate job, and that logs
  fed to an LLM without controls can carry prompt-injection content.
- Cites a SANS 2025 SOC Survey figure (42% send all data to the SIEM without a usage plan) and a
  vendor example of one ~400-token packet replacing six ~200-token tool calls; neither is the
  author's own data.

## Limitations

- Opinion and conceptual practitioner model; no original data or method.
- Covers the data layer only; Part 2 (human-speed organisations) was not reviewed for this card.
- Other architecture claims attributed to the author online (a four-part model with a knowledge
  graph, investigation engine and response layer; a 2024 SACR report "done in collaboration with"
  him) appear in secondary or co-branded sources and were not used here.
- The author holds a role at an AI SOC vendor, per secondary sources; potential bias.

## Where it applies in this repo

- [../../ai-for-security/architectures/layered-ai-soc.md](../../ai-for-security/architectures/layered-ai-soc.md)
- [../../foundations/rag-and-context.md](../../foundations/rag-and-context.md)
- [../../securing-ai/vulnerabilities/prompt-injection-indirect.md](../../securing-ai/vulnerabilities/prompt-injection-indirect.md)
- [../../getting-started/01-readiness-check.md](../../getting-started/01-readiness-check.md)

## BibTeX key

`stojkovski2026twobottlenecks`
