# 01 — Anime Character Portrait Generator

Generate stunning anime character portraits with customizable hair color, outfit, mood, and background.

## Prompt Template

```
Masterful anime portrait of a [CHARACTER_DESCRIPTION] with [HAIR_COLOR] hair, wearing [OUTFIT], [EXPRESSION] expression. [BACKGROUND_SETTING]. Soft volumetric lighting, detailed eyes with light reflections, cel-shaded anime art style with painterly backgrounds. Sakura petals floating in the air. Color palette: [COLOR_PALETTE]. Studio quality, 4K detail, inspired by Makoto Shinkai and Violet Evergarden aesthetics.
```

## Variables

| Variable | Description | Examples |
|----------|-------------|----------|
| `CHARACTER_DESCRIPTION` | Character type | "young woman", "mysterious warrior", "gentle healer" |
| `HAIR_COLOR` | Hair color | "pastel pink", "silver", "deep blue" |
| `OUTFIT` | Clothing description | "a flowing white kimono", "modern streetwear with a hoodie" |
| `EXPRESSION` | Facial expression | "serene", "determined", "melancholic" |
| `BACKGROUND_SETTING` | Scene backdrop | "Golden hour cherry blossom garden", "Neon-lit rainy cyberpunk alley" |
| `COLOR_PALETTE` | Overall color feel | "warm pinks and golds", "cool blues and silver" |

## Example

![Anime Portrait](../examples/01-anime-portrait.png)

**Prompt used:** `young woman | pastel pink | flowing white kimono | serene | Golden hour cherry blossom garden | warm pinks and golds`

## Settings

- **Model:** Flux Schnell (also works with Dev)
- **Steps:** 4
- **Sampler:** Euler
- **CFG:** 1.0
- **Resolution:** 1024×1024
