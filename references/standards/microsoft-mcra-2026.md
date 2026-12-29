---
title: "Microsoft Cybersecurity Reference Architectures (MCRA)"
authors: ["Mark Simos", "Microsoft"]
publisher: "Microsoft (Microsoft Security Blog, Tech Community)"
year: 2026
date_published: "2026-12"
version: "December 2026 release (blog post v1.0)"
url: "https://techcommunity.microsoft.com/blog/microsoft-security-blog/microsoft-cybersecurity-reference-architectures-mcra/4581591"
doi_or_id: "n/a"
type: standard
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [reference-architecture, microsoft, zero-trust, secops, agent-governance, human-agent-operating-model]
faces: both
bibtex_key: "microsoft2026mcra"
---

# Microsoft MCRA (December 2026 AI update)

## Summary

Blog announcement of the December 2026 release of the Microsoft Cybersecurity Reference Architectures, a slide
deck of architecture diagrams and notes that links security strategy to capabilities and implementation under
Zero Trust. The update frames AI in three ways: faster attacks, new AI risks and governance needs, and new
defender capabilities from agents. It adds agent governance, Zero Trust views for AI applications and agents,
and a set of operating-model rules for splitting work between people, agents and automation. The deck itself
(aka.ms/mcra) was not opened; this card covers what the announcement states.

## Key points

- MCRA is part of the Microsoft Security Adoption Framework and contains vendor-neutral models plus mappings to
  Microsoft products.
- Strategy-to-architecture views cover identity, data, applications, infrastructure, SecOps, AI and agent
  governance.
- Slide 25 "People, agents, and automation": operating-model rules about which tasks can be delegated, where
  human judgment remains essential, and how accountability is kept; Microsoft asks for feedback on them.
- Slides 30, 32-37, 48: updated Open Group Zero Trust reference models applied to AI apps, models, agents,
  identities and access paths.
- Slide 53: updated Open Group reference on security roles, responsibilities and accountabilities.
- Slide 56 (main diagram) treats AI as an asset monitored by SecOps, and adds agents for defenders and an agent
  lifecycle governance product.
- Slide 95: integrated SOC architecture combining XDR, SIEM, a security data lake and AI assistants/agents.
- Slide 20: Security Rapid Modernization Plan (RaMP) with 10 prioritized actions.
- Also listed: expanded guidance on agent identities, permissions and attack surfaces; refreshed data security
  architecture for AI apps and agents.

## Limitations

- Vendor framework; implementation mappings are Microsoft products.
- Only the announcement was read; slide-level content and the exact operating-model rules were not verified.
- No autonomy scale or formal approval model is described in the announcement.
- No empirical evaluation.

## Where it applies in this repo

- [Layered AI SOC](../../ai-for-security/architectures/layered-ai-soc.md)
- [Human in the loop](../../securing-ai/controls/human-in-the-loop.md)
- [Least privilege and identity](../../securing-ai/controls/least-privilege-and-identity.md)
- [Identity and privilege abuse](../../securing-ai/vulnerabilities/identity-and-privilege-abuse.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)

## BibTeX key

`microsoft2026mcra`
