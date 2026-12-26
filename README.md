# ساجدة — Sajeda

## Project title
**Pharmacovigilance in Practice: Real-World Examples and the Role of CADD in a Safer Future**

## Presentation settings
- Duration: 15–20 minutes (target ~18 minutes)
- Audience: General academic audience
- Slides: English
- Speaker notes: Arabic
- Format: Responsive HTML presentation using Reveal.js 5.2.1
- Repository visibility: Public (GitHub Pages is published on the free public-repository setup)

## Main deliverables
- `presentation/index.html`: 19-slide interactive presentation with Arabic speaker notes and navigation.
- `presentation/speaker-notes-ar.md`: Full Arabic speaking script and likely Q&A.
- `research/outline.md`: Slide sequence, timing, central message and scientific guardrails.
- `research/literature-review.md`: Curated literature matrix, key findings and interpretation cautions.
- `research/evidence-log.md`: Claim-to-source verification log.
- `research/reference-audit.md`: Bibliographic corrections and verification record.
- `research/references.md`: Selected authoritative and peer-reviewed sources.
- `skills/sajeda-academic-presentation/SKILL.md`: Reusable project workflow and scientific requirements.

## Research update
- Revised to 19 slides to include Libya-specific evidence, Librax safety, tirzepatide post-marketing analyses, and long-term PPI evidence.
- Vancouver-style references and a claim-to-source audit are maintained under `research/`.
- The previous version is preserved in branch `modification-1-archive-2026-12-26`.

## Core message
Pharmacovigilance monitors and helps prevent medicine-related harm across development and real-world use. CADD can support earlier drug discovery and optimization, including computational exploration of activity and selected safety-related properties. They are complementary, and computational predictions must be experimentally and clinically validated.

## Evidence principles
- Do not invent statistics, references, study results, or patient cases.
- Distinguish adverse events (AE), adverse drug reactions (ADR), and safety signals.
- A safety signal is a reason to investigate, not proof of causation.
- The Vioxx withdrawal case is attributed to long-term APPROVe trial findings and subsequent regulatory assessment.
- CADD / ADMET predictions are not proof or certification of clinical safety.
- The integration of pharmacovigilance and CADD is presented as a conceptual research opportunity.
- Do not upload or publish copyrighted subscription PDFs or publisher figures without permission.
- No ScienceDirect account credentials are required or stored.

## Run the presentation
Open `presentation/index.html` in a modern browser. The slide framework and theme are loaded from a CDN, so an internet connection is required for the full Reveal.js presentation. Use the arrow keys or on-screen controls to navigate. Press the speaker-notes key supported by Reveal.js (typically `S`) when presenting from a desktop browser.

## Before formal submission
1. Add the presenter name, institution and date on slide 1.
2. Apply the citation style required by the department (e.g. Vancouver or APA).
3. Verify all final bibliographic details against publisher / PubMed records.
4. Rehearse to keep the delivery within 15–20 minutes.
5. Check local requirements for attribution of any third-party visuals.

## GitHub Pages
The presentation is published at https://shrufaa.github.io/sajeda/ using GitHub Pages from this public repository. The deployment workflow is defined in `.github/workflows/pages.yml` and publishes the presentation when relevant files change on `main`.
