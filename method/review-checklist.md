# Review checklist

Use this checklist on every pull request. A reviewer ticks each box or explains why it does not
apply.

## Every page

- [ ] English only; file and folder names in lowercase ASCII kebab-case.
- [ ] Relative links only; every link resolves (CI runs lychee).
- [ ] markdownlint passes (CI).
- [ ] No employer data: no company names of the author's employer, internal hostnames, ticket keys,
      customer data, secrets, prompts containing secrets or PII.
- [ ] No quote over 15 words; at most one quote per source.
- [ ] The page is listed in its folder's `README.md` (no orphan pages).

## Source cards (`references/`)

- [ ] Frontmatter complete, following [`templates/source-card.md`](../templates/source-card.md).
- [ ] `evidence_level` set using [evidence levels](evidence-levels.md).
- [ ] `status: verified` only if the author opened the source; otherwise `unverified` plus a
      `TODO: verify` line.
- [ ] `date_accessed` set; URL is the canonical one actually opened.
- [ ] Summary paraphrased, 3-5 sentences; Limitations not empty.
- [ ] Entry added to [`references/README.md`](../references/README.md) and
      [`bibliography.bib`](../references/bibliography.bib).

## Synthesis pages (patterns, vulnerabilities, controls, foundations, crosswalks)

- [ ] Every claim links to a source card.
- [ ] No claim rests on an `unverified` or level-E card.
- [ ] Framework IDs (OWASP, ATLAS, NIST) are only those confirmed in a verified card.
- [ ] Pattern pages have a **Securing this agent** section linking at least two vulnerability pages
      and the relevant controls.
- [ ] Vulnerability pages have an **Impact in SecOps** section linking at least one pattern.
- [ ] Tools appear only as examples inside a page, never as folder names.

## Getting-started pages

- [ ] Readable on their own (no theory page needed to act).
- [ ] Under about 800 words.
- [ ] End with a checklist and a **Go deeper** section.

## Case studies and labs

- [ ] Case studies anonymized ("a Brazilian fintech"); no detail beyond what the author approved.
- [ ] Labs use synthetic data only, pinned versions, and are reproducible from the README.
