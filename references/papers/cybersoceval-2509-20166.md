---
title: "CyberSOCEval: Benchmarking LLMs Capabilities for Malware Analysis and Threat Intelligence Reasoning"
authors: ["Lauren Deason", "Adam Bali", "Ciprian Bejean", "Diana Bolocan", "James Crnkovich", "Ioana Croitoru", "Krishna Durai", "Chase Midler", "Calin Miron", "David Molnar", "Brad Moon", "Bruno Ostarcevic", "Alberto Peltea", "Matt Rosenberg", "Catalin Sandu", "Arthur Saputkin", "Sagar Shah", "Daniel Stan", "Ernest Szocs", "Shengye Wan", "Spencer Whitman", "Sven Krasser", "Joshua Saxe"]
publisher: "arXiv (Meta and CrowdStrike)"
year: 2025
date_published: "2025-11-10"
version: "arXiv v2 (2025-11-10); v1 2025-09-24"
url: "https://arxiv.org/abs/2509.20166"
doi_or_id: "arXiv:2509.20166"
type: paper
evidence_level: C
status: verified
date_accessed: "2026-12-29"
tags: [benchmark, soc, malware-analysis, threat-intelligence, cyberseceval, open-source, llm-evaluation]
faces: ai-for-security
bibtex_key: "deason2025cybersoceval"
---

# CyberSOCEval (2509.20166)

## Summary

CyberSOCEval is an open-source benchmark suite from Meta and CrowdStrike, released as part of CyberSecEval 4, that
tests LLMs on two SOC tasks: malware analysis from sandbox detonation reports, and reasoning over threat intelligence
reports. Both use multiple-choice questions where several answers can be correct, scored as exact-set accuracy. Across
the tested models, accuracy was about 23-34% on malware analysis and 43-53% on threat intelligence reasoning, far from
saturation. Reasoning models with test-time thinking did not gain the large boost seen in coding and math.

## Key points

- Malware Analysis: 609 question-answer pairs built from Hybrid Analysis reports produced by detonating public Windows
  malware samples in CrowdStrike Falcon Sandbox; five categories (EDR/AV killers, ransomware, Remcos RAT, infostealers,
  user-mode unhooking); up to ten correct options per question (§3.1).
- Threat Intelligence Reasoning: 588 question-answer pairs from 45 threat intelligence reports (APT campaign analyses,
  malware reports, vulnerability advisories), given to the model as page images; up to six options (§3.2).
- Questions were generated with Llama 3.2 90B and Llama 4 Maverick, then manually validated and edited by security
  experts (§3.1, §3.2).
- Metric: accuracy = share of questions where the model selects exactly the correct set; Jaccard score reported as
  partial credit (§3, Appendix A, E).
- Results (§4): malware analysis accuracy about 23-34% vs a random-guess baseline of about 0.63%; threat intelligence
  about 43-53% vs about 1.7%. Models came from OpenAI, Google, Anthropic, Meta and DeepSeek, at provider default
  settings, without fine-tuning.
- Larger, newer models tend to score higher; reasoning models (for example o3, deepseek-r1) did not show a step change
  (§5.3).
- All tested models did better with extracted text than with page images; text plus image was similar or slightly
  worse than text alone (§5.2).
- Filtering the large sandbox reports down to key fields had no statistically significant effect on accuracy
  (Appendix D), so smaller-context models can run the benchmark.
- Code runs in Meta's PurpleLlama repository (CybersecurityBenchmarks); data, including CrowdStrike reports, is in
  the CrowdStrike/CyberSOCEval_data repository (per the PurpleLlama README and paper footnotes).

## Limitations

- Multiple-choice format trades realism for repeatability; it does not test free-form answers or deciding when to act
  (§5.4).
- Possible bias in favour of Llama models, since Llama models generated the questions (§5.4).
- Benchmark data differs from any one organization's telemetry; scores give a relative signal between models, not a
  prediction of production accuracy (§5.4).
- Malware tasks cover Windows only; no triage or incident response task yet (listed as future work, §5.5).
- Per-model scores are in figures only; the text gives ranges.

## Where it applies in this repo

- [Benchmarks](../../ai-for-security/evaluation/benchmarks.md)
- [Metrics](../../ai-for-security/evaluation/metrics.md)
- [Threat intelligence](../../ai-for-security/patterns/threat-intelligence.md)
- [Alert triage](../../ai-for-security/patterns/alert-triage.md)
- [Measure and improve](../../getting-started/05-measure-and-improve.md)
- [Labs](../../labs/README.md)

## BibTeX key

`deason2025cybersoceval`
