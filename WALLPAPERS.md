# Wallpaper provenance

The images in `backgrounds/` are original digital paintings generated
procedurally by a Python script, using a small
numpy toolkit: layered silhouettes,
fractal noise, depth fog, light shafts, bloom and a filmic tone curve,
rendered at 3840×2160 and saved as WebP. A last step, the green grade, maps each
picture's brightness onto the greens of the theme palette in `colors.toml`
(black, `#0F3D1F`, `#008F23`, `#00FF41`, `#6BFF9E`, `#D4FFE0`, with lime and
mint leanings where the original was warm or blue). The grade also sinks the
mid-tones (a gamma of 2.5 for the forest, 2.2 for the gate, 1.3 for the blossom) so
fog and glow stay dim behind windows. In the forest and gate the brightest light is
capped at `#008F23`, the darkest green in the palette, so the sun and portal read as
a dark green glow rather than pale mint.
The emblem `unlock.webp` is the word OMARCHY in Elder Futhark runes, drawn as
strokes by the same generator and rasterised with librsvg.

They contain no screenshots, textures, logos or other assets from any game or
other work, and were not made with AI image generation.

| File                          | Description                                                  |
| ----------------------------- | ------------------------------------------------------------ |
| `backgrounds/1-gate.webp`     | A glowing ring gate at the top of a mossy stone stair        |
| `backgrounds/2-forest.webp`   | A misty ancient forest, sun rays falling on a flower meadow  |
| `backgrounds/3-blossom.webp`  | A flowering cherry branch against a green aurora over a lake |
| `unlock.webp`                 | OMARCHY in Elder Futhark runes, in three palette greens      |

The three scenes are built around emerald light, mossy stone, ancient trees,
blossom and fields of flowers. They are composed from scratch in code; no
screenshot or game image was traced, edited or used as a texture.

The artwork is released under the same [MIT License](LICENSE) as the rest of
the theme.
