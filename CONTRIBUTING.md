# Contributing

Thanks for helping. The handbook is only as useful as its evidence trail, so every contribution
follows the same rules.

## Ground rules

1. **English only.** File and folder names in lowercase ASCII kebab-case.
2. **Never invent a source, URL, ID, figure or quote.** Open the source before writing about it.
3. **Paraphrase.** Quotes only when exact wording matters, under 15 words, at most one per source.
4. **Every synthesis claim links to a source card** in [`references/`](references/README.md).
5. **No employer or personal data**: no company names from your own work, internal hostnames,
   ticket keys, secrets, customer data or PII. Cases are anonymized ("a Brazilian fintech").
6. **Tool-agnostic first.** Tools are examples inside pages, never folder names.
7. **Plain GitHub-flavored Markdown**, relative links, Mermaid for diagrams.

## Add a source card

1. Open the source and read it.
2. Copy [`templates/source-card.md`](templates/source-card.md) into the right folder:
   `references/standards/`, `papers/`, `industry/` or `tools/`. Name the file after the source in
   kebab-case (for arXiv papers, end with the ID, e.g. `cybersoceval-2509-20166.md`).
3. Fill the frontmatter. Pick the evidence level with [evidence levels](method/evidence-levels.md).
   If you could not open the source, set `status: unverified` and start the body with
   `TODO: verify`.
4. Add a row to [`references/README.md`](references/README.md) and an entry to
   [`references/bibliography.bib`](references/bibliography.bib) using the card's `bibtex_key`.

## Add or extend a page

1. Start from the matching template in [`templates/`](templates/README.md).
2. Link every claim to a verified card of level D or better.
3. Keep the cross-links: pattern pages need **Securing this agent** (at least two vulnerability
   pages plus controls); vulnerability pages need **Impact in SecOps** (at least one pattern).
4. List the page in its folder's `README.md`.

## Add a lab

Use [`templates/lab.md`](templates/lab.md). Synthetic data only, pinned versions, reproducible from
the README alone. Code is MIT ([LICENSE-CODE](LICENSE-CODE)).

## Add a decision

Use [`templates/decision-record.md`](templates/decision-record.md) in [`decisions/`](decisions/README.md),
numbered `NNNN-short-title.md`.

## Review

Every pull request is reviewed against the [review checklist](method/review-checklist.md). CI runs
markdownlint and a link check (lychee) on each pull request. Run them locally with:

```bash
npx markdownlint-cli2 "**/*.md"
lychee --offline --no-progress "**/*.md"
```

## License of contributions

By contributing you agree that content is licensed under [CC BY 4.0](LICENSE) and code under
[MIT](LICENSE-CODE).
