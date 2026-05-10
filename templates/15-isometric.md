# 15 — Isometric Game Asset Generator

Generate charming isometric 3D game buildings and structures for any setting.

## Prompt Template

```
Isometric 3D render of a [BUILDING_DESCRIPTION], [EXTERIOR_DETAILS], [INTERIOR_HINT], [AMBIENT_DETAILS], [ART_STYLE] game art, clean edges, vibrant hand-painted texture style, single [STRUCTURE_TYPE] on [BACKGROUND_TYPE] background, mobile game quality asset
```

## Variables

| Variable | Description | Examples |
|----------|-------------|----------|
| `BUILDING_DESCRIPTION` | Building type | "charming medieval blacksmith workshop", "futuristic space station module" |
| `EXTERIOR_DETAILS` | Outside look | "stone walls with wooden beams, smoking chimney" |
| `INTERIOR_HINT` | Visible inside | "anvil visible through open door", "holographic displays through windows" |
| `AMBIENT_DETAILS` | Surroundings | "small garden with herbs, warm lighting from forge inside" |
| `ART_STYLE` | Art direction | "low poly stylized", "sci-fi" |
| `STRUCTURE_TYPE` | Object type | "building", "structure" |
| `BACKGROUND_TYPE` | Background | "clean", "clean dark" |

## Example

![Isometric](../examples/15-isometric.png)

**Prompt used:** `charming medieval blacksmith workshop | stone walls with wooden beams, smoking chimney | anvil visible through open door | small garden with herbs, warm lighting from forge inside | low poly stylized | building | clean`

## Settings

- **Model:** Flux Schnell (also works with Dev)
- **Steps:** 4
- **Sampler:** Euler
- **CFG:** 1.0
- **Resolution:** 1024×1024
