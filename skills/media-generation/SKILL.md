---
name: media-generation
description: Use EVERY time you make an image, video or voice with the lab's ComfyUI workflows, or write, review or audit a prompt for one: character swap in a video or a photo, face swap, outfit swap, remove anything from a photo, text to image, clone a reference image's vibe, character sheet, image and video upscale, censor, text to speech. Each task says which workflow, which inputs, what to write, the run command, how to check the result and the lessons we paid for; each model says how to prompt it.
---

# Media generation

## Pick your task
| You want | Task file | Workflow | Model |
|---|---|---|---|
| A character replaces the whole person in a video (character swap, the default) | `tasks/video-swap.md` | `minimax-h3-reference-to-video` | `models/minimax-h3.md` |
| Only the face and hair in a video (face swap, on request only) | `tasks/video-swap.md` (Pick the mode) | `minimax-h3-reference-to-video` | `models/minimax-h3.md` |
| A swap render relit to the source clip's light (on a yes to the swap's light question) | `tasks/video-relight.md` | cv-tools `color_match` + ffmpeg | no prompt |
| Captions on a swap render, plain or word by word (on request, or on a yes when the render lost the source's captions) | `tasks/video-captions.md` | `scripts/transcribe.py` + ffmpeg | no prompt |
| Black bars taken out of a clip, shot by shot (on request) | `tasks/video-remove-bars.md` | cv-tools `shots` + ffmpeg | no prompt |
| A character replaces the whole person in a photo | `tasks/image-character-swap.md` | `qwen-character-swap` | `models/qwen-image-edit.md` |
| Dress a person or a character sheet in an outfit from a picture | `tasks/image-outfit-swap.md` | `qwen-outfit-swap` | `models/qwen-image-edit.md` |
| Remove text, logos, tattoos, jewellery or anything else from a photo | `tasks/image-remove-anything.md` | `qwen-remove-anything` | `models/qwen-image-edit.md` |
| Build a character sheet (front, back, head) | `tasks/image-character-sheet.md` | `qwen-character-sheet-build` + `seedvr2-upsample` | `models/qwen-image-edit.md` |
| An image from a text description | `tasks/image-text-to-image.md` | `krea2-text-to-image` | `models/krea2.md` |
| A new image with a reference photo's look, the character in it | `tasks/image-clone-vibe.md` | `krea2-clone-vibe` | `models/krea2.md` |
| Upscale or enhance an image ×1, ×2 or ×4 | `tasks/image-upscale.md` | `seedvr2-upsample` (default) or `kandinsky-image-upscale` (fast 2D alt) | no prompt |
| Upscale a video ×2 or ×4 (audio preserved) | `tasks/video-upscale.md` | `seedvr2-video-upscale` (default) or `kandinsky-video-upscale` | no prompt |
| Censor nudity in an image | `tasks/image-censor.md` | `nudenet-censor` | no prompt |
| Speech from text in a cloned voice | `tasks/speech-text-to-speech.md` | `qwen3-text-to-speech` | `models/qwen3-tts.md` |
| What is said or sung in a clip, with word times (swap `<d>` lines, captions) | `tasks/speech-transcribe.md` | `scripts/transcribe.py` (Whisper) | no prompt |

Workflows live in ComfyUI's Workflows menu. Make, edit or run them with the `comfyui-workflow` skill. Every task's run command uses its runner:

```bash
RUN="python3 <comfyui-workflow skill>/scripts/run_workflow.py"   # e.g. ~/.claude/skills/comfyui-workflow
$RUN <workflow> --list      # inputs and groups, before your first run of a workflow
```

`--set "Title.input=@/local/file"` uploads a local file into that loader.

The video tasks also run [cv-tools](https://github.com/FrancescoSaverioZuppichini/cv-tools) (shots, guides, colour match), cloned on every GPU machine. Change it on the test machine, push, pull on the others: every clone on the same commit with a clean tree before a run.

## Rules for every task
1. **Ask before you guess.** Each task lists what to ask when the request doesn't say: which character sheet, which outfit, which part of the clip, sound or not.
2. **Prompts are general.** Write what is true for this input, in the task's template; never tune a prompt to make one result pass.
3. **Describe only what you want.** Never name what you remove or what's drawn or overlaid on the input: these models draw what the prompt names, "no" or not.
4. **Sizes come from the source.** Width, height and video length follow the input (the size node), unless the task says otherwise.
5. **Check your own work.** Run the task's check (a script where there is one), then look at the result yourself before you hand it over.
6. **Show the inputs with the outputs** when you report, and give the run time.
7. **Every lesson carries its date and evidence** (strong = fixed on several runs; medium = one before/after; open = no fix yet).

## Files
- `models/<model>.md`: how to prompt the model, from its official guide plus what we measured.
- `tasks/<task>.md`: the recipe: goal, ask-if-unsure, inputs, what you write, run, check, lessons.
- `scripts/h3_audit.py <dir>`: checks MiniMax H3 swap prompts (both video tasks). Exit 1 = fix and rerun.
- `scripts/face_strip.py`: her face every 1/4 s, for the mouth lines of the video swaps. `scripts/transcribe.py`: words with their times (`tasks/speech-transcribe.md`).
- `references/`: official guides, evidence and history per task.
