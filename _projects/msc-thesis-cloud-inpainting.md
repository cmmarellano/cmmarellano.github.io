---
in_notes: true   # listed on Notes, linking to this page
date: 2023-07-01   # MSc completed (CV 07/2023)
name: "Stable diffusion model for cloud removal"
image: /assets/img/msc/cloud-inpainting/reverse-diffusion.png
group: flagship
order: 5
tools: [Diffusion Models, PyTorch, Inpainting, SEN2VENµS]
description: "Treating cloud removal as image inpainting with a conditional diffusion model, trained on Perlin-noise simulated clouds."
---
<!-- TODO(Carla): link the repo or thesis PDF if public. -->

# Conditional diffusion for cloud removal

**MSc thesis** (Université Bretagne Sud and Universität Salzburg, 2023)
Supervisors: Dr. Nicolas Courty, Dr. Martin Sudmanns

Clouds hide parts of most optical satellite images. I framed cloud removal as image inpainting and used a conditional diffusion model which is good at filling masked regions while keeping edges and textures.

- Simulated clouds with Perlin noise over cloud-free satellite images and generated matching cloud masks.
- Trained and evaluated the conditional diffusion model on the original and the simulated datasets.
- **Result:** the method struggled to reconstruct realistic surfaces, which made clear how hard cloud removal is for diffusion models at this scale.
- **What I'd change:** more denoising timesteps, larger and more diverse training data, a deeper U-Net for inpainting features, and other diffusion pipelines.

<!-- Added by the MSc posts thread: detailed write-up below. CHECK(Carla): PSNR 5.31 dB in the thesis table does not match MSE 0.0149 (on 0–1 data that implies ~18 dB). Worth re-checking before publishing the number. Is the Master_Thesis repo public? If yes, link it. -->

![Simulated cloud and mask generation](/assets/img/msc/cloud-inpainting/cloud-simulation.png)

## Data
- **SEN2VENµS**: cloud-free Sentinel-2 patches paired with same-day VENµS acquisitions. I used the 5 m VENµS patches (bands 2, 3, 4; 256 × 256 px).
- Subset of 12 sites in France, Kyrgyzstan and Madagascar: 24,318 patches, 90-10 train and validation split (21,886 training patches).

## Method
- **Cloud simulation:** Perlin-noise clouds (SatelliteCloudGenerator, Czerkawski & Tachtatzis 2022), thick clouds only, with non-binary and binary masks. Shadows, blur and colour shifts were deliberately switched off to keep the first experiment simple.
- **Model:** a conditional denoising diffusion model (Palette / SR3-style). A U-Net receives the noisy image concatenated with the cloudy image and its binary mask, and learns p(x₀ | cloudy image, mask). 2,000 diffusion timesteps, trained on one NVIDIA A100.

![Reverse diffusion from the cloudy condition to the inpainted result](/assets/img/msc/cloud-inpainting/reverse-diffusion.png)

## Results
On 10 held-out test patches (inference time limited the evaluation):

| PSNR | SSIM | LPIPS | MSE | MAE |
|---|---|---|---|---|
| 5.31 | 0.28 | 0.60 | 0.015 | 0.071 |

![Input, simulated clouds, inpainted output and histograms](/assets/img/msc/cloud-inpainting/result-so2.jpg)

The model removed clouds and recovered some structure (mountain ridges show up once the output is contrast-stretched), but outputs were low-contrast and noisy, and thick clouds left traces.

## What I learned
- **Radiometry matters.** Surface reflectance in a narrow 0–1 range, plus bright synthetic clouds, squashed the output histogram. Normalisation is a modelling choice, not preprocessing.
- **Synthetic clouds are a crutch.** Real clouds scatter light, cast shadows and are semi-transparent. A model trained on simple Perlin blobs will not see those cases.
- **No baseline is a problem.** In early 2023 there was no diffusion-based cloud removal baseline to compare against. Next time I would benchmark against GAN methods (SpA-GAN, CloudGAN) from the start, and add SAR as an extra input, as later diffusion work did.
