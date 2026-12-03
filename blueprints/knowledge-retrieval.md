# Knowledge, retrieval and local search

[Home](../README.md)

```mermaid
flowchart LR
    A[Documents] --> B[Parse and chunk]
    B --> C[Embedding model]
    C --> D[Retrieval index]
    Q[Question] --> D
    D --> E[Relevant evidence]
    E --> F[Local LLM answer]
```

- [BGE-M3](https://huggingface.co/BAAI/bge-m3) — local embedding API test passed.
- [Open WebUI](https://github.com/open-webui/open-webui) — chat and retrieval experiments; an earlier small-model test retrieved a source but failed to answer adequately.
- [OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1) — acquired OCR model; full downstream qualification pending.
- [SearXNG](https://github.com/searxng/searxng) — self-hosted search endpoint tested.
- [Infinite Context Memory](https://github.com/rtk-ai/icm) — memory research reference.

Retrieval success, model answer quality, attribution and native agent tool execution must be measured separately. The diagram is a reference architecture, not a claim that all components have been integrated.

## Screenshot-to-Markdown

See [the operational screenshot-processing showcase](../showcases/screenshot-intelligence.md). OCR text extraction, Markdown generation and LLM troubleshooting are distinct stages.
