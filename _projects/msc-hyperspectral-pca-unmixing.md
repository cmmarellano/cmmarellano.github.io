---
name: "Hyperspectral dimensionality reduction and spectral unmixing"
group: msc
order: 5
published: true   # draft
date: 2022-10-20
tools: [Hyperspectral, PCA, Spectral Unmixing, AVIRIS, scikit-learn]
image: /assets/img/msc/hyperspectral/unmixing-abundances.png
description: "PCA on a 72-band forest scene and endmember extraction plus abundance estimation on AVIRIS data."
---
<!-- CHECK(Carla): Advanced Methods & Tools in Remote Sensing labs (IMT Atlantique, Lucas Drumetz). Date is a guess (autumn 2022). The PCA dataset is shared "for this lab only, do not distribute": confirm you're fine publishing figures from it, or swap to the AVIRIS figures only. -->

# Hyperspectral dimensionality reduction and spectral unmixing

**Advanced Methods and Tools in Remote Sensing** · IMT Atlantique labs · 2022

**TL;DR** Two classic hyperspectral problems, implemented by hand: compressing a 72-band forest image with PCA (5 components keep 99.9% of the variance), and unmixing an AVIRIS scene into pure materials and their per-pixel abundances.

## Part 1: PCA on a forest scene
- 72-band airborne hyperspectral image with conifer and broadleaf labels.
- Conifers reflect more than broadleaf trees, and the classes separate mainly beyond 700 nm (near infrared).
- **PC1 alone explains ~96.5% of the variance, and 5 PCs explain 99.88%.** The later components are mostly noise, so keeping them adds storage without information.
- Fitting PCA only on labelled pixels raised PC1 to ~98% and made the two species clearly separable in the first three components.

![Conifer vs broadleaf spectra](/assets/img/msc/hyperspectral/conifer-broadleaf-spectra.png)
![Pixels in the PC1 and PC2 space](/assets/img/msc/hyperspectral/pc-scatter.png)

## Part 2: spectral unmixing on AVIRIS
- Validated first on simulated data (144 bands, 4 materials: vegetation, metal sheets, asphalt, concrete).
- Real data: AVIRIS over Calaveras Reservoir, California (192 bands).
- Implemented the **Successive Projection Algorithm (SPA)** for endmember extraction, then estimated abundances with **fully constrained least squares (FCLSU)** and a sparsity-promoting **social unmixing** variant.

![AVIRIS subset over Calaveras Reservoir](/assets/img/msc/hyperspectral/unmixing-rgb.png)
![Endmembers and abundance maps](/assets/img/msc/hyperspectral/unmixing-abundances.png)

## What I took from it
- With 4 endmembers, FCLSU and social unmixing gave nearly identical maps. At 5, the sparsity prior separated water from vegetation much more cleanly.
- Choosing the number of endmembers is the real modelling decision. Past a point, new endmembers are near-duplicates of existing ones.
- Mixed pixels are the norm in EO, which is why I prefer models that output fractions or uncertainty over hard labels.
