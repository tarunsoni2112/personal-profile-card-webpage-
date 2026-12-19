# Tarun Soni — Developer Passport (Identity 001)

An interactive, single-file 8-page 3D **Developer Passport** / personal profile card webpage built with HTML, CSS, JavaScript, **Lenis**, **GSAP**, and **Three.js (WebGL + custom GLSL shader)**.

## Features
- **8 Unique Passport Pages** covering identity, technical skills (`React.js`, `Python`, `Node.js` + interactive stamp badges), project archives, professional experience, education, research reference, and contact links.
- **3D Curved Paper-Curl Engine:** 8-strip kinematic 3D curved fold powered by **Lenis** smooth scroll inertia, mouse wheel, keyboard shortcuts (`←`/`→`, `Space`), glassmorphism navigation buttons, and mobile swipe gestures.
- **Responsive Experience:** Centered 2-page spread booklet on desktop; dedicated single-page full-width view on mobile (`<= 640px`).
- **Light / Dark Mode Toggle:** Glassmorphism theme orb (`T` shortcut) persisted via `localStorage`, live-updating both CSS surfaces and the GLSL shader lighting & bokeh particles.
- **Additional Interactions:** Clickable skill ink-stamps, procedural Web Audio flip/stamp SFX (`M` to mute), one-click copy email, and embedded halftone portraits.

## Local Preview
Open `index.html` directly in any modern browser, or serve the directory locally:

```bash
npx serve .
```

## Deploy (GitHub Pages / Vercel)
Because everything is self-contained inside `index.html` (including embedded base64 halftone portraits), deploy directly from the repository root with no build step required.
