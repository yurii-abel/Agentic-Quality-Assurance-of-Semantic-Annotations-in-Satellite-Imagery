---
name: annotate-image
description: Create or refine a pixel-level annotation mask and polygons for a satellite image using Claude's own vision plus a spectral baseline and polygon rasterization. Use when a mask must be produced or corrected, not merely judged (for judging use review-annotations).
---

# annotate-image

You are the annotator; tools provide candidates and rasterize your decisions. No other model is called.

## Workflow
1. `inspect-imagery`. Confirm the classes wanted (default scheme `wildfire` in `configs/annotation_classes.yaml`; add a scheme
   there for other tasks, nothing is hard-coded).
2. Multispectral: `detect-burn-scars` gives `candidate_classes.png` as the starting mask. RGB-only: start from an empty mask
   (all 0) and annotate from vision alone, stating that no spectral evidence exists.
3. One cheap whole-scene look:
   `python3 scripts/prepare_image.py <image> --out outputs/<name>/preview.png --composite swir --mask <mask>`
4. Crop only regions that need a decision (`--bbox`, coordinates in mask pixels), then correct with polygons:
   ```bash
   python3 scripts/rasterize_polygons.py --base <mask.png> --polygons polygons.json --out outputs/<name>/edit
   ```
   Format and semantics: `scripts/rasterize_polygons.py --help`. Use class 2 (uncertain) for regions you cannot decide;
   **keep uncertain regions separate, never silently fold them into burned or background.** Put a `note` on every polygon.
5. Review the result with `review-annotations`, then `export-annotations`.

## Rules
- Original images are never modified; each step writes a new file under `outputs/`.
- Resolution: reason on previews, but polygons and masks stay in full-resolution mask pixels.
- Your edits are annotations by Claude, not ground truth; say so in the summary.
- If something cannot be decided (cloud cover, smoke, tiny patches), mark it uncertain and list it.

Worked examples: `examples.md` (read only if the polygon format is unclear).
