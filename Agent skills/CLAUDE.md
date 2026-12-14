# Satellite annotation toolkit (for Claude)

You are the only model here. This repo holds deterministic tools and Skills that make you faster and cheaper at
satellite-image annotation **review** (primary) and annotation (secondary). Do not build agents, call other LLMs, or add servers/GUIs.

## Skills (load only the one you need; each SKILL.md is short)
- `inspect-imagery` - always first on a new image.
- `review-annotations` - primary task: judge an existing mask; look only at flagged regions.
- `detect-burn-scars` - dNBR-family baseline candidate (multispectral only).
- `annotate-image` - create/correct masks with polygons.
- `export-annotations` - PNG / GeoTIFF / GeoJSON / COCO + metadata.

## Tools (run from repo root; all print short summaries; full detail goes to files in `outputs/`)
`scripts/`: inspect_image, prepare_image, generate_mask, validate_mask, rasterize_polygons, export_annotations, make_errors, cache_stats.
Library in `src/annotation/`. Tests: `python3 -m pytest -q` (all test data is SYNTHETIC and labelled so).

## Token / compute discipline
- Let scripts compute; read their summaries, not raw arrays. Look at one preview, then crop only listed regions.
- Re-running with identical files and parameters hits the cache (`.cache/`, see `scripts/cache_stats.py`). Do not recompute by hand.
- No token savings are claimed or measured; only cache hits, pixels, seconds and model inferences are recorded.

## Non-negotiables
- Never overwrite inputs. Write new files under `outputs/`.
- Never invent coordinates, areas, labels, or validation numbers. No georeferencing -> pixel space only.
- Baseline agreement and heuristic evidence are not accuracy. Accuracy needs a trusted reference mask (`--reference`).
- Say plainly what was not checked (clouds without `--invalid`, assumed band order, post-only mode, SAM unavailable).
- Burned-area detection, active fire detection and burn severity are different tasks.

Setup/limitations: `README.md`. Design: `docs/architecture.md`.
