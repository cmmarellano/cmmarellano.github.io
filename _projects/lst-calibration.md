---
in_notes: true   # listed on Notes, linking to this page
date: 2026-12-20   # last update of this card (Reykjanes lava work)
name: "Land surface temperature (LST)"
image: /assets/img/projects/hot-neusiedlersee-lst.jpg
group: flagship
order: 3
tools: [LST, Landsat 8, ECOSTRESS, Emissivity, Calibration, Lava Flows]
description: "Deriving and calibrating LST from thermal satellite data and applications on heatwave impacts at Neusiedler See and the thermal evolution of lava flows in Iceland."
---

# Land surface temperature: computation and calibration

How close is the LST computed from a satellite to the real surface temperature, and what does it take to close the gap? Emissivity, atmospheric correction, sensor resolution, revisit time and clouds all influence that.

## (HOT) Heatwaves at Neusiedler See – Seewinkel (StartClim 2024–2025)
*HOT – Analyse der Auswirkungen von Hitzeperioden auf die Oberflächen- und Wassertemperatur in der Region Neusiedler See – Seewinkel mit thermischen Satellitendaten.* With V. Streifeneder, Z. Dabiri and D. Hölbling (Z_GIS), we analysed how heatwaves (1982–2024) affect surface and water temperature, using Landsat 8 and ECOSTRESS LST and Sentinel-2 vegetation indices. Protected areas stayed about 10 °C cooler at the surface than non-protected land. This was presented at the 25th Austrian Klimatag (Innsbruck, 2025).

![Neusiedler See: Google imagery and Landsat 8 LST, July 2022](/assets/img/projects/hot-neusiedlersee-lst.jpg)

![ECOSTRESS LST before and after processing, 19 June 2025](/assets/img/projects/hot-ecostress-lst.jpg)
*ECOSTRESS ECOL2T, raw vs. processed LST, 19 June 2025.*

Gap-free hourly LST for cities via a data cube is described on [Thermal EO Analytics](/projects/termatics).

## (MorphEO) Thermal evolution of lava flows, Reykjanes Peninsula (ongoing)
Lava flows from the 2021–2025 eruptions at Fagradalsfjall and Sundhnúkur. During emplacement, temperatures and sub-pixel variability are poorly captured by standard LST products; after emplacement, the lava–terrain temperature difference reflects residual heat as well as albedo, emissivity and thermal inertia. Using multi-temporal flow delineations from EO to define flow units and emplacement zones, I compare LST inside each unit with nearby non-lava terrain for every acquisition: how large the difference is, how it decays with time since emplacement, whether zones of different ages stay distinguishable, and how this varies between eruption episodes. Submitted to the [ESA International Workshop on High-resolution Thermal EO 2027](https://thermal2027.esa.int/) (Frascati).

![Litli-Hrútur lava field, Landsat 8 LST during and after the 2023 eruption, with mean LST time series](/assets/img/projects/lava-flow-lst-reykjanes.jpg)
*Litli-Hrútur (eruption 10 Jul – 5 Aug 2023): Landsat 8 LST during the eruption (18 Jul) and five weeks after (11 Sep), and mean LST across the flow outline 2015–2026.*
