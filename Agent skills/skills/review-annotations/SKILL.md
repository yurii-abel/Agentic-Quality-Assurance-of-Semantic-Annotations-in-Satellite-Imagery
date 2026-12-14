---
name: review-annotations
description: Review an existing segmentation mask / annotation of satellite imagery (accept, reject, or flag for human review) by comparing it with an independent spectral baseline and inspecting only the flagged regions. Use whenever a mask is provided for quality checking, error detection, or comparing alternative masks.
---

# review-annotations

You (Claude) make the judgement. Scripts only compute evidence and tell you where to look.

## Workflow
1. `inspect-imagery` on the image (skip if already done). Note georef and whether NBR is possible.
2. **If multispectral:** run `detect-burn-scars` to get `outputs/<name>/cand`. Use `--invalid` if a cloud/shadow mask exists.
   **If RGB-only:** no baseline is possible; go to step 4 with the whole-scene preview and say the review is visual only.
3. Run:
   ```bash
   python3 scripts/validate_mask.py --mask <mask> --candidate outputs/<name>/cand --image <image> --out outputs/<name>/review \
       [--positive 1] [--ignore 255] [--reference <trusted_gt_mask>]
   ```
   Read only the stdout summary: `triage`, agreement numbers, and up to 10 regions (`R1..`, kind, area, bbox, baseline evidence).
4. Look at `outputs/<name>/review/overlay.png` (one image). Then inspect **only the listed regions**, most important first:
   ```bash
   python3 scripts/prepare_image.py <image> --out outputs/<name>/review/R1.png --composite swir \
       --mask outputs/<name>/review/review_map.png --mask-kind review --bbox x0,y0,x1,y1
   ```
   Use a plain `--composite rgb` crop as well when SWIR is ambiguous. Do not re-view the whole scene repeatedly.
5. For each inspected region decide: annotation error | baseline error | ambiguous, with the visible reason (colour, texture,
   shadow, water, field boundary). Disagreement with the baseline is **not** an error by itself; the baseline is crude.
6. Give the verdict: **accept**, **reject**, or **needs human review**, plus per-region findings.

## Output format (keep short)
Verdict - 2 lines of justification - table of regions (id, kind, your finding, confidence: high/medium/low) - what you could not check.

## Hard rules
- `agreement_with_baseline` is **not accuracy**. Only `ground_truth_metrics` (when `--reference` is supplied) are accuracy numbers; keep them separate.
- `triage` is a routing hint, never the verdict. Never state a probability or accuracy you did not compute.
- Confidence labels are yours (high/medium/low) and must be justified by what you saw; do not call them verified.
- Without georeferencing, areas are pixel counts only; never claim hectares or coordinates.
- Alternative masks: run `validate_mask.py` for each against the same candidate and compare; for direct comparison
  use `--reference <other_mask>` and say that neither is ground truth.
- Optional SAM refinement exists (`src/annotation/segmentation.py`) but is unavailable unless torch, segment-anything and a
  checkpoint are present; use it only when the flagged problem is boundary misalignment, and compare against the baseline first.
