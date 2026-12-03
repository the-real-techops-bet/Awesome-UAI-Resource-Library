# Screenshot intelligence and Markdown

[Home](../README.md) · [Practical model roles](../resources/model-roles.md)

A personal screenshot-processing utility turns image files into individual and combined Markdown documents, preserving the original images. This makes console errors, configuration screens and troubleshooting evidence easier to search and share.

```mermaid
flowchart LR
    A[Screenshot] --> B[OCR text extraction]
    B --> C[Individual Markdown]
    B --> D[Combined Markdown]
    C --> E[Human review or LLM troubleshooting]
    D --> E
    A --> F[Preserved original]
```

## Documented results

The December 1 operational record reports three OCR tests at 1.6190, 1.5677 and 1.6526 seconds (mean 1.6131 seconds), successful setup and operator-confirmed utility operation. These timings belong to the tested utility, not an isolated OCRia model benchmark. Reboot, offline and full-batch qualification remain outstanding.

[OCRia-nano-1](https://huggingface.co/llamaindex/OCRia-nano-1) was separately acquired: 22 files, 48,255,999 bytes, reported Git blob or LFS integrity verification. Exact equivalence between the acquired archive and the deployed OCR engine is not yet established.

The name Orca Mini was not confirmed in the reviewed screenshot records; do not conflate it with OCRia. OCR extracts text; interpretation and troubleshooting require separate reasoning and human verification. No private screenshots, paths or raw logs are published here.
