# Sajeda Visual Benchmark 01 — Test Protocol

## Purpose
Evaluate the isolated visual prototype before any component is considered for the published Sajeda presentation. The production presentation and GitHub Pages workflow must remain unchanged during this benchmark.

## Prototype
- `index.html`: four scenes — human research photograph with GSAP camera drift and lab overlays, molecular-inspired 3D scene (Three.js), pharmacovigilance trend (SVG), and CADD workflow (GSAP).
- Branch: `visual-benchmark-phase-01`
- This is a visual prototype, not validated scientific content. The trend chart is illustrative; the 3D model is not chemically accurate.

## Test sequence

### A. Functional checks
- Open the page over HTTPS with an active internet connection.
- Confirm the researcher photograph appears; replay should animate the camera drift, scan line, focus brackets and lab readout. The human subject itself is a still photograph.
- Select **Load 3D scene**; confirm the canvas appears and the model rotates.
- Select **Pause / resume**; confirm rotation stops and resumes.
- Confirm the signal chart and CADD workflow render.
- Select **Replay workflow**; confirm the workflow animation replays.
- Rotate the phone between portrait and landscape and check that content remains visible.
- Test keyboard focus on buttons and browser back/forward navigation.

### B. Device and browser matrix
Record actual results; do not infer results from source code.

| Device / browser | Viewport | Functional | Layout | Notes |
|---|---|---|---|---|
| Android Chrome | phone portrait | Pending | Pending | |
| Android Chrome | phone landscape | Pending | Pending | |
| Desktop Chrome / Edge | wide | Pending | Pending | |
| Desktop Firefox | wide | Pending | Pending | |
| Desktop Safari, if available | wide | Pending | Pending | |

### C. Performance checks
Use browser DevTools / Lighthouse when available:
- Record Performance score, Accessibility score, Best Practices score and SEO score.
- Record total page transfer size and largest contentful paint.
- Check for console errors and failed CDN requests.
- Check WebGL availability and behavior on a lower-powered phone.
- Compare initial load before and after pressing **Load 3D scene**. Three.js is intentionally lazy-loaded.

### D. Accessibility and resilience
- Enable the operating system's reduced-motion setting and confirm motion is minimized.
- Check readable text contrast and zoom at 200%.
- Confirm the explanatory labels remain meaningful if WebGL fails.
- Check that the page remains usable if the 3D CDN import fails.

## Scoring rubric (100 points)
- Visual quality: 25
- Motion / 3D quality: 20
- Scientific clarity: 20
- Performance / loading: 15
- Phone + desktop compatibility: 10
- Navigation / delivery quality: 10

Do not assign scores until the corresponding checks have been performed. Record evidence and issues beside every score.

## Decision gates
1. Fix functional blockers before scoring.
2. Reject any animation that obscures scientific meaning or makes text hard to read.
3. Prefer lightweight SVG/CSS/GSAP for scenes where full 3D adds no meaningful value.
4. Use Three.js only where depth materially improves the scientific explanation.
5. Do not merge into the production presentation until the user reviews the prototype and explicitly approves the chosen direction.

## Known limitations
- GSAP and Three.js are loaded from public CDNs; the prototype needs an internet connection.
- The researcher scene uses a real still photograph with animated camera movement and interface overlays; the person in the photograph does not physically move.
- The molecular structure is illustrative and must not be used to communicate a real molecule's geometry.
- No device performance scores have been collected yet.
