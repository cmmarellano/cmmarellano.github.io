---
name: "Small boat extraction with morphological trees"
group: msc
order: 4
published: true   # draft
date: 2023-01-06
tools: [Max-tree, Attribute Profiles, Mathematical Morphology, SAP, Python]
image: /assets/img/msc/tree-boats/boats-final.png
description: "Extracting small boats from a port scene with max-trees and attribute filtering, with no training data."
---
<!-- CHECK(Carla): this is from the Image Analysis intensive session (Activity 3). Confirm the image source/sensor, and whether the figures I picked (area filter, land mask, final boats) are the right ones. -->

# Small boat extraction with morphological trees

**Image Analysis, Université Bretagne Sud** · Jan 2023

**TL;DR** Built a training-free pipeline that isolates small boats in a satellite image of a port using component trees and attribute filtering. 36 boats extracted, about 5 to 6 missed.

## Problem
A 926 × 943 RGB satellite image of a port with a highway, built-up areas, vegetation, and large and small boats. Goal: extract only the small boats on water. Small cars and roofs on land look very similar at this scale, so size alone is not enough.

## Method
Component trees represent an image as nested connected regions, each with measurable attributes. Using the Simple Attribute Profiles (`sap`) library:

1. Built the **max-tree** of the grey-level image (1.46 million nodes), since small boats appear brighter than the dark water around them.
2. Filtered by **area** and **compactness**, and computed area **differential profiles** to isolate small bright structures.
3. Used the **dynamics** attribute (contrast to the surroundings), since the targets sit on static, uniformly dark water.
4. Built further trees on the dynamics profile and on the **tree of shapes** to construct a land mask.
5. Removed every candidate that touched the land mask.

![Area filtering of the max-tree](/assets/img/msc/tree-boats/area-filter.png)
![Land and water mask](/assets/img/msc/tree-boats/land-mask.png)
![Extracted small boats](/assets/img/msc/tree-boats/boats-final.png)

## Results
36 small boats extracted. About 5 to 6 were missed, mostly at the edge of the area threshold.

## What I took from it
- Morphological trees give interpretable, controllable object extraction with zero labels. Every decision is a threshold on a physical attribute.
- The hard part was not finding boats but rejecting look-alikes, which needed context (land vs water) more than a better boat detector. The same lesson shows up in deep learning detectors.
- To improve: tune the area threshold to recover the missed boats, and build the land mask from a single, better-chosen attribute.
