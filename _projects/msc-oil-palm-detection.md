---
name: "Oil palm plantation detection under class imbalance with ResNet and DenseNet"
group: msc
order: 2
published: true   # draft
date: 2023-01-15
tools: [PyTorch, ResNet, DenseNet, Transfer Learning, Planet]
image: /assets/img/msc/oil-palm/samples.png
description: "Binary scene classification of Planet imagery for oil palm (WiDS Datathon 2019), and why overall accuracy hides a poor detector."
---
<!-- CHECK(Carla): date is a guess (Deep Learning course, winter 2022/23). Repo: UBS_DeepLearning. -->

# Oil palm plantation detection under class imbalance

**Deep Learning course assignment** · WiDS Datathon 2019 data · 2022/23

**TL;DR** A fine-tuned ResNet-50 reached ~90% overall accuracy but an F1 of only 0.58 on the oil palm class. Rebalancing the training data traded accuracy for a much better detector (F1 0.78 to 0.81). The lesson: on imbalanced EO problems, pick the metric before the model.

## Problem
Oil palm expansion is a major driver of tropical deforestation. The task: given a Planet satellite tile, decide whether it contains an oil palm plantation.

## Data
- 7,594 labelled Planet tiles (WiDS Datathon 2019), only **12.4% positive** (944 with oil palm, 6,650 without).
- 60-20-20 train, validation and test split.

![Sample tiles with labels](/assets/img/msc/oil-palm/samples.png)

## Method
- Transfer learning in PyTorch with ImageNet-pretrained ResNet-18, ResNet-34, ResNet-50 and DenseNet-121, with a new classification head.
- Same training budget for each (5 epochs), then the best backbone retrained with downsampled and upsampled training data.

## Results

| Model | Training data | Overall accuracy | F1 (oil palm) |
|---|---|---|---|
| ResNet-18 | imbalanced | 35.2% | 0.22 |
| ResNet-34 | imbalanced | 28.5% | 0.23 |
| DenseNet-121 | imbalanced | 80.6% | 0.48 |
| **ResNet-50** | imbalanced | **89.6%** | 0.58 |
| ResNet-50 | downsampled | 77.1% | 0.78 |
| ResNet-50 | upsampled | 81.8% | **0.81** |

![Confusion matrix, ResNet-50 on imbalanced data](/assets/img/msc/oil-palm/cm-imbalanced.png)

## What I took from it
- With 88% negatives, a model can look excellent on accuracy and still miss 40% of plantations (78 of 192 missed in the test set above).
- ResNet-18 and ResNet-34 collapsed under the same settings, which points at the learning rate and the short schedule rather than at the architectures.
-Caveat:* the upsampling was done before splitting, so copies of the same tile can sit in both train and test, and the balanced test sets are not directly comparable with the original one. Today I would split first, rebalance only the training set (or use a weighted loss), and report precision, recall and F1 on the untouched test set.
