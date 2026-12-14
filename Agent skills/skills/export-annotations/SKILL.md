---
name: export-annotations
description: Export a finished class mask to reusable dataset formats (PNG, GeoTIFF, GeoJSON, COCO) with provenance metadata (source hash, CRS, parameters, class scheme, software versions). Use after annotating or reviewing, when results must be saved or handed over.
---

# export-annotations

```bash
python3 scripts/export_annotations.py --mask <mask> --source <image> --out outputs/<name>/export \
    [--formats png,geotiff,geojson,coco] [--processing outputs/<name>/cand/candidate_meta.json] [--scheme wildfire]
```
Stdout is a small JSON: files written, feature counts, warnings.

## Behaviour to rely on
- Georeferenced outputs (GeoTIFF, GeoJSON in EPSG:4326 with `area_ha`) only when valid georeferencing exists on the mask,
  or on `--source` with the same pixel grid. Otherwise GeoTIFF is skipped and **pixel-space polygons** are written to
  `*_pixel_polygons.json` (not GeoJSON, `georeferenced: false`). Never describe those as geographic.
- Ignore classes (e.g. 3 invalid) are excluded from vector outputs; uncertain (class 2) is exported as its own class.
- COCO: one instance per connected component, outer contour only (`has_holes` flags dropped holes); `area` is the true pixel count.
- `*_metadata.json` carries source sha256, CRS, pixel area, per-class pixel/ha counts, processing record, software versions.
  Confidence fields there are baseline-agreement information, **not verified accuracy**.
- Source images are never overwritten.

Report to the user: which files, which were skipped and why, and whether areas are in hectares or pixels.
