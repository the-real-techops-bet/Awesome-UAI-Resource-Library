# Model storage and workflow sizes

[Back to collection](../README.md) · [Model library](../resources/models.md)

Decimal GB = 1,000,000,000 bytes; GiB = 1,073,741,824 bytes. Exact byte sizes below come from a pinned upstream catalog or documented acquisition. Approximate reported sizes are labeled separately. Disk size is not required VRAM/RAM, and alternative quantizations are not additive requirements.

For earlier local model inventories and duplicate-file findings, see [Local LLM laboratory](local-llm-inventory.md).

## Local language and OCR collection

| Model or variant | Storage | Evidence |
| --- | ---: | --- |
| Qwen3.8 27B UD-Q4_K_M | ~16.6 GB | Transfer reported complete; independent hash unverified |
| Inkling Mix-12G | ~11.63 GB | Acquired, local hash recorded; upstream comparison pending |
| Inkling Mix-16G | ~15.72 GB | Acquired, local hash recorded; upstream comparison pending |
| Bonsai 27B PTQ1_0 | ~5.99 GB | Research estimate; acquisition not confirmed |
| Bonsai 27B PQ2_0 | ~7.25 GB | Research estimate; acquisition not confirmed |
| Bonsai 27B Q2_0 | ~7.67 GB | Research estimate; acquisition not confirmed |
| OCRia-nano-1 | 48,255,999 bytes (0.048 GB) | Acquired repository, 22 files verified in operator report |
| Qwen3.5 9B Q4_K_M writer | 6.10 GiB (~6.55 GB) | Reported runtime model size; song-writing integration exercised |
| Wan 2.2 TI2V 5B | ~10 GB | Selected checkpoint estimate only |
| LTX-Video distilled 2B | ~6.3 GB | Selected checkpoint estimate only |

Other model-card entries have no confirmed selected-file size in the reviewed registry. Do not assume repository totals equal a single quantization.

## Creative model file catalog

Source: [Plenio v2.0.3 upstream model catalog](https://github.com/jplenio/Plenio-Music-Production-System/blob/v2.0.3/resources/models.toml). These are exact upstream file sizes, not a claim that all variants were downloaded locally. Licenses are catalog labels; consult original terms.

| File / direct source | Bytes | GB | License label |
| --- | ---: | ---: | --- |
| [yue2_3b_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/YuE2/resolve/2f76ca75e6ee094169de899cc7fc99d6887e2196/checkpoints/yue2_3b_int8_convrot.safetensors) | 3,960,938,800 | 3.961 | CC BY-NC 4.0 |
| [yue2_3b_bf16.safetensors](https://huggingface.co/Comfy-Org/YuE2/resolve/2f76ca75e6ee094169de899cc7fc99d6887e2196/checkpoints/yue2_3b_bf16.safetensors) | 7,799,983,228 | 7.800 | CC BY-NC 4.0 |
| [ar_lora_inst_v3abc_comfyui.safetensors](https://huggingface.co/Mothersuperior/YuE2-instrumental-cot-full-loras/resolve/947f2f4b28978b2b6c3e316e6a87925c76bf3c4b/ar_lora_inst_v3abc_comfyui.safetensors) | 212,891,736 | 0.213 | CC BY-NC 4.0 |
| [sheetsage2_bf16.safetensors](https://huggingface.co/Comfy-Org/YuE2/resolve/2f76ca75e6ee094169de899cc7fc99d6887e2196/audio_encoders/sheetsage2_bf16.safetensors) | 1,386,868,122 | 1.387 | CC BY-NC 4.0 |
| [pytorch_model.bin](https://huggingface.co/woongzip1/universr-audio/resolve/1c3294844285af851b6ffa56cbde4e43cd41fc2b/pytorch_model.bin) | 229,072,395 | 0.229 | CC BY 4.0 (weights); MIT (inference code) |
| [model_bs_roformer_ep_17_sdr_9.6568.ckpt](https://github.com/ZFTurbo/Music-Source-Separation-Training/releases/download/v1.0.12/model_bs_roformer_ep_17_sdr_9.6568.ckpt) | 527,385,512 | 0.527 | MIT (trainer); trained on MUSDB18-HQ, whose dataset terms are research-oriented |
| [gemma4_e4b_it_fp8_scaled.safetensors](https://huggingface.co/Comfy-Org/gemma-4/resolve/63d0f7c476756b88910170c1df75e2384ea1af31/text_encoders/gemma4_e4b_it_fp8_scaled.safetensors) | 9,057,782,194 | 9.058 | Apache-2.0 |
| [gemma4_12b_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/gemma-4/resolve/63d0f7c476756b88910170c1df75e2384ea1af31/text_encoders/gemma4_12b_int8_convrot.safetensors) | 12,055,234,634 | 12.055 | Apache-2.0 |
| [gemma4_e2b_it_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/gemma-4/resolve/63d0f7c476756b88910170c1df75e2384ea1af31/text_encoders/gemma4_e2b_it_int8_convrot.safetensors) | 5,199,997,904 | 5.200 | Apache-2.0 |
| [minimax_music3_dit_fp16.safetensors](https://huggingface.co/Comfy-Org/MiniMax-Music-3/resolve/9e364ccd290a401561091fb441ed19cd7de92550/diffusion_models/minimax_music3_dit_fp16.safetensors) | 4,914,197,682 | 4.914 | MiniMax-Music3 Community License |
| [minimax_music3_dit_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-Music-3/resolve/9e364ccd290a401561091fb441ed19cd7de92550/diffusion_models/minimax_music3_dit_int8_convrot.safetensors) | 2,502,161,682 | 2.502 | MiniMax-Music3 Community License |
| [minimax_music3_text_encoder_pruned_int8_convrot.safetensors](https://huggingface.co/Comfy-Org/MiniMax-Music-3/resolve/9e364ccd290a401561091fb441ed19cd7de92550/text_encoders/minimax_music3_text_encoder_pruned_int8_convrot.safetensors) | 9,196,611,886 | 9.197 | MiniMax-Music3 Community License |
| [minimax_music3_dav.safetensors](https://huggingface.co/Comfy-Org/MiniMax-Music-3/resolve/9e364ccd290a401561091fb441ed19cd7de92550/vae/minimax_music3_dav.safetensors) | 216,696,128 | 0.217 | MiniMax-Music3 Community License |
| [flux-2-klein-4b.safetensors](https://huggingface.co/Comfy-Org/Flux-2-Klein-4B/resolve/5b3abca5c0dc1ecd4eaf3340868d09063fc1c965/split_files/diffusion_models/flux-2-klein-4b.safetensors) | 7,751,105,712 | 7.751 | Apache-2.0 |
| [flux-2-klein-4b-fp8.safetensors](https://huggingface.co/black-forest-labs/FLUX.2-klein-4b-fp8/resolve/5b4408e59397a4a37ccb46afe426d8ed86379441/flux-2-klein-4b-fp8.safetensors) | 4,070,624,520 | 4.071 | Apache-2.0 |
| [qwen_3_4b.safetensors](https://huggingface.co/Comfy-Org/Flux-2-Klein-4B/resolve/5b3abca5c0dc1ecd4eaf3340868d09063fc1c965/split_files/text_encoders/qwen_3_4b.safetensors) | 8,044,982,048 | 8.045 | Apache-2.0 |
| [qwen_3_4b_fp4_flux2.safetensors](https://huggingface.co/Comfy-Org/Flux-2-Klein-4B/resolve/5f526678002e43af5551dadb73ce2e8c91b43afe/split_files/text_encoders/qwen_3_4b_fp4_flux2.safetensors) | 3,848,213,998 | 3.848 | Apache-2.0 |
| [flux2-vae.safetensors](https://huggingface.co/Comfy-Org/Flux-2-Dev/resolve/9630c1b4b6e690497ae0c19bb6b1b35d4ebedcb7/split_files/vae/flux2-vae.safetensors) | 336,213,556 | 0.336 | Apache-2.0 |

## Selected component bundles

These sums cover only listed model components, excluding caches, runtime, optional features and generated files. Shared files should be counted only once in a combined installation.

| Bundle | GB |
| --- | ---: |
| MiniMax Music 3 fp16 | 14.328 |
| MiniMax Music 3 int8 | 11.915 |
| FLUX.2 Klein standard | 16.132 |
| FLUX.2 Klein lower precision | 8.255 |
| YuE2 cover core (int8) | 5.561 |

```mermaid
xychart-beta
    title "Selected component bundle sizes (GB)"
    x-axis ["Music3 fp16","Music3 int8","FLUX standard","FLUX lower","YuE2 cover"]
    y-axis "GB" 0 --> 18
    bar [14.328,11.915,16.132,8.255,5.561]
```

## Large-model research estimates

| Model | Selected variant estimate |
| --- | --- |
| Qwen3-Coder-Next | 45–55 GB Q4 |
| Qwen3.5 122B-A10B | 70–85 GB Q4 |
| gpt-oss 120B | 60–70 GB |
| Qwen3.5 397B-A17B | Potentially over 200 GB Q4 |
| GLM-4.7 / DeepSeek R1 0528 | Pending exact file selection |

## Storage planning

- Select one suitable quantization unless deliberately comparing alternatives.
- Budget for every required shard, text encoder, VAE, projector, adapter and tokenizer.
- Reserve temporary space for downloads, cache, output and updates; allow 15–20% headroom as a starting planning heuristic.
- Keep archive weights separate from managed runtime stores, and verify hashes before reuse.
- Record physical file sizes and avoid double-counting shared blobs or duplicate copies.
- Actual device capacity, RAM/VRAM and inference benchmarks require separate measurement.

No total personal archive usage is asserted; complete live inventory is not available.
