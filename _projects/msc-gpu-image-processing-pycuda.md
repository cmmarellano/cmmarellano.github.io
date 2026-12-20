---
name: "GPU image processing with PyCUDA"
group: msc
order: 6
published: true   # draft
date: 2022-12-01
tools: [CUDA, PyCUDA, HPC, Apache Sedona, Python]
#image: https://upload.wikimedia.org/wikipedia/commons/b/b9/Nvidia_CUDA_Logo.jpg   # PyCUDA has no logo of its own; NVIDIA CUDA logo (Wikimedia Commons)
image: /assets/img/msc/pycuda/gaussian.png
description: "Writing CUDA kernels from Python for grayscale conversion, histograms and convolution filters."
---
<!-- CHECK(Carla): optional post. It is less on-message than the others; you could keep it as a short card or fold it into an "HPC" line on the CV. There is no CPU baseline in the notebook, so I did not claim a speed-up. The Sedona/SpaceNet-2 scripts are in the same repo if you want to add a paragraph on them. -->

# GPU image processing with PyCUDA

**High Performance Computing for Big Data** · winter 2022

**TL;DR** Wrote raw CUDA kernels from Python with PyCUDA for common image operations, and ran them on a Tesla T4 in milliseconds.

## Tasks
- **Grayscale conversion** (average and luminosity-weighted), one thread per pixel: 0.14 ms for a 580 × 386 image.
- **Histogram** with `atomicAdd` so threads can safely increment shared bins: ~1.4 ms.
- **2D convolution filters**: mean filter (3×3 to 9×9, ~2 to 3 ms) and Gaussian blur with kernels generated per σ (σ = 1 to 10, kernels up to 29×29, ~3 to 7 ms).

![Gaussian blur at increasing sigma](/assets/img/msc/pycuda/gaussian.png)

## What I took from it
- Thinking in grids of blocks and blocks of threads changes how you write even simple operations. Memory access patterns matter more than arithmetic.
- These are the same operations that sit inside every CNN layer. Writing them by hand made the cost of convolution on large EO rasters concrete.
- In the same course I used Apache Sedona to prepare SpaceNet-2 building footprints at scale (renaming, rasterising masks and converting to shapefiles).
