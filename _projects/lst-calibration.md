---
name: "Land surface temperature"
image: /assets/img/projects/lst-neusiedlersee-landsat.jpg
group: flagship
order: 3
tools: [LST, Landsat 8, Emissivity, Calibration, Thermal IR]
description: "Computing and calibrating LST from thermal satellite data"
---
<!-- CHECK(Carla): confirm the HOT project name/funder and your role, and the lava flow site (MorphEO_lava_surfacetemp). -->

# Land surface temperature: computation and calibration

Most of my thermal work comes down to one question: how close is the LST we compute from a satellite to the real surface temperature, and what does it take to close the gap? Emissivity, atmospheric correction, sensor resolution, revisit time and clouds all decide that.

**HOT: heatwaves at Neusiedler See – Seewinkel (Z_GIS).** With V. Streifeneder, Z. Dabiri and D. Hölbling, we analysed how heatwaves (Kysely days, 1982–2024) affect surface and water temperature in the region, using Landsat 8 LST at 30 m and Sentinel-2 vegetation indices. On average, protected areas stayed about 10 °C cooler at the surface than non-protected land. The work also showed the limits of single-overpass LST: daytime-only values, missing pixels, striping and sparse revisits. Presented at the 25th Austrian Klimatag (Innsbruck, 2025).
HOT- Analyse der Auswirkungen von Hitzeperioden auf die Oberflächen- und Wassertemperatur in der Region Neusiedler See - Seewinkel mit thermischen Satellitendaten

![Landsat 8 LST over Neusiedler See during a July 2022 heatwave](/assets/img/projects/lst-neusiedlersee-landsat.jpg)
*Landsat 8 land surface temperature (30 m), Neusiedler See, July 2022.*

**Related:** gap-free hourly LST and emissivity correction at Termatics (see [Thermal analytics](/projects/termatics)).

**Next: thermal LST for lava flows** - (ongoing) volcanic surfaces, where emissivity, sub-pixel hot spots and saturation make LST a bit more challenging, and where the thermal signal helps delineate and track active lava flows through time.
