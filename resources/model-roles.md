# Practical model roles

[Home](../README.md) · [Model library](models.md) · [Storage comparisons](../benchmarks/model-storage.md)

Different models serve different jobs. These are documented roles and research candidates, not a head-to-head quality benchmark.

| Model | Task | Recorded storage | Evidence |
| --- | --- | --- | --- |
| [Qwen3.5 9B](https://ollama.com/library/qwen3.5:9b) Q4_K_M | Music writing: lyrics, structure and creative briefs | 6.10 GiB (local writer variant) | Personally used; song-generation writing integration passed |
| [OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1) | OCR and screenshot-to-text extraction | 48,255,999 bytes (22-file archive) | Acquisition integrity reported; exact deployed OCR runtime identity pending |
| [Qwen3-Coder 30B](https://ollama.com/library/qwen3-coder:30b) | Coding and agent research | ~18 GB (dated Ollama display) | Prior OpenCode default; not a universal coding benchmark winner |
| [BGE-M3](https://huggingface.co/BAAI/bge-m3) Q4_K_M | Document embeddings and retrieval | ~0.41 GiB standalone | Embedding API tested |

Qwen3.5 9B is the confirmed music writer, running locally through Ollama with a 16K profile. It is distinct from the YuE2 and MiniMax models that generate audio. OCRia is a specialized OCR model, not a general-purpose lyric writer or troubleshooting reasoner. Extracted screenshot text can be supplied to a language model for Markdown organization and troubleshooting; automatic reasoning over that text is a separate capability.

See [Screenshot intelligence](../showcases/screenshot-intelligence.md) and [Music production](../blueprints/music-production.md).
