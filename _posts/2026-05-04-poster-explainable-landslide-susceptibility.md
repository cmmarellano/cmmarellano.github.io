---
title: "Opening up landslide susceptibility models with SHAP"
description: "EGU 2026 poster from LEONA: is a random forest's view of Cyclone Freddy landslides in Malawi physically sensible, and does it hold across sampling strategies?"
tags: [Poster, Explainable AI, Landslides, Machine Learning]
---

*EGU General Assembly 2026 · session NH6.10 · Vienna* · [EGU26-13408](https://meetingorganizer.copernicus.org/EGU26/EGU26-13408.html)

Susceptibility maps from machine learning look convincing, but with one event and a patchy inventory it is hard to tell *why* a model flags a slope. In the LEONA project (with Médecins Sans Frontières) I asked whether SHAP explanations of such a model are physically sensible, and whether they stay stable.

**Setup.** Cyclone Freddy, Malawi (landfall March 2023). 517 landslide polygons delineated on Sentinel-2. Eight open predictors at 30 m: slope, aspect, hillshade, height above nearest drainage, flow accumulation, topographic position index (TPI), distance to drainage and pre-event NDVI. A random forest (128 trees, 70/30 split), explained with SHAP TreeExplainer as global importance, dependence plots and spatial SHAP maps, under four presence/absence sampling strategies.

**What came out**
- AUC 0.91 with eight open EO variables.
- Slope, flow accumulation and TPI explain the pattern: susceptibility concentrates on ridges and steep slopes.
- Slope stays the top factor under every sampling strategy (AUC 0.87–0.91), so the interpretation is consistent.

![SHAP feature importance and direction](/assets/img/projects/xai-lsm-shap-importance.jpg)

**Caveats.** This is exploratory: one event, an incomplete inventory and no spatial cross-validation. Spatial CV is the obvious next check.

Full write-up on the [Research card](/projects/xai-landslide-susceptibility).
