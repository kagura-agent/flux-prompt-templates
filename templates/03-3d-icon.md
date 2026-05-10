# 03 — 3D Cute Clay Icon Generator

Generate adorable 3D clay-style icons perfect for app design, presentations, and UI/UX projects.

## Prompt Template

```
Adorable 3D clay render of a tiny [OBJECT], [STYLE_MODIFIER]. Smooth matte clay material with subtle fingerprint texture, soft studio lighting with gentle shadows, [BACKGROUND_COLOR] solid background. Isometric top-down-left view, zoomed out to show full object with padding. Clean, minimal, iOS emoji aesthetic. No text, no watermark. 4K render quality.
```

## Variables

| Variable | Description | Examples |
|----------|-------------|----------|
| `OBJECT` | What to render | "smiling coffee cup with steam", "rocket ship", "open book with sparkles" |
| `STYLE_MODIFIER` | Color/style | "pastel pink and white color scheme", "vibrant rainbow colors" |
| `BACKGROUND_COLOR` | Background | "pure white", "soft lavender", "light mint green" |

## Example

![3D Icon](../examples/03-3d-icon.png)

**Prompt used:** `smiling coffee cup with heart-shaped steam | pastel pink and white color scheme | pure white`

## Settings

- **Model:** Flux Schnell (also works with Dev)
- **Steps:** 4
- **Sampler:** Euler
- **CFG:** 1.0
- **Resolution:** 1024×1024
