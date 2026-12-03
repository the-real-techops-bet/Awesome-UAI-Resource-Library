# Selected local model weight sizes

[Back to collection](../README.md)

Approximate decimal GB for selected GGUF artifacts recorded during model research. These are storage estimates, not benchmark measurements or total RAM/VRAM requirements.

| Model variant | Weight size |
| --- | ---: |
| Bonsai 27B PTQ1_0 | 5.99 GB |
| Bonsai 27B PQ2_0 | 7.25 GB |
| Bonsai 27B Q2_0 | 7.67 GB |
| Inkling Mix-12G | 11.63 GB |
| Inkling Mix-16G | 15.72 GB |

```mermaid
xychart-beta
    title "Approximate GGUF weight size (GB)"
    x-axis ["Bonsai PTQ1","Bonsai PQ2","Bonsai Q2","Inkling 12G","Inkling 16G"]
    y-axis "GB" 0 --> 16
    bar [5.99,7.25,7.67,11.63,15.72]
```

- [Bonsai model card](https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF)
- [Inkling model card](https://huggingface.co/orcarouter/Inkling-2-Mini-abliterated-GGUF)

Both Inkling variants were acquired locally; inference performance has not been established. Bonsai is a research/acquisition candidate with completion unconfirmed. Runtime memory depends on context, architecture, caches and backend support. No tokens-per-second, quality or latency results are claimed.
