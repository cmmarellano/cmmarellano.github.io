---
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

Landslides, lava flows and glacial lakes change in shape, extent and activity. Mapping them separately on each date says little about continuity: is this the same landslide that reactivated, or a new one next to it?

I am building a raster-to-object deep learning framework for evolving objects observed irregularly and across sensors:

- **Input:** multimodal satellite image time series (optical, radar, thermal).
- **Model:** a feature encoder learns representations of objects and their change; an object decoder produces object masks plus embeddings that let objects be associated across dates.
- **Output:** linked, time-indexed object polygons carrying identity, state and uncertainty.

The core question is how learned features and geomorphic constraints can separate change *within* an existing object from the appearance of a *new* one, including under clouds, gaps and ambiguous boundaries. Evaluation covers delineation accuracy, temporal association and robustness across observation conditions.

**Current work:** baselines on Sen12Landslides (Sentinel-1/2 landslide time series) and thermal LST of lava flows on the Reykjanes Peninsula (see [Land surface temperature](/projects/lst-calibration)).

![Sentinel-2 time series over a landslide in Itogon, Philippines](/assets/img/projects/phd-landslide-timeseries.jpg)
*Baseline result, Itogon (Philippines): reference landslide (red) vs. a static prediction (blue) across a cloudy Sentinel-2 time series.*
