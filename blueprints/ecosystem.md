# Technology ecosystem

[Back to collection](../README.md)

A conceptual map of the technologies in this collection. Connections describe possible relationships, not a claim that every integration has been built or tested.

```mermaid
flowchart TD
    U[User and creative intent] --> A[Agents and orchestration]
    A --> T[MCP and skills]
    A --> M[Memory and retrieval]
    A --> L[Local inference]
    T --> L
    M --> L
    U --> C[Creative workflows]
    C --> P[ComfyUI and Plenio]
    P --> D[Ardour and audio production]
    L -. possible integration .-> V[Voice AI research]
    L -. possible integration .-> O[Document intelligence]
    I[Infrastructure: Git, model hubs, Windows and Linux] --- A
    I --- C
```

| Layer | Example resources |
| --- | --- |
| Agents | [Goose](https://github.com/aaif-goose/goose), [Hermes Agent](https://github.com/NousResearch/hermes-agent), [OpenHands](https://github.com/OpenHands/OpenHands) |
| Tools | [MCP](https://modelcontextprotocol.io/), [ICM Runtime](https://github.com/KakkoiDev/icm-runtime) |
| Memory | [Infinite Context Memory](https://github.com/rtk-ai/icm) |
| Inference | [Ollama](https://github.com/ollama/ollama), [llama.cpp](https://github.com/ggml-org/llama.cpp) |
| Creative media | [ComfyUI](https://github.com/Comfy-Org/ComfyUI), [Plenio](https://github.com/jplenio/Plenio-Music-Production-System), [Ardour](https://github.com/Ardour/ardour) |
| Voice research | [Dograh](https://github.com/dograh-hq/dograh) — collected, not personally used |
| Documents | [OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1) |

See the [hands-on showcase](../showcases/README.md) for experience rather than architectural possibilities.
