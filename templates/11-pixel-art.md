# 11 — Pixel Art Scene Generator

Generate beautiful 16-bit pixel art scenes for any setting.

## Prompt Template

```
Detailed pixel art scene of a [SCENE_DESCRIPTION], [LIGHTING_DESCRIPTION]. [KEY_ELEMENTS]. 16-bit retro game aesthetic, clean pixel edges, [COLOR_PALETTE] color palette, [PERSPECTIVE] perspective, no text, professional pixel art quality
```

## Variables

| Variable | Description | Examples |
|----------|-------------|----------|
| `SCENE_DESCRIPTION` | The scene | "cozy fantasy tavern interior", "neon-lit cyberpunk city street at night" |
| `LIGHTING_DESCRIPTION` | Lighting | "warm candlelight glowing on wooden tables", "neon signs reflecting off rain-slicked pavement" |
| `KEY_ELEMENTS` | Scene details | "adventurers sitting at the bar, potions on shelves" |
| `COLOR_PALETTE` | Colors | "rich warm amber and deep brown", "neon pink and electric blue" |
| `PERSPECTIVE` | View type | "isometric", "side-scrolling game" |

## Example

![Pixel Art](../examples/11-pixel-art.png)

**Prompt used:** `neon-lit cyberpunk city street at night | neon signs reflecting off rain-slicked pavement | street food vendor with steam rising, flying cars | neon pink and electric blue | side-scrolling game`

## Settings

- **Model:** Flux Schnell (also works with Dev)
- **Steps:** 4
- **Sampler:** Euler
- **CFG:** 1.0
- **Resolution:** 1024×1024
