---
title: "Advancing Autonomous Incident Response: Leveraging LLMs and Cyber Threat Intelligence"
authors: ["Amine Tellache", "Abdelaziz Amara Korba", "Amdjed Mokhtari", "Horea Moldovan", "Yacine Ghamri-Doudane"]
publisher: "arXiv"
year: 2025
date_published: "2025-08-14"
version: "arXiv v1 (2025-08-14)"
url: "https://arxiv.org/abs/2508.10677"
doi_or_id: "arXiv:2508.10677"
type: paper
evidence_level: C
status: verified
date_accessed: "2026-12-29"
tags: [rag, cti, incident-response, siem-alert-enrichment, virustotal, llm-as-judge, mitre-caldera]
faces: ai-for-security
bibtex_key: "tellache2025rag"
---

# RAG for CTI-enriched incident response (2508.10677)

## Summary

The paper builds a RAG pipeline that enriches a SIEM alert with threat intelligence and then drafts an incident
response plan. Retrieval is hybrid: IOCs are parsed and looked up through the VirusTotal API, then an LLM rewrites the
alert so it can be matched by similarity search against a vector store of public APT reports. GPT-4o generates the
response plan. Evaluation used 100 real alerts from the authors' company SIEM and 10 alerts from attacks emulated with
MITRE Caldera. Other LLMs scored answer relevance, context relevance and groundedness on a 1-5 scale, and one in-house
expert scored the 10 simulated alerts.

## Key points

- Pipeline (§II): IOC parser, VirusTotal lookups (domains, hashes, IPs, URLs), LLM-augmented alert, cosine-similarity
  search over a Chroma vector store of vx-underground APT reports (PyMuPDF extraction), GPT-4o generation.
- New CTI can be added by embedding new reports, without fine-tuning (§I, §II).
- Real-world set: 100 alerts randomly sampled from the authors' LogPoint SIEM between 10 August and 8 September 2024
  (§III-A).
- Simulated set: 10 alerts from Caldera emulations (for example Advanced Thief, Stowaway, Super Spy) on Windows and
  Linux VMs with ELK and Elastic Defend (Table I).
- Automated judges: Mistral-large-2407, Llama-3.1-70B-Instruct, Llama-3.2-3B-Instruct, each scoring 1-5 (§III-B).
- Real alerts (Table II): mean answer relevance 4.97 (Mistral-large), 4.95 (Llama-70B), 4.26 (Llama-3B); groundedness
  4.53, 4.51, 4.19; combined context relevance only 3.15, 3.62, 3.35. The authors attribute the low context relevance
  to false-positive alerts and IOCs unknown to VirusTotal.
- Expert evaluation of the 10 simulated alerts by one in-house expert (Table IV): answer relevance 4.20, context
  relevance 4.10, groundedness 4.10.
- The authors list robustness against adversarial attacks as future work (§IV).

## Limitations

- Small samples: 100 real alerts with no ground truth on response quality, and 10 simulated alerts reviewed by a
  single expert.
- No baseline (for example, LLM without retrieval, or analyst-written plans) and no task-outcome metric such as time to
  respond or correctness of containment.
- Relies on LLM-as-judge scores. No code or data release is mentioned.
- Not peer-reviewed as far as the arXiv page shows. Industry co-authors evaluated on their own company's SIEM.

## Where it applies in this repo

- [Threat intelligence](../../ai-for-security/patterns/threat-intelligence.md)
- [Incident response](../../ai-for-security/patterns/incident-response.md)
- [Alert triage](../../ai-for-security/patterns/alert-triage.md)
- [RAG and context](../../foundations/rag-and-context.md)
- [Memory and context poisoning](../../securing-ai/vulnerabilities/memory-and-context-poisoning.md)
- [Metrics](../../ai-for-security/evaluation/metrics.md)

## BibTeX key

`tellache2025rag`
