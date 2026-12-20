---
title: "Ongoing: spatio-temporal deep learning for evolving geomorphic objects"
description: "Where my PhD stands: delineating landslides and lava flows as objects in satellite image time series, and keeping their identity through time."
tags: [Ongoing, PhD, Spatio-temporal DL, Landslides, Lava Flows]
image: /assets/img/projects/phd-framework-diagram.jpg
---
<!-- Ongoing note: update the "Where I am now" and "Next" parts as the work moves. Facts are from the PhD card and CV. -->

*PhD in Geoinformatics · Z_GIS, University of Salzburg · since March 2026 · linked to the FWF project MorphEO (2026–2028)*

Landslides, lava flows and glacial lakes change in shape, extent and activity. Mapping them separately on each date says little about continuity: is this the same landslide that reactivated, or a new one next to it? My PhD asks how deep learning can delineate these features as **objects** in satellite image time series and keep their **identity through time**.

![Raster-to-object framework: multimodal satellite image time series, feature encoder, learned object and change features, object decoder, linked time-indexed objects](/assets/img/projects/phd-framework-diagram.jpg)

**The idea.** A raster-to-object framework for objects observed irregularly and across sensors:
- **in:** multimodal image time series (optical, radar, thermal);
- **model:** an encoder learns object and change features, a decoder outputs object masks plus embeddings to associate objects across dates;
- **out:** linked, time-indexed polygons with identity, state and uncertainty.

The hard part is separating change *within* an existing object from a *new* object, under clouds, gaps and fuzzy boundaries.

**Where I am now**
- Baselines on **Sen12Landslides** (Sentinel-1/2 landslide time series).
- A second application: the thermal evolution of the **Reykjanes lava flows** (see the [thermal note](/notes/ongoing-thermal-remote-sensing)).
- UAV data collection over lava flows and glacial lakes in Iceland.
- A curated list of study areas, datasets and methods: [MorphEO resources](https://github.com/cmmarellano/morpheo).

**Next:** what the baselines show, in a follow-up note.

Details on the [Research card](/projects/phd-morpheo).
