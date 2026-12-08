<div align="center">

# 🌸 LEGO‑style Lily Bouquet

### *~170,000 tiny voxel cubes. One draw call. Zero dependencies.*

A hand‑crafted, procedurally generated lily bouquet — built out of LEGO‑style cubes, lit with soft shadows, and spinning in real time in your browser.

[![Live Demo](https://img.shields.io/badge/▶_live_demo-open-ff4d94?style=for-the-badge)](https://essech7.github.io/lego-lily-bouquet/)
[![Three.js](https://img.shields.io/badge/three.js-r160-000000?style=for-the-badge&logo=three.js&logoColor=white)](https://threejs.org/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![License](https://img.shields.io/badge/license-MIT-3fb950?style=for-the-badge)](LICENSE)
[![No Build Step](https://img.shields.io/badge/build_step-none-8b5cf6?style=for-the-badge)](#)

<img src="https://img.shields.io/badge/cubes-~170,000-ff6b9d?style=flat-square" />
<img src="https://img.shields.io/badge/draw_calls-1-4caf50?style=flat-square" />
<img src="https://img.shields.io/badge/file_size-1_file-ffb300?style=flat-square" />
<img src="https://img.shields.io/badge/dependencies-0-blue?style=flat-square" />

</div>

---

## ✨ What is this?

A single self‑contained `index.html` that renders an interactive, rotating bouquet of lilies — every petal, leaf, stem, stamen, bud, and sprig of baby's‑breath is **built from tiny voxel cubes** (about **170,000** of them), all drawn in **one `InstancedMesh` draw call** with soft shadows and tone‑mapped lighting.

No frameworks. No build step. No `node_modules`. Just open it in a browser and it runs.

<br />

## 🎮 Controls

| Key | Action |
| :---: | :--- |
| 🖱️ **Drag / Scroll** | Rotate / zoom the camera |
| <kbd>Space</kbd> | Pause / resume the spin |
| <kbd>R</kbd> | Generate a **new random bouquet** |
| <kbd>1</kbd> | **Stargazer** — pink petals, dark centre |
| <kbd>2</kbd> | **White** — ivory petals, chartreuse heart |
| <kbd>3</kbd> | **Pink** — soft blush petals |
| <kbd>4</kbd> | **Mix** — random variety per flower head |
| <kbd>S</kbd> | **Save a screenshot** as PNG |

<br />

## 🌷 Flower varieties

<table>
  <tr>
    <th align="center">Variety</th>
    <th align="center">Key</th>
    <th align="center">Palette</th>
  </tr>
  <tr>
    <td align="center"><strong>🌺 Stargazer</strong></td>
    <td align="center"><kbd>1</kbd></td>
    <td align="center">White → vivid pink petals, deep magenta centre, orange anthers</td>
  </tr>
  <tr>
    <td align="center"><strong>🤍 White</strong></td>
    <td align="center"><kbd>2</kbd></td>
    <td align="center">Ivory petals with pale chartreuse heart, golden anthers</td>
  </tr>
  <tr>
    <td align="center"><strong>🌸 Pink</strong></td>
    <td align="center"><kbd>3</kbd></td>
    <td align="center">Soft blush petals with warm pink gradient, amber anthers</td>
  </tr>
  <tr>
    <td align="center"><strong>🎨 Mix</strong></td>
    <td align="center"><kbd>4</kbd></td>
    <td align="center">Random variety picked per flower head</td>
  </tr>
</table>

<br />

## 🚀 Running it locally

Browsers block ES‑module imports over `file://`, so serve the folder over HTTP — that's it.

**Python (recommended on Windows):**
```powershell
py -m http.server 8000

Node.js:

powershell
npx --yes serve .
Then open http://localhost:8000 (or the port npx serve prints) in any modern browser. Leave the terminal open — that is your server. Press <kbd>Ctrl</kbd>+<kbd>C</kbd> in it when you want to stop.

💡 Why not just double‑click index.html?
The page imports Three.js as an ES module. Browsers refuse to load modules from file:// for security reasons, so you need a tiny local server. That's the whole reason for the step above.

🧠 How it works
Everything you see is procedurally generated at load time and stuffed into a single THREE.InstancedMesh.

text
┌─────────────────────────────────────────────────────────┐
│                                                         │
│   Procedural generators                                 │
│   ─────────────────────                                 │
│   · Cubic Bézier stems      → curved voxel columns      │
│   · Parametric petals       → recurved whorled tepals   │
│   · Bezier leaves           → drooping voxel blades     │
│   · Stamens / pistil        → curled filaments          │
│   · Buds & filler sprigs    → closed heads + sparkles   │
│                                                         │
│              ↓ pushCube(x, y, z, colour, scale)         │
│                                                         │
│   Flat arrays: positions · colours · scales · rotations │
│                                                         │
│              ↓ one pass                                 │
│                                                         │
│   THREE.InstancedMesh  (≈170,000 instances)             │
│              ↓                                          │
│   One draw call · one shadow pass · 60 fps              │
│                                                         │
└─────────────────────────────────────────────────────────┘
Rendering highlights
InstancedMesh — all cubes share one BoxGeometry, drawn in a single call. Per‑cube colour comes from setColorAt, so the whole bouquet is one draw call and one shadow pass.

Soft shadows — PCFSoftShadowMap with a 2048² shadow map and a slightly biased directional key light for smooth penumbrae on the ground.

ACES‑filmic tone mapping — gives the pastel petals a gentle, filmic rolloff.

Damped orbit controls — OrbitControls with enableDamping for silky rotation.

Deterministic random — a seeded mulberry32 PRNG makes every bouquet reproducible from a single seed, so <kbd>R</kbd> can hand you a fresh arrangement while the variety keys (<kbd>1</kbd>–<kbd>4</kbd>) keep the same layout.

🛠️ Tweak it
Want a different look? Everything lives in one file — no rebuilds, just refresh.

What to change	Where
Spin speed	The 0.28 multiplier in the setAnimationLoop block
Number of lilies / buds / sprigs	N_LILY, N_BUD, N_SPRIG inside buildBouquet()
Cube count	Adjust the uSteps / vSteps inside addPetal()
Palette	The PALETTES object — colours are plain hex
Shadow quality	keyLight.shadow.mapSize (drop to 1024 for older GPUs)
Background colour	scene.background = new THREE.Color(...)

📁 Project structure
text
lego-lily-bouquet/
├── index.html     ← the entire app (HTML + CSS + JS + shaders)
└── README.md      ← this file
That's literally it. The whole app is one file, ~1,100 lines, no bundler, no package.json, no build step.