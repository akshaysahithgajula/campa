# CAMPA — The Great Indian Taste | Interactive 3D Showcase

An interactive, single-file 3D product showcase celebrating **50+ years of Campa Beverages** — built with zero build tools, zero paid APIs, and a crisp light minimalist aesthetic powered by **HTML5, CSS3, Vanilla ES6+ JavaScript, and Three.js (v0.160.0)**.

---

## Highlights & 3D Features

- **Procedural 3D PET Bottle (`LatheGeometry`)**
  - Molded contour silhouette with sculpted upper and lower 3D helical grip swirls, neck collar, mouth rim, tamper-evident band, and a 36-ridge knurled screw cap.
  - Translucent `MeshPhysicalMaterial` (`clearcoat: 1.0`, `ior: 1.49`) lit by a daylight `PMREMGenerator` studio softbox environment, key light, cool fill light, warm heritage gold (`#D4A64A`) rim light, and flavor-reactive radial halo glow.
- **Chilled Condensation Droplets & Ice Pedestal**
  - 210 procedural water beads clinging to the outer PET bottle curves via a lightweight `InstancedMesh`.
  - Frosted floating circular ice pedestal with a gold trim ring and dynamic contact shadow that scales with bottle size (`200 ml` – `2 L`) and reacts smoothly as the bottle spins.
- **Dynamic Canvas Labels**
  - High-resolution procedural `CanvasTexture` wrap-around label updating live per flavor and size with `"CELEBRATING 50 YEARS"`, bold slanted **CAMPA** wordmark, active flavor motif, net quantity, barcode, Reliance Consumer Products Ltd., and helpline (`022-6964-7321`).
- **Signature "Open Cap & Fizz Burst" Animation**
  - Click the **Open Cap** button or directly click the 3D cap (`Raycaster`) to watch the cap unscrew, lift, and tilt aside while triggering 4 particle systems (CO2 fizz bubbles, mist droplets, cold vapor plume, and mouth foam) plus optional synthesized Web Audio fizz sound.
- **Interactive 3D-Projected Hotspot Pins**
  - **Pin 1 (Cap):** *"High-Fizz Carbonation — Click to Unscrew"* with a quick Pop Cap action.
  - **Pin 2 (Label):** Opens the dynamic Nutrition Facts & Label Info modal.
  - **Pin 3 (Base):** *"100% Recyclable PET • Pack Size: [active ml]"* reflecting the selected bottle size.
- **Bulk Case Toggle, Live Cart & Demo Checkout**
  - Switch between **Single Bottle** and **Case of 24 (~15% Bulk Saver off)**.
  - Slide-out Cart Drawer persisted in `localStorage`.
  - Itemized **Demo Checkout** modal with delivery city selection, instant order confirmation ID (`CMP-2026-XXXXXX`), and recent demo orders stored in `localStorage`.
- **Performance & Accessibility**
  - Smooth fade-in loading screen during Three.js initialization.
  - Automatically pauses rendering when the browser tab is hidden (`visibilitychange`) and resumes cleanly without physics spikes.
  - Responsive desktop/tablet/mobile layouts and WCAG-conscious contrast tokens across every flavor theme.

---

## All 7 Campa Flavors & Dynamic Themes

| Flavor | Tagline | Pack Sizes & MRP | Theme Accent | Secondary | Liquid Tint |
|---|---|---|---|---|---|
| **Campa Cola** | *Naye India ka Apna Thanda* | 200 ml ₹10 – 2 L ₹80 | `#5E2CA5` (Royal Purple) | `#E8483C` | `#3B120C` |
| **Campa Orange** | *Burst of flavour & fun* | 200 ml ₹10 – 2 L ₹80 | `#E65C00` | `#FF9F1C` | `#FF7700` |
| **Campa Lemon** | *Crisp & zingy thirst quencher* | 200 ml ₹10 – 2 L ₹80 | `#2E7D32` | `#C0CA33` | `#D8F396` |
| **Campa Power-Up** | *Ab Power Apne Hath Mein* | 200 ml ₹10 – 2 L ₹80 | `#1A1A2E` | `#D90429` | `#1F080A` |
| **Campa Cricket** | *Powered with electrolytes* | 200 ml ₹10 – 2 L ₹80 | `#0052CC` | `#00B4D8` | `#00A8E8` |
| **Campa POP Jeera Twist** | *Fizz Bhi. Goodness Bhi. — Prebiotic* | **200 ml ₹20** (exclusive) | `#6D4C41` | `#D4A64A` | `#8D5B2B` |
| **Campa POP Lemony Twist** | *Fizz Bhi. Goodness Bhi. — Prebiotic* | **200 ml ₹20** (exclusive) | `#558B2F` | `#FDD835` | `#E6EE9C` |

---

## Tech Stack (Zero Build Tools / Zero Paid APIs)

- **HTML5** — semantic layout, accessible modals, and inline SVG favicon
- **CSS3** — CSS custom properties with `0.5s ease` live theme transitions, frosted glassmorphism, responsive CSS Grid/Flexbox
- **Vanilla JavaScript (ES6+ Modules)** — state management, `localStorage` cart & demo order history, Web Audio API fizz synthesis
- **Three.js `v0.160.0`** — loaded via `importmap` from `https://unpkg.com/three@0.160.0/build/three.module.js`
- **Google Fonts** — *Barlow Condensed* & *Plus Jakarta Sans* (with clean system font fallbacks)

---

## How to Run Locally

Because `index.html` uses `<script type="module">` with an ES `importmap`, serve it through any simple local HTTP server (for best browser compatibility):

```bash
# Option 1: Python
python -m http.server 8080

# Option 2: Node.js (npx)
npx serve .

# Option 3: VS Code
# Right-click index.html -> "Open with Live Server"
```

Then visit `http://localhost:8080` in any modern WebGL-enabled browser (Chrome, Edge, Firefox, Safari).

---

## Project Structure

```text
campa/
├── index.html   # Complete self-contained 3D showcase (HTML + CSS + JS + Three.js)
└── README.md    # Project documentation & disclaimer
```

---

## Disclaimer

This is a **fan-made, non-commercial 3D portfolio showcase** created for design and engineering demonstration purposes. All trademarks, brand names, logos, taglines, and product references (including *CAMPA*, *Campa POP*, *Campa Cricket*, and *Campa Power-Up*) belong to their respective owners (**Reliance Consumer Products Ltd.**). Pricing, FSSAI numbers, nutrition breakdowns, and checkout orders shown on this page are illustrative/simulated.
