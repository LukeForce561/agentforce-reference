# agentforce-reference

A reference implementation for production-grade Agentforce design:
a partner architecture review assistant that scores an Agentforce design
against a production-readiness checklist — agent design, retrieval,
guardrails, observability, cost, security.

## Why this exists

Partner teams ship agents that demo well and break in production:
wrong subagent routed, ungrounded answers, silent credit burn.
This repo packages the review discipline as a working agent,
an evaluation harness, and a cost model — patterns a partner
team can fork.

## Architecture (placeholder, fills in during the build)

- Agentforce Builder agent, 3 subagents, Flow + Apex invocable actions
- Agent Script hybrid reasoning: deterministic checks (`->`) for rules,
  scoring, and data fetches; prompt reasoning (`|`) only for narrative findings
- Grounding: Agentforce Data Library over architecture guidance,
  retriever with metadata filters, citations on every finding
- Guardrails: running-user permissions, action allowlist,
  human escalation, confirmation before writes
- Evaluation: Testing Center + `sf agent test` YAML spec in source control,
  junit results in CI
- Cost: Flex Credits model at 1k / 10k / 100k conversations

See [docs/architecture.md](docs/architecture.md) for the diagram.

## Status

Building in public, Dec 2026. Working agent, eval harness with
before/after pass rates, and a one-page production-readiness
scorecard land here as they are finished.
