---
title: "Opening up landslide susceptibility models with SHAP"
description: "EGU 2026: using explainable ML to check whether a susceptibility model learned geomorphology or just quirks of the inventory."
tags: [Talk, Explainable AI, Landslides, Machine Learning]
---

<!-- DRAFT (files in _drafts/ are not built). To publish: move to _posts/ as 2026-05-04-explainable-landslide-susceptibility.md
     Written from the EGU26-13408 abstract plus your leona/malawi_shap_pipeline notebooks (not read in detail yet).
     Please check: study area, model used, the 1–2 key findings, and whether it was a talk or poster. -->

Machine-learning susceptibility maps look convincing, but in data-scarce regions with patchy inventories it's hard to tell *why* a model flags a slope. At EGU 2026 (session NH6.10) I presented work from the LEONA project on making that visible.

**Setup.** An existing landslide inventory plus standard conditioning factors: elevation, slope, curvature, flow accumulation, distance to rivers and roads, and EO-derived vegetation (NDVI). <!-- TODO: area (Malawi?) and model (RF / XGBoost?) -->

**Method.** SHAP values, read two ways:
- **globally**, to see which factors drive the model overall, and
- **locally**, mapped in space, to see where and why the model changes its mind.

Then the reality checks: do the explanations agree with geomorphological understanding, and how sensitive are they to inventory quality and the way non-landslide samples are drawn?

**Takeaway.** <!-- TODO(Carla): your one-sentence finding, e.g. which factor dominated, or how much the sampling strategy changed the picture. -->
The point is not a prettier map but one that can be questioned before it is used for preparedness.

📄 [Abstract EGU26-13408](https://doi.org/10.5194/egusphere-egu26-13408) <!-- add slides/poster link -->
