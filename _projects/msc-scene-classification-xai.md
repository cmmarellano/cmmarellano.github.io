---
name: "eXplainable AI (Grad-CAM, LIME) with EuroSAT"
group: msc
order: 3
published: true   # draft
date: 2022-12-15
tools: [PyTorch, TensorFlow, Transfer Learning, Grad-CAM, LIME, EuroSAT]
image: /assets/img/msc/scene-xai/xai-landslide.png
description: "Transfer learning strategies on EuroSAT and UC Merced, then opening the black box with Grad-CAM, Grad-CAM++ and LIME."
---
<!-- CHECK(Carla): the xAI notebook outputs (landslide, earthquake, wildfire) come from the ground-level disaster image dataset, not satellite images. The EuroSAT Grad-CAM figures are only in your xAI.pdf slides. If you can export one of those slides as an image, it would fit this post better. Co-presenter on the xAI talk: Arioluwa Aribisala. -->

# Scene classification and explainability

**Image Analysis course** · Université Bretagne Sud · Dec 2022 · 

**TL;DR** Compared training from scratch, feature extraction and fine-tuning for three CNNs on two remote sensing scene datasets (best: DenseNet fine-tuned with Adam, 95.6% on EuroSAT, 94.1% on UC Merced). Then used Grad-CAM, Grad-CAM++ and LIME to check *what* a ResNet-50 classifier looks at, not only how often it is right.

## Part 1: which transfer learning strategy?
- **Data:** EuroSAT (Sentinel-2 RGB, 10 land-use classes) and UC Merced (aerial, 21 classes, 100 images each), split 50-30-20.
- **Models:** SqueezeNet, DenseNet-121, ResNet-18 (PyTorch), 40 epochs, SGD with momentum, and an Adam variant ("fine-tuning++").

Validation accuracy (%):

| Model | Strategy | EuroSAT | UC Merced |
|---|---|---|---|
| SqueezeNet | from scratch | 90.3 | 43.7 |
| SqueezeNet | feature extraction | **93.8** | 92.5 |
| SqueezeNet | fine-tuning++ (Adam) | 68.1 | 92.7 |
| DenseNet-121 | from scratch | 95.4 | 74.6 |
| DenseNet-121 | feature extraction | 91.4 | 93.7 |
| DenseNet-121 | fine-tuning++ (Adam) | **95.6** | **94.1** |
| ResNet-18 | from scratch | 95.1 | 77.8 |
| ResNet-18 | feature extraction | 88.0 | 91.3 |
| ResNet-18 | fine-tuning++ (Adam) | 95.1 | 92.2 |

![EuroSAT validation accuracy, DenseNet fine-tuned vs from scratch](/assets/img/msc/scene-xai/eurosat-densenet-curves.png)

Dataset size decided the strategy. On EuroSAT (27k images), training from scratch was competitive. On UC Merced (2.1k images), pretrained features were essential and scratch training stalled below 80%.

## Part 2: what is the model looking at?
- ResNet-50 (ImageNet weights, Keras) fine-tuned on a 12-class disaster image dataset (95% test accuracy) and on EuroSAT (89% after 3 epochs, 93.6% after 15).
- Explanations with **LIME** (superpixel perturbation), **Grad-CAM** and **Grad-CAM++** (gradient-weighted activation maps from the last convolutional block).

![LIME, Grad-CAM and Grad-CAM++ for a landslide image](/assets/img/msc/scene-xai/xai-landslide.png)

## What I took from it
- Grad-CAM maps sharpened as training went on (3 vs 15 epochs on EuroSAT), even when the accuracy gain was small. Explanations are a useful training diagnostic, not only a presentation tool.
- LIME and Grad-CAM often disagree. Which layer and which method you pick changes the story, so explanations need the same scrutiny as metrics.
- Adapting CAM methods to satellite imagery is not plug-and-play, and in 2022 there were few verified remote sensing xAI implementations to start from.
