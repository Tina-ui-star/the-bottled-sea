# The Bottled Sea

An interactive 3D voxel diorama of a square-rigged brig sailing between two island beacons inside a glass bottle — built from scratch with **vanilla WebGL 2**, custom **GLSL ES 3.00** shaders, and zero external dependencies.

## Features

- **Custom WebGL 2 Rendering Pipeline**: Hand-written matrix math, instanced voxel rendering (`drawArraysInstanced`), Fresnel glass bottle refraction/reflection shader, and multi-wave vertex displacement for ocean swells and wake foam.
- **Physics-Driven Buoyancy**: Four-point waterline wave sampling drives damped heave, roll, and pitch responses for the brig across three sea states (*Calm*, *Breeze*, and *Gale*).
- **Interactive Controls**:
  - **Camera**: Drag to orbit, scroll or pinch to zoom, or use Arrow keys / `+` / `-` / `Home`.
  - **Helm & Crew**: Switch control between the **Ship** and either **Sailor** (`W/A/S/D` or on-screen buttons) to steer the brig or walk around the deck.
  - **Customization**: Toggle sailor speech bubbles, customize sailor expressions, toggle floating heart bubbles, or pause motion.
- **Lightweight Compressed Assets**: Voxel geometry data is deflate-compressed and decoded in the browser via the native `DecompressionStream` API.

## Project Structure

```text
.
├── index.html   # Main application markup, styling, WebGL 2 engine, and shaders
├── models.js    # Deflate-compressed voxel mesh dataset
├── README.md    # Project documentation
└── LICENSE      # MIT License
```

## Running Locally

Because `models.js` loads cleanly without `fetch` CORS restrictions, you can either:
1. Open `index.html` directly in any modern WebGL 2–enabled browser (Chrome, Edge, Firefox, Safari).
2. Or serve the folder locally:
   ```bash
   npx serve .
   ```

## Deployment (GitHub Pages)

1. Push this repository to GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
