# 07 — Book Cover Concept Generator

Generate professional book cover art concepts for any genre.

## Prompt Template

```
Professional book cover art, [GENRE] genre. [SCENE_DESCRIPTION]. [MOOD] atmosphere with [LIGHTING]. Cinematic composition with clear upper third for title text space. [ART_STYLE_DIRECTION]. Rich color grading: [COLOR_GRADING]. No text, no title, no author name — art only. Commercial publishing quality, 6x9 portrait aspect ratio feel.
```

## Variables

| Variable | Description | Examples |
|----------|-------------|----------|
| `GENRE` | Book genre | "dark fantasy", "sci-fi thriller", "literary fiction", "romance" |
| `SCENE_DESCRIPTION` | Cover scene | "A lone figure standing before an enormous ancient gate carved into a mountain" |
| `MOOD` | Emotional tone | "mysterious and foreboding", "hopeful yet melancholic", "tense and electric" |
| `LIGHTING` | Light treatment | "dramatic rim lighting from behind", "soft golden hour warmth" |
| `ART_STYLE_DIRECTION` | Rendering style | "Photorealistic with painterly edges", "Moody illustration with ink textures" |
| `COLOR_GRADING` | Color palette | "deep purples and burnished gold", "desaturated teal and orange" |

## Example

![Book Cover](../examples/07-book-cover.png)

**Prompt used:** `dark fantasy | A lone figure standing before an enormous ancient gate carved into a mountain, runes glowing faintly | mysterious and foreboding | dramatic rim lighting from behind | Digital painting with painterly textures | deep purples and burnished gold`

## Settings

- **Model:** Flux Schnell (also works with Dev)
- **Steps:** 4
- **Sampler:** Euler
- **CFG:** 1.0
- **Resolution:** 1024×1024
