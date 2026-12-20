---
title: "SAR coherence is the auxiliary layer that matters for post-storm landslide mapping"
description: "New paper in Remote Sensing and an open multimodal dataset from Cyclone Freddy, Malawi: which geo-auxiliary inputs actually help a SegFormer segment landslides."
tags: [Paper, Dataset, Landslides, SAR, Deep Learning]
---

<!-- DRAFT (files in _drafts/ are not built). To publish: move to _posts/ as 2026-10-29-sar-coherence-landslide-segmentation.md
     Written from the paper abstract and the Zenodo record. CHECK: the dataset DOI here (zenodo.22877237) differs from your CV (zenodo.22877238); one of them is wrong.
     Please check every claim and add: your role, one figure, and the code link if public. -->

After Tropical Cyclone Freddy hit southern Malawi in March 2023, thousands of rainfall-induced landslides had to be mapped fast. Most deep learning work on this uses optical imagery alone, and rarely asks whether the extra layers we add (terrain, SAR, indices) still help in a region the model has never seen.

In our new paper, led by Abdelkader Riche, we tested that systematically.

**Model.** A *Residual Dual-Branch SegFormer*: the RGB branch stays a standard SegFormer, and a lightweight residual CNN encodes the auxiliary layers. A multi-scale gated fusion module decides, per scale, how much of the auxiliary signal to let in.

**What we found**
- RGB + pre/post-event **Sentinel-1 coherence** worked best on an independent Malawi test area (mIoU 80.6%, F1 78.0%).
- Among static terrain inputs, **RGB + slope** transferred best, beating the RGB-only baseline zero-shot on two public datasets (Landslide4Sense and Lushan).
- Short version: if you can get post-event SAR coherence, use it.

**Open data.** The [Malawi multimodal dataset](https://doi.org/10.5281/zenodo.22877237) is on Zenodo (CC BY 4.0): 128×128 patches at 3 m with landslide masks, DEM derivatives, and Sentinel-1 VV/VH and coherence. PlanetScope layers can't be redistributed, so we ship the metadata to rebuild them.

<!-- TODO(Carla): 1–2 sentences on what you did (data, SAR processing, annotation?) and what you'd try next. -->

📄 [Paper (Remote Sensing 18(21), 3722)](https://doi.org/10.3390/rs18213722) · 🗂️ [Dataset](https://doi.org/10.5281/zenodo.22877237)
