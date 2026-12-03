# Awesome UAI Resource Library

![Awesome UAI Resource Library](assets/banner.svg)

![GitHub directory](https://img.shields.io/badge/GitHub%20references-290-2463a5) ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-37-e5a900) ![Ollama](https://img.shields.io/badge/Ollama%20links-13-178574)

A personal curated collection of AI models, open-source tools, agents, creative software and practical technical research — from discovery to real-world use.

**[Browse all tools](resources/github.md) · [Browse models](resources/models.md) · [Model comparison](resources/model-roles.md) · [Hands-on projects](showcases/README.md)**

## Explore the library

| Area | Guides and resources |
| --- | --- |
| Local AI laboratory | [Inference architecture](blueprints/local-ai.md) · [Model inventory](benchmarks/local-llm-inventory.md) · [Model storage](benchmarks/model-storage.md) |
| Agent engineering | [Goose qualification design](blueprints/goose-lab.md) · [OpenCode testing](benchmarks/agent-qualification.md) · [Operations and governance](blueprints/agent-operations.md) |
| Knowledge and troubleshooting | [Retrieval and search](blueprints/knowledge-retrieval.md) · [Screenshot-to-Markdown](showcases/screenshot-intelligence.md) |
| Creative studio | [Music production](blueprints/music-production.md) · [Creative model components](benchmarks/model-storage.md) |
| Architecture and research | [Ecosystem map](blueprints/ecosystem.md) · [Hybrid CPU/GPU inference](blueprints/hybrid-inference.md) · [Research links](resources/research.md) |

## Practical model roles

| Model | Role | Evidence |
| --- | --- | --- |
| [Qwen3.5 9B Q4_K_M](https://ollama.com/library/qwen3.5:9b) | Local music writer, lyrics and creative direction | Personally used; 16K profile, 6.10 GiB |
| [Qwen3-Coder 30B](https://ollama.com/library/qwen3-coder:30b) | Coding and agent experiments | Previous OpenCode default |
| [BGE-M3](https://huggingface.co/BAAI/bge-m3) | Embeddings and retrieval | Embedding API tested |
| [OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1) | OCR research and screenshot text extraction | Archive acquired; deployed engine identity pending |

[Full comparison and evidence](resources/model-roles.md)

## From research to real projects

```mermaid
flowchart LR
    A[Local models] --> B[Agent engineering]
    A --> C[Creative studio]
    A --> D[Knowledge and retrieval]
    B --> E[OpenCode and Goose research]
    C --> F[Qwen writer / Plenio / Ardour]
    D --> G[OCR / Markdown / troubleshooting]
```

- **Music:** Qwen3.5 9B through Ollama, Plenio and ComfyUI for tracks and covers, and a working native Windows Ardour build.
- **Agents:** supervised OpenCode and llama.cpp native read-tool testing; Goose benchmark supervision remains a proposed workflow.
- **Documents:** working screenshot-to-Markdown utility, three successful OCR tests averaging about 1.61 seconds; separate OCRia acquisition.
- **Research:** Dograh and voice-agent workflows are collected for exploration, not personally used.

<details>
<summary>Featured tools by category</summary>

### Local AI and inference

- **[Ollama](https://github.com/ollama/ollama)** — Run local language models with an API and model manager.
- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** — Efficient GGUF inference on CPU and supported accelerators.
- **[Open WebUI](https://github.com/open-webui/open-webui)** — Self-hosted interface for language models.
- **[LlamaFactory](https://github.com/hiyouga/LlamaFactory)** — Training and fine-tuning toolkit for language models.

### Agents, skills and memory

- **[Goose](https://github.com/aaif-goose/goose)** — Extensible AI agent for coding and tool-driven tasks.
- **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** — Agent harness for tool-assisted workflows.
- **[OpenHands](https://github.com/OpenHands/OpenHands)** — Software development agent platform.
- **[Aider](https://github.com/Aider-AI/aider)** — Terminal-based AI pair programming.
- **[ICM Runtime](https://github.com/KakkoiDev/icm-runtime)** — Folder-based agent execution with checkpoints and permission gates.
- **[ICM Kit](https://github.com/usebessemer/icm-kit)** — Workspace initialization, auditing and structure validation.
- **[ICM Spec](https://github.com/andyrids/icm-spec)** — Specification-driven agent development and approval gates.
- **[Infinite Context Memory](https://github.com/rtk-ai/icm)** — Persistent local agent memory using SQLite.
- **[ICM Field Guide](https://github.com/jonathanmalkin/icm-field-guide)** — Guidance for choosing agent architectures and workflows.

### Music, audio and voice

- **[Ardour](https://github.com/Ardour/ardour)** — Multitrack recording, editing and mixing DAW.
- **[Plenio Music Production System](https://github.com/jplenio/Plenio-Music-Production-System)** — AI music generation workflows and integrated Player for ComfyUI.
- **[LMMS](https://github.com/LMMS/lmms)** — Music composition and beat production.
- **[Audacity](https://github.com/audacity/audacity)** — Audio recording and editing.
- **[Dograh](https://github.com/dograh-hq/dograh)** — Self-hostable voice agents with visual workflows and MCP integration.
- **[Surge XT](https://github.com/surge-synthesizer/surge)** — Open-source synthesizer.
- **[Hydrogen](https://github.com/hydrogen-music/hydrogen)** — Pattern-based drum machine.

### Image, video and creative tools

- **[ComfyUI](https://github.com/Comfy-Org/ComfyUI)** — Node-based generative media workflows.
- **[FreeVideo](https://github.com/FlashML-org/FreeVideo)** — Local AI video generation; review GPU compatibility.
- **[ACE-Step](https://github.com/ACE-Music/ACE-Step-1.5)** — Music generation model and related software.
- **[Smart ComfyUI Gallery](https://github.com/biagiomaf/smart-comfyui-gallery)** — Gallery and organization for generated media.

### Media, files and privacy

- **[LibreGet](https://github.com/OpenSelena/libreget)** — Desktop media acquisition and processing tools with MCP integration.
- **[Cobalt](https://github.com/imputnet/cobalt)** — Self-hostable media acquisition service for supported sources.
- **[Arke](https://github.com/Koimsurai/Arke)** — Windows file explorer focused on responsive file operations.
- **[f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers)** — Privacy opt-out request automation; review data handling before use.
- **[FFmpeg](https://github.com/FFmpeg/FFmpeg)** — Multimedia conversion and processing.

</details>

## About

This directory links to upstream projects, not redistributed binaries or model weights. Descriptions and storage figures are not endorsements or performance guarantees. Hands-on use, dated observations and proposed research are identified separately. Check upstream licenses, hardware compatibility and documentation before use.

[Full GitHub directory](resources/github.md) · [Model library](resources/models.md) · [Changelog](CHANGELOG.md)
