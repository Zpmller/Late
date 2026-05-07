# Late

Late is a custom Codex animated pet: a compact chibi boxing-cat mascot with a dark navy helmet-like head, orange striped ears, yellow-pink eyes, deep navy boxing gloves, a white body, and tiny white pointed feet.

## Files

- `pet.json` - Codex pet manifest.
- `spritesheet.webp` - Final 8x9 Codex pet atlas, 1536x1872 RGBA WebP.
- `qa/contact-sheet.png` - Contact sheet for checking every animation row.
- `qa/videos/` - Preview loops for each animation state.

## Animation Rows

Late includes the standard Codex pet states:

- `idle`
- `running-right`
- `running-left`
- `waving`
- `jumping`
- `failed`
- `waiting`
- `running`
- `review`

The directional running rows use a marching goose-step kick cycle, with the small white pointed feet kept visible. The `running` row is a push-up loop using the boxing gloves as grounded hands.

## Installation

Copy the repository contents into a Codex pet folder:

```text
<CODEX_HOME>/pets/late/
  pet.json
  spritesheet.webp
```

The manifest expects `spritesheet.webp` to sit next to `pet.json`.

## QA

The generated atlas was validated as:

- Format: WebP
- Mode: RGBA
- Size: 1536x1872
- Validation errors: none
- Review warnings: none
