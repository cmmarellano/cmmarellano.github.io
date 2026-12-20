---
name: "Coconut fractional cover from Landsat 8 with Mixture-Tuned Matched Filtering"
image: /assets/img/projects/bsc-mtmf-coconut.jpg
order: 0
tools: [Landsat 8, Spectral Unmixing, MTMF, LiDAR, ENVI]
description: "BSc thesis (2017): sub-pixel coconut cover estimation with Mixture Tuned Matched Filtering, validated against a LiDAR-derived coconut map."
---

# Coconut fractional cover estimation using MTMF of a Landsat image

**BSc thesis in Geodetic Engineering, University of the Philippines Diliman, 2017** · with J. Diaz · Adviser: Dr. Ariel C. Blanco

![MTMF output over Mati City with coconut validation grid](/assets/img/projects/bsc-mtmf-coconut.jpg)

**Problem.** Coconut cover in the Philippines was quantified by manual field measurement, which is slow and laborious.

**Method.** On a Landsat 8 subset over Mati City, Davao Oriental (646 ha):
- atmospheric correction with FLAASH, then a Minimum Noise Fraction (MNF) transform to separate noise and reduce dimensionality;
- endmembers from highly pure coconut pixels, identified with a high-resolution LiDAR-derived coconut cover map (Phil-LiDAR 2);
- Mixture Tuned Matched Filtering (MTMF) to estimate sub-pixel coconut abundance;
- multiple linear regression of MF score and infeasibility against LiDAR-derived fractional cover.

**Result.** MTMF did not reliably estimate coconut fraction overall (low R²). Models were significant only for 40–50% and 70–100% cover, likely because coconut spatial patterns are heterogeneous across cover levels. A useful early lesson: 30 m pixels and a single linear model struggle with mixed tropical canopies.
