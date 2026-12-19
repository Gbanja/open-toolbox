# Architecture

Open Toolbox is one static file, `index.html`, with no build step.

- **Data:** the `CATS` array in the script holds categories. Each tool is a 6-item array: `[name, url, what it does, why it fits, how to earn, license]`. License codes: `P` permissive, `C` copyleft, `S` source-available, `R` resource.
- **AI tools:** the `AI` object maps category ids to AI tool rows; they render in a highlighted section at the end of each category.
- **Rendering:** `draw()` filters the flattened list by category, license, search text and saved state, then builds HTML with template strings. All data passes through `esc()` before insertion.
- **State:** saved tools live in `localStorage` under `ot-saved`, wrapped in try/catch so the page works without storage.
- **Styling:** CSS custom properties with `light-dark()` for themes; fonts Red Hat Display and Red Hat Text from Google Fonts.
- **3D and motion:** Three.js r128 draws the hero constellation on `#scene` (paused when off screen); GSAP 3.12.5 + ScrollTrigger run the entrance and scroll reveals. Both load from cdnjs and are optional: the list renders without them. `prefers-reduced-motion` gets one still frame.
