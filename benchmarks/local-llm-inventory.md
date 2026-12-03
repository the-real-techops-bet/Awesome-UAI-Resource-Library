# Local LLM laboratory — model and storage inventory

[Home](../README.md) · [Model library](../resources/models.md) · [Creative and general storage](model-storage.md)

Dated observations from October 7 and November 3, 2026. Not a live inventory. Ollama displayed decimal GB and standalone file audit used binary GiB; rounded values are not exact bytes. Roles are intended uses, not proven model rankings.

| Model / component | Ollama GB | Standalone GiB | Role |
| --- | ---: | ---: | --- |
| Gemma 3 27B Q5_K_M | 19 | 17.95 | General reasoning |
| Devstral Small 2 24B Q5_K_M | 16 | 15.61 | Coding |
| Qwen3.8 27B Heretic ARA Q4_K_M | 16 | 15.66 | Agent experiments |
| Qwen3-Coder 30B Q4_K_M | 18 | — | Coding; prior OpenCode default |
| Qwen3.5 27B Q4_K_M | 17 | — | Reasoning |
| Qwen3.5 9B | 6.6 | — | General / writing |
| Qwen3.5 4B Q4_K_M | 2.7 | 2.52 | Lightweight inference |
| Qwen3 1.7B | 1.4 | — | Small-model experiments |
| BGE-M3 Q4_K_M | — | 0.41 | Embeddings |
| Ternary Bonsai 2 27B PTQ1_0 | — | 5.54 | Low-bit research |
| Qwen Image 2.1 Turbo Abliterated Q5_K | — | 5.85 | Image generation |
| Qwen Image projector | — | 1.08 | Auxiliary |
| Gemma 3 projector | — | 0.80 | Auxiliary |
| Qwen3.8 projector | — | 0.59 | Auxiliary |

## Standalone model sizes

```mermaid
xychart-beta
    title "Selected standalone GGUF files (GiB)"
    x-axis ["Gemma 27B","Devstral 24B","Qwen Heretic","Bonsai 2","Qwen Image","Qwen 4B","BGE-M3"]
    y-axis "GiB" 0 --> 20
    bar [17.95,15.61,15.66,5.54,5.85,2.52,0.41]
```

## Storage findings

The November scan recorded 30 GGUF files with about 71.09 GiB of reported storage, including 19 small vocabulary/sample files and one incomplete 5.02 GiB Qwen artifact. The latter was rejected by the loader; do not use it as a model. It is not an additional healthy model.

Three complete source GGUFs (Gemma, Devstral and Qwen Heretic) were reported SHA-256 identical to their corresponding managed Ollama blobs: about **49.22 GiB** of potential duplicate content. This is not space actually reclaimed, and paths may be needed by other applications.

```mermaid
flowchart LR
    A[Standalone GGUF] --> B[SHA-256 and exact length]
    C[Managed Ollama blob] --> B
    B --> D{Exact match?}
    D -->|No| E[Keep separate]
    D -->|Yes| F[Check active references]
    F --> G[Plan verified copy or retention]
    G --> H[Explicit approval before removal]
```

## Candidate additions (not confirmed installed)

| Model | Estimated Ollama GB |
| --- | ---: |
| Ministral 3 8B | 6.0 |
| Qwen3 8B | 5.2 |
| Llama 3.1 8B | 4.9 |
| Qwen2.5-Coder 7B | 4.7 |
| Mistral 7B | 4.4 |
| Gemma 3 12B | 8.2 |

Rounded planning total: 33.4 GB before shared blobs or temporary overhead. Later records indicate additional tags but do not identify every model; no invented inventory or current total.

## Practical principles

Never sum all Ollama tags as unique physical disk usage. Record exact hashes, lengths, dependencies, quantization and source revision. Keep projectors separate from standalone text models. Do not delete managed blobs manually. Storage is not runtime memory.
