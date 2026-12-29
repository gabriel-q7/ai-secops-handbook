---
title: "GenAI Security Industry Framework Crosswalk"
authors: ["OWASP GenAI Security Project", "Emmanuel Guilherme Junior"]
publisher: "OWASP Foundation (OWASP GenAI Security Project)"
year: 2026
date_published: "2026-09-01"
version: "4.0.0 (2026-08-28; crosswalk version 2026-Q3)"
url: "https://genai.owasp.org/resource/genai-security-industry-framework-crosswalk/"
doi_or_id: "n/a"
type: standard
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [owasp, crosswalk, compliance-mapping, nist-ai-rmf, iso-42001, mitre-atlas, eu-ai-act, maestro, aisvs]
faces: both
bibtex_key: "owasp2026crosswalk"
---

# OWASP GenAI Security Industry Framework Crosswalk

## Summary

An open-source mapping from OWASP GenAI risk lists to controls in industry security, governance and
compliance frameworks, published as a resource page on 2026-09-01. It is maintained on GitHub
(GenAI-Security-Project/crosswalk, CC BY-SA 4.0) with a web view at genai-security-project.github.io/crosswalk/.
The resource page says it covers 51 GenAI vulnerabilities from four OWASP source lists, mapped to 25
frameworks, and is meant to show which controls address which risks and where coverage is missing. The
repository also ships machine-readable data, an npm package and evaluation profiles for open-source
red-teaming tools.

## Key points

- Four source lists: OWASP LLM Top 10 (2026), LLM01-LLM10; OWASP Agentic Top 10 (2026), ASI01-ASI10;
  OWASP GenAI Data Security Risks (2026), DSGAI01-DSGAI21; OWASP Agentic Skills Top 10 (2026),
  AST01-AST10.
- The README coverage matrix lists 21 frameworks: MITRE ATLAS, NIST AI RMF 1.0, EU AI Act, ISO/IEC
  27001:2022, NIST CSF 2.0, ISA/IEC 62443, CSA MAESTRO, ISO/IEC 42001:2023, CIS Controls v8.1, OWASP ASVS
  5.0.0, OWASP AISVS 1.01, SOC 2 TSC, PCI DSS v4.0, ENISA Multilayer Framework, OWASP SAMM v2.0, NIST SP
  800-82r3, AIUC-1, OWASP NHI Top 10, NIST SP 800-218A, FedRAMP and DORA. CoSAI and the EU AI Act Code of
  Practice have draft-only rows.
- Release 4.0.0 (2026-08-28) moved the LLM entries to the 2026 list, a breaking renumbering:
  LLM03→LLM04, LLM04→LLM05, LLM05→LLM10, LLM06→LLM03, LLM07→LLM08, LLM08→LLM09, LLM09→LLM07,
  LLM10→LLM06. LLM01 and LLM02 keep their numbers. The changelog warns that this is a permutation, not a
  shift.
- 4.0.0 also raised the severity of LLM03 (Excessive Agency, 2026 numbering) to Critical, and of LLM06 and
  LLM07 to High.
- Repository contents include per-list mapping folders, incident data, scripts, Garak/PyRIT/LAAF
  evaluation profiles and translations.

## Limitations

- Framework counts disagree: the resource page says 25, the README badges say 26, and the coverage matrix
  lists 21.
- Mappings are the maintainers' judgment, not endorsed by the framework owners.
- A single creator leads it, and it changes fast (versions 2.0.0 through 4.0.0 between March and August
  2026). Pin a version when citing.
- Uses 2026 LLM IDs, so citing alongside documents that use LLM:2025 IDs needs care.
- Not to be confused with the separate OWASP AIUC-1 crosswalk or a third-party npm package of a similar
  name.

## Where it applies in this repo

- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)
- [Threat landscape](../../securing-ai/threat-landscape.md)
- [Red-teaming tools](../../securing-ai/testing/red-teaming-tools.md)
- [Minimum security baseline](../../getting-started/03-minimum-security-baseline.md)

## BibTeX key

`owasp2026crosswalk`
