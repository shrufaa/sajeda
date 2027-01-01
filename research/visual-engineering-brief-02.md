# Sajeda Visual Engineering Brief — Phase 02

**Branch:** `sajeda-visual-engineering-02`  
**Base:** `main`  
**Status:** Requirements and implementation direction; no presentation HTML changed yet.  
**Purpose:** Build a visibly stronger, standalone HTML prototype for the Sajeda pharmacovigilance presentation while preserving every published and archived version.

## 1. Non-negotiable user requirements

The new version must not be a flat sequence of similar cards or slides with only slowly shifting gradients/backgrounds.

- Use professional, ready-made open-source slide systems, templates, layouts and components where they materially improve the result.
- Use a broad visual vocabulary: timelines, process flows, comparison panels, molecular diagrams, data visualizations, maps/networks, callouts, layered compositions, SVG illustrations, photo-led scenes and 3D objects.
- Include varied motion: cinematic scene transitions, staggered text entrances, exits, reveals, morph/transform effects, orbiting, floating, rotation, scale, parallax and synchronized timelines. Motion must explain or reinforce the scientific idea.
- Include real interactive popups: click/tap a term, molecule, card, warning or diagram node to open a readable detail panel/modal/popover; provide close, keyboard and touch behavior. Do not mistake hover highlights or selected-card borders for popups.
- Change the visual scene/object approximately every two slides, guided by the topic. Avoid one repeated floating object throughout.
- Use credible, realistic research/clinical/laboratory photography and human scenes. Avoid distorted, uncanny or silly-looking generated people and generic cartoon researchers.
- Preserve the academic English slide content and useful Arabic speaker notes. Maintain a polished 16:9 presentation on desktop and a deliberately redesigned readable phone layout.
- Keep navigation, progress, slide counter, pause/resume, fullscreen, keyboard and touch/swipe support.
- Respect reduced-motion preferences, contrast, legibility, performance and attribution/licensing for every external asset.

## 2. Existing project material to reuse intelligently

- `modification-1.html`: visual reference for photo-led cinematic composition, separate photographic scenes, subtle image drift, staggered entrance and simple deck controls. Its cards are selectable but it does not yet provide the requested rich contextual popup system or a broad range of topic-specific animated objects.
- `presentation/index.html`: content/structure reference; uses reveal.js, SVG scientific diagrams, flow layouts, comparison panels and Arabic notes in the existing project history. Do not replace it in this phase.
- Earlier V4 and Awesome Template Lab 01 were rejected by the user. Do not repeat their card-heavy/flat visual direction or present structural checks as proof of visual quality.

## 3. Template, component and motion toolkit shortlist

Prefer free/open-source, pinned and locally vendored dependencies where practical. Confirm the current license for each release and for each individual asset before shipping.

| Tool / source | Intended role | Use decision |
|---|---|---|
| reveal.js | Slide framework, navigation, presenter notes, transitions | Retain as the likely deck foundation; already present in the project |
| GSAP | Carefully choreographed timelines, staggered entrances/exits, SVG motion and scene synchronization | Priority motion engine prototype |
| Three.js | Selected high-impact 3D molecular/research scenes, particles and spatial visualization | Use selectively, not on every slide; static fallback required |
| SVG + CSS | Lightweight scientific shapes, labels, diagrams, callouts, paths and responsive animation | Core visual building blocks |
| D3.js | Interactive evidence/data diagrams and charts | Use only where data storytelling adds clarity |
| dotLottie Web | Reusable 2D animated illustrations | Test suitable licensed assets; never use generic animation as filler |
| Rive | Interactive vector/character scenes | Conditional only; free export branding/plan restrictions must be checked |
| Playwright | Desktop/mobile screenshots, navigation and regression tests | Required quality gate if browser automation is available |
| WebSlides | Ready-made HTML slide components and layouts | Evaluate selected components as inspiration/possible source, not wholesale template copying |
| HTML PPT Studio | Theme/layout/animation/canvas-effect catalogue | Already trialled in Awesome Lab 01 and rejected; do not repeat that implementation |
| Awesome HTML Slides | Standalone HTML deck examples | Inspect for genuinely distinct layouts and visual treatments |
| Awesome Slide Templates | Open HTML decks and template catalogue | Inspect only directly reusable, license-compatible decks |
| Motion UI / Foundation Motion UI | Motion patterns and transitions | Extract suitable patterns, not a whole design system |
| Animate.css | Small entrance/exit patterns | License is not MIT; use only after license review and only if justified |

## 4. Visual grammar for Sajeda

Each two-slide pair should have a distinct visual treatment selected from this library:

1. Cinematic photographic hero with layered title and controlled parallax.
2. Full-bleed real-world clinical/research scene with foreground annotation.
3. Animated pharmacovigilance reporting-to-signal pipeline.
4. Global safety database/network visualization with nodes, links and signal pulses.
5. Historical case-study split scene with timeline and evidence callouts.
6. Librax two-component molecular/brain–gut explanation with tap-to-open component details.
7. Anticholinergic burden / older-adult risk explanation using a clear layered body-system diagram and accessible popups.
8. Interactive case comparison with revealable evidence panels.
9. CADD molecular-design scene with rotating molecule, binding-pocket/compound visualization and restrained particle motion.
10. Closing synthesis with a connected safety ecosystem, not a generic thank-you slide.

The visual scene, shapes, movement and popup content must be specific to the scientific point being taught.

## 5. Popup and interaction specification

- Provide at least three distinct popup patterns in the prototype: anchored popover, side detail panel, and centered modal.
- Popups must open by tap/click and work on touch screens; hover may be an enhancement only.
- Include close button, Escape-to-close, sensible focus handling, readable content and no clipping on small screens.
- Examples: click a signal node to inspect a signal; click Thalidomide/Vioxx timeline events for concise case details; click Clidinium or Chlordiazepoxide for component details; click a CADD molecule region for an explanatory annotation.
- Do not place essential scientific information exclusively inside hover states.

## 6. Benchmark and acceptance gates

A prototype is not successful because it loads or contains many CSS animations. It must pass all gates:

- **Visual difference:** clearly distinct scenes and compositions; no repetitive card grid.
- **Motion quality:** multiple purposeful motion families with well-timed entrances, exits and transitions; no distracting constant motion.
- **Scientific clarity:** every animation, shape and popup explains the topic accurately.
- **Popup quality:** all three popup patterns work with mouse, touch and keyboard.
- **Human imagery:** authentic, credible photography/illustration; no uncanny human characters.
- **Performance:** mobile remains responsive; 3D is limited and has a graceful static fallback.
- **Responsive quality:** test narrow Android viewport and desktop 16:9.
- **Accessibility:** reduced-motion, focus visibility, contrast and keyboard navigation.
- **Content integrity:** retain the approved scientific content and Arabic speaker notes; do not invent medical claims.
- **Licensing:** record the source and license for templates, code, fonts, photos, 3D models and animations.

Score each criterion only after an actual browser visual test. A code inspection or a successful HTTP load is not a visual pass.

## 7. Safe workflow

1. Keep `main`, GitHub Pages and all existing published files untouched.
2. Work only in this branch and use a new preview path.
3. First build one representative proof-of-concept scene (pharmacovigilance signal detection) that demonstrates cinematic photography, a different animated visual object, scientific shapes, all three popup patterns and mobile layout.
4. Test and inspect the actual rendered page before expanding to the full deck.
5. Show the user the preview and evidence of what changed. Do not merge or publish to the main presentation without explicit approval.

## 8. Explicit non-goals

- No new repository.
- No paid subscription or paid-only asset dependency.
- No rework of the published presentation during the prototype phase.
- No repetition of V4 or Awesome Template Lab 01.
- No claim that a visual improvement has been achieved until the rendered prototype has been inspected.
