---
name: "Explainable machine learning for landslide susceptibility"
image: /assets/img/projects/xai-lsm-susceptibility.jpg
group: flagship
order: 2
tools: [Explainable AI, SHAP, Random Forest, Sentinel-2, Landslides, Humanitarian Response]
description: "Landslide susceptibility after Cyclone Freddy in Malawi with random forests and SHAP: which terrain factors drive the predictions, and do the explanations hold across sampling strategies?"
---

# Interpreting landslide susceptibility models using explainable machine learning

**LEONA project (FFG ASAP), with Médecins Sans Frontières** · Arellano, Hölbling, Nafieva, van Ek, Henriod, Rebois, Schwingshandl, Forcieri, Heidrich, Hörbe & Abad · [EGU General Assembly 2026, EGU26-13408](https://meetingorganizer.copernicus.org/EGU26/EGU26-13408.html)

A susceptibility map tells a disaster manager *where* slopes may fail, but not *why*. Without the why, it is hard to trust the map or act on it. We asked whether SHAP explanations of a landslide susceptibility model are physically sensible and stable.

**Setup.** Study area in Malawi, triggered by Cyclone Freddy (landfall March 2023). Inventory of 517 landslide polygons manually delineated on Sentinel-2. Eight predictors at 30 m: slope, aspect, hillshade, height above nearest drainage, flow accumulation, topographic position index, distance to drainage and pre-event NDVI (NASADEM, MERIT Hydro, GlobalHAND, Sentinel-2). Random forest (128 trees, 70/30 split), explained with SHAP TreeExplainer as global importance, dependence plots and spatial SHAP maps, under four presence/absence sampling strategies.

**Results.** AUC 0.91 with eight open EO variables. Slope, flow accumulation and topographic position explain the Cyclone Freddy landslide pattern; susceptibility concentrates on ridges and steep slopes. Slope stays the top factor under every sampling strategy (AUC 0.87–0.91), so the interpretation is consistent. The results are exploratory: one event, an incomplete inventory and no spatial cross-validation.

![Landslide susceptibility map, Malawi](/assets/img/projects/xai-lsm-susceptibility.jpg)

![SHAP dependence for slope, flow accumulation and TPI](/assets/img/projects/xai-lsm-shap-dependence.jpg)

![SHAP feature importance and direction](/assets/img/projects/xai-lsm-shap-importance.jpg)

*In memory of our colleague and friend Lorena Abad.*
