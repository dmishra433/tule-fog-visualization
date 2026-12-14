# Tule fog visualization: project context

Read this first when picking the project back up.

## Goal
Interactive visualization of how tule fog forms in California's Central Valley, showing the
Coast Ranges (west), the valley floor, and the Sierra Nevada (east). Owner: Dev.

## Key science (settled)
- Tule fog is radiation fog, not warm/cold air mixing.
- Recipe: winter rain soaks ground -> high pressure, clear skies, calm air -> long nights cool
  the ground -> near-ground air hits dew point -> fog forms and deepens upward (usually < 2,000 ft).
- Mountains form a bowl; cold dense air pools on the valley floor under a warm inversion lid.
- Weak winter sun thins it to haze; it reforms at night; a new storm's wind breaks the inversion.
- Season ~Nov 1 to Mar 31. Fog days fell ~46% (1981-2014), mostly linked to cleaner air.

## Outputs so far
- Explainer + draft stages (Claude Doc): https://claude.ai/artifact/C6pro5NEDg8gQuRaZ581ca
- Interactive visualization v1: https://claude.ai/artifact/PfP9ZBezEJomngr7qiiR3e (source: index.html in repo root; single self-contained HTML, SVG + vanilla JS, stage data in array S)

## Agreed visualization stages
1. Storm  2. Clearing at sunset  3. Cold pool forms  4. Fog forms and thickens
5. Trapped under warm lid (peaks poke out into sun)  6. Weak winter sun, fog reforms nightly
7. New storm clears it
Extras: temperature-vs-height graph showing inversion; small locator map.

## Plan status
- [x] 1. Research + explainer
- [x] 2. Stages sketched, approved by Dev (2026-12-13)
- [x] 3. Build interactive cross-section (v1, 2026-12-13)
- [x] 3b. Added real imagery (2026-12-14): NASA satellite section + 5 numbered pins on the cross-section linking to photo cards (array P in index.html). Images in img/, credits in img/CREDITS.md. Artifact republished with img/ files.
- [ ] 4. Revise from feedback

## Current state (2026-12-14)
Dev is happy with v2 (cross-section + photos + satellite). Work paused here; next session starts from Dev's new requests. All changes so far were committed straight to main; use branches + PRs for future changes if Dev wants review.

## Notes for future sessions
- Cloud env now allows commons.wikimedia.org, upload.wikimedia.org, assets.science.nasa.gov. Commons API rate-limits hard; fetch thumbs directly from upload.wikimedia.org at standard widths (e.g. 1280px) with pauses.
- Republish the artifact with publish_files (slug b784f670-e9fe-431a-854f-90c842f7e2f1), including img/ files.

## Open questions
- Audience not yet stated.
- GitHub repo: https://github.com/dmishra433/tule-fog-visualization (files live here now). Dev has a local clone path; do not touch it unless asked.
