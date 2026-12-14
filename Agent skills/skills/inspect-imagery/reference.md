# inspect-imagery reference

## Band roles (accepted description tokens, case-insensitive)
| role | tokens | Sentinel-2 | native res |
|---|---|---|---|
| blue / green / red | b02 / b03 / b04, blue/green/red | B02 B03 B04 | 10 m |
| nir | b08, b8, nir | B8 | 10 m |
| nir_narrow | b8a, nir08 | B8A | 20 m |
| swir1 / swir2 | b11, swir16 / b12, swir22 | B11 / B12 | 20 m |

If a file has 12 bands without descriptions the standard L2A order (B01..B09, B11, B12) is **assumed** (13 bands: L1C
order incl. B10). This is flagged; verify before trusting. Pass `--bandmap "nir=8,swir2=12,red=4"` to override;
values may also be separate files (`swir2=B12_20m.tif:1`).

## Resolution
NBR needs NIR (B8, 10 m) and SWIR2 (B12, 20 m). `generate_mask.py` uses the **coarsest** band grid by default
(here 20 m; finer bands are area-averaged) so no detail is invented; `--grid finest` bilinear-upsamples the coarse band.
The chosen grid and each resampling are recorded in `candidate_meta.json`.

## Scale / offset
Indices are ratios (scale-free), but an additive DN offset is not. Sentinel-2 processing baseline >= 04.00 uses
`BOA_ADD_OFFSET = -1000` -> pass `--offset -1000`. Check the product metadata; the toolkit does not guess it.
DN 0 is treated as nodata for integer rasters (recorded; disable with `--keep-zero`).
