---
name: "Rule-based rice mapping from Sentinel-1 VH"
image: /assets/img/projects/mapalay-rice-bataan.jpg
order: -1
tools: [Sentinel-1, SAR, SNAP Plug-in, Rule-based Classification, Rice]
description: "An open-source algorithm that maps rice areas, start of season and LAI from Sentinel-1 VH time series (ACRS 2019)."
---

# MaPalay: satellite-based rice mapping for the Philippines

**University Researcher, TCAGP, University of the Philippines Diliman** · C. Arellano, R. Lopez, E. Paringit & C. Sarmiento, *Asian Conference on Remote Sensing (ACRS) 2019*

Rice accounts for the largest share of Philippine agricultural production, so timely rice area maps matter. Radar sees paddies through clouds, and rice has a distinctive backscatter cycle: low when fields are flooded, rising through the vegetative stages to a peak at heading.

**What I built:** a rule-based rice classification algorithm that was added at a SNAP-Plug in
- Sentinel-1A GRD (VH) pre-processing in S1TBX: precise orbits, calibration, stacking, multi-looking to 20 m, speckle filtering, terrain correction.
- The rule-based algorithm is based on the temporal radar backscatter, which gives the outputs: rice class (rice, early, late), start of season, LAI and a filter flag band.
- Tested for two 2017 seasons in Bataan against PhilRice monitoring-field and rice/not-rice points.

**Results:** up to 90–100% agreement with monitoring fields when early and late rice are counted, lower against rice/not-rice points; area differences against PhilRice maps pointed to adding elevation and Sentinel-2.

![Rice classification outputs over Bataan](/assets/img/projects/mapalay.png)
