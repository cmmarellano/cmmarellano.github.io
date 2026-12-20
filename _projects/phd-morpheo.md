---
in_notes: true   # listed on Notes, linking to this page
date: 2026-03-01   # PhD start (CV 03/2026)
name: "Spatio-temporal deep learning for geomorphic features"
image: /assets/img/projects/phd-framework-diagram.jpg
group: flagship
order: 1
tools: [Spatio-temporal DL, Representation Learning, Multimodal SITS, Landslides, Lava Flows]
description: "Delineating individual geomorphic objects in satellite image time series and keeping their identity as they grow, change or disappear."
---

# Geomorphic object delineation and temporal identity in EO time series

**PhD research** *(ongoing)*

![Raster-to-object framework: multimodal satellite image time series, feature encoder, learned object and change features, object decoder, and linked time-indexed object polygons](/assets/img/projects/phd-framework-diagram.jpg)

Landslides, lava flows, and glacial lakes change in shape, extent and activity. Mapping them separately on each date says little about continuity: is this the same landslide that reactivated, or a new one next to it?

I am building a raster-to-object deep learning framework for evolving objects observed irregularly and across sensors:

- **Input:** multimodal satellite image time series (optical, radar, thermal).
- **Model:** a feature encoder learns representations of objects and their change; an object decoder produces object masks plus embeddings that let objects be associated across dates.
- **Output:** linked, time-indexed object polygons carrying identity, state and uncertainty.

The core question is how learned features and geomorphic constraints can separate change *within* an existing object from the appearance of a *new* one, including under clouds, gaps and ambiguous boundaries. Evaluation covers delineation accuracy, temporal association and robustness across observation conditions.

**Current work:** baselines on Sen12Landslides (Sentinel-1/2 landslide time series) and (2nd application) thermal LST of lava flows on the Reykjanes Peninsula (see [Land surface temperature](/projects/lst-calibration)).

**Resources:** [MorphEO resources on GitHub](https://github.com/cmmarellano/morpheo), my curated list of study areas, datasets and methods for multi-temporal landslide and geomorphic mapping.

**Fieldwork:** UAV data collection over lava flows and glacial lakes in Iceland.
{: #uav-fieldwork}
<!-- CHECK(Carla): add year, sites (e.g. which lava field / lakes), drone and sensors (RGB, thermal, multispectral?), and one photo or orthomosaic under assets/img/projects/ if you have one. -->

