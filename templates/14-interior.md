# 14 — Interior Design Visualization Generator

Generate photorealistic interior design visualizations for any style.

## Prompt Template

```
Professional interior design visualization of a [STYLE] [ROOM_TYPE], [FURNITURE_DESCRIPTION], [FLOORING_AND_WALLS], [LIGHTING_SOURCE], [DECOR_ELEMENTS], [PLANTS_ACCESSORIES], [COLOR_DESCRIPTION] color palette, architectural photography style, [ATMOSPHERE]
```

## Variables

| Variable | Description | Examples |
|----------|-------------|----------|
| `STYLE` | Design style | "modern Scandinavian", "serene Japanese-inspired", "industrial loft" |
| `ROOM_TYPE` | Room type | "living room", "bedroom", "home office" |
| `FURNITURE_DESCRIPTION` | Main furniture | "minimalist furniture with clean lines, gray linen sofa" |
| `FLOORING_AND_WALLS` | Surfaces | "light oak wood flooring, white walls" |
| `LIGHTING_SOURCE` | Light source | "large window with natural light streaming in" |
| `DECOR_ELEMENTS` | Decoration | "floating shelves with curated decor", "shoji screen room divider" |
| `PLANTS_ACCESSORIES` | Plants/accents | "potted monstera plant", "indoor bonsai tree" |
| `COLOR_DESCRIPTION` | Color feel | "warm neutral", "muted earth tone with cream and natural wood" |
| `ATMOSPHERE` | Mood/camera | "wide angle lens, soft natural lighting", "calm zen atmosphere" |

## Example

![Interior](../examples/14-interior.png)

**Prompt used:** `modern Scandinavian | living room | minimalist furniture with clean lines, gray linen sofa | light oak wood flooring, white walls | large window with natural light streaming in | floating shelves with curated decor | potted monstera plant | warm neutral | wide angle lens, soft natural lighting`

## Settings

- **Model:** Flux Schnell (also works with Dev)
- **Steps:** 4
- **Sampler:** Euler
- **CFG:** 1.0
- **Resolution:** 1536×1024
