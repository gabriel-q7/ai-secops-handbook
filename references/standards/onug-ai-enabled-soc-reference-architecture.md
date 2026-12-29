---
title: "Building the Reference Architecture for AI-Enabled Security Operations (Built for Trust podcast, episode 111)"
authors: ["Nick Lippis", "Peter Campbell", "ONUG"]
publisher: "ONUG"
year: 2026
date_published: "2026-08-27"
version: "n/a"
url: "https://onug.net/?p=128456"
doi_or_id: "Built for Trust podcast, episode 111"
type: industry
evidence_level: E
status: verified
date_accessed: "2026-12-29"
tags: [ai-soc, reference-architecture, autonomy-levels, agent-personas, human-approval, podcast]
faces: ai-for-security
bibtex_key: "onug2026aisocpodcast"
---

# ONUG AI-Enabled SOC reference architecture (podcast)

## Summary

A 24-minute ONUG podcast episode in which the host and the lead of ONUG's agentic AI working groups describe the
reference architecture the AI-Enabled SOC Working Group is drafting. It outlines three layers (planning; access,
enforcement and audit; an agentic operations loop with a human decide gate), agent personas modeled on L1-L3
analyst tiers, and four autonomy levels L0-L3. No written ONUG publication of the architecture was found: the
working group page lists a playbook, buyer's guide and reference architectures as planned outputs only. Graded E
because the only source is a podcast page.

## Key points

- Three layers: a planning layer (agent personas, autonomy levels, model choice, estate under watch); an access,
  enforcement and audit layer (what agents can reach, every interaction tracked); an agentic operations loop
  (agents detect, investigate and propose; a decide gate controls whether action is taken).
- Autonomy levels: L0 observe only; L1 observe and recommend to a human; L2 ask permission before acting;
  L3 act autonomously with broad access and visibility. Trust is built at lower levels and agents are promoted
  over time.
- Personas: each agent has a narrow task focus, compared to L1/L2/L3 engineer tiers; the persona sets the
  agent's rights and policies.
- Two access patterns: A, distributed agent-to-agent (agents call telemetry, rule sets, other agents and MCP
  servers directly); B, federated (agents request services through an orchestrator that makes the API calls).
- Human approval: the SOC blueprint is described as more conservative than ONUG's network-operations version;
  humans hold the decide gate, agents may not rewrite detection or enforcement rules, and responses should
  respect evidence preservation and chain of custody because blocking can tip off an adversary or destroy
  evidence.
- Buyer guidance: ask vendors for each agent's autonomy level, persona and where it runs.
- Context claim from the episode: non-human identities outnumber humans roughly 45 to 1 (unsourced).

## Limitations

- Podcast summary, not a specification; the architecture is a working-group draft.
- Figures (such as the 45:1 ratio) are unsourced claims.
- The working group page (onug.net/?p=34765) lists deliverables as planned; no published document was found on
  2026-12-29.

## Where it applies in this repo

- [Autonomy levels](../../foundations/autonomy-levels.md)
- [Layered AI SOC](../../ai-for-security/architectures/layered-ai-soc.md)
- [Incident response](../../ai-for-security/patterns/incident-response.md)
- [Human in the loop](../../securing-ai/controls/human-in-the-loop.md)

## BibTeX key

`onug2026aisocpodcast`
