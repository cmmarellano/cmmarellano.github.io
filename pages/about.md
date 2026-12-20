---
layout: page
title: About
permalink: /about/
weight: 3
---

{% include sketch/style.html %}
<style>
  .about-hi { display: flex; align-items: center; gap: 1rem; margin-bottom: 1rem; }
  .about-hi .sk-me { cursor: default; }
  .about-hi p { margin: 0; }
</style>
<div class="about-hi">
<span class="sk-me" aria-hidden="true">{% include sketch/tiny-me.html %}</span>
<p>Hi! I'm Carla, a research scientist in AI for Earth Observation at the University of Salzburg, where I work in the <a href="https://www.plus.ac.at/geoinformatik/research/risk-hazard-climate/team/?lang=en">Risk, Hazard &amp; Climate Lab</a>.</p>
</div>

### What I work on

I currently work on deep learning for satellite image time series (SITS) focusing on evolving geomorphic features: landslides, lava flows, and glacial lakes. The aim is to delineate them as objects and preserve their identity through time so that changes in their extent and state can be measured consistently. Alongside this, I work on other applications: landslides, thermal EO, and Copernicus capacity building; see [Research](/research/).

{% include sketch/framework.html %}
<!-- Old framework picture (kept in assets/img/about/): <img src="{{ '/assets/img/about/morpheo-framework.jpg' | relative_url }}" alt="PhD framework" style="width:100%"> -->
<p class="text-muted small text-center">Landslides, lava flows and glacial lakes in multimodal image time series, encoded and decoded into objects that keep their identity through time.</p>

### Research interests

- Spatio-temporal SITS
- Multimodal EO: optical, radar, and thermal
- Geomorphic processes, environment, and natural hazards
- EO foundation models and how to evaluate them
- Explainable AI

### Skills

**Deep learning for EO:** spatio-temporal models, segmentation and detection, generative models, EO foundation models, explainable AI<br>
**Earth observation:** optical, radar, and thermal data, object-based image analysis, LiDAR and photogrammetry, geodetic surveying (GNSS, UAV[drone license A1,A2,A3], Total Station, Level)<br>
**Tools:** Python (PyTorch, geospatial stack), R, Google Earth Engine, Spark/Sedona, SNAP, QGIS/ArcGIS, eCognition, ENVI

<div style="display:flex; flex-wrap:wrap; align-items:center; gap:14px; margin: 0.75rem 0 1.5rem;">{% for logo in site.data.skill-logos %}<img src="{{ '/assets/img/logos/' | append: logo.file | append: '.svg' | relative_url }}" alt="{{ logo.name }}" title="{{ logo.name }}" style="display:inline-block; width:26px; height:26px; margin:0;">{% endfor %}</div>

### Beyond research

After our master's in the [Copernicus Master in Digital Earth](https://master-cde.eu/), I am co-founding [Termatics](https://termatics.com) with [Max](https://maxaragon.com/) and [Jose](https://jegomezg.github.io/portfolio/). We are putting our problem-solving skills and our interest in thermal satellite data + methods into helping cities map heat, developed through projects funded by the Austrian Research Promotion Agency (FFG) and support from Startup Salzburg and ESA BIC Austria.

Outside work I like food 🍜 and the outdoors 🌲🌋!

[CV](/cv/) · [ORCID](https://orcid.org/0009-0009-6648-964X) · [PURE](https://uni-salzburg.elsevierpure.com/en/persons/carla-mae-arellano/)


<div class="row">
{% include about/timeline.html %}
</div>
