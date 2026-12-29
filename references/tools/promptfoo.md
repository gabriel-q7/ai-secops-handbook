---
title: "promptfoo: LLM evaluation and red-teaming CLI and library"
authors: ["promptfoo"]
publisher: "promptfoo (GitHub)"
year: 2026
date_published: "2026-12-13"
version: "0.128.0"
url: "https://github.com/promptfoo/promptfoo"
doi_or_id: "n/a"
type: tool
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [red-teaming, llm-evaluation, ci-cd, prompt-injection, excessive-agency, mcp, open-source]
faces: securing-ai
bibtex_key: "promptfoo2026promptfoo"
---

# promptfoo

## Summary

promptfoo is an open-source CLI and library for testing prompts, agents and RAG applications, with
a red-teaming mode that generates adversarial test cases from plugins (what to attack) and
strategies (how to deliver the attack). Tests are declared in config files and run from the command
line or in CI/CD, which makes it suited to regression testing an LLM application on every change.
The repository banner says the project is now part of OpenAI. A SecOps team would use it to gate
changes to an internal security agent (prompts, tools, model) in the pipeline.

## Key points

- License MIT; written in TypeScript (Node.js); latest release 0.128.0, published 2026-12-13;
  about 29k stars at access.
- Ownership: the GitHub repository states the project is now part of OpenAI; terms not described.
- Providers named include OpenAI, Anthropic, Azure, Bedrock, Ollama, Gemini and DeepSeek.
- CI/CD: declarative configs run from the CLI in pipelines; the repository also ships a code-scan
  GitHub Action that reviews pull requests for LLM-related security issues.
- Red-team plugins present in source at access include `indirectPromptInjection`, `excessiveAgency`,
  `mcp`, `toolDiscovery`, `pii`, `crossSessionLeak`, `dataExfil`, `promptExtraction`,
  `ragDocumentExfiltration`, `ragPoisoning`, `bola`, `bfla`, `rbac`, `ssrf`, `shellInjection`,
  `sqlInjection`, `hijacking`, `codingAgent`, and an agentic `memoryPoisoning` plugin.
- Strategies present in source include `crescendo`, `goat`, `hydra`, `iterative`, `bestOfN`, `gcg`,
  `likert`, `base64`, `rot13`, `leetspeak`, `homoglyph`, `multilingual`, `indirectWebPwn`, and a
  `promptInjections` library.
- The red-team docs page names prompt injection (direct and indirect), jailbreaking, PII leakage from
  training data or RAG context, tool-based risks such as SQL injection, hijacking, and exfiltration
  via markdown images as threat categories.

## Limitations

- Plugin and strategy names above come from the source tree, not from a curated docs list; check
  current docs before citing a specific plugin.
- Some features are in a commercial enterprise tier; the docs do not list which.
- Ownership change may affect roadmap and licensing in future releases.
- LLM-graded results depend on the grader model and can produce false positives and negatives.

## Where it applies in this repo

- [../../securing-ai/testing/red-teaming-tools.md](../../securing-ai/testing/red-teaming-tools.md)
- [../../securing-ai/testing/README.md](../../securing-ai/testing/README.md)
- [../../securing-ai/vulnerabilities/excessive-agency.md](../../securing-ai/vulnerabilities/excessive-agency.md)
- [../../securing-ai/vulnerabilities/tool-misuse.md](../../securing-ai/vulnerabilities/tool-misuse.md)
- [../../securing-ai/vulnerabilities/mcp-and-supply-chain.md](../../securing-ai/vulnerabilities/mcp-and-supply-chain.md)
- [../../getting-started/05-measure-and-improve.md](../../getting-started/05-measure-and-improve.md)

## BibTeX key

`promptfoo2026promptfoo`
