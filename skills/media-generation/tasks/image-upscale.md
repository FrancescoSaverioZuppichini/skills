# Task: upscale an image

**Goal:** a sharper image `×2` or `×4` (or `×1` enhance) with the same face, natural skin pores, framing, and colours. No prompt.

## Pick the upscaler
- **SeedVR2 (`seedvr2-upsample`, primary / default):** 1-step diffusion restoration + `seedvr2_ema_vae_fp16.safetensors` + LAB/wavelet colour fix, zero text encoder. Preserves natural human skin pores and works identically across 2D images and 3D videos (`tasks/video-upscale.md`).
  - `seedvr2_7b_sharp_fp16.safetensors` (default): maximum sharpness & natural skin pores.
  - `seedvr2_3b_int8_convrot.safetensors`: faster and much lower VRAM (`~12 GiB` even on video).
- **Kandinsky ImageSR 2.0 (`kandinsky-image-upscale`, optional ultra-fast 2D-only alternative):** official `kandinskylab/kandinsky-image-sr` (single-step diffusion SR, INT8 ConvRot `3.73 GiB` default or BF16 `7.93 GiB` + FLUX.1-schnell VAE). Great when you want ultra-fast 2D upscaling (`9.1 s` on RTX 4090, `14.2 s` on RTX 3090), `×1` native-resolution enhancement, or controllable `creativity` (`0`–`8`).

## Ask if unsure
- Scale: `×2` or `×4` (or `×1` with Kandinsky ImageSR 2.0)? Default: `×2`.
- Model variant (SeedVR2): `7B sharp` (max detail, default) or `3B INT8 ConvRot` (speed / low VRAM)?
- Creativity (Kandinsky ImageSR 2.0 only): `0`–`8`? Default: `4` (`1`–`3` keeps pores/freckles strictest on close portraits; `4` balanced; `5`–`7` invents finer texture on soft inputs).

## Inputs — SeedVR2 (`seedvr2-upsample`, default)
| Node | Set |
|---|---|
| `Image to upscale` | `image` (local file via `@in.png`) |
| `Scale (2 or 4) · lanczos stretch` | `resize_type.multiplier`: `2` or `4` |
| `Model · SeedVR2 7B sharp` | `unet_name`: `seedvr2_7b_sharp_fp16.safetensors` (default, max pores/sharpness) or `seedvr2_3b_int8_convrot.safetensors` (speed / low VRAM) |
| `Colour fix (lab)` | `color_correction_method`: `lab` (default) or `wavelet` |

## Inputs — Kandinsky ImageSR 2.0 (`kandinsky-image-upscale`, optional 2D alt)
| Node | Set |
|---|---|
| `Image to upscale` | `image` (local file via `@in.png`) |
| `Upscale` | `scale`: `x1`, `x2`, or `x4` (default `x2`); `creativity`: `0`–`8` (default `4`) |
| `Kandinsky ImageSR 2.0` | `model`: `models/diffusers/Kandinsky-ImageSR-2.0`; `transformer_weights`: `models/diffusion_models/Kandinsky-ImageSR-2.0-INT8-ConvRot.safetensors` (default) or `""` for full BF16 |

## Run

### ComfyUI — SeedVR2 (default)
```bash
# Max sharpness & natural pores (7B sharp, default)
$RUN seedvr2-upsample \
  --set "Image to upscale.image=@in.png" \
  --set "Scale (2 or 4) · lanczos stretch.resize_type.multiplier=2"

# Faster / low-VRAM (3B INT8 ConvRot)
$RUN seedvr2-upsample \
  --set "Model · SeedVR2 7B sharp.unet_name=seedvr2_3b_int8_convrot.safetensors" \
  --set "Image to upscale.image=@in.png" \
  --set "Scale (2 or 4) · lanczos stretch.resize_type.multiplier=2"
```
Output: `output/seedvr2-upsample/out` (PNG) and `output/seedvr2-upsample/phone` (iPhone EXIF JPEG).

### ComfyUI — Kandinsky ImageSR 2.0 (optional fast 2D alternative)
```bash
$RUN kandinsky-image-upscale \
  --set "Image to upscale.image=@in.png" \
  --set "Upscale.scale=x2" \
  --set "Upscale.creativity=4"
```
Output: `output/kandinsky-image-upscale/out` (PNG) and `output/kandinsky-image-upscale/phone` (iPhone EXIF JPEG).

### Native `tela` CLI (unified upscaler)
```bash
# Standalone image upscale with SeedVR2
tela --upscaler seedvr2:x2 --ref in.png --out out_2x.png

# Chained generation + automatic upscale (base generator unloads before SR)
tela --checkpoint h3 ... --upscaler seedvr2:x2
```

## Measured performance (2D `1122×1402 → 2244×2804`, `×2`)
| Workflow & Model | GPU | Wall time | Peak VRAM |
|---|---|---:|---:|
| `kandinsky-image-upscale` · INT8 ConvRot (`creativity=4`) | RTX 4090 (24 GB) | `9.1 s` | `8.9 GiB` |
| `kandinsky-image-upscale` · BF16 (`creativity=4`) | RTX 4090 (24 GB) | `9.6 s` | `12.6 GiB` |
| `kandinsky-image-upscale` · INT8 ConvRot (`creativity=4`) | RTX 3090 (24 GB) | `14.2 s` | `9.0 GiB` |

## Check
- **Same face and details,** sharper lashes, hair strands, fabric, and edges.
- **Natural human skin pores** — no plastic airbrushing or invented texture on skin.
- **Colours unchanged** (SeedVR2 LAB/wavelet colour fix on; verify no warm/cool cast).

## Lessons
- 2026-12-09 · Keep SeedVR2 as the primary upscaler for both 2D images and 3D videos (`seedvr2_7b_sharp_fp16` for max pores/sharpness, `seedvr2_3b_int8_convrot` for speed/low-VRAM). Use Kandinsky ImageSR 2.0 when you want ultra-fast 2D-only upscaling (`9.1 s` / `8.9 GiB` on 4090, `14.2 s` / `9.0 GiB` on 3090) or `×1` enhancement; INT8 ConvRot matches BF16 visually while saving `3.7 GiB` VRAM. Strong (4090 + 3090 verified).
- 2026-11-21 · The character-sheet build uses `seedvr2-upsample` as saved, for its `×2` step. Rule.
