# CAMPA — The Great Indian Taste | Interactive 3D Showcase

An interactive, production-quality, single-file 3D product showcase and e-commerce demo celebrating **50+ years of Campa Beverages** — built with zero build tools, zero paid APIs, and a crisp light minimalist aesthetic powered by **HTML5, CSS3, Vanilla ES6+ JavaScript, and Three.js `v0.160.0`**.

---

## Features

- **Dual Stage Mode Toggle (`3D Model` | `Real Photo`)**
  - **3D Model Mode:** Interactive Three.js WebGL stage with 360° drag-to-spin, automatic geometry switching between **Swirled PET Bottle** and **Sleek Aluminium Can**, authentic packaging-matched procedural `CanvasTexture` wraps, `210` chilled condensation droplets (`InstancedMesh`) matched to the exact lathe silhouette, floating frosted ice pedestal with `#D4A64A` gold rim, and flavor-reactive radial halo glow.
  - **Real Photo Mode:** Centers the active product's real PNG (`object-contain`) over a frosted CSS pedestal with smooth pointer-driven 3D perspective tilt (`rotateX` / `rotateY`), soft drop shadow, and animated condensation sheen. Includes graceful `onerror` fallbacks so missing PNGs never leave broken image icons or console errors.
- **Signature Fizz Burst Animation**
  - Click **Open Cap** / **Pop Tab** (or click directly on the 3D cap/pull-tab via `Raycaster`) to watch the PET screw cap unscrew and tilt aside — or the can pull-tab flip open — launching 4 synchronized CO2 particle pools (`NormalBlending` bubbles, mist droplets, cold vapor plume, and mouth foam) with optional synthesized Web Audio fizz sound.
- **3 Interactive 3D-Projected Hotspot Pins**
  - **Pin 1 (Cap / Pull-Tab):** `"High-Fizz Carbonation — Click to Open"` with quick open/reseal action.
  - **Pin 2 (Label):** Directly opens the **Nutrition Facts & Label Info** modal scaled dynamically per selected ml size.
  - **Pin 3 (Base):** `"100% Recyclable [PET / Aluminium] • Pack Size: [active ml]"`.
- **Bulk Case Toggle, Live Cart & Demo Checkout**
  - Segment toggle between **Single Bottle/Can** and **Case of 24 (~15% Bulk Saver off)**.
  - Slide-out Cart Drawer (`localStorage` persisted) with real PNG thumbnails, quantity steppers, and remove controls.
  - Itemized **Demo Checkout** modal with Delivery City quick-chips (`Hyderabad`, `Mumbai`, `Delhi`, `Bengaluru`, `Pune`, `Chennai`), instant Order Confirmation ID (`CMP-2026-XXXXXX`), and **Recent Demo Orders** saved in `localStorage`.
- **Performance & Accessibility**
  - Smooth fade-out loading overlay while Three.js initializes; pauses `requestAnimationFrame` automatically when the tab is hidden (`visibilitychange`).
  - WCAG-conscious light minimalist tokens (`--accent-text`, `--pill-ink`, `--secondary-ink`) across all 9 flavor themes and responsive desktop/tablet/mobile layouts.

---

## Complete 9-Product Lineup & Local Assets

| # | Product | Container | Pack Sizes & MRP | Asset Path |
|---|---|---|---|---|
| 1 | **Campa Cola** | PET Bottle | 200 ml ₹10, 500 ml ₹20, 600 ml ₹30, 1 L ₹40, 2 L ₹80 | `./assets/campa-cola.png` |
| 2 | **Campa Orange** | PET Bottle | 200 ml ₹10, 500 ml ₹20, 600 ml ₹30, 1 L ₹40, 2 L ₹80 | `./assets/campa-orange.png` |
| 3 | **Campa Jeera Up Masala** | PET Bottle | 200 ml ₹10, 500 ml ₹20, 1 L ₹40 | `./assets/campa-jeera-up.png` |
| 4 | **Campa Cola Zero Sugar** | Sleek Can | 185 ml Can ₹30 | `./assets/campa-cola-zero-can.png` |
| 5 | **Campa Extra Neon Boost** | Sleek Can | 185 ml Can ₹30, 330 ml Can ₹50 | `./assets/campa-neon-boost-can.png` |
| 6 | **Campa Extra Power Up** | Sleek Can | 185 ml Can ₹30, 330 ml Can ₹50 | `./assets/campa-power-up-can.png` |
| 7 | **Campa Energy Gold Boost** | Sleek Can | 185 ml Can ₹30, 330 ml Can ₹50 | `./assets/campa-gold-boost-can.png` |
| 8 | **Campa Lemon Flavoured** | Sleek Can | 185 ml Can ₹20, 330 ml Can ₹40 | `./assets/campa-lemon-can.png` |
| 9 | **Campa Energy Gold Boost** | PET Bottle | 250 ml ₹20, 500 ml ₹35 | `./assets/campa-gold-boost-bottle.png` |

---

## Tech Stack

- **HTML5** — semantic structure, accessible dialogs, inline SVG favicon
- **CSS3** — CSS custom properties (`0.5s ease` transitions), frosted glassmorphism (`backdrop-filter`), responsive CSS Grid/Flexbox
- **Vanilla JavaScript (ES6+ Modules)** — `localStorage` cart & demo order history, Web Audio API fizz synthesis, pointer controls
- **Three.js `v0.160.0`** — loaded via `importmap` from `https://unpkg.com/three@0.160.0/build/three.module.js`
- **Google Fonts** — *Barlow Condensed* & *Plus Jakarta Sans* (with system font fallbacks)

---

## Project Structure

```text
campa/
├── index.html                           # Complete self-contained 3D + Real Photo app
├── README.md                            # Documentation, lineup & deployment guide
└── assets/                              # Case-sensitive paths for GitHub Pages / Vercel
    ├── campa-cola.png                   # Campa Cola (PET bottle)
    ├── campa-orange.png                 # Campa Orange (PET bottle)
    ├── campa-jeera-up.png               # Campa Jeera Up Masala (PET bottle)
    ├── campa-cola-zero-can.png          # Campa Cola Zero Sugar (Can)
    ├── campa-neon-boost-can.png         # Campa Extra Neon Boost (Can)
    ├── campa-power-up-can.png           # Campa Extra Power Up (Can)
    ├── campa-gold-boost-can.png         # Campa Energy Gold Boost (Can)
    ├── campa-lemon-can.png              # Campa Lemon Flavoured (Can)
    └── campa-gold-boost-bottle.png      # Campa Energy Gold Boost (PET bottle)
```

---

## Run Locally & Deploy

### Run Locally
Because `index.html` uses `<script type="module">` with an ES `importmap`, serve the directory via any static HTTP server:

```bash
# Option 1: Python
python -m http.server 8080

# Option 2: Node.js (npx)
npx serve .

# Option 3: VS Code
# Right-click index.html -> "Open with Live Server"
```

### Deploy to Vercel or GitHub Pages
- **Zero build step required:** Set the project root as the publish directory (no build command needed).
- **Case-sensitive filenames:** Ensure all 9 PNG files inside `assets/` use **strictly lowercase** filenames matching the table above, as Linux-based Vercel and GitHub Pages CDNs are case-sensitive.

---

## Disclaimer

This is a **fan-made, non-commercial 3D portfolio showcase** created for design and engineering demonstration purposes. All trademarks, brand names, logos, packaging designs, and taglines belong to their respective owners (**Reliance Consumer Products Ltd.**). Pricing, FSSAI placeholder details, nutrition estimates, and checkout confirmations are illustrative/simulated.
