# Awesome UAI Resource Library

![Awesome UAI Resource Library](assets/banner.svg)

![GitHub references](https://img.shields.io/badge/GitHub%20references-290-2463a5) ![Hugging Face models](https://img.shields.io/badge/Hugging%20Face%20models-37-e5a900) ![Collection](https://img.shields.io/badge/collection-curated-178574)

A personal collection of interesting and useful AI, open-source software, creative tools, automation, models, agents and research. Some tools are used regularly; others are saved for future exploration.

**Browse:** [Full GitHub index (290 references)](resources/github.md) · [Hugging Face models](resources/models.md) · [Research and documentation](resources/research.md)

## Explore the UAI ecosystem

| Local AI laboratory | Agent engineering | Creative studio |
| --- | --- | --- |
| [Models and distributions](resources/models.md) | [Goose benchmark design](blueprints/goose-lab.md) | [AI music workflow](blueprints/music-production.md) |
| [Local LLM inventory](benchmarks/local-llm-inventory.md) | [OpenCode qualification](benchmarks/agent-qualification.md) | [Creative model sizes](benchmarks/model-storage.md) |
| [Hybrid CPU/GPU research](blueprints/hybrid-inference.md) | [Operations and governance](blueprints/agent-operations.md) | [Hands-on showcase](showcases/README.md) |
| [Knowledge and retrieval](blueprints/knowledge-retrieval.md) | [Technology ecosystem](blueprints/ecosystem.md) | [Full GitHub index](resources/github.md) |

**Evidence labels:** Hands-on = documented use; proposed = design or experiment not yet qualified; collected = resource of interest. No blanket endorsement or deployment claim.

## From research to real projects

| Explore | What you will find |
| --- | --- |
| [Technology ecosystem](blueprints/ecosystem.md) | How agents, models, tools and creative software can fit together |
| [AI music production](blueprints/music-production.md) | A workflow informed by hands-on track and cover creation |
| [Local AI and agents](blueprints/local-ai.md) | Reference architecture for local inference and agent integration |
| [Model storage comparison](benchmarks/model-storage.md) | Language, OCR and creative model sizes, component bundles and storage planning |
| [Hands-on showcase](showcases/README.md) | Personally used tools and clearly distinguished research candidates |

**Practical model roles:** [Music writer, OCR, coding and embeddings](resources/model-roles.md) · [Screenshot intelligence](showcases/screenshot-intelligence.md)

**Hands-on highlights:** Local Ollama inference, supervised OpenCode/llama.cpp tool execution, BGE-M3 embeddings, ComfyUI, Plenio Music Production System and Player, Ardour.

**Research only:** Dograh and voice-agent systems have not been used in a real voice workflow. Other directory entries may be interesting discoveries rather than tested tools.

## Featured resources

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

## About this collection

This is a directory of references, not a software distribution. Follow upstream documentation and license terms; availability, hardware requirements and suitability vary. The full index includes additional discoveries whose detailed annotations are still being developed. Suggestions and corrections are welcome via GitHub issues.
