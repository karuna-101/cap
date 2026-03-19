# AR Color Capture App

A web application built with Astro, Svelte, and AR.js that captures colors from AR markers and applies them to 3D objects.

## Features

- Augmented Reality using AR.js and A-Frame
- Color capture from marker images
- Real-time 3D object color update
- Modern, attractive UI with AR-themed design
- Mobile-optimized experience

## Getting Started

1. Install dependencies:
   ```sh
   bun install
   ```

2. Start the development server:
   ```sh
   bun run dev
   ```

3. Open your browser to `http://localhost:4321`

4. Click "Start Scan" to activate the camera and begin AR experience.
5. Print or display a Hiro marker and point your camera at it to see the 3D object with captured color.
6. Click "Stop Scan" to deactivate the camera.

## Assets

- `public/object.obj`: Custom 3D model (placeholder cube; replace with your actual .obj file)
- `public/line-art.png`: Line art texture (placeholder; replace with your actual PNG image)

## Mobile Optimization

The app is optimized for mobile devices:
- Fullscreen AR scene
- Responsive UI overlay
- Touch-friendly controls
- Automatic camera access for AR

Test on mobile browsers that support WebGL and camera access (e.g., Chrome, Safari).

## Technologies Used

- Astro
- Svelte
- A-Frame
- AR.js
- Three.js

Replace the placeholder files with your actual assets for the best experience.

Astro looks for `.astro` or `.md` files in the `src/pages/` directory. Each page is exposed as a route based on its file name.

There's nothing special about `src/components/`, but that's where we like to put any Astro/React/Vue/Svelte/Preact components.

Any static assets, like images, can be placed in the `public/` directory.

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `bun install`             | Installs dependencies                            |
| `bun dev`             | Starts local dev server at `localhost:4321`      |
| `bun build`           | Build your production site to `./dist/`          |
| `bun preview`         | Preview your build locally, before deploying     |
| `bun astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `bun astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).
