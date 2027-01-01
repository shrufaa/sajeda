# Awesome Repository Audit — Ready-Made Presentation Assets
Date: 2027-01-01
Project: `shrufaa/sajeda`
Experiment branch: `awesome-template-experiment-01`

## Executive finding

The original discovery source, [sindresorhus/awesome](https://github.com/sindresorhus/awesome), is an index of curated lists, not a presentation-template library. Its README points to relevant specialist lists including:
- [Awesome Slide Shows](https://github.com/slideshow-s9/awesome-slideshows): HTML presentation frameworks and template systems.
- [Motion UI Design](https://github.com/fliptheweb/motion-ui-design): motion design references, animation libraries and transition examples.
- [Awesome Tailwind CSS](https://github.com/aniftyco/awesome-tailwindcss): reusable UI components, interactions and templates.
- [Awesome Web Animation](https://github.com/sergey-pimenov/awesome-web-animation): browser animation resources (the referenced repository path did not resolve during this audit; verify before reuse).

The practical value is not one magic tool. It is a route to reusable slide systems, layout components, animation catalogs and presenter interactions.

## What the nested lists actually offer

### 1. Presentation frameworks and ready-made components

- [WebSlides](https://github.com/webslides/WebSlides) — MIT; full-screen HTML presentations, downloadable demos and 40+ ready-made components such as covers, cards, quotes, backgrounds and media layouts. Good for studying reusable slide composition.
- [reveal.js](https://github.com/hakimel/reveal.js) — MIT; already used by Sajeda. Provides slide navigation, speaker notes, fragments and Auto-Animate, but it is a framework rather than a catalogue of polished visual templates.
- [deck.js](https://github.com/imakewebthings/deck.js) — includes a boilerplate, themes, extensions and a sample deck; older project, so treat as a reference rather than the first choice for a new build.
- [slideshow-s9/awesome-slideshows](https://github.com/slideshow-s9/awesome-slideshows) — a useful directory of frameworks, but many entries are older; it does not itself provide a modern ready-made deck.

### 2. Motion and transitions

- [Motion UI Design](https://github.com/fliptheweb/motion-ui-design) lists animation libraries, transition examples, interaction references and performance guidance. Its list contains old/retired products as well as useful ideas; every candidate must be checked individually.
- [Foundation Motion UI](https://github.com/foundation/motion-ui) — MIT; reusable CSS transitions and animations, with precompiled CSS/JS distributions.
- [Animate.css](https://github.com/animate-css/animate.css) has a large catalogue of entrance, exit and attention effects, but its current repository license is Hippocratic-2.1, not MIT. Do not assume it is interchangeable with permissively licensed assets; review the terms before use.
- [Awesome Tailwind CSS](https://github.com/aniftyco/awesome-tailwindcss) includes reusable components. Notable examples: Meraki UI (RTL support), HyperUI, Ripple UI, Kokonut UI and Xtend UI (advanced interactions/animations). Some require React or Tailwind and are components, not complete presentation decks.

## Strong ready-made deck candidates discovered beyond the original index

### A. HTML PPT Studio — selected for the first Sajeda experiment

Repository: https://github.com/lewislulu/html-ppt-skill
Pinned source revision: `fd1629067909ff55b36b905476de4e5f26062a1f`
License: MIT
Last commit observed during this audit: 2026-09-14

Its repository documents:
- 36 visual themes, including `academic-paper`, `editorial-serif`, `corporate-clean`, `aurora` and `glassmorphism`.
- 15 complete multi-slide templates.
- 36 single-page layouts, including image, gallery and before/after layouts.
- 27 CSS entrance/attention animations.
- 20 Canvas effects, including knowledge graph, neural network, orbit, galaxy, particles and data-stream effects.
- Presenter mode opened with the S key, with current-slide preview, next-slide preview, speaker script and timer cards.
- Keyboard navigation, theme switching, animation cycling, touch swipe navigation and static HTML/CSS/JS delivery without a build step.

Important distinction: these are visual effects and slide interactions, not animated photorealistic human characters. Real people/lab footage or illustrations still need separately licensed assets.

### B. Awesome HTML Slides

Repository: https://github.com/ideaforceai-sys/awesome-html-slides
License: MIT for templates; bundled fonts have their own SIL OFL notices.

Contains five standalone, responsive HTML decks: Htmlslides Signature, Pocket Arcade, Noir Briefing, Ivory Research and Shape Cast. It is a good alternative if we want a complete design system with minimal dependencies. Ivory Research is appropriate for academic material but intentionally restrained; Noir Briefing is more dramatic.

### C. Awesome Slide Templates

Repository: https://github.com/Sophon-LLC/awesome-slide-templates
License: CC BY 4.0; attribution to Cue Slides is required.

Contains 20 open HTML slide decks (92 slides) plus a catalogue of 3,559 external templates. Useful examples include biology experiment notebook, report charts, roadmaps and infographic diagrams. The open decks use Tailwind, Google Fonts and Lucide from CDNs; some use ApexCharts or highlight.js. The external catalogue entries are not source files in this repository, and placeholder data must be replaced.

## First application to Sajeda

Created a separate, non-production experiment:
- File: `presentation/awesome-template-lab-01.html`
- Branch: `awesome-template-experiment-01`
- Based on: HTML PPT Studio's `presenter-mode-reveal` template and MIT-licensed runtime/assets, pinned to the revision above.
- Contains 19 slides in the same order as V4.
- Preserves all 19 Arabic speaker notes from V4.
- Starts with the `academic-paper` theme; T cycles through academic/editorial/corporate/effect-heavy themes.
- Uses reusable card, grid, agenda, rule-row and feature-row layouts.
- Uses selected CSS entry animations and Canvas effects.
- Adds the S-key presenter popup, notes/timer workflow and touch swipe navigation.

The experiment references the template's static assets through jsDelivr. It therefore needs an internet connection for those assets. It has passed structural checks (19 opening/closing slide sections, 19 Arabic notes, expected runtime and animation references). A real browser/mobile visual test has not yet been completed.

## What Awesome has added to the project

1. A much larger visual toolkit than hand-writing CSS for every slide.
2. Reusable slide layouts and themes, not just animation libraries.
3. Ready-made transition/entrance effects that can be re-triggered on each slide.
4. A presenter popup with next-slide preview, script and timer.
5. A repeatable method: copy a proven template, replace content, test, then keep or discard it.

## What remains unsolved

- Photorealistic moving researchers or laboratory staff are not supplied by this template pack.
- External photos, videos, 3D models and Lottie files require separate license checks.
- The first experiment has only been statically checked; it must be opened on Android and desktop before we call it successful.
- Do not merge this experiment into `main` or change the published presentation without explicit approval.

## Decision

Keep HTML PPT Studio as the first template candidate for a real visual test. Keep Awesome HTML Slides and WebSlides as alternatives. Do not add legacy animation libraries simply because they appear in an Awesome list; check maintenance, licensing, performance and mobile behaviour first.
