# Architecture

Placeholder — fills in during the build. Diagram first, decisions as they are made.

```mermaid
flowchart LR
    U[Partner architect] --> A[Review agent]
    A --> R[Agent Router]
    R --> S1[Design review subagent]
    R --> S2[Cost review subagent]
    R --> S3[Guardrails subagent]
    S1 --> DL[(Data Library: architecture guidance)]
    S1 --> SC[Deterministic scoring - Agent Script]
    S2 --> CM[Flex Credits cost model]
    A --> EV[Eval harness: Testing Center + sf agent test]
```

## Decisions to record here

- [ ] Subagent boundaries: what each subagent owns, what it must never do
- [ ] Deterministic vs prompt reasoning split (Agent Script `->` vs `|`)
- [ ] Grounding source, retriever filters, citation format
- [ ] Guardrails: permissions, action allowlist, escalation, write confirmation
- [ ] Eval spec: cases, pass bar, CI gate
- [ ] Cost model assumptions: credits per conversation at 1k / 10k / 100k
