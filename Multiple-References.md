# Multiple References

Extra references go in the **ImageStitch Integrated** gallery. In img2img the input image is `<image1>` and the gallery starts at `<image2>`; in txt2img the gallery alone makes a new picture.

### Outfit from a product photo (img2img)

<table><tr><td align="center" valign="top"><a href="images/multi/woman.png"><img src="images/multi/woman.png" alt="&lt;image1&gt;" width="320"></a><br><sub>&lt;image1&gt;</sub></td><td align="center" valign="top"><a href="images/multi/raincoat.png"><img src="images/multi/raincoat.png" alt="&lt;image2&gt;" width="320"></a><br><sub>&lt;image2&gt;</sub></td><td align="center" valign="top"><a href="images/multi/m_outfit.png"><img src="images/multi/m_outfit.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
Dress the woman from <image1> in the yellow raincoat from <image2>, with the hood down. Keep her face, hair and the plain grey background exactly as they are. Waist-up framing.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1.0, Seed: 1234, Size: 1024x1024, Model: qwen_image_2.1_bf16, Denoising strength: 1.0, References: 2</sub>

### The same with the turbo checkpoint, 6 steps

<table><tr><td align="center" valign="top"><a href="images/multi/woman.png"><img src="images/multi/woman.png" alt="&lt;image1&gt;" width="320"></a><br><sub>&lt;image1&gt;</sub></td><td align="center" valign="top"><a href="images/multi/raincoat.png"><img src="images/multi/raincoat.png" alt="&lt;image2&gt;" width="320"></a><br><sub>&lt;image2&gt;</sub></td><td align="center" valign="top"><a href="images/multi/u_outfit_woman.png"><img src="images/multi/u_outfit_woman.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
Dress the woman from <image1> in the yellow raincoat from <image2>, with the hood down. Keep her face, hair and the plain grey background exactly as they are. Waist-up framing.
```

<sub>Steps: 6, Sampler: Euler, Schedule type: Viggle Turbo, CFG scale: 1.0, Seed: 1234, Size: 1024x1024, Model: Qwen-Image-2.1-viggle-turbo-v0.3-6step-int8_convrot, Denoising strength: 1.0, References: 2</sub>

### Logo on a product (img2img)

<table><tr><td align="center" valign="top"><a href="images/multi/mug.png"><img src="images/multi/mug.png" alt="&lt;image1&gt;" width="320"></a><br><sub>&lt;image1&gt;</sub></td><td align="center" valign="top"><a href="images/multi/logo.png"><img src="images/multi/logo.png" alt="&lt;image2&gt;" width="320"></a><br><sub>&lt;image2&gt;</sub></td><td align="center" valign="top"><a href="images/multi/m_mug2.png"><img src="images/multi/m_mug2.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
Put the logo from <image2> on the blue mug from <image1> as a realistic printed decal, keeping the logo shape, its orange and white colors and the word "BEANS" exactly. Keep the mug, the table and the background exactly as they are.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1.0, Seed: 1234, Size: 1024x1024, Model: qwen_image_2.1_bf16, Denoising strength: 1.0, References: 2</sub>

### A new picture from five references (txt2img)

<table><tr><td align="center" valign="top"><a href="images/multi/woman.png"><img src="images/multi/woman.png" alt="&lt;image1&gt;" width="200"></a><br><sub>&lt;image1&gt;</sub></td><td align="center" valign="top"><a href="images/multi/man.png"><img src="images/multi/man.png" alt="&lt;image2&gt;" width="200"></a><br><sub>&lt;image2&gt;</sub></td><td align="center" valign="top"><a href="images/multi/elder.png"><img src="images/multi/elder.png" alt="&lt;image3&gt;" width="200"></a><br><sub>&lt;image3&gt;</sub></td><td align="center" valign="top"><a href="images/multi/cafe.png"><img src="images/multi/cafe.png" alt="&lt;image4&gt;" width="200"></a><br><sub>&lt;image4&gt;</sub></td><td align="center" valign="top"><a href="images/multi/logo.png"><img src="images/multi/logo.png" alt="&lt;image5&gt;" width="200"></a><br><sub>&lt;image5&gt;</sub></td><td align="center" valign="top"><a href="images/multi/m_group.png"><img src="images/multi/m_group.png" alt="result" width="420"></a><br><sub>result</sub></td></tr></table>

```text
A photo of exactly three people sitting together at a small table in the coffee shop from <image4>: the woman from <image1>, the man from <image2> and the woman from <image3>, each holding a white coffee mug with the logo from <image5> printed on it. They laugh and talk. Keep every face exactly as it is. Warm daylight, photorealistic.
```

<sub>Steps: 25, Sampler: Euler, Schedule type: Qwen Base, CFG scale: 1.0, Seed: 1234, Size: 1376x768, Model: qwen_image_2.1_bf16, References: 5</sub>

The reference pictures above were made with Qwen-Image 2.1 too; their prompts are in [[Reference Pictures]].

---

Click any picture to open it in full resolution. Every example was made with this extension in Forge Neo.
