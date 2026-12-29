---
title: "Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile (NIST SP 800-61r3)"
authors: ["Alex Nelson", "Sanjay Rekhi", "Murugiah Souppaya", "Karen Scarfone"]
publisher: "National Institute of Standards and Technology"
year: 2025
date_published: "2025-04"
version: "Revision 3"
url: "https://csrc.nist.gov/pubs/sp/800/61/r3/final"
doi_or_id: "10.6028/NIST.SP.800-61r3"
type: standard
evidence_level: A
status: verified
date_accessed: "2026-12-29"
tags: [nist, incident-response, csf-2-0, community-profile, soc, detection, recovery]
faces: ai-for-security
bibtex_key: "nelson2025sp80061r3"
---

# NIST SP 800-61r3: Incident response as a CSF 2.0 profile

## Summary

SP 800-61 Revision 3 (April 2025) replaces the 2012 Computer Security Incident Handling Guide (r2). Instead of
procedural how-to steps, it frames incident response as part of cybersecurity risk management and expresses its
guidance as a NIST CSF 2.0 Community Profile. All six CSF 2.0 Functions play a role: Govern, Identify and Protect
prepare for and reduce incidents; Detect, Respond and Recover handle them; the Identify Improvement category
(ID.IM) feeds lessons learned back continuously. Each CSF element gets a priority for incident response and,
where useful, recommendations, considerations and notes. It does not address AI specifically.

## Key points

- Supersedes SP 800-61r2 (August 2012) (Sec. 1.1). The scope changed: detailed procedures change too often for a
  static document, so r3 focuses on CSF 2.0 outcomes and points to online resources such as CPRT mappings.
- New life cycle model (Sec. 2.1, Fig. 2): Govern, Identify, Protect form the preparation layer (broader risk
  management, not incident response itself); Detect, Respond, Recover form the incident response layer;
  ID.IM (Improvement) sits between them, fed by lessons from all Functions at any time.
- Mapping from the old model (Table 1): Preparation maps to Govern, Identify (all categories), Protect; Detection
  and Analysis to Detect and ID.IM; Containment, Eradication and Recovery to Respond, Recover and ID.IM;
  Post-Incident Activity to ID.IM.
- Profile format (Sec. 3): Table 2 covers preparation and lessons learned (GV, ID, PR, ID.IM); Table 3 covers
  incident response (DE, RS, RC). Priority is High (core IR activity), Medium (directly supports) or Low
  (indirectly supports). Items are R (recommendation), C (consideration) or N (note), giving IDs such as
  GV.OC-03.R1.
- Detection (DE.AE-02): use tools such as SIEM and SOAR to monitor logs continuously, use current CTI in log
  analysis, and review manually what automation cannot cover; DE.AE-03 recommends central log collection and
  event correlation.
- Response: RS.MA covers triage, categorization, prioritization and escalation of incidents; RS.AN-03 asks to
  rebuild the sequence of events, identify the threats and actors involved, and find root causes; RS.MI
  (containment, eradication) notes that criteria and procedures make action selection faster.
- Recovery (RC.RP): verify the integrity of backups and restored assets, confirm essential services, and close
  with an after-action report (RC.RP-06).
- Roles (Sec. 2.2): IR depends on many internal and external parties, including leadership, incident handlers
  (on staff, outsourced SOC/MSSP, or cloud provider teams), legal and others. GV.RM-03.R1 asks that incident-related
  decisions be informed by other risk types (privacy, operational, safety, reputational, AI), not only cyber risk.

## Limitations

- Generic IR guidance; no AI-specific incident types, telemetry or playbooks. AI-specific overlays come from
  sources such as the CoSAI AI Incident Response Framework.
- Outcome-level recommendations; implementation detail lives in external resources that change over time.

## Where it applies in this repo

- [Incident response pattern](../../ai-for-security/patterns/incident-response.md)
- [Alert triage pattern](../../ai-for-security/patterns/alert-triage.md)
- [Incident response for AI](../../securing-ai/incident-response-for-ai.md)
- [Layered AI SOC](../../ai-for-security/architectures/layered-ai-soc.md)
- [Frameworks crosswalk](../../crosswalks/frameworks-crosswalk.md)
- [Case studies](../../case-studies/README.md)

## BibTeX key

`nelson2025sp80061r3`
