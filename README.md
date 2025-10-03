# Front-End Interview - Static Build

## What this is
A semantic, responsive static template intended as a starting point for converting a Figma design into HTML/CSS.

## How to adapt to your Figma design (pixel-perfect steps)
1. Open Figma and export:
   - Desktop / Tablet / Mobile artboard PNGs (full page).
   - All icons and logos as SVG.
   - Note the exact fonts and font weights.
   - Note color hex codes and spacing scale.

2. Replace placeholders:
   - `assets/hero-screenshot.png` → export of the Figma artboard or component.
   - `assets/logo.svg` → Figma exported logo.
   - Fonts: replace Google fonts link in `index.html` with the Figma-specified fonts (or host local fonts).
   - Colors: edit `:root` variables in `styles.css` to match Figma palette.

3. Fine-tune spacing & typography:
   - Use the developer inspector in the browser to match margins and font sizes exactly.
   - Swap `--h1`, `--h2`, and other variables to match pixel sizes from Figma.

4. For extra fidelity:
   - Use `transform: translateY(...)` and precise paddings to match the artboard positions.
   - Replace placeholder text with copy from Figma.

## Deployment (create live link)
### Option A — GitHub Pages (simple)
1. Create a GitHub repo, push project files (`index.html`, `styles.css`, `assets/`).
2. In repo Settings → Pages → Source select `main` branch root → Save.
3. GitHub will give you a live link like `https://<your-username>.github.io/<repo>`.

### Option B — Netlify (recommended, quick)
1. Sign into Netlify and "New site from Git".
2. Connect your GitHub repo and deploy (no build command for static).
3. Netlify provides a free HTTPS live URL you can share with HR.

## ZIP & submission
- Compress project folder into a zip.
- Upload to your hosting or attach to your application if asked (but here HR requested a live link — deploy to Netlify or GitHub Pages and share URL).

## Notes / Accessibility
- All images have `alt` attributes.
- Keyboard focus styles included.
- Semantic tags used (header, section, article, footer).

