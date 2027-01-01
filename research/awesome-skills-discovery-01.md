# Awesome Skills Discovery — Phase 01
## Sajeda Presentation Engineering

**Status:** Discovery shortlist prepared; hands-on benchmark pending.  
**Date:** 2027-01-01  
**Parent project:** `shrufaa/sajeda`  
**Discovery source:** https://github.com/sindresorhus/awesome

## Goal

Select impressive, professional, zero-subscription technologies for the Sajeda HTML presentation. Preserve the scientific content, Arabic speaker notes, current published version, and archived versions. No production presentation files are changed during discovery.

## Candidate stack

| Technology | Role in Sajeda | License / cost finding | Decision |
|---|---|---|---|
| reveal.js 5.2.1 (already used) | Slide framework, navigation, speaker notes, Auto-Animate, PDF export | MIT; open-source framework | KEEP as presentation foundation |
| GSAP | Timelines, choreography, text entrances, SVG motion, synchronized scene transitions | Current official project describes the full toolset as free, including plugins; verify current standard license before shipping | PRIORITY TEST |
| Three.js | Real-time 3D molecules, particles, molecular environments and scientific scenes | MIT | PRIORITY TEST |
| SVG + native CSS animation | Lightweight diagrams, pathways, labels, responsive motion, reduced-motion fallbacks | Web platform standards; no library subscription | PRIORITY TEST |
| dotLottie Web | Small, reusable 2D animated illustrations and interface-like visual sequences | MIT web player; individual animation files have their own licenses | TEST ASSET WORKFLOW |
| Rive Web runtime | Interactive character/illustration animations and state-machine scenes | Runtime is MIT; free editor exports include a Rive splash screen, so assess whether that is acceptable before using | CONDITIONAL TEST |
| D3.js | Data-driven scientific diagrams, evidence charts and interactive visual explanations | ISC; free/open source | PRIORITY TEST |
| Playwright | Automated desktop/mobile browser checks, screenshots, navigation and regression testing | Apache-2.0; free/open source | TEST / QUALITY GATE |

## Important exclusions and cautions

- Do not use the old `@lottiefiles/lottie-player`: its repository marks it deprecated. Prefer the current dotLottie Web project if an animation player is needed.
- Motion One's original `motionone` repository is archived. If a Motion library is needed, evaluate the maintained `motion` project instead; it is not required for the initial stack because GSAP already covers advanced sequencing.
- Rive runtime licensing and Rive Editor/export plan limits are separate. The free plan currently adds a Rive splash screen to exported files; do not assume a completely unbranded free export.
- A library's MIT/ISC license does not automatically license third-party images, 3D models, fonts, audio, or animation assets. Audit each asset separately.
- Use external CDNs only as a first prototype. For the final GitHub Pages build, prefer pinned versions and local vendored assets where practical, with graceful fallback if a remote resource fails.
- Respect mobile GPU limits, reduced-motion preferences, keyboard navigation, contrast, and readable Arabic speaker notes.

## Proposed architecture for the first benchmark

1. Keep reveal.js as the slide and navigation layer.
2. Use GSAP for timeline control and orchestrating scene transitions.
3. Use Three.js only on selected high-impact slides; provide static/lightweight fallbacks.
4. Use SVG/D3 for accurate scientific diagrams and data storytelling.
5. Use dotLottie only where a ready-made animation materially improves clarity.
6. Evaluate Rive only if the free-export splash restriction can be accepted or avoided legitimately.
7. Use Playwright to check desktop and mobile layout, slide navigation, console errors, and screenshots.

## Benchmark gate

No candidate is approved for the production presentation until it passes a small HTML proof-of-concept.

| Criterion | Weight |
|---|---:|
| Visual quality | 25 |
| Motion / 3D quality | 20 |
| Scientific clarity | 20 |
| Performance / loading | 15 |
| Phone + desktop compatibility | 10 |
| Navigation / delivery quality | 10 |
| **Total** | **100** |

Record actual results, device/browser, measured load behavior, known limitations, and asset licenses. A score is not to be invented before the test.

## Official references

- Awesome index: https://github.com/sindresorhus/awesome
- reveal.js: https://github.com/hakimel/reveal.js
- GSAP: https://github.com/greensock/GSAP and https://gsap.com/standard-license
- Three.js license: https://threejs.org/license/
- dotLottie Web: https://github.com/LottieFiles/dotlottie-web
- Rive Web runtime: https://github.com/rive-app/rive-wasm and https://rive.app/pricing
- D3: https://github.com/d3/d3 and https://d3js.org/
- Playwright: https://github.com/microsoft/playwright

## Next step

Build a separate, disposable HTML benchmark page in a new development path. Compare GSAP + SVG, Three.js, dotLottie and D3 scenes on a representative pharmacovigilance topic. Do not alter `presentation/index.html` until the benchmark is reviewed and approved.
