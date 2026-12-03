# Agent engineering and qualification

[Home](../README.md) · [Goose laboratory](../blueprints/goose-lab.md)

## OpenCode and llama.cpp

[OpenCode](https://opencode.ai/) with [llama.cpp](https://github.com/ggml-org/llama.cpp) and [Ollama](https://github.com/ollama/ollama) was explored for local coding and IT agents.

| Evidence checkpoint | Result | Scope |
| --- | --- | --- |
| October 29 supervised native read | Passed | Completed tool event, correct fixture answer, unchanged fixture hash |
| October 30 structured API model probes | 11 successful model/context combinations across 7 completion models | Not proof of native OpenCode tool execution |
| Later native reads | Mixed | Some timeouts, tool reads without final answer, and incorrect alias configuration |
| Selected agent profiles | 10 basic read-and-response tests passed | Not production readiness or permission enforcement |
| Model comparison session exports | 12 verified JSON exports | Not 12 model benchmark wins |

A supervised read succeeded at 8192 context. Later tests exposed harness defects including answer leakage, weak timeout enforcement and missing process exit status. A test with a disclosed expected answer cannot establish grounded accuracy. Tool completion and final response are distinct gates.

```mermaid
flowchart LR
    A[Fixed fixture] --> B[Agent request]
    B --> C[Native tool event]
    C --> D[Grounded final answer]
    D --> E[Check unchanged fixture]
    E --> F[Review evidence]
```

## Reusable evaluation checklist

- Pin model, quantization, runtime and context.
- Keep the expected answer out of the prompt.
- Require actual tool event evidence; measure final response separately.
- Use explicit time budgets and verify process completion.
- Test permission denial separately before granting writes.
- Record failures and limitations, not just successful runs.

References: [OpenCode agents](https://opencode.ai/docs/agents/), [skills](https://opencode.ai/docs/skills/), [MCP](https://modelcontextprotocol.io/).
