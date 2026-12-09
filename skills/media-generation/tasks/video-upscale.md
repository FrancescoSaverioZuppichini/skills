# Task: upscale a video

**Goal:** upscale a video `×2` or `×4` with temporal consistency, natural human skin pores, faithful colours, and original audio + frame rate preserved. No prompt.

## Why SeedVR2 is the primary video upscaler
Use **`seedvr2-video-upscale` (default)** over Kandinsky 6.0 VSR 2.0 for video:
- **~4× faster:** `116.9 s` (`3B INT8 ConvRot`) / `134.5 s` (`7B Sharp FP16`) vs `497.7 s` (Kandinsky VSR 2.0 on RTX 3090 for a 73-frame `736×1312 → 1472×2624` clip).
- **Real human skin pores, not plastic airbrushing:** SeedVR2 preserves natural pores, peach fuzz, and micro-texture; Kandinsky VSR 2.0 tends to smooth/airbrush human faces.
- **Simpler, unified architecture:** 1-step diffusion with zero text encoder, temporal chunking (`SeedVR2TemporalChunk` + Hann crossfade `SeedVR2TemporalMerge`), tiled VAE (`seedvr2_ema_vae_fp16.safetensors`), and LAB/wavelet colour anchoring — works identically for both 2D images (`tasks/image-upscale.md`) and 3D videos.

| Upscaler | Variant | Wall time (73 f · `×2`) | Peak VRAM | Skin & Texture |
|---|---|---:|---:|---|
| **SeedVR2 (primary)** | `seedvr2_3b_int8_convrot.safetensors` | **`116.9 s`** | **`12.1 GiB`** | Crisp, natural pores; best speed/VRAM |
| **SeedVR2 (primary)** | `seedvr2_7b_sharp_fp16.safetensors` | **`134.5 s`** | **`21.8 GiB`** | Max sharpness & natural human skin pores |
| Kandinsky 6.0 VSR 2.0 (optional) | 2-step distilled (`kandinsky-video-upscale`) | `497.7 s` (3090) | `20.4 GiB` | Clean edges, but ~4× slower and smoother/airbrushed skin |

## Ask if unsure
- Scale: `×2` or `×4`? Default: `×2`.
- Model variant (SeedVR2): `7B sharp` (`seedvr2_7b_sharp_fp16.safetensors`, default for max pores/sharpness) or `3B INT8 ConvRot` (`seedvr2_3b_int8_convrot.safetensors`, speed & low VRAM)?

## Inputs — SeedVR2 (`seedvr2-video-upscale`, primary)
| Node | Set |
|---|---|
| `Video to upscale` | `file` (local clip via `@clip.mp4`) |
| `Scale (2 or 4)` | `resize_type.multiplier`: `2` or `4` (default `2`) |
| `SeedVR2 model` | `unet_name`: `seedvr2_7b_sharp_fp16.safetensors` (max sharpness/pores, `21.8 GiB`) or `seedvr2_3b_int8_convrot.safetensors` (speed/low-VRAM, `12.1 GiB`) |
| `Temporal chunk` | `temporal_overlap`: `2` (default); `chunking_mode`: `auto` (fits free VRAM automatically) or `manual` (`4n+1` frames per chunk) |
| `Colour fix (lab)` | `color_correction_method`: `lab` (default) or `wavelet` |

Models (already in `comfyui-setup/models.txt`):
- `models/diffusion_models/seedvr2_7b_sharp_fp16.safetensors` (`16.48 GB`)
- `models/diffusion_models/seedvr2_3b_int8_convrot.safetensors` (`3.46 GB`)
- `models/vae/seedvr2_ema_vae_fp16.safetensors` (`0.50 GB`)

## Run

### ComfyUI — SeedVR2 (primary)
```bash
# Max sharpness & natural skin pores (7B sharp FP16, ~134.5 s / 21.8 GiB)
$RUN seedvr2-video-upscale \
  --set "Video to upscale.file=@clip.mp4" \
  --set "Scale (2 or 4).resize_type.multiplier=2"

# Speed & low-VRAM mode (3B INT8 ConvRot, ~116.9 s / 12.1 GiB)
$RUN seedvr2-video-upscale \
  --set "SeedVR2 model.unet_name=seedvr2_3b_int8_convrot.safetensors" \
  --set "Video to upscale.file=@clip.mp4" \
  --set "Scale (2 or 4).resize_type.multiplier=2"
```
Output: `output/seedvr2-video-upscale/out` (MP4 with original audio & fps).

### Native `tela` CLI (unified upscaler)
```bash
# Standalone video upscale with SeedVR2
tela --upscaler seedvr2:x2 --ref clip.mp4 --out clip_2x.mp4

# Chained generation + automatic SeedVR2 upscale
tela --checkpoint h3 ... --upscaler seedvr2:x2
```

### ComfyUI — Kandinsky 6.0 VSR 2.0 (`kandinsky-video-upscale`, optional)
Only use if specifically comparing against Kandinsky VSR 2.0 (`2x`, `2.25x`, `4x`). Requires official `kandinsky6-sr` + `models/diffusion_models/Kandinsky-6.0-VSR-2.0-distilled2steps-Diffusers/`, `tiles_batch_size=1`, `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`, and 24 GB stage eviction + `KVAE_DECODE_SEG=4` to avoid KVAE decode OOM on 24 GB cards:
```bash
$RUN kandinsky-video-upscale \
  --set "Video to upscale.file=@clip.mp4" \
  --set "Latent Upscaler.target_scale=2x" \
  --set "Upscale.scale=2x" \
  --set "Upscale.seed=42"
```
Output: `output/kandinsky-video-upscale/out` (MP4 with original audio). Note: switch **both** `Latent Upscaler.target_scale` and `Upscale.scale` to `4x` for `4×` runs.

## Check
- `ffprobe` confirms scaled width/height, matching frame count and fps, and intact audio stream.
- Pull early / mid / late frames side by side against the source: natural skin pores preserved (no airbrushed/plastic smoothing), sharper eyes/hair/fabric, no colour shift, no temporal flicker or chunk boundary jump.

## Lessons
- 2026-12-09 · SeedVR2 (`seedvr2_3b_int8_convrot` at `116.9 s` / `12.1 GiB`, `seedvr2_7b_sharp_fp16` at `134.5 s` / `21.8 GiB`) beats Kandinsky 6.0 VSR 2.0 (`497.7 s` / `20.4 GiB` on RTX 3090) by ~4× in speed while keeping authentic human skin pores instead of plastic smoothing, with 1 step, zero text encoder, and LAB/wavelet colour anchoring. Make SeedVR2 the primary upscaler for both 2D images and 3D videos. Strong (4090 + 3090 measured).
- 2026-12-09 · Official `kandinsky6-sr` on 24 GB GPUs (RTX 3090 / 4090) OOMs during 17-frame causal KVAE decode unless inactive SR stages are evicted between stages and `KVAE_DECODE_SEG=4` is used (`20.4 GiB` peak after fix). Strong (verified on RTX 3090).
