# Flying V Builder

A 3D product configurator for a Gibson-style Flying V electric guitar, built for the school project "3D-Objekt im Web".
I modelled the guitar in Blender, exported it as glTF and display it in the browser with Three.js and Threlte inside a SvelteKit site.

## Features

- **Konfigurator component** (`src/lib/Konfigurator.svelte`) with orbit, zoom and camera views (headstock, neck, pickups, bridge, controls, back)
- **Body finishes:** 12 finishes including sunbursts, flame maple, metallic and a custom colour picker
- **Surfaces:** gloss, satin, matte, metal flake and relic (procedurally generated wear, flake normal map, smudged clearcoat)
- **Geometry changes:**
  - Body shape sliders (shoulders and wings) using morph targets
  - Headstock shape (pointed, rounded, split) using morph targets
  - Vibrola tailpiece arm moved by a bone (drag it to bend the pitch)
- **'67 or '58 layout**, plus hardware, pickups, pickguard, knobs, fretboard and inlays
- **Stickers** that you click onto the body (they follow the body shape)
- **Exploded view** with labels for every part
- **Playable strings:** click a string or press 1–6 to play it, S to strum (Karplus–Strong synthesis with the Web Audio API)
- **Studio and stage lighting**, turntable mode and screenshot export
- **Live price and build summary**, plus a share link that saves the whole configuration in the URL
- **Loading screen** with progress while the model loads

## Tech stack

- [Blender](https://www.blender.org/) – modelling, shape keys, armature, glTF export
- [SvelteKit](https://svelte.dev/) with Svelte 5 runes, static adapter
- [Three.js](https://threejs.org/) and [Threlte](https://threlte.xyz/)
- [Tailwind CSS v4](https://tailwindcss.com/)
- ESLint and Prettier

## Getting started

```bash
npm install
npm run dev
```

Open http://localhost:5173.

```bash
npm run build     # static build into /build
npm run preview   # preview the build
npm run lint      # Prettier + ESLint
```

## Project structure

```
src/
  lib/
    Konfigurator.svelte     the configurator component
    config.svelte.js        options, prices, state, share link
    audio.js                string synthesis
    stickers.js             sticker designs
    scene/
      Scene.svelte          camera, lights, environment
      Guitar.svelte         model loading, materials, morphs, bone, stickers, exploded view
      StageBeams.svelte     stage light beams
      finishes.js           procedural body finishes
    ui/                     loader, panel, top bar, summary
  routes/
    +page.svelte            landing page using <Konfigurator />
static/
  models/FlyingV.glb        the exported Blender model
```

## Author

Orest Bashi
