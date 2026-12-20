---
in_notes: true   # listed on Notes, linking to this page
date: 2026-12-20   # last update of this card
name: "Thermal EO Analytics"
image: /assets/img/projects/topview.png
group: flagship
order: 4
tools: [Thermal EO, Sentinel-HLS, Datacube, Deep Learning, Large Vision Models, Emissivity]
description: "Technical work on: a gap-free hourly LST data cube for Austrian cities, emissivity-corrected city-scale thermal mapping with large vision models, and drone–satellite thermal calibration."
external_url:
---

# Thermal EO Analytics

**Co-founder, [Termatics](https://termatics.com), 2023 to present**, with my colleagues Max and Jose.

## TopView: Austrian thermal data cube (FFG, 2025–2026)
Sparse Harmonized Landsat Sentinel-2 (HLS) thermal observations become a gap-free, hourly LST data cube for eight Austrian cities through deep learning reconstruction, validated against satellites, airborne thermal and in-situ data. Viewer: [topview.termatics.com](https://topview.termatics.com).

![TopView poster, AGIT 2026](/assets/img/projects/topview-agit2026-poster.jpg)

## PROMETHEUS: emissivity-corrected thermal mapping (FFG, 2024–2026)
Very-high-resolution airborne thermography gets roof temperatures wrong when emissivity is assumed uniform; metal roofs can appear tens of degrees too cold. Expert-labelled roofs fine-tune a large vision model that classifies roof materials across Klagenfurt; materials map to emissivity, and the GRAZ method produces calibrated city-scale LST for the city's digital twin.

![PROMETHEUS workflow: RGB, thermal, land cover, atmospheric and in-situ inputs, LVM fine-tuning for material classification, emissivity merge and city-scale LST](/assets/img/projects/prometheus-workflow.jpg)

## Drone2Sat: drone–satellite thermal calibration (ESA BIC Austria, 2024–2026)
Combining in-situ thermal sensors, drone mapping and satellite thermal data for calibrated thermal maps, with PV plant monitoring as the first use case.

![Drone2Sat: in-situ sensors, drone mapping and satellite mapping combined for calibrated thermal maps](/assets/img/projects/drone2sat.jpg)
