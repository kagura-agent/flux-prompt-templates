# 12 — Fashion Illustration Generator

Generate editorial-quality fashion illustrations for any style.

## Prompt Template

```
Fashion illustration of a [FIGURE_DESCRIPTION] wearing [OUTFIT_DESCRIPTION], [ACCESSORIES], [POSE] pose, clean white background, fashion sketch style with [RENDERING_STYLE], elongated proportions, editorial [STYLE_CATEGORY] illustration, [COLOR_PALETTE] color palette
```

## Variables

| Variable | Description | Examples |
|----------|-------------|----------|
| `FIGURE_DESCRIPTION` | Model type | "stylish young woman", "elegant model" |
| `OUTFIT_DESCRIPTION` | Clothing | "oversized pastel lavender hoodie, wide-leg cargo pants, chunky sneakers" |
| `ACCESSORIES` | Accessories | "crossbody mini bag", "gold jewelry accents" |
| `POSE` | Pose style | "confident relaxed", "three-quarter elegant" |
| `RENDERING_STYLE` | Art technique | "watercolor accents", "ink linework and watercolor rendering" |
| `STYLE_CATEGORY` | Fashion category | "trendy streetwear", "haute couture" |
| `COLOR_PALETTE` | Colors | "soft pastel", "rich jewel-tone with gold highlights" |

## Example

![Fashion](../examples/12-fashion.png)

**Prompt used:** `elegant model | flowing floor-length evening gown with dramatic draping | gold jewelry accents | three-quarter elegant | ink linework and watercolor rendering | haute couture | rich jewel-tone with gold highlights`

## Settings

- **Model:** Flux Schnell (also works with Dev)
- **Steps:** 4
- **Sampler:** Euler
- **CFG:** 1.0
- **Resolution:** 768×1024
