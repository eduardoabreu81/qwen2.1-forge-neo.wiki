# Character Sheets

img2img with the character as `<image1>`, a wide output size and Denoising strength 1.

### From a chest-up portrait: the model draws the rest of the body

<table><tr><td align="center" valign="top"><a href="images/sheets/woman.png"><img src="images/sheets/woman.png" alt="&lt;image1&gt;" width="320"></a><br><sub>&lt;image1&gt;</sub></td><td align="center" valign="top"><a href="images/sheets/woman-sheet.png"><img src="images/sheets/woman-sheet.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
A character sheet of the character from <image1>, full body from head to feet, standing in a relaxed neutral pose, lit brightly and evenly. Three views side by side in one row, all at the same size, from left to right: front view facing the viewer, side view in profile facing right, back view seen from behind. Keep the same face, hairstyle, clothing, colors, proportions and art style as in <image1>.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1.0, Seed: 1234, Size: 1376x768, Model: qwen_image_2.1_bf16, Denoising strength: 1.0, References: 1</sub>

### A 3D cartoon character keeps its style

<table><tr><td align="center" valign="top"><a href="images/sheets/fox.png"><img src="images/sheets/fox.png" alt="&lt;image1&gt;" width="320"></a><br><sub>&lt;image1&gt;</sub></td><td align="center" valign="top"><a href="images/sheets/fox-sheet.png"><img src="images/sheets/fox-sheet.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
A character sheet of the character from <image1>, full body from head to feet, standing in a relaxed neutral pose, lit brightly and evenly. Three views side by side in one row, all at the same size, from left to right: front view facing the viewer, side view in profile facing right, back view seen from behind. Keep the same face, hairstyle, clothing, colors, proportions and art style as in <image1>.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1.0, Seed: 1234, Size: 1376x768, Model: qwen_image_2.1_bf16, Denoising strength: 1.0, References: 1</sub>

### Three views

<table><tr><td align="center" valign="top"><a href="images/sheets/man.png"><img src="images/sheets/man.png" alt="&lt;image1&gt;" width="320"></a><br><sub>&lt;image1&gt;</sub></td><td align="center" valign="top"><a href="images/sheets/man-sheet.png"><img src="images/sheets/man-sheet.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
A character sheet of the character from <image1>, full body from head to feet, standing in a relaxed neutral pose, lit brightly and evenly. Three views side by side in one row, all at the same size, from left to right: front view facing the viewer, side view in profile facing right, back view seen from behind. Keep the same face, hairstyle, clothing, colors, proportions and art style as in <image1>.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1.0, Seed: 1234, Size: 1376x768, Model: qwen_image_2.1_bf16, Denoising strength: 1.0, References: 1</sub>

## A full design sheet

A long prompt that lays out every zone of the sheet - name, palette, hero view, turnaround, expressions and detail close-ups - at about 3.4 MP. The extension needs nothing special; the work is in the prompt.

<p><a href="images/sheets/woman-ref.png"><img src="images/sheets/woman-ref.png" alt="image 1" width="220"></a> <a href="images/sheets/full-design-sheet.png"><img src="images/sheets/full-design-sheet.png" alt="full design sheet" width="640"></a></p>

```text
1. Overall canvas and rendering: a 3:2 landscape character design sheet on warm off-white paper, with a thin ink-black border inset from every edge and small orange-to-copper gradient corner ticks. The sheet is split into zones by light warm-gray hairline dividers: a left metadata column, a large central hero panel, a turnaround row at the top right, an expression row at the middle right, and a detail grid along the bottom. Photorealistic rendering, soft studio light, crisp clean layout like a professional fashion lookbook. 2. Left metadata column: at the top, the name "IVY" in a large high-contrast Didone serif in ink black, and under it the small letter-spaced uppercase line "CHARACTER DESIGN SHEET". Below, three labeled rows with small thin line icons: "HAIR" with "LONG CURLY COPPER RED", "EYES" with "GREEN", "OUTFIT" with "WHITE T-SHIRT, BLUE JEANS". Under them, three round color swatches in a row labeled "COPPER HAIR", "WHITE TEE" and "DENIM BLUE". 3. Central hero panel: the woman from <image1>, full body from head to feet, standing in a relaxed three-quarter pose with one hand in her jeans pocket, smiling softly, wearing a plain white t-shirt, light blue jeans and white sneakers, in front of a soft blurred city street at golden hour. Her face, freckles, green eyes and long curly copper red hair exactly as in <image1>. Header "HERO VIEW" in small uppercase with a gradient dot. 4. Turnaround row: three full-body views of the same woman on plain off-white, the same size, side by side: front view, side view in profile facing right, back view, labeled "FRONT", "SIDE", "BACK". 5. Expression row: three head-and-shoulders close-ups of her face on plain off-white, labeled "CALM", "LAUGHING", "SURPRISED". 6. Detail grid along the bottom: four square close-up tiles labeled "EYE", "CURLS", "FRECKLES", "SNEAKER", each a sharp macro photo of that detail of the same woman. 7. Consistency: every view shows the same woman from <image1>, with the same face, freckles, hair color and curls, and the same clothes. 8. Typography: all labels are small regular ink-black sans-serif in uppercase, spelled exactly as written, in English.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1.0, Seed: 1234, Size: 2240x1504, Model: qwen_image_2.1_bf16, Denoising strength: 1.0, References: 1, Reference size: Same as the output</sub>

---

Click any picture to open it in full resolution. Every example was made with this extension in Forge Neo.
