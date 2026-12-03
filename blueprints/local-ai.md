# Local AI and agents blueprint

[Back to collection](../README.md)

A reference architecture for exploring local models with agent tools. Local Ollama inference has been used; the complete multi-agent architecture below is illustrative.

```mermaid
flowchart LR
    A[User] --> B[Agent or chat UI]
    B --> C[Local inference API]
    C --> D[Language model]
    B -. optional .-> E[MCP tools]
    B -. optional .-> F[Local knowledge and memory]
```

Explore [Ollama](https://github.com/ollama/ollama), [llama.cpp](https://github.com/ggml-org/llama.cpp), [Open WebUI](https://github.com/open-webui/open-webui), [Goose](https://github.com/aaif-goose/goose), [Hermes Agent](https://github.com/NousResearch/hermes-agent) and the [MCP specification](https://modelcontextprotocol.io/).

Start with a supported model and verify actual inference before introducing tool access, memory or automation. Check license, permissions, hardware and security independently. Avoid exposing local inference or agent endpoints unnecessarily.

[Model directory](../resources/models.md) · [Weight size comparison](../benchmarks/model-storage.md)
