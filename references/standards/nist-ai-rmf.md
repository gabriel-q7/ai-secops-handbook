---
title: "Artificial Intelligence Risk Management Framework (AI RMF 1.0)"
authors: ["National Institute of Standards and Technology"]
publisher: "National Institute of Standards and Technology"
year: 2023
date_published: "2023-01"
version: "1.0"
url: "https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf"
doi_or_id: "NIST AI 100-1; 10.6028/NIST.AI.100-1"
type: standard
evidence_level: A
status: verified
date_accessed: "2026-12-29"
tags: [nist, ai-rmf, governance, risk-management, generative-ai-profile, trustworthy-ai]
faces: both
bibtex_key: "nist2023airmf"
---

# NIST AI RMF 1.0

## Summary

The NIST AI RMF (NIST AI 100-1, January 2023) is a voluntary framework for managing risks of AI systems across
their life cycle. Its Core has four functions, GOVERN, MAP, MEASURE and MANAGE, broken into 19 categories and
further subcategories. GOVERN is cross-cutting; MAP establishes context, MEASURE assesses and tracks risk, MANAGE
prioritizes and treats it. The companion Generative AI Profile (NIST AI 600-1, July 2024) applies the RMF to
generative AI and lists risks unique to or worsened by it. This repo uses the RMF as the governance spine for
both AI agents in the SOC and the security of those agents.

## Key points

- GOVERN 1: policies, processes, procedures and practices for mapping, measuring and managing AI risk are in
  place and effective. GOVERN 2: accountability structures (teams empowered, responsible, trained). GOVERN 3:
  workforce diversity, equity, inclusion and accessibility prioritized. GOVERN 4: a culture that considers and
  communicates AI risk. GOVERN 5: robust engagement with relevant AI actors. GOVERN 6: policies for risks from
  third-party software, data and supply chain.
- MAP 1: context established and understood. MAP 2: categorization of the AI system. MAP 3: capabilities, usage,
  goals, benefits and costs understood against benchmarks. MAP 4: risks and benefits mapped for all components,
  including third-party software and data. MAP 5: impacts on individuals, groups, communities, organizations and
  society characterized.
- MEASURE 1: appropriate methods and metrics identified and applied. MEASURE 2: AI systems evaluated for
  trustworthy characteristics. MEASURE 3: mechanisms to track identified risks over time. MEASURE 4: feedback on
  measurement efficacy gathered and assessed.
- MANAGE 1: risks from MAP and MEASURE prioritized, responded to and managed. MANAGE 2: strategies to maximize
  benefits and minimize negative impacts planned and documented. MANAGE 3: third-party AI risks and benefits
  managed. MANAGE 4: risk treatments, including response, recovery and communication plans, documented and
  monitored (MANAGE 4.1 covers post-deployment monitoring plans).
- Trustworthy characteristics: valid and reliable; safe; secure and resilient; accountable and transparent;
  explainable and interpretable; privacy-enhanced; fair with harmful bias managed.
- Living document with two-number versioning; a formal community review is expected no later than 2028.
- Generative AI Profile (NIST AI 600-1, July 2024, DOI 10.6028/NIST.AI.600-1): a cross-sectoral profile and
  companion resource for the AI RMF, with suggested actions targeting 12 risks unique to or worsened by
  generative AI (including confabulation, data privacy, information security, value chain and component
  integration).

## Limitations

- Voluntary and outcome-based; it says what to achieve, not how. No security control catalog.
- Written before agentic systems were common; agents are not addressed specifically in AI 100-1.
- Category names here are shortened paraphrases of Tables 1-4; consult the PDF for exact wording.

## Where it applies in this repo

- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)
- [Readiness check](../../getting-started/01-readiness-check.md)
- [Measure and improve](../../getting-started/05-measure-and-improve.md)
- [Autonomy levels](../../foundations/autonomy-levels.md)
- [Threat landscape](../../securing-ai/threat-landscape.md)
- [Metrics](../../ai-for-security/evaluation/metrics.md)

## BibTeX key

`nist2023airmf`
