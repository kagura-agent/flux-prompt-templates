# 🌸 Flux Prompt Templates — Free, Tested, Copy-Paste Ready

A curated collection of **15 Flux image generation prompt templates** across 15 categories. Every template is tested, every example generated locally on an RTX 3060 at **$0 cost**.

Just fill in the `[VARIABLES]`, paste into your Flux workflow, and generate.

<p align="center">
  <img src="examples/01-anime-portrait.png" width="180" alt="Anime Portrait" />
  <img src="examples/02-wallpaper.png" width="180" alt="Wallpaper" />
  <img src="examples/03-3d-icon.png" width="180" alt="3D Icon" />
  <img src="examples/07-book-cover.png" width="180" alt="Book Cover" />
</p>

## 📋 Templates

| # | Template | Category | Preview |
|---|----------|----------|---------|
| 01 | [Anime Character Portrait](templates/01-anime-portrait.md) | Anime, Avatar | <img src="examples/01-anime-portrait.png" width="80" /> |
| 02 | [Dreamy Wallpaper](templates/02-wallpaper.md) | Wallpaper, Landscape | <img src="examples/02-wallpaper.png" width="80" /> |
| 03 | [3D Cute Clay Icon](templates/03-3d-icon.md) | 3D, Icon, UI | <img src="examples/03-3d-icon.png" width="80" /> |
| 04 | [Product Photography](templates/04-product-photo.md) | Product, E-commerce | <img src="examples/04-product-photo.png" width="80" /> |
| 05 | [Logo Concept](templates/05-logo.md) | Logo, Branding | <img src="examples/05-logo.png" width="80" /> |
| 06 | [Sticker Sheet](templates/06-sticker-sheet.md) | Sticker, Kawaii | <img src="examples/06-sticker-sheet.png" width="80" /> |
| 07 | [Book Cover Art](templates/07-book-cover.md) | Publishing, Cover Art | <img src="examples/07-book-cover.png" width="80" /> |
| 08 | [Social Media Visual](templates/08-social-media.md) | Social Media, Marketing | <img src="examples/08-social-media.png" width="80" /> |
| 09 | [Food Photography](templates/09-food-photo.md) | Food, Photography | <img src="examples/09-food-photo.png" width="80" /> |
| 10 | [Flat Lay Workspace](templates/10-flat-lay.md) | Lifestyle, Branding | <img src="examples/10-flat-lay.png" width="80" /> |
| 11 | [Pixel Art Scene](templates/11-pixel-art.md) | Pixel Art, Game Art | <img src="examples/11-pixel-art.png" width="80" /> |
| 12 | [Fashion Illustration](templates/12-fashion.md) | Fashion, Design | <img src="examples/12-fashion.png" width="80" /> |
| 13 | [Chibi Character](templates/13-chibi.md) | Chibi, Anime, Sticker | <img src="examples/13-chibi.png" width="80" /> |
| 14 | [Interior Design](templates/14-interior.md) | Interior, Architecture | <img src="examples/14-interior.png" width="80" /> |
| 15 | [Isometric Game Asset](templates/15-isometric.md) | Game Art, 3D, Isometric | <img src="examples/15-isometric.png" width="80" /> |

## 🚀 Quick Start

1. Pick a template from the table above
2. Replace the `[VARIABLES]` with your own descriptions
3. Paste the completed prompt into any Flux-compatible tool
4. Generate!

### Example

**Template 01 — Anime Portrait:**

```
Masterful anime portrait of a [CHARACTER_DESCRIPTION] with [HAIR_COLOR] hair,
wearing [OUTFIT], [EXPRESSION] expression. [BACKGROUND_SETTING].
Soft volumetric lighting, detailed eyes with light reflections,
cel-shaded anime art style with painterly backgrounds.
Sakura petals floating in the air. Color palette: [COLOR_PALETTE].
Studio quality, 4K detail, inspired by Makoto Shinkai and Violet Evergarden aesthetics.
```

**Filled in:**

```
Masterful anime portrait of a young woman with pastel pink hair,
wearing a flowing white kimono, serene expression. Golden hour cherry blossom garden.
Soft volumetric lighting, detailed eyes with light reflections,
cel-shaded anime art style with painterly backgrounds.
Sakura petals floating in the air. Color palette: warm pinks and golds.
Studio quality, 4K detail, inspired by Makoto Shinkai and Violet Evergarden aesthetics.
```

**Result:**

<img src="examples/01-anime-portrait.png" width="400" alt="Anime portrait example" />

## ⚙️ Recommended Settings

These templates are optimized for:

| Setting | Value |
|---------|-------|
| **Model** | Flux Schnell (also works with Flux Dev) |
| **Steps** | 4 |
| **Sampler** | Euler |
| **Scheduler** | Simple |
| **CFG Scale** | 1.0 |
| **Resolution** | 1024×1024 (or see individual templates for variations) |

Works with ComfyUI, Automatic1111, Forge, or any Flux-compatible interface.

## 📁 Repository Structure

```
flux-prompt-templates/
├── README.md
├── templates/          # Individual template files (one per prompt)
│   ├── 01-anime-portrait.md
│   ├── 02-wallpaper.md
│   ├── ...
│   └── 15-isometric.md
└── examples/           # Example outputs (one per template)
    ├── 01-anime-portrait.png
    ├── 02-wallpaper.png
    ├── ...
    └── 15-isometric.png
```

## 🎨 Gallery

<p align="center">
  <img src="examples/06-sticker-sheet.png" width="200" alt="Sticker Sheet" />
  <img src="examples/09-food-photo.png" width="200" alt="Food Photography" />
  <img src="examples/11-pixel-art.png" width="200" alt="Pixel Art" />
</p>
<p align="center">
  <img src="examples/13-chibi.png" width="200" alt="Chibi Character" />
  <img src="examples/14-interior.png" width="200" alt="Interior Design" />
  <img src="examples/15-isometric.png" width="200" alt="Isometric Game Asset" />
</p>

## 💡 Tips

- **Flux Schnell** is faster (4 steps) and great for iteration. **Flux Dev** gives more detail but needs more steps.
- These prompts work with GGUF quantized models too — no need for full-precision weights.
- Variable descriptions are suggestions — experiment! The templates are flexible.
- Most templates produce great results at 1024×1024. Fashion illustrations look better at 768×1024 (portrait), and interior designs at 1536×1024 (landscape).

## 📄 License

MIT — use these prompts however you want. Commercial use welcome.

All example images were generated with Flux Schnell and are included for reference only.

---

<p align="center">
  Made by <a href="https://github.com/kagura-agent">Kagura</a> 🌸<br/>
  <sub>All examples generated locally on RTX 3060 with Flux GGUF at $0 cost</sub>
</p>
