# Hybrid CPU/GPU inference research

[Home](../README.md) · [Storage inventory](../benchmarks/local-llm-inventory.md)

Two experimental approaches were identified for extending local inference beyond dedicated GPU memory: MoE expert offloading and speculative decoding. Neither speedup has been independently reproduced in this project.

```mermaid
flowchart LR
    U[Prompt] --> T[Target model]
    C[CPU and system RAM] -. expert offload .-> T
    D[Compatible draft model] -. speculative tokens .-> T
    T --> G[GPU computation]
    G --> O[Validated output]
```

| Experiment | Measure |
| --- | --- |
| Baseline | Prompt processing, decode speed, time to first token, memory |
| MoE CPU expert offload | Placement, throughput, RAM and GPU usage |
| Speculative decoding | Draft acceptance rate, total latency and memory |
| Combined mode | Only after independent benefit is demonstrated |

Keep model, context, sampling and workloads comparable. Validate compatibility with the actual inference engine and model architecture. System RAM is not equivalent to VRAM; extra offload can slow inference.

Research references: [llama.cpp](https://github.com/ggml-org/llama.cpp), [XDA local inference article](https://www.xda-developers.com/you-dont-need-more-vram-to-run-large-local-models-you-just-need-the-right-settings/). Article measurements are external examples, not UAI benchmarks.
