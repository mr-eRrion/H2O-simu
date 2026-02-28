# Water Molecules Simulation Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a single-file browser-based 2D real-time water molecule simulation and make it deployable to GitHub Pages.

**Architecture:** Implement one self-contained `index.html` with embedded CSS/JS. Use a canvas animation loop for physics + rendering, plus lightweight overlay controls for runtime tuning (count/temperature/attraction/pause/reset/randomize) and stats (FPS/count/avg speed).

**Tech Stack:** HTML5, CSS3, vanilla JavaScript, Canvas 2D API, GitHub Pages.

---

### Task 1: Scaffold single-file app shell

**Files:**
- Create: `index.html`

**Step 1: Write the failing test**

Add a temporary startup assertion block inside `<script>`:

```js
(() => {
  const canvas = document.getElementById('sim');
  if (!canvas) throw new Error('TEST_FAIL: canvas #sim missing');
})();
```

**Step 2: Run test to verify it fails**

Run: `python3 -m http.server 8080`
Expected: Opening `http://localhost:8080/` throws `TEST_FAIL: canvas #sim missing` in browser console.

**Step 3: Write minimal implementation**

Create base document with:
- `<canvas id="sim"></canvas>`
- controls container and stats container placeholders
- basic styles (fullscreen canvas, overlay cards)

**Step 4: Run test to verify it passes**

Run: `python3 -m http.server 8080`
Expected: No startup assertion errors; full-window canvas visible.

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: scaffold single-file canvas simulation shell"
```

### Task 2: Add molecule state generation and reset flow

**Files:**
- Modify: `index.html`

**Step 1: Write the failing test**

Add temporary assertion in script:

```js
(() => {
  const arr = window.__debugCreateMolecules?.(10, 800, 600);
  if (!arr || arr.length !== 10) throw new Error('TEST_FAIL: molecule init count incorrect');
})();
```

**Step 2: Run test to verify it fails**

Run: `python3 -m http.server 8080`
Expected: Browser console shows `TEST_FAIL: molecule init count incorrect`.

**Step 3: Write minimal implementation**

Implement:
- molecule type `{x,y,vx,vy,radius,mass,angle,spin}`
- `createMolecules(count, width, height)`
- simple non-overlap attempts during spawn
- `resetSimulation()` using current control values
- expose `window.__debugCreateMolecules = createMolecules` during development

**Step 4: Run test to verify it passes**

Run: `python3 -m http.server 8080`
Expected: Assertion passes and reset creates correct molecule count.

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add molecule initialization and reset mechanics"
```

### Task 3: Implement physics update loop

**Files:**
- Modify: `index.html`

**Step 1: Write the failing test**

Add temporary test function:

```js
(() => {
  const m = [{x:10,y:10,vx:100,vy:0,radius:6,mass:1,angle:0,spin:0}];
  window.__debugStepPhysics?.(m, 0.1, {w:100,h:100,temp:1,attract:0});
  if (!(m[0].x > 10)) throw new Error('TEST_FAIL: integration not advancing');
})();
```

**Step 2: Run test to verify it fails**

Run: `python3 -m http.server 8080`
Expected: `TEST_FAIL: integration not advancing`.

**Step 3: Write minimal implementation**

Implement `stepPhysics(molecules, dt, env)` including:
- dt clamp
- integration (`x += vx*dt`, `y += vy*dt`, `angle += spin*dt`)
- wall collisions and bounce
- pairwise overlap/collision response
- short-range attraction force
- speed cap + temperature scaling
- expose `window.__debugStepPhysics = stepPhysics` during development

**Step 4: Run test to verify it passes**

Run: `python3 -m http.server 8080`
Expected: No physics assertion errors; visible animated movement.

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: implement molecule physics and collision updates"
```

### Task 4: Implement molecule rendering

**Files:**
- Modify: `index.html`

**Step 1: Write the failing test**

Add a temporary draw call assertion:

```js
(() => {
  if (typeof window.__debugDrawMolecule !== 'function') {
    throw new Error('TEST_FAIL: draw function missing');
  }
})();
```

**Step 2: Run test to verify it fails**

Run: `python3 -m http.server 8080`
Expected: `TEST_FAIL: draw function missing`.

**Step 3: Write minimal implementation**

Implement:
- background clear with slight alpha for subtle trails
- `drawMolecule(ctx, molecule)` drawing oxygen + two hydrogens at rotated offsets
- per-frame render of all molecules
- expose `window.__debugDrawMolecule = drawMolecule` during development

**Step 4: Run test to verify it passes**

Run: `python3 -m http.server 8080`
Expected: No draw assertion; molecules render as H2O icons.

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: render stylized water molecules on canvas"
```

### Task 5: Add UI controls and live stats

**Files:**
- Modify: `index.html`

**Step 1: Write the failing test**

Add temporary assertion:

```js
(() => {
  const ids = ['count','temp','attract','pauseBtn','resetBtn','randomBtn'];
  for (const id of ids) {
    if (!document.getElementById(id)) throw new Error(`TEST_FAIL: missing control ${id}`);
  }
})();
```

**Step 2: Run test to verify it fails**

Run: `python3 -m http.server 8080`
Expected: Fails until all controls exist and are wired.

**Step 3: Write minimal implementation**

Implement controls:
- sliders: count/temperature/attraction
- buttons: pause/resume, reset, randomize
- live text labels for slider values
- stats refresh for FPS, count, average speed

**Step 4: Run test to verify it passes**

Run: `python3 -m http.server 8080`
Expected: No control assertion errors; interactions update simulation live.

**Step 5: Commit**

```bash
git add index.html
git commit -m "feat: add runtime controls and simulation statistics"
```

### Task 6: Handle resize, cleanup debug asserts, and polish defaults

**Files:**
- Modify: `index.html`

**Step 1: Write the failing test**

Add temporary assertion:

```js
(() => {
  const ok = typeof window.__debugHandleResize === 'function';
  if (!ok) throw new Error('TEST_FAIL: resize handler missing');
})();
```

**Step 2: Run test to verify it fails**

Run: `python3 -m http.server 8080`
Expected: Fails before resize logic is implemented.

**Step 3: Write minimal implementation**

Implement:
- `resizeCanvas()` on `window.resize`
- clamp molecules inside new bounds
- pick stable defaults (e.g., count 120, temp 1.0, attract 0.35)
- remove all temporary `TEST_FAIL` assertions and debug globals not needed in final deliverable

**Step 4: Run test to verify it passes**

Run: `python3 -m http.server 8080`
Expected: Resizing keeps molecules in view; no debug test errors remain.

**Step 5: Commit**

```bash
git add index.html
git commit -m "chore: finalize resize behavior and clean debug scaffolding"
```

### Task 7: Verify GitHub Pages deployment readiness

**Files:**
- Verify: `index.html`
- Modify (if needed): `README.md`

**Step 1: Write the failing test**

Create deployment checklist in notes:
- root `index.html` present
- relative/local-only assets (none external)
- opens via static server without errors

**Step 2: Run test to verify it fails (if any item missing)**

Run: `python3 -m http.server 8080`
Expected: If checklist item missing, fix before proceeding.

**Step 3: Write minimal implementation**

If needed, add minimal README deployment section:

```md
## Deploy to GitHub Pages
1. Push to GitHub
2. Settings → Pages
3. Source: Deploy from branch
4. Branch: `main`, folder: `/ (root)`
```

**Step 4: Run test to verify it passes**

Run: `python3 -m http.server 8080`
Expected: Simulation runs locally; repository is Pages-ready.

**Step 5: Commit**

```bash
git add index.html README.md
git commit -m "docs: add github pages deployment instructions"
```
