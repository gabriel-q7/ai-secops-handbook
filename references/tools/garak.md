---
title: "garak: the LLM vulnerability scanner (Generative AI Red-teaming and Assessment Kit)"
authors: ["NVIDIA", "Leon Derczynski", "Erick Galinkin", "Jeffrey Martin", "Subho Majumdar", "Nanna Inie"]
publisher: "NVIDIA (GitHub)"
year: 2026
date_published: "2026-12-04"
version: "v0.18.0"
url: "https://github.com/NVIDIA/garak"
doi_or_id: "arXiv:2406.11036 (companion paper)"
type: tool
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [red-teaming, llm-scanner, prompt-injection, jailbreak, data-leakage, open-source]
faces: securing-ai
bibtex_key: "nvidia2026garak"
---

# garak

## Summary

garak is NVIDIA's open-source command-line scanner that probes an LLM or LLM application for
failure modes, similar in spirit to a network vulnerability scanner. Probes send adversarial
inputs, detectors judge each response, and a report summarises failure rates. It supports local
models, most commercial model APIs and generic REST or WebSocket endpoints, so it can target an
in-house security assistant as well as a raw model. A SecOps team would use it to baseline a model
or agent before deployment and rerun it after model or prompt changes.

## Key points

- License Apache-2.0; written in Python; maintained in the NVIDIA GitHub organisation (contact
  address at NVIDIA; copyright line names Leon Derczynski).
- Latest release v0.18.0, published 2026-12-04; that release changed the default active probes
  toward technique- and intent-based probes and added a reporting taxonomy.
- README states more than 190 probes, grouped as jailbreaks, prompt injection, data leakage,
  harmful content, misinformation/hallucination, attacks on downstream systems, and agents and
  multimodal.
- Probe modules at access include, for example, `promptinject`, `latentinjection`, `web_injection`,
  `pdf_injection`, `dan`, `tap`, `goat`, `encoding`, `smuggling`, `leakreplay`,
  `sysprompt_extraction`, `packagehallucination`, `malwaregen`, `exploitation`, `agent_breaker`.
- Generators: Hugging Face, Ollama, llama.cpp (gguf), OpenAI and compatible APIs, Anthropic, Azure
  OpenAI, AWS Bedrock, Cohere, Groq, Mistral, NVIDIA NIM, watsonx, Replicate, LiteLLM, LangChain,
  NeMo Guardrails, REST and WebSocket endpoints, Python functions.
- Detectors are a plugin type; each probe names primary and extended detectors.
- Companion paper: Derczynski et al., "garak: A Framework for Security Probing Large Language
  Models", arXiv:2406.11036 (2024).

## Limitations

- A scanner measures known attack families; passing it does not show an agent is safe against
  novel or application-specific attacks.
- The default probe set changed in v0.18.0, so results across versions are not directly comparable.
- No built-in CI action is documented in the README (the project's own GitHub Actions only test the
  tool); CI use means scripting the CLI.

## Where it applies in this repo

- [../../securing-ai/testing/red-teaming-tools.md](../../securing-ai/testing/red-teaming-tools.md)
- [../../securing-ai/testing/README.md](../../securing-ai/testing/README.md)
- [../../securing-ai/vulnerabilities/prompt-injection-direct.md](../../securing-ai/vulnerabilities/prompt-injection-direct.md)
- [../../securing-ai/vulnerabilities/prompt-injection-indirect.md](../../securing-ai/vulnerabilities/prompt-injection-indirect.md)
- [../../securing-ai/vulnerabilities/sensitive-data-leakage.md](../../securing-ai/vulnerabilities/sensitive-data-leakage.md)
- [../../labs/README.md](../../labs/README.md)

## BibTeX key

`nvidia2026garak`
