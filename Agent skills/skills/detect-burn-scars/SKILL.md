---
name: detect-burn-scars
description: Compute a baseline burned-area candidate (dNBR/RdNBR/RBR + thresholds) from multispectral Sentinel-2-like imagery, ideally pre- and post-fire. Use to get an independent spectral opinion for annotating or reviewing wildfire burned-area masks. Not for RGB-only images, active-fire detection, or severity classification.
---

# detect-burn-scars

Needs NIR + SWIR2 bands. Run `inspect-imagery` first and confirm `can: nbr`. RGB-only input is refused by the script.

```bash
python3 scripts/generate_mask.py --post <post.tif> --pre <pre.tif> --out outputs/<name>/cand \
    [--bandmap nir=8,swir2=12,red=4] [--offset -1000] [--invalid scl_mask.png] \
    [--index dnbr|rdnbr|rbr] [--high 0.27 --low 0.10] [--min-pre-ndvi 0.2] [--grid coarsest|finest]
```

Outputs in `--out`: `candidate.npz`, `candidate_classes.png` (0 unburned, 1 burned, 2 uncertain, 3 invalid),
`candidate_meta.json` (params, grid, resampling notes, stats, Otsu suggestion). Stdout is a 4-line summary.
Index computation is cached by file hash + params: re-running with other thresholds does not recompute bands.

## Rules
- **Thresholds are parameters, not truth.** The dNBR defaults (burned >= 0.27, uncertain 0.10-0.27) are the FIREMON
  "first approximation" table (Key & Benson 2006), not universal; vegetation type, season and sensor shift them.
  For `rdnbr`/`rbr` and post-only mode the script demands explicit thresholds.
- **Post-only is weak** (no baseline): say so in any result built on it.
- Otsu output is only a suggestion; trust it only when `separability` is high (>0.6) and the scene has a substantial burn.
- Burned pixels whose pre-fire NDVI < `--min-pre-ndvi` become *uncertain* (not vegetation: bare soil, water, cloud edge).
  This and the uncertain band are experimental heuristics, not established methods.
- Clouds/shadows are excluded only if you pass `--invalid` (e.g. from the Sentinel-2 SCL). Without it, say clouds are unchecked.
- This is **burned-area** mapping. Active fire detection and burn severity are different tasks; do not mix them.
- Model confidence is not accuracy: `evidence` is a heuristic score, never a probability.

Details, formulas, and what is established vs experimental: `methodology.md` (read only when deciding thresholds or explaining).
Errors: "REFUSED: ..." messages state exactly what is missing (bands, thresholds); fix the input rather than working around them.
