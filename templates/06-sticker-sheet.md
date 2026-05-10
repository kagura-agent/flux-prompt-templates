# 06 — Sticker Sheet Generator

Generate adorable sticker sheets with themed sets of cute characters and objects.

## Prompt Template

```
Cute kawaii sticker sheet, 6 individual stickers arranged in a grid on white background. Theme: [THEME]. Style: [ART_STYLE], thick black outlines, vibrant colors. Each sticker features [STICKER_SUBJECTS]. White die-cut border around each sticker. Clean flat white background, no shadows, print-ready quality. Consistent [COLOR_PALETTE] color palette across all stickers.
```

## Variables

| Variable | Description | Examples |
|----------|-------------|----------|
| `THEME` | Sticker theme | "cozy coffee shop", "space adventure", "cottagecore garden" |
| `ART_STYLE` | Art style | "Japanese kawaii chibi", "retro 90s cartoon", "watercolor hand-drawn" |
| `STICKER_SUBJECTS` | Items in set | "coffee cups, pastries, a tiny barista cat, latte art, beans" |
| `COLOR_PALETTE` | Color scheme | "pastel pink and brown", "vibrant neon", "soft earth tones" |

## Example

![Sticker Sheet](../examples/06-sticker-sheet.png)

**Prompt used:** `cozy coffee shop | Japanese kawaii chibi | coffee cups, pastries, a tiny barista cat, latte art, beans | pastel pink and brown`

## Settings

- **Model:** Flux Schnell (also works with Dev)
- **Steps:** 4
- **Sampler:** Euler
- **CFG:** 1.0
- **Resolution:** 1024×1024
