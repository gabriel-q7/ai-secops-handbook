---
title: "PyRIT: Python Risk Identification Tool for generative AI"
authors: ["Microsoft AI Red Team"]
publisher: "Microsoft (GitHub)"
year: 2026
date_published: "2026-11-18"
version: "v1.2.1"
url: "https://github.com/microsoft/PyRIT"
doi_or_id: "n/a"
type: tool
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [red-teaming, multi-turn-attacks, jailbreak, prompt-injection, open-source]
faces: securing-ai
bibtex_key: "microsoft2026pyrit"
---

# PyRIT

## Summary

PyRIT is Microsoft's open-source toolkit for finding security and safety weaknesses in generative
AI systems, built by the Microsoft AI Red Team. It offers a command-line scanner, a browser GUI and
a Python framework for custom attack workflows, with automated scans and adaptive multi-turn
attacks. The repository moved from `Azure/PyRIT` (archived, read-only since 2026-03-27) to
`microsoft/PyRIT`. A SecOps team would use it for deeper, scripted red-team exercises against an
internal agent, especially multi-turn attacks a single-prompt scanner misses.

## Key points

- License MIT; Python; maintained by the Microsoft AI Red Team with community contributors.
- Latest release v1.2.1, published 2026-11-18 (v1.2.0 on 2026-11-13).
- Interfaces: CLI scanner, browser GUI (CoPyRIT), Python framework.
- Targets: OpenAI, Anthropic, Azure OpenAI, Microsoft Foundry, Azure ML, Gemini, Vertex AI, Bedrock,
  Hugging Face, Ollama, Groq, OpenRouter, Cohere, GitHub Copilot, plus HTTP, WebSocket, Playwright
  browser automation and custom targets; optional LiteLLM adapter.
- Package modules at access include `converter`, `score`, `datasets`, `scenario`, `memory`,
  `prompt_target` and `executor`; multi-turn attack modules include `crescendo`, `pair`,
  `tree_of_attacks`, `red_teaming` and `chunked_request`.
- Preferred citation (CITATION.cff): Lutz et al., "PyRIT: Democratizing AI Red Teaming Through
  Open-Source Tooling" (report, linked as PDF from the README).

## Limitations

- A framework more than a turnkey scanner: getting value needs Python work and red-team skill.
- The README names no attack taxonomy; module names were read from the source tree.
- No documented CI action; pipeline use needs scripting.

## Where it applies in this repo

- [../../securing-ai/testing/red-teaming-tools.md](../../securing-ai/testing/red-teaming-tools.md)
- [../../securing-ai/testing/README.md](../../securing-ai/testing/README.md)
- [../../securing-ai/vulnerabilities/prompt-injection-direct.md](../../securing-ai/vulnerabilities/prompt-injection-direct.md)
- [../../securing-ai/vulnerabilities/prompt-injection-indirect.md](../../securing-ai/vulnerabilities/prompt-injection-indirect.md)

## BibTeX key

`microsoft2026pyrit`
