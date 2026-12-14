# Burn-scar methodology (what is established, what is experimental)

## Established
- NBR = (NIR - SWIR) / (NIR + SWIR); for Sentinel-2 here NIR=B8, SWIR=B12 (Landsat 8-9: B5, B7). USGS NBR product page.
- dNBR = NBR_pre - NBR_post (Key & Benson 2006, FIREMON). Unscaled units here (about -2..2); FIREMON tables are often x1000.
- FIREMON first-approximation dNBR classes (secondary source; calibrate locally):
  < -0.25 high regrowth | -0.25..-0.1 low regrowth | -0.1..0.1 unburned | 0.1..0.27 low | 0.27..0.44 moderate-low | 0.44..0.66 moderate-high | > 0.66 high.
- NDVI = (NIR - Red) / (NIR + Red).
- RdNBR = dNBR / sqrt(|NBR_pre|) with |NBR_pre| floored at 0.001 (Miller & Thode 2007); RBR = dNBR / (NBR_pre + 1.001) (Parks et al. 2014).

## Experimental adaptations in this toolkit (flagged in outputs)
- Two thresholds -> burned / uncertain / unburned, with removed small components also marked uncertain.
- Pre-fire NDVI demotion of burned -> uncertain.
- Evidence score = clip((indicator - low) / (high - low), 0, 1): monotone, not calibrated.
- Boundary agreement within a pixel tolerance as a mask-quality signal.

## Known failure modes (check visually in crops)
Clouds and shadows, water and wetland changes, harvested/ploughed fields, snow melt, phenology differences between
pre and post dates, burn scars under smoke, low-severity burns (dNBR < 0.1), partially burned mixed pixels at 20 m.

## Not covered
Active fire detection (thermal/FRP), burn severity classes as a product, SAR/Landsat time series.
Landsat band mapping needs an explicit `--bandmap` (descriptions `SR_B5` etc. are not auto-identified).
