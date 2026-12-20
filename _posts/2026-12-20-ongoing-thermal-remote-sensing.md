---
title: "Ongoing: thermal remote sensing, from LST calibration to applications"
description: "Why I keep coming back to land surface temperature: closing the gap between satellite LST and the real surface, and where it matters, from heatwaves and cities to cooling lava."
tags: [Ongoing, Thermal EO, LST, Emissivity]
image: /assets/img/projects/hot-neusiedlersee-lst.jpg
---
<!-- Ongoing note: a running summary of the thermal work. Facts are from the LST and Thermal EO Analytics cards and the CV. -->

*Z_GIS, University of Salzburg and [Termatics](https://termatics.com) · 2023 to now*

How close is the land surface temperature (LST) we compute from a satellite to the real surface temperature, and what does it take to close the gap? Emissivity, atmospheric correction, sensor resolution, revisit time and clouds all play in. That question runs through most of my thermal work.

**Calibration and the pieces that break it**
- **Emissivity.** Airborne thermography gets roofs wrong when emissivity is assumed uniform; metal roofs can look tens of degrees too cold. In PROMETHEUS (FFG, Klagenfurt) a large vision model fine-tuned on expert-labelled roofs classifies roof materials, which map to emissivity for calibrated city-scale LST.
- **Gaps in time.** Satellite thermal data are sparse. In TopView (FFG) deep learning reconstructs a gap-free, hourly LST data cube for eight Austrian cities from Harmonized Landsat Sentinel-2 (HLS), validated against satellite, airborne and in-situ data.
- **Scale.** Drone2Sat (ESA BIC Austria) combines in-situ sensors, drone mapping and satellite data for calibrated thermal maps, with PV plant monitoring as the first use case.

**Applications**
- **Heatwaves at Neusiedler See – Seewinkel (HOT, StartClim).** Heatwaves 1982–2024 with Landsat 8 and ECOSTRESS LST: protected areas stayed about 10 °C cooler at the surface than non-protected land. Presented at the 25th Austrian Klimatag (Innsbruck, 2025).
- **Cooling lava on Reykjanes (PhD, ongoing).** For the 2021–2025 flows at Fagradalsfjall and Sundhnúkur, I compare LST inside each flow unit with nearby terrain over time: how the difference decays with time since emplacement, and whether units of different ages stay distinguishable. Submitted to the [ESA High-resolution Thermal EO workshop 2027](https://thermal2027.esa.int/).

![Neusiedler See: imagery and Landsat 8 LST, July 2022](/assets/img/projects/hot-neusiedlersee-lst.jpg)

Details on the [LST card](/projects/lst-calibration) and [Thermal EO Analytics](/projects/termatics).
