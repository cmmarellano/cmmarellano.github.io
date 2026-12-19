---
name: "Fine-grained roof detection using Mask-RCNN and Data Fusion"
group: msc
order: 1
published: true   # draft: set to true (or delete this line) after review
date: 2023-02-26
tools: [Mask R-CNN, Swin Transformer, MMDetection, Data Fusion, SAR]
image: /assets/img/msc/roof-detection/prediction-1.png
description: "Instance segmentation of 12 roof types across 17 cities for the IEEE GRSS Data Fusion Contest 2023, comparing RGB, SAR, early and late fusion."
---
<!-- CHECK(Carla): is the UBS_DFC repo public? If yes, link it below. Co-author name: "Adriko, K." from the paper; add full name if you want. -->

# Fine-grained roof detection from RGB and SAR

**IEEE GRSS Data Fusion Contest 2023, Track 1** · GeoDataScience workshop paper, Université Bretagne Sud · with K. Adriko · Feb 2023

**TL;DR** Fine-tuned Mask R-CNN to detect and classify 12 roof types in very-high-resolution imagery. A Swin-T backbone on RGB alone was best (AP50 0.319 on the contest's development set). SAR on its own was close to useless, early fusion hurt, and late fusion recovered part of the gap.

## Problem
Roof type and geometry matter for urban planning, disaster response and energy studies, but fine-grained roof classes are hard to separate: they are small, look alike, and the classes are very imbalanced. The contest asked for instance segmentation of 12 roof categories, with optical and radar data available for every tile.

## Data
- SuperView-1 and Gaofen-2 optical (RGB) plus Gaofen-3 C-band SAR, all resampled to 0.5 m, 512 × 512 tiles.
- 17 cities on 6 continents, with large differences in architecture and landforms.
- Train, validation and test splits (70-20-10, later 80-20) balanced **by city**, so every split keeps the regional variety.

![Sample tiles from each city](/assets/img/msc/roof-detection/cities.png)
![Roof class counts per split](/assets/img/msc/roof-detection/class-counts.png)

## Method
- Mask R-CNN from MMDetection, fine-tuned from COCO weights, with rotation, flip and translation augmentation.
- Backbones: ResNet-50, ResNet-101 and Swin-T. SOLOv2 as a second instance segmentation family.
- **Early fusion:** stack RGB and SAR channels at the input.
- **Late fusion:** train separate RGB and SAR models, then merge their detections with a weighted sum of scores and boxes, a confidence threshold and non-maximum suppression.

## Results
Codalab development-phase scores (organiser baseline: RGB AP50 0.281, RGB+SAR AP50 0.199):

| Input | Model | AP50 | mAP |
|---|---|---|---|
| RGB | Mask R-CNN, ResNet-50 | 0.295 | 0.177 |
| RGB | Mask R-CNN, ResNet-101 | 0.299 | 0.180 |
| RGB | SOLOv2, ResNet-50 | 0.249 | 0.147 |
| **RGB** | **Mask R-CNN, Swin-T** | **0.319** | **0.191** |
| SAR | Mask R-CNN, ResNet-50 | 0.004 | 0.001 |
| RGB+SAR, early fusion | Mask R-CNN, ResNet-50 | 0.205 | 0.112 |
| RGB+SAR, late fusion | Swin-T (RGB) + ResNet-50 (SAR) | 0.234 | 0.144 |

![Predicted roof instances](/assets/img/msc/roof-detection/prediction-1.png)

## What I took from it
- The transformer backbone helped most, probably because roof type depends on context around the building, not only its outline.
- Naively stacking SAR with RGB made things worse. SAR at 0.5 m is dominated by layover and speckle, so the network learns little from it at the input layer. Fusing at decision level was the better use of it.
- Next steps I proposed: intermediate (feature-level) fusion, deeper backbones, and rebalancing rare roof types. These questions on multi-modal fusion carried straight into my future work.
