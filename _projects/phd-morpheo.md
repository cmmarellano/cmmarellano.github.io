---
name: "Spatio-temporal deep learning for geomorphic features"
image: /assets/img/projects/phd-landslide-timeseries.jpg
group: flagship
order: 1
tools: [Spatio-temporal DL, Sentinel-1/2, Thermal, Landslides]
description: "Tracking landslides and other geomorphic objects through satellite image time series with instance-aware, multi-modal deep learning."
---
<!-- TODO(Carla): confirm title, start year, university/group, supervisors, funding. Figure is a baseline patch result from MorphEO_PhD/results. -->

# Spatio-temporal deep learning for geomorphic monitoring

**PhD research** *(ongoing)*

![Sentinel-2 time series over a landslide in Itogon, Philippines, with reference outline (red) and a static U-Net ConvLSTM prediction (blue)](/assets/img/projects/phd-landslide-timeseries.jpg)
*Itogon, Philippines, 2018–2019: reference landslide (red) vs. a static baseline prediction (blue) across a Sentinel-2 time series. Clouds come and go; the object should keep its identity.*

Geomorphic features such as landslides, lava flows and erosion scars change shape, merge and disappear over time. Most EO deep learning segments each image on its own, which loses the identity of the object. My PhD asks:

1. How can instance-based spatio-temporal models preserve geomorphic object identity across satellite image time series?
2. How does integrating optical, radar and thermal EO make delineation more robust?
3. How well do these models transfer across geomorphic processes and regions?

**Current work:** benchmarking on Sen12Landslides (Sentinel-1/2 landslide time series) and a lava surface temperature time series study.

**Outputs:** see Research. <!-- link to the Research page once the other thread adds it -->
