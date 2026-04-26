# Mixing HTML and WebGL — Three.js Journey

Quick recap of the **Mixing HTML and WebGL** lesson from [Three.js Journey](https://threejsjourney.com/) by Bruno Simon.

## What this project covers

This project demonstrates how to combine a Three.js 3D scene with regular HTML UI elements so both layers feel integrated. It includes 3D annotation points projected into screen space, occlusion checks with raycasting, and CSS-based interactions for clean, readable tooltips.

- **Hybrid UI approach** where WebGL renders the model and HTML renders labels/tooltips.
- **3D-to-2D point projection** using `Vector3.project(camera)` to position DOM elements.
- **Occlusion-aware visibility** with `Raycaster` so points only appear when not blocked by geometry.
- **Interactive hotspot system** made of `.point` elements with hover text content.
- **Polished scene foundation** with model loading, environment lighting, loading transition, and responsive rendering.

## What I built

- Created a Three.js scene with `PerspectiveCamera`, `OrbitControls`, and a shadow-enabled `WebGLRenderer`.
- Loaded the `DamagedHelmet` glTF model and applied custom scale/rotation for framing.
- Added an environment cube map used for both `scene.background` and `scene.environment`.
- Implemented a shared `LoadingManager` with:
  - DOM loading bar progress updates
  - shader overlay fade-out using GSAP
  - delayed scene readiness to reveal points at the right moment
- Built three annotation points with:
  - fixed 3D positions in world space
  - matching HTML nodes (`.point-0`, `.point-1`, `.point-2`)
  - hoverable text descriptions in the DOM
- Added a per-frame sync step that:
  - projects each 3D point into normalized device coordinates
  - converts projected coordinates into pixel translation for each HTML point
  - tests line-of-sight with a `Raycaster` to toggle the `visible` class
- Styled labels and tooltips in CSS with transitions for smooth appearance.
- Added responsive resize handling for camera projection, renderer size, and pixel ratio.

## What I learned

### 1) How to combine DOM and WebGL effectively

- WebGL is great for 3D rendering, but HTML/CSS is often better for rich text UI.
- Keeping annotations in the DOM makes styling, hover states, and layout easier to iterate.
- A layered architecture gives both flexibility and performance when used carefully.

### 2) How to anchor HTML to 3D world positions

- `Vector3.project(camera)` converts world coordinates into screen-space coordinates.
- From normalized coordinates, I can compute pixel offsets for DOM transforms.
- Updating these values every frame keeps labels visually attached while the camera moves.

### 3) Why occlusion checks are essential for believable annotations

- Without occlusion testing, points can appear through the model and break immersion.
- Casting a ray from camera to projected point detects blocking geometry.
- Showing labels only when visible creates a much more coherent user experience.

### 4) How to structure an annotation system

- Each point can be represented by a pair: a 3D position and a DOM element reference.
- A simple array-based structure makes it easy to add, remove, or tune annotations.
- Centralized update logic keeps behavior consistent across all points.

### 5) How CSS interactions complement 3D scenes

- Label visibility transitions (`scale`, `opacity`) provide clean visual feedback.
- Hover-based tooltip reveal is straightforward with DOM, compared to in-shader text solutions.
- Small UI details significantly improve readability and user guidance in 3D experiences.

### 6) Presentation quality comes from coordinated layers

- Scene loading, camera controls, lighting, and HTML overlays must feel synchronized.
- Performance and clarity improve when each layer has a clear responsibility.
- Mixing HTML and WebGL is not just technical; it is a UX design pattern for 3D apps.

## Run the project

```bash
npm install
npm run dev
```

## Credits

Part of the **Three.js Journey** course by Bruno Simon.
