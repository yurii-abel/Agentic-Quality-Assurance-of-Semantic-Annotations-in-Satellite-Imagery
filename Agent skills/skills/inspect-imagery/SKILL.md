---
name: inspect-imagery
description: Inspect a satellite image or raster (GeoTIFF, PNG, JPG) BEFORE any annotation or review - format, size, bands, CRS, resolution, nodata, and whether NBR/dNBR or area calculations are possible. Use first on any new image.
---

# inspect-imagery

Run once per new input, before any other annotation skill.

```bash
python3 scripts/inspect_image.py <image> [--json outputs/<name>/inspect.json]
```

Prints ~10 lines: format, size, band count, dtype, `kind` (multispectral | multispectral_unidentified | rgb | single_band),
sensor, georef/CRS/resolution, identified band roles (`desc` = read from metadata, `assu` = ASSUMED from band count),
what is possible (`can:`) and warnings (`!`). Use `--full` only if a detail is missing from the summary.

## Decide from the output
- `kind=rgb` or `can` lacks `nbr` -> **no spectral indices**. Do not fabricate them; review/annotate visually only.
- `kind=multispectral_unidentified`, or role basis `assu` -> confirm the band order with the user, or pass `--bandmap` later.
- `georef=False` -> pixel-space only: no hectares, no GeoJSON, no coordinates. Say so in the result.
- Warnings about nodata / zeros / constant bands -> mention them; they change what counts as valid.
- `SYNTHETIC` warning -> test data, never present as real imagery.

Resolution, band tables and Sentinel-2 specifics: `reference.md` (read only when needed).
Errors: unreadable file -> report the exact exception; never guess the format.
