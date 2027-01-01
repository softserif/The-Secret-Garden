# The Secret Garden

An interactive botanical dream by Christina Wang — an immersive woodland that blooms wherever you touch.

## Run locally

The GitHub repository includes the complete source in `source.zip`. Download and extract it (or unzip it from the repository root). No npm install or build step is required. From the extracted project directory:

```sh
python3 -m http.server 8000 --directory dist
```

Open http://localhost:8000 in your browser.

## Experience

- Plant cosmos, poppies, moonflowers, irises, and dahlias with a click or touch.
- On phones and tablets, swipe up/down to walk through the woodland, swipe sideways to look around, and tap to plant without accidentally sowing while navigating.
- The Explore depth slider provides direct forward/back navigation in portrait and landscape. On desktop, scroll to move through the forest's layered perspective.
- Choose Moonlight, Rose Dawn, or Golden Hour.
- Watch Blender-rendered blossoms unfold, insects roam, and moving light shafts illuminate the garden.
- The experience supports reduced motion, keyboard planting, local browser persistence, and image export.

## Source

- `dist/index.html` — page and controls
- `dist/style.css` — responsive layouts and typography
- `dist/garden.js` — canvas renderer, projected 3D insect geometry, animation, planting, lighting, and camera
- `dist/assets/` — botanical sprites, forest textures, images, and fonts
- `design/` — Blender/Python scripts for regenerating botanical and forest renders

The original Blender scenes can be regenerated using the scripts in `design/`; the browser-ready assets are included. For GitHub Pages, publish the contents of `dist/` as the static site. No credentials or hosting-specific settings are required.

Font licenses are included alongside their assets.
