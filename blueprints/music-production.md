# AI music production blueprint

[Back to collection](../README.md)

This blueprint draws on hands-on work with Plenio, ComfyUI and Ardour. Music tracks and covers have been created, and the native Windows Ardour build is in use. The full diagram also includes optional production stages that have not been independently qualified.

```mermaid
flowchart TD
    A[Musical idea and creative direction] --> B[Plenio / ComfyUI]
    L[Qwen3.5 9B via Ollama] --> B
    B --> C[Generate tracks or covers]
    C --> P[Preview and refine in Plenio Player]
    P --> E[Audio output]
    E --> D[Ardour: editing and mixing]
    E -. optional .-> S[Stem separation]
    S -. optional .-> D
    D -. further qualification .-> F[Master and export]
```

## Confirmed music writer

**Qwen3.5 9B Q4_K_M** is the personally used music writer, with a local 16K profile and recorded model size of 6.10 GiB. It assists with lyrics, song structure and creative direction; Plenio and the audio models handle music generation. See [model role comparison](../resources/model-roles.md).

## Hands-on work

- **[Plenio Music Production System](https://github.com/jplenio/Plenio-Music-Production-System):** local music generation and cover experiments; Player integration and a YuE2 song-generation API run succeeded.
- **[ComfyUI](https://github.com/Comfy-Org/ComfyUI):** underlying node-based workflow runtime.
- **[Ardour](https://github.com/Ardour/ardour):** native Windows build, installed and used for music production and multitrack work.
- **[Ollama](https://github.com/ollama/ollama):** local language model service; a writing integration was exercised in the song-generation workflow.

## Further exploration

MiniMax Music 3, additional music-generation templates, stem separation, subtitle generation, mastering and recording/export qualification are topics for further exploration. Optional features in the diagram are not all verified. See [model cards](../resources/models.md) and [component storage sizes](../benchmarks/model-storage.md) for YuE2 and MiniMax Music 3.

Check the license of each model, recording, sample, cover and generated asset before distributing music or using it commercially. No audio files or private project sessions are distributed here.

[Hands-on showcase](../showcases/README.md)
