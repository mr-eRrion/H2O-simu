# Water Molecules Browser Simulation Design

## Scope
- Build a browser-based 2D real-time water molecule simulation.
- Deliver as a single `index.html` file (no external libraries, no build tooling).
- Make it deployable on GitHub Pages from repository root.

## Chosen Approach
- **Simulation style:** 2D real-time particle simulation.
- **Realism level:** Arcade-realistic.
- **Architecture:** HTML + CSS + JavaScript in one file, canvas-driven render loop.

## Functional Design

### Simulation Model
- Represent each molecule as one moving body with state:
  - position `(x, y)`
  - velocity `(vx, vy)`
  - radius, mass
  - orientation angle and spin
- Use frame loop with delta-time (`requestAnimationFrame`).
- Physics update per frame:
  1. Integrate movement from velocity.
  2. Resolve wall bounces.
  3. Resolve close-contact molecule collisions (elastic-like).
  4. Apply short-range attractive force to mimic liquid clustering.
- Add speed cap and dt clamp for stability.

### Rendering
- Fullscreen canvas background.
- Render each molecule as a stylized H2O icon:
  - one larger oxygen circle
  - two smaller hydrogens at fixed local offsets
  - icon rotated by molecule angle
- Optional subtle trail/fade via translucent canvas clear.

### UI Controls
- Overlay panel includes:
  - molecule count slider
  - temperature slider (speed scaling)
  - attraction strength slider
  - pause/resume button
  - reset button
  - randomize button
- Stats panel includes:
  - FPS
  - molecule count
  - average speed

### Responsiveness
- Canvas resizes with viewport changes.
- Molecules are clamped back within bounds on resize.

## Non-Functional Requirements
- Single-file deliverable.
- Smooth runtime on typical laptop browsers with moderate molecule count (~80-160 default).
- No network dependency at runtime.

## Deployment Design (GitHub Pages)
- Keep `index.html` at repository root.
- Push repository to GitHub.
- Enable Pages from `main` branch root (`/`).
- Access at `https://<username>.github.io/<repo>/`.

## Acceptance Criteria
- Opening `index.html` locally shows animated molecules.
- Controls update simulation behavior in real time.
- Pause/resume and reset operate correctly.
- Page deploys and runs on GitHub Pages without build steps.
