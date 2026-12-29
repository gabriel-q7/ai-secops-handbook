---
title: "Automated Alert Classification and Triage (AACT): An Intelligent System for the Prioritisation of Cybersecurity Alerts"
authors: ["Melissa Turcotte", "François Labrèche", "Serge-Olivier Paquette"]
publisher: "arXiv; v2 metadata lists Conference on Applied Machine Learning for Information Security (CAMLIS) 2026"
year: 2025
date_published: "2026-11-30"
version: "arXiv v2 (2026-11-30); v1 2025-05-14"
url: "https://arxiv.org/abs/2505.09843"
doi_or_id: "arXiv:2505.09843"
type: paper
evidence_level: C
status: verified
date_accessed: "2026-12-29"
tags: [alert-triage, alert-prioritisation, machine-learning, gradient-boosting, managed-soc, non-llm-baseline, alert-fatigue]
faces: ai-for-security
bibtex_key: "turcotte2025aact"
---

# AACT: ML alert classification and triage (2505.09843)

## Summary

AACT is a supervised, non-LLM system that learns from SOC analysts' past triage decisions to score new alerts. It can
auto-close alerts that are likely benign and rank the rest. Its features encode how analysts recently and historically
handled alerts of the same category or with the same entities, plus rarity features. A gradient boosting classifier
uses these features, so frequent retraining is not needed. It was evaluated on 6 months of the authors' managed SOC
data and on the public AIT alert dataset, against a simple baseline and DeepCase. It has also run in production. It is
a useful non-LLM baseline for LLM triage agents.

## Key points

- Method (§4): dynamic features (per-category and per-entity rates of each analyst action over lookback windows,
  per tenant and global), rarity features (time since a category was last seen), and static alert features. Gradient
  boosting was chosen over logistic regression and random forest. Evaluation uses time-series cross-validation to
  avoid leaking the future.
- Internal dataset (§3, §5.1): 1,202,868 alerts over 6 months; 474,034 usable training samples after removing alerts
  already auto-closed by the live system; 161,886 positives (added to an investigation).
- Internal results (Table 2, threshold 0.5, 10-fold time-series CV): gradient boosting accuracy 87.02, precision 78.79,
  recall 78.21, F1 78.27, ROC AUC 93.32.
- A threshold can remove 40.14% of alerts from the queue at a 1.5% false negative rate (§5.1, Figure 4).
- AIT dataset (§5.2, Table 4; 2,655,821 alerts from Suricata, Wazuh and AMiner): AACT precision 99.45, recall 90.97,
  F1 94.95, alert reduction 95.45, FNR 9.03; DeepCase 97.25, 66.97, 79.24, 89.74, 33.03; category-rate baseline 96.70,
  87.55, 91.90, 95.45, 12.44.
- Live deployment (§6): about 3.1 million alerts in 6 months; 61% alert reduction with a 1.36% FNR, measured by
  stratified sampling of would-be-closed alerts sent to humans. It scores 300 alerts per minute, and retraining takes
  about 26 minutes.
- Safeguards (§6): the model does not train on its own closures, a stratified sample of auto-closed alerts goes to
  analysts, and the UI shows a threat score with the top features behind it.
- Stated limitation (§7): analyst mislabels feed directly into the features. The authors judge evasion risk low because
  an attacker would need analysts to mislabel alerts.

## Limitations

- Internal results and live-deployment numbers are self-reported by the vendor's own team on proprietary data. Treat
  the 61% and 1.36% figures as E-grade claims until reproduced.
- The AIT comparison uses a synthetic testbed where even the simple baseline does very well (authors' note).
- Code is not released. The AIT dataset is public (github.com/ait-aecid/alert-data-set).
- Venue: the v2 HTML metadata names CAMLIS 2026. Peer-review status was not confirmed beyond that, so level C.

## Where it applies in this repo

- [Alert triage](../../ai-for-security/patterns/alert-triage.md)
- [Metrics](../../ai-for-security/evaluation/metrics.md)
- [Benchmarks](../../ai-for-security/evaluation/benchmarks.md)
- [Pick your first use case](../../getting-started/02-pick-your-first-use-case.md)
- [Human in the loop](../../securing-ai/controls/human-in-the-loop.md)

## BibTeX key

`turcotte2025aact`
