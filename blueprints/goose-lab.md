# Goose — model qualification laboratory

[Home](../README.md) · [Local model inventory](../benchmarks/local-llm-inventory.md) · [Agent qualification](../benchmarks/agent-qualification.md)

[Goose](https://github.com/aaif-goose/goose) is an agent framework explored as a supervisor for repeatable local model qualification. Our October 13 benchmark-watcher design is a proposal, not a deployed autonomous system.

```mermaid
flowchart TD
    A[Approved model intake] --> B[Validated benchmark job]
    B --> C[Goose supervision]
    C --> D[Fixed test battery]
    D --> E[Per-model evidence]
    E --> F[Role scorecard]
    F --> G[Human-reviewed assignment]
    G -. new experiment .-> B
```

| Test lane | Evaluation |
| --- | --- |
| General reasoning | Correctness and consistency |
| Coding | Working code and tests, not plausible prose |
| Structured output | JSON and schema validity |
| Tool use | Actual completed native tool event and grounded answer |
| Retrieval | Evidence-grounded answers, no invented sources |
| Efficiency | Load time, throughput, RAM, VRAM and timeouts |

Suggested roles include coordinator, coding specialist, lightweight reviewer, research assistant and embedding/retrieval worker. These are hypotheses to qualify, not an automatic model ranking.

A watcher may consume validated jobs, load one model at a time and save timestamped reports. It must not accept arbitrary shell text, delete models, grant itself permissions or modify production services. Human review decides role assignment.
