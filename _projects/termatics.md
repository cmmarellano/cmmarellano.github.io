---
name: "Thermal analytics from space and air"
image: /assets/img/projects/thermal-datacube.jpg
group: flagship
order: 4
tools: [Thermal EO, HLS, Deep Learning, Airborne Thermography, LVM]
description: "Urban heat products with Termatics: an hourly Austrian thermal data cube, emissivity-corrected airborne thermal maps, and drone–satellite calibration."
external_url:
---

# Thermal analytics with Termatics

**Co-founder, [Termatics](https://termatics.com), 2023 to present**, with my colleagues Max and Jose.

Cities need temperature information that is continuous in time and correct at roof scale. These are the applications we work on:

- **TopView: Austrian thermal data cube** (FFG TIKS, 2025–2026). Sparse Harmonized Landsat Sentinel-2 (HLS) observations become a gap-free, *hourly* LST cube for eight Austrian cities, reconstructed with deep learning and validated against Landsat, geostationary and polar sensors, and airborne thermal data (e.g. Graz RMSE 1.8 °C). It feeds heat hotspot detection, UHI characterisation, greening prioritisation and energy planning. Explore it at [topview.termatics.com](https://topview.termatics.com).
- **PROMETHEUS: emissivity-corrected airborne thermography** (FFG, with Z_GIS, HTflux and the City of Klagenfurt). About 1,600 expert-labelled rooftops fine-tune a large vision model that maps roof materials over 170 km² of Klagenfurt. Materials become per-roof emissivity, which fixes the large cold bias of metal roofs in standard LST pipelines. The layer goes into Klagenfurt's digital twin.
- **Drone2Sat:** matching drone thermal flights with Landsat, Sentinel-2 and Sentinel-3 SLSTR overpasses for cross-scale calibration.

![TopView poster, AGIT 2026](/assets/img/projects/topview-agit2026-poster.jpg)
*TopView: Austrian Thermal Data Cube for Urban Heat Island Analysis (Gomez, Aragon, Arellano), AGIT 2026.*

![Roof material map of Klagenfurt from the fine-tuned vision model](/assets/img/projects/prometheus-roof-materials.jpg)
*PROMETHEUS: per-roof material classes in Klagenfurt, the basis for the emissivity layer (AGIT 2026 talk).*
