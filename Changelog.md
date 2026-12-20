# Changelog

See also the [releases](https://github.com/eduardoabreu81/qwen2.1-forge-neo/releases).

## v0.5.1 - Off reForge's Verified List

- **Off reForge's list of verified scripts** - the extension no longer adds itself to it, so reForge decides which scripts it has verified. reForge's notice about scripts not verified with a model family may name this extension again

## v0.5.0 - Transparency On reForge

- **Transparent background on reForge** - the same checkbox as on Forge Neo, with the wording added and the stray specks cleared
- **Plain pictures saved as RGB on reForge** - reForge saved every Qwen-Image 2.1 picture with the VAE's alpha, a few pixels half transparent; now only a transparent request keeps it
- **Edits with the seed that made the input image, on reForge** - the starting noise is reshuffled from the references, as on Forge Neo, so the edit happens
- **No "not verified" notice on reForge** - reForge lists the extension among its verified third-party scripts, so the "is not verified with third-party scripts" notice it writes on every generation of other families no longer names it
- **Forge Neo unchanged** - the same pictures as v0.4.0, pixel for pixel

## v0.4.0 - Runs On reForge

- **Runs on reForge** - the same install now also works on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6), which loads Qwen-Image 2.1 on ComfyUI's code; the extension adds only what reForge lacks and changes no reForge file
- **Editing on reForge** - reForge's own **Reference images** field (up to three pictures), prepared as the diffusers pipeline does: cropped to their proportions at about 1024², RGBA for the autoencoder, over white for the vision encoder
- **Remove VAE grid** - in the extension's accordion on reForge too
- **Not on reForge yet** - transparent backgrounds and the noise decorrelation
- **Forge Neo unchanged** - everything works as in v0.3.0

## v0.3.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones
- **Forge's own Qwen-Image-2.1 preset** - the new Forge Neo has a **Qwen-Image-2.1** preset of its own, which the extension leaves as it is: for turbo checkpoints, set **Viggle Turbo**, 8 steps and CFG 1 on it in Forge's **Preset Editor**, or save them there as a new preset such as *Qwen-Image-2.1 Turbo*. On an older Forge Neo the **qwen21** preset works as before
- **Turbo and Base suggestions for Model Profiles** - with [Model Profiles](https://github.com/eduardoabreu81/sd-model-profiles-neo) installed, a **Turbo** profile (Euler, Viggle Turbo, 8 steps, CFG 1) and a **Base** profile (Euler, Qwen Base, 20 steps, CFG 2.5) are suggested

## v0.2.1 - Tiled VAE Fix

- **Tiled VAE decoding works with Forge Neo's native support** - with **Never OOM > Enabled for VAE (always tiled)**, or when Forge Neo falls back to tiled decoding after running out of memory, the generation no longer crashes at the very end, and transparent images keep their transparency.

## v0.2.0 - Ready for Native Support

- **Works alongside Forge Neo's native Qwen-Image 2.1 support** - when Forge Neo loads the model by itself, the extension steps aside and keeps its schedules, VAE grid removal, transparent background, same-seed edit fix, fp16 compute and fast VAE decoding on older GPUs (an RTX 2070 went from about 7 minutes to under a minute per image).

## v0.1.0 - First Release

- **Qwen-Image 2.1 in Forge Neo** - checkpoint, text encoder and VAE load through the usual **VAE / Text Encoder** selector, including the quantized files made for ComfyUI.
- **qwen21 UI preset** - sampler, schedule, steps and CFG ready for turbo checkpoints (a newer Forge Neo has a **Qwen-Image-2.1** preset of its own; see the Tips).
- **Viggle Turbo schedule** - the steps turbo checkpoints were trained on, for sharp images in 6-8 steps.
- **Transparent background** - one checkbox, and the image is saved as a PNG with real transparency.
- **Remove VAE grid** - cleans the faint dot-and-stripe pattern the Qwen-Image 2.1 VAE leaves on smooth areas.
- **LoRA support** - Qwen-Image 2.1 LoRAs with the usual `<lora:name:weight>` syntax.
- **Image editing** - in img2img, describe the change and the model edits your image, keeping the rest of it.
- **Multiple reference images** - up to 10, from Forge Neo's **ImageStitch Integrated** gallery, numbered on screen as `<image1>`, `<image2>`... for the prompt; in txt2img they make a new picture.
