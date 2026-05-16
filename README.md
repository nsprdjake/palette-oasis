# Palette Oasis 🌴

A polished, single-file color palette extractor for designers. Drop any image — get a gorgeous, usable palette in seconds.

**Live:** https://paletteoasis.nsprd.com
**Built:** 2026-05-16 (overnight by Jack)

## What it does

- Drag, drop, paste, or pick an image (or try a built-in sample)
- Extract 3–10 dominant colors using k-means++ clustering
- See each color's hex, RGB, HSL, and percentage coverage
- Auto-suggested color names (e.g. "Dusky Coral", "Pale Sage", "Midnight Indigo")
- Click anywhere on the image to sample a specific pixel (built-in eyedropper)
- Copy individual swatches or the whole palette with one click
- Export to CSS variables, SCSS, Tailwind config, JSON, hex list, or SVG swatch sheet
- Save palettes to localStorage — load them again any time
- Mobile-friendly, dark mode, runs 100% in the browser (zero uploads)

## Why it's useful

Jake runs Inspired Design (nsprd.com). Picking palettes from reference images is daily work for him. Most online tools either:
- require uploads (privacy / friction)
- give bad clusters with washed-out greys
- export in only one format
- have ugly UIs that designers wouldn't actually use

Palette Oasis does it locally, gives nice clusters via k-means++, and exports to every format a designer or dev would actually use.

## Built-in samples

Procedurally drawn on the fly with `<canvas>` so there are no image dependencies:
- **Desert Sunset** — Palm Springs evening colors
- **Pool Party** — Aqua + flamingo + sunshine
- **Neon Diner** — Hot pink + cyan + amber on black
- **Cactus Garden** — Sage + sand + terracotta
- **Mid-Century** — Cream + rust + teal + mustard

## Tech

- Pure HTML/CSS/JS, single file, no build step, no external libs except Google Fonts
- K-means++ clustering on downsampled image (200px max dimension for speed)
- localStorage for saved palettes
- Native clipboard API with execCommand fallback

## Run locally

```bash
open index.html
# or
python3 -m http.server 8000
```

## Roadmap (future polish)

- Color harmony picker (complementary, triadic, etc.)
- WCAG contrast checker between any two swatches
- Pantone nearest-match (offline table)
- Lock a color and re-extract around it
- Generate a tints-and-shades scale from a base color
- Share palette via URL hash
