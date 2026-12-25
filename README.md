# Props set in 3D

A static website with original game props, each from a game world. The start page shows all of them. Every prop has its own page with a 3D viewer: turn, zoom, switch between finished look, clay and the single texture maps, show the wireframe, hide parts.

The props were designed, modelled and textured by an AI model (DeepSeek) that writes Blender scripts. These are light web versions: the models as they are, the textures in 1K and 2K instead of 4K.

- `index.html`: start page. `media/`: pictures and turntables.
- `<prop>/`: viewer page, `model.glb`, `labels.bin` (which triangle belongs to which object), `facts.json` (names, parts, numbers), `1k/`, `2k/` and `thumb/` (textures).
- No build step and no server code. The viewer uses three.js (MIT licence, from jsDelivr) and the Barlow typeface (Open Font License, from Google Fonts).

To look at it on a computer: `python -m http.server` in this folder.
