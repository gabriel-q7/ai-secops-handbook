---
title: "Wazuh: open-source security platform (unified XDR and SIEM)"
authors: ["Wazuh Inc."]
publisher: "Wazuh Inc. (GitHub, wazuh.com)"
year: 2026
date_published: "2026-12-15"
version: "v5.0.0"
url: "https://github.com/wazuh/wazuh"
doi_or_id: "n/a"
type: tool
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [siem, xdr, open-source, lab-platform, threat-hunting, local-llm]
faces: ai-for-security
bibtex_key: "wazuh2026wazuh"
---

# Wazuh

## Summary

Wazuh is a free, open-source security platform for threat prevention, detection and response that
covers endpoints and cloud workloads; it describes itself as unified XDR and SIEM. It has an
endpoint agent, a manager that analyses agent data, an indexer and a web dashboard, and it can be
self-hosted or used as a managed cloud service. Wazuh's own blog shows proof-of-concept setups where
a locally hosted LLM agent queries Wazuh data for threat hunting through dedicated read-only
accounts. This makes it a practical, no-licence-cost platform for labs in this repository.

## Key points

- Licence: mostly GPLv2; the analysis engine (`src/engine/`) is AGPLv3-or-later and some shared
  libraries are dual GPLv2 or AGPLv3 (per the repository LICENSE file at access).
- Primary language per GitHub: C++ (with C and Python). Maintainer: Wazuh Inc.; based on OSSEC.
- Latest release v5.0.0, published 2026-12-15; the website announces Wazuh 5.0.
- Capabilities: intrusion detection, log analysis, file integrity monitoring, vulnerability
  detection, configuration assessment, active response, compliance (PCI DSS, GDPR and others),
  cloud and container security.
- Integrations: AWS, Azure, Google Cloud, Docker, syslog; website lists VirusTotal, TheHive and
  PagerDuty.
- Wazuh blog "Threat hunting with Agentic AI and Wazuh" (2026-06-04, Wazuh 4.14.5,
  <https://wazuh.com/blog/threat-hunting-with-agentic-ai/>): a PoC agent on a local Qwen3 model via
  Ollama uses two dedicated read-only accounts (server API read on agents, FIM and inventory;
  indexer search on `wazuh-alerts-*`), asks the analyst to confirm each query before it runs, and
  keeps response decisions with the analyst. The post calls the code a PoC and reports no accuracy
  results.

## Limitations

- No native LLM features are documented in the core repository or homepage; AI use is via
  integrations and blog PoCs.
- The agentic PoC disables TLS verification and binds its UI to all interfaces without documented
  authentication; it is not production-ready.
- Mixed GPL/AGPL licensing matters if a team modifies and redistributes the engine.

## Where it applies in this repo

- [../../labs/README.md](../../labs/README.md)
- [../../ai-for-security/patterns/threat-hunting.md](../../ai-for-security/patterns/threat-hunting.md)
- [../../ai-for-security/patterns/alert-triage.md](../../ai-for-security/patterns/alert-triage.md)
- [../../securing-ai/controls/least-privilege-and-identity.md](../../securing-ai/controls/least-privilege-and-identity.md)
- [../../getting-started/04-build-your-first-agent.md](../../getting-started/04-build-your-first-agent.md)

## BibTeX key

`wazuh2026wazuh`
