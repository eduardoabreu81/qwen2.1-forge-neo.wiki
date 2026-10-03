# More Edits

### Sketch marks

<table><tr><td align="center" valign="top"><a href="images/more/sketch-input.png"><img src="images/more/sketch-input.png" alt="&lt;image1&gt; with the boxes drawn on" width="320"></a><br><sub>&lt;image1&gt; with the boxes drawn on</sub></td><td align="center" valign="top"><a href="images/more/sketch-result.png"><img src="images/more/sketch-result.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
Inside the blue box: add a red knitted beanie that fits his head. Inside the red box: change the t-shirt to a light blue denim shirt. Remove the blue and red box outlines from the image. Keep everything else exactly as it is.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1, Seed: 1234, Model: qwen_image_2.1_bf16, Denoising strength: 1, Size: 1024x1024</sub>

### Remove the background (Transparent background on)

<table><tr><td align="center" valign="top"><a href="images/more/dancer.png"><img src="images/more/dancer.png" alt="&lt;image1&gt;" width="320"></a><br><sub>&lt;image1&gt;</sub></td><td align="center" valign="top"><a href="images/more/dancer-no-background.png"><img src="images/more/dancer-no-background.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
Remove the background, and output a PNG image
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1, Seed: 1234, Model: qwen_image_2.1_bf16, Denoising strength: 1, Size: 1024x1024, Transparent background: True</sub>

### Outpaint

<table><tr><td align="center" valign="top"><a href="images/more/outpaint-input.png"><img src="images/more/outpaint-input.png" alt="&lt;image1&gt; on a wider gray canvas" width="320"></a><br><sub>&lt;image1&gt; on a wider gray canvas</sub></td><td align="center" valign="top"><a href="images/more/outpaint-result.png"><img src="images/more/outpaint-result.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
Outpaint the image: replace the solid gray areas with a seamless continuation of the scene, keeping the existing picture unchanged.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1, Seed: 1234, Model: qwen_image_2.1_bf16, Denoising strength: 1, Size: 1824x1024</sub>

### Pose from an OpenPose skeleton

<table><tr><td align="center" valign="top"><a href="images/more/man.png"><img src="images/more/man.png" alt="&lt;image1&gt;" width="320"></a><br><sub>&lt;image1&gt;</sub></td><td align="center" valign="top"><a href="images/more/pose-skeleton.png"><img src="images/more/pose-skeleton.png" alt="&lt;image2&gt; from the openpose_full preprocessor" width="320"></a><br><sub>&lt;image2&gt; from the openpose_full preprocessor</sub></td><td align="center" valign="top"><a href="images/more/pose-result.png"><img src="images/more/pose-result.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
The man from <image1>, full body, in exactly the body pose of the OpenPose skeleton in <image2>: same position of the head, arms, hands, legs and feet. Keep his face, hair and black t-shirt, with grey jeans, on a sunny beach.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1.0, Seed: 1234, Size: 1024x1024, Model: qwen_image_2.1_bf16, Denoising strength: 1.0, References: 2</sub>

### Layout from a Canny edge map (txt2img)

<table><tr><td align="center" valign="top"><a href="images/more/canny-map.png"><img src="images/more/canny-map.png" alt="&lt;image1&gt;" width="320"></a><br><sub>&lt;image1&gt;</sub></td><td align="center" valign="top"><a href="images/more/canny-result.png"><img src="images/more/canny-result.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
<image1> is an edge map. Make a photorealistic picture of the same coffee shop at night, lit by warm candles and neon signs, following exactly the lines, shapes and layout of <image1>.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1.0, Seed: 1234, Size: 1024x1024, Model: qwen_image_2.1_bf16, References: 1</sub>

### Editing a transparent picture (Transparent background on)

<table><tr><td align="center" valign="top"><a href="images/more/fox.png"><img src="images/more/fox.png" alt="&lt;image1&gt;, made with Transparent background" width="320"></a><br><sub>&lt;image1&gt;, made with Transparent background</sub></td><td align="center" valign="top"><a href="images/more/fox-edited.png"><img src="images/more/fox-edited.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
Change the green scarf to a red and white striped scarf, and put a small yellow beanie on its head. Keep everything else exactly as it is.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1, Seed: 1234, Model: qwen_image_2.1_bf16, Denoising strength: 1, Size: 1024x1024, Transparent background: True</sub>

### Texture-Fix VAE

The same seed and prompt decoded with the standard VAE (left) and the Texture-Fix VAE (right), both with Remove VAE grid off. Open both and compare the grass and the stones.

<p><a href="images/more/vae-standard.png"><img src="images/more/vae-standard.png" alt="standard VAE" width="420"></a> <a href="images/more/vae-texture-fix.png"><img src="images/more/vae-texture-fix.png" alt="Texture-Fix VAE" width="420"></a></p>

---

Click any picture to open it in full resolution. Every example was made with this extension in Forge Neo.
