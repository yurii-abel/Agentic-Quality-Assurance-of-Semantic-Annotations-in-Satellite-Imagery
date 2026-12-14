# annotate-image examples

## polygons.json (pixel coordinates of the base mask; x = column, y = row)
```json
{"polygons": [
  {"class_id": 1, "op": "add",   "points": [[120,80],[210,85],[205,160],[118,150]], "note": "dark red SWIR scar missed by baseline"},
  {"class_id": 0, "op": "erase", "erase_to": 0, "points": [[40,300],[90,300],[90,340],[40,340]], "note": "bare field, not burned"},
  {"class_id": 2, "op": "add",   "points": [[300,20],[340,20],[340,60],[300,60]], "note": "smoke over area, undecidable"}
]}
```

## Typical session
```bash
python3 scripts/inspect_image.py data/post.tif
python3 scripts/generate_mask.py --post data/post.tif --pre data/pre.tif --out outputs/a/cand
python3 scripts/prepare_image.py data/post.tif --out outputs/a/preview.png --composite swir \
        --mask outputs/a/cand/candidate_classes.png
# (look at preview, crop a doubtful region, write polygons.json)
python3 scripts/rasterize_polygons.py --base outputs/a/cand/candidate_classes.png --polygons polygons.json --out outputs/a/edit
python3 scripts/validate_mask.py --mask outputs/a/edit/edited_mask.png --candidate outputs/a/cand --image data/post.tif --out outputs/a/review
python3 scripts/export_annotations.py --mask outputs/a/edit/edited_mask.png --source data/post.tif --out outputs/a/export
```
