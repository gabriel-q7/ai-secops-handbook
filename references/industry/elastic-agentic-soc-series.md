---
title: "Inside Elastic InfoSec's Agentic SOC (parts 1-3), with related Customer Zero posts on HackerOne report triage and auditing AI coding agent tool calls"
authors: ["Aaron Jewitt", "Ioannis Kakavas", "Wieger van der Meulen"]
publisher: "Elastic Security Labs"
year: 2026
date_published: "2026-07-02"
version: "n/a"
url: "https://www.elastic.co/security-labs/alert-triage-agentic-soc-elastic-workflows"
doi_or_id: "n/a"
type: industry
evidence_level: D
status: verified
date_accessed: "2026-12-29"
tags: [agentic-soc, alert-triage, workflow-orchestration, token-cost, bug-bounty-triage, agent-audit-logging, customer-zero]
faces: both
bibtex_key: "elastic2026agenticsoc"
---

# Elastic InfoSec agentic SOC series

## Summary

Elastic's internal security team ("Customer Zero") describes in three posts how it runs LLM agents
in production for alert triage. A deterministic workflow, not an agent, orchestrates the pipeline:
query-based checks and enrichment run first, and LLM agents only see alerts that queries could not
resolve. Part 2 compares a single skills-based agent with a set of narrow specialized agents and
reports token and dollar costs. Part 3 describes a method to cut the number of LLM calls per
investigation. Two related posts in the same program cover agent-based triage of HackerOne
bug-bounty reports (with a detailed sandboxing and prompt-injection containment design) and
fleet-wide audit logging of AI coding agent tool calls. All four sources were opened; their numbers
are self-reported.

Parts and related posts (all opened 2026-12-29):

- Part 1 (2026-07-02, A. Jewitt): "Inside Elastic InfoSec's agentic SOC: cutting alert triage from
  30 minutes to under 3",
  <https://www.elastic.co/security-labs/alert-triage-agentic-soc-elastic-workflows>
- Part 2 (2026-07-24, A. Jewitt): "When to inline your agent's skills for a 5x cost reduction",
  <https://www.elastic.co/security-labs/agentic-soc-token-budget-architecture>
- Part 3 (2026-07-27, A. Jewitt): "How we cut AI agent LLM calls by 60%",
  <https://www.elastic.co/security-labs/ai-agent-optimization-production-scale>
- Related (2026-08-04, I. Kakavas): "Agents vs. agents: how we triage HackerOne reports for $2 each,
  85% as well as a human",
  <https://www.elastic.co/security-labs/ai-vulnerability-triage-bug-bounty-hackerone>
- Related (2026-08-11, W. van der Meulen): "13 million tool calls: auditing every AI coding agent
  action with Elastic Agent",
  <https://www.elastic.co/security-labs/ai-coding-agent-audit-cursor-hooks>

## Key points

Part 1, alert triage pipeline:

- An Elastic Workflow is the orchestrator. Rule tags (for example `Triage: Workstation`) select
  which deterministic checks run; ES|QL queries (up to 16 for IP-based sources) close clear false
  positives; enrichment from more than 20 data sources is written into one shared context note.
- An Initial Triage agent returns a structured verdict; high-confidence false positives are closed
  with a timeline note. Surviving alerts get a case, and routing on ECS fields (`agent.type`,
  `host.os.type`, `event.dataset`) dispatches only the relevant of 11 specialized domain agents
  (macOS, Windows, Linux, AWS CloudTrail, Okta, Azure, GCP, and others).
- A Final Review agent with no query tools writes the verdict from the case contents only.
  High-confidence false positives are closed; high-confidence true positives get a severity raise
  and a Slack or PagerDuty page.
- Stated principle: a check a query can resolve should be a query, not an LLM call. A workflow is
  preferred over an agent as orchestrator because it is deterministic, fast and uses no tokens.
- Specialized agents report facts only; the Final Review agent makes the call.
- Reported results: a manual investigation of about 30 minutes now completes in under 3 minutes;
  Initial Triage usually finishes within a minute and averages about 50k tokens, against 500k or
  more for a general-purpose agent. No accuracy or closure-rate figures are given.
- Automated closures leave a tagged, searchable audit trail; there is no human approval gate before
  an automated closure. Inference goes only to providers with zero data retention.

Part 2, architecture and cost:

- Compares one agent with a thin prompt and 14 on-demand skills against the Part 1 workflow of
  specialized agents with methodology written into their prompts.
- Data set: 36,822 Agent Builder conversations (production and QA), about 8 billion tokens, about
  99.3% on one model. Specialized-route totals are sums of per-agent medians; two routes were also
  compared on matched live runs of the same alert.
- Tokens per investigation: Windows endpoint route about 113k (specialized) vs about 649k (single
  agent), 5.7x; Higher-Order threshold route about 243k vs about 722k, about 3.0x. Cost per
  investigation: $0.69 vs $3.42 and $1.48 vs $3.82.
- macOS matched test on 4 alerts: inline methodology used 4 LLM calls, about 43k tokens, $0.23 and
  41 s, and traced process ancestry in 4 of 4 runs; skill delegation used 12 calls, about 347k
  tokens, $1.65 and 148 s, and traced ancestry in 2 of 4. The author calls the ratios directionally
  correct, not precise.
- The number of LLM calls, not prompt size, best predicted total tokens, because each call carries
  the growing conversation history.
- Recommendation: specialized agents for high-volume repeatable triage; a single skills-based agent
  for analyst-led exploratory investigation.

Part 3, LLM call reduction:

- Baseline: agents used up to 19 LLM calls for work that needed 8; after changes the same workload
  took 7-9 calls. A forensics agent with a written budget of "5-10 rounds, hard cap 12" actually took
  14-19 calls; a named ordered stopping checklist brought it to 7-9.
- Method: measure baseline, capture representative conversations, analyse traces, revise and verify,
  monitor for drift (suggested alerts: tokens more than 20% over baseline, 2-3x run-to-run variance).
- Lesson: textual budgets do not stop agents; an explicit ordered step list ending in a verdict does.

Related: HackerOne report triage (bug-bounty / AppSec):

- Two phases on ephemeral cloud VMs: analysis (no code execution, then a separate adversarial review)
  and, only when recommended, reproduction in a sandboxed container. Workflows handle VM lifecycle,
  concurrency, posting internal comments and routing. A human makes the final call on every report;
  an adversarial disagreement halts the pipeline and routes to a human.
- Reported: about $2 per typical report; 85% agreement with human decisions on 764 known-outcome
  reports (retrospective); calibration over 3,300+ historical reports raised accuracy from 75% to 84%
  and precision from 52% to 68% on a 300-report sample.
- Prompt-injection containment: the agent cannot act externally, the platform API token stays in the
  orchestrator, skills are baked into an immutable image, egress goes through a proxy, the tester has
  no internet, runs non-root with 512 MB RAM, 1 CPU and a 5-minute timeout, and VMs self-destruct
  after 30 minutes.
- Stated weakness: early versions adopted the report's own framing without independent checks in
  over 30% of analyses.

Related: auditing AI coding agent actions:

- Cursor hooks log each agent action (shell, file read/edit, MCP call, sub-agent, session) as JSONL;
  the endpoint agent ships it to the SIEM. Hooks are sensor-only and fail open.
- Over two months: more than 13 million tool-call events from over 1,100 machines and nearly 900
  users; file reads outnumbered shell commands about 4 to 1; more than 300 distinct MCP servers were
  seen, 86% used by only one or two people.
- Only metadata is logged (no file contents, prompts or responses); field-level security limits
  access. Admin users can remove hooks, so the control is not tamper-proof.

## Limitations

- All performance, cost and accuracy numbers are self-reported by the vendor about its own
  products and internal team, with no independent reproduction; treat them as E-grade claims.
- Part 1 gives no accuracy, false-positive or closure-rate data; the 30-to-3-minute figure has no
  stated sample or method.
- Part 2 matched tests are tiny (4 alerts, one run each); Part 3 does not say how the 60% was
  computed or the sample used.
- The 85% agreement figure is retrospective, not production accuracy on new reports.
- The pipeline is built on Elastic's own commercial features (Workflows, Agent Builder, ES|QL).

## Where it applies in this repo

- [../../ai-for-security/patterns/alert-triage.md](../../ai-for-security/patterns/alert-triage.md)
- [../../ai-for-security/architectures/layered-ai-soc.md](../../ai-for-security/architectures/layered-ai-soc.md)
- [../../ai-for-security/patterns/appsec-review.md](../../ai-for-security/patterns/appsec-review.md)
- [../../ai-for-security/evaluation/metrics.md](../../ai-for-security/evaluation/metrics.md)
- [../../securing-ai/vulnerabilities/prompt-injection-indirect.md](../../securing-ai/vulnerabilities/prompt-injection-indirect.md)
- [../../securing-ai/vulnerabilities/unbounded-consumption.md](../../securing-ai/vulnerabilities/unbounded-consumption.md)
- [../../securing-ai/controls/sandboxing-and-isolation.md](../../securing-ai/controls/sandboxing-and-isolation.md)
- [../../securing-ai/controls/audit-logging.md](../../securing-ai/controls/audit-logging.md)
- [../../securing-ai/controls/human-in-the-loop.md](../../securing-ai/controls/human-in-the-loop.md)
- [../../getting-started/04-build-your-first-agent.md](../../getting-started/04-build-your-first-agent.md)
- [../../getting-started/05-measure-and-improve.md](../../getting-started/05-measure-and-improve.md)

## BibTeX key

`elastic2026agenticsoc`
