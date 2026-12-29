---
title: "A Survey on Agentic Security: Applications, Threats and Defenses"
authors: ["Asif Shahriar", "Md Nafiu Rahman", "Sadif Ahmed", "Farig Sadeque", "Md Rizwan Parvez"]
publisher: "Transactions on Machine Learning Research (TMLR); preprint on arXiv"
year: 2026
date_published: "2026-10-31"
version: "arXiv v4 (2026-10-31); v1 2025-10-07"
url: "https://arxiv.org/abs/2510.06445"
doi_or_id: "arXiv:2510.06445; OpenReview Od4ZnAUv9T"
type: paper
evidence_level: B
status: verified
date_accessed: "2026-12-29"
tags: [survey, agentic-security, soc-agents, alert-triage, incident-response, threat-hunting, prompt-injection, memory-poisoning, mcp, autonomy-levels, defense-taxonomy]
faces: both
bibtex_key: "shahriar2026agenticsecurity"
---

# Survey on agentic security (2510.06445)

## Summary

A systematic survey of 274 papers (January 2023 to May 2026) on LLM-based agents in security, organized in three pillars:
applications (red team, blue team, domain-specific), threats to agents, and defenses. Each pillar has a narrative review
and a quantitative analysis computed from a released coded corpus (43 fields per paper). For SOC work, it covers
agentic alert triage, CTI-driven response, threat hunting and forensics, and finds that defensive agents are kept at
lower autonomy than offensive ones. The arXiv v4 comment and the OpenReview record list it as accepted by TMLR in 2026;
it was also shown as a poster at the ICLR 2026 workshop "Agents in the Wild". It is the seed paper for this repo's
snowballing.

## Key points

- Corpus: 113 application papers, 86 threat papers, 123 defense papers, 274 after deduplication; search over ACL
  Anthology, IEEE Xplore, ACM DL and arXiv plus manual scans of top security and AI venues, with backward and forward
  snowballing (Appendix A). Coding by three authors with cross-checks (Appendix B).
- §3.2.1 (autonomous threat detection and incident response) reviews CORTEX (multi-agent triage), a RAG agent that
  enriches SIEM alerts with CTI (Tellache et al.), AACT (Turcotte et al.), IRCopilot, CyberSOCEval and CTI-REALM.
- §3.4.1 lifecycle map (defensive side): detection 27 papers, digital forensics 17, remediation 19, threat hunting 11,
  root-cause analysis 10, alert triage 9, response 6. Fully autonomous response is rare because actions like host
  quarantine carry operational risk.
- §3.4.2 four-level autonomy scale: L0 recommends only, L1 copilot, L2 executes parts of a workflow with approval at
  critical points, L3 plans and executes end to end with minimal or no human input.
- §3.4.2 autonomy asymmetry: of 47 offensive systems, 39 (83.0%) are L3; of 35 defensive systems, 5 (14.3%) are L3,
  15 (42.9%) L1, 10 (28.6%) L2, 5 (14.3%) L0. 85.7% of defensive systems keep an approval gate vs 17.0% of offensive.
- Defensive agent failure modes named: alert fatigue from false positives, contradictions in CTI pipelines,
  hallucinated findings in auditing agents (§3.2 summary, §3.4.2).
- §3.4.3 dual use: 60 of 113 application systems (53.1%) expose offensive or dual-use capabilities.
- §4.1 attack taxonomy: injection, poisoning, jailbreak, agent manipulation, pre-execution cognitive, red-teaming,
  interface-level attacks. §4.1.4 cites telemetry-injection attacks against LLM-driven AIOps agents (Pasquini et
  al., 2025), a pattern directly relevant to agents that read logs.
- §4.4.1 entry points: conversational input is the most attacked (56.8% of 74 papers); retrieved documents (17 papers),
  environment observations (20) and inter-agent messages (5) are the main agent-specific surfaces.
- §4.4.2 failure stage: reasoning (54 papers) and action selection (41) are most targeted; reflection 0.
- §4.4.3: 50.5% of attacks are agent-native; injections are mostly agent-native (23 of 36 labels), jailbreaks mostly
  inherited or amplified (20 of 25).
- §4.4.4 dominant threat model: black-box (51.9%) or no model access (27.3%); most common objective is inducing an
  unauthorized action (65.8%), then data exfiltration (46.8%).
- §4.4.5: 76.7% of threat papers report attack success rate as headline; only 19 also report utility under attack and
  14 report cost; 75.0% of 124 benchmarks are used by one paper only.
- §5.3.1 ten defense strategies among 92 defense papers (non-exclusive): LLM-based monitoring 53.3%, capability-scoped
  execution 32.6%, input sanitization 31.5%, sandboxing and formal verification 27.2%, red-team simulation 21.7%,
  structured queries 19.6%, cryptographic verification 18.5%, consensus 14.1%, dataset sanitation 6.5%, moving target
  5.4%. §5.3.2 lists human-in-the-loop as a structural composition for high-stakes actions.
- Paper list maintained at github.com/kagnlp/Awesome-Agentic-Security; the coded corpus is released (Corpus Release
  section).

## Limitations

- Secondary source: counts describe what papers study, not measured effectiveness (the survey says so for §6.1).
- Corpus closes in May 2026 and includes many preprints; a field this fast dates quickly.
- Its one-line summaries of cited papers can be imprecise. Example: §3.2.1 describes Turcotte et al. (AACT) as using
  density-based clustering and isolation forests, while the AACT paper itself uses a gradient boosting classifier over
  analyst-action features. Cite the primary paper for details.
- The autonomy scale is the authors' own coding scheme, not a standard.

## Where it applies in this repo

- [Alert triage](../../ai-for-security/patterns/alert-triage.md)
- [Incident response](../../ai-for-security/patterns/incident-response.md)
- [Threat hunting](../../ai-for-security/patterns/threat-hunting.md)
- [Threat intelligence](../../ai-for-security/patterns/threat-intelligence.md)
- [Autonomy levels](../../foundations/autonomy-levels.md)
- [Threat landscape](../../securing-ai/threat-landscape.md)
- [Indirect prompt injection](../../securing-ai/vulnerabilities/prompt-injection-indirect.md)
- [Memory and context poisoning](../../securing-ai/vulnerabilities/memory-and-context-poisoning.md)
- [MCP and supply chain](../../securing-ai/vulnerabilities/mcp-and-supply-chain.md)
- [Human in the loop](../../securing-ai/controls/human-in-the-loop.md)
- [Benchmarks](../../ai-for-security/evaluation/benchmarks.md)

## BibTeX key

`shahriar2026agenticsecurity`
