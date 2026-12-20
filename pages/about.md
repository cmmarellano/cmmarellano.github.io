---
layout: page
title: About
permalink: /about/
weight: 3
---

# **About**

*Mabuhay!* I'm Carla, a research scientist in AI for Earth Observation at the [Department of Geoinformatics (Z_GIS)](https://www.plus.ac.at/geoinformatik/?lang=en), University of Salzburg, where I work in the [Risk, Hazard & Climate Lab](https://www.plus.ac.at/geoinformatik/research/risk-hazard-climate/team/?lang=en).

### What I work on

I work on deep learning for satellite image time series, focused on landforms that change: landslides, lava flows and glacial lakes. The aim is to delineate them as objects and follow them through time across optical, radar and thermal data, so that changes in their extent and state can be measured consistently. Alongside this I work on landslide information for humanitarian response, thermal EO and Copernicus capacity building; see [Research](/research/).

<img src="{{ '/assets/img/about/morpheo-framework.jpg' | relative_url }}" alt="From landslides, lava flows and glacial lakes in multimodal satellite image time series to linked, time-indexed geomorphic objects" style="width:100%; height:auto; margin: 0.5rem 0 0.25rem;">
<p class="text-muted small">Landslides, lava flows and glacial lakes in multimodal image time series, encoded and decoded into objects that keep their identity through time.</p>

### Research interests

- Spatio-temporal deep learning for satellite image time series
- Multimodal EO: optical, SAR and thermal
- Geomorphic and natural hazard monitoring
- EO foundation models and how to evaluate them
- Explainable AI for decision support

### Skills

**Deep learning for EO:** spatio-temporal models, segmentation and detection, generative models, EO foundation models, explainable AI<br>
**Earth observation:** optical, SAR and thermal data, object-based image analysis, LiDAR and photogrammetry, geodetic surveying<br>
**Tools:** Python (PyTorch, geospatial stack), Spark/Sedona, R, Google Earth Engine, SNAP, QGIS/ArcGIS, eCognition

<div style="display:flex; flex-wrap:wrap; align-items:center; gap:14px; margin: 0.75rem 0 1.5rem;">{% for logo in site.data.skill-logos %}<img src="{{ '/assets/img/logos/' | append: logo.file | append: '.svg' | relative_url }}" alt="{{ logo.name }}" title="{{ logo.name }}" style="display:inline-block; width:26px; height:26px; margin:0;">{% endfor %}</div>

### Beyond research

After our master's in the [Copernicus Master in Digital Earth](https://master-cde.eu/), I co-founded [Termatics](https://termatics.com) with [Max](https://maxaragon.com/) and [Jose](https://jegomezg.github.io/portfolio/). We put our problem-solving skills and our interest in thermal satellite data and methods into helping cities map heat: city-scale thermal analytics from satellite, airborne and drone data, developed through projects such as PROMETHEUS and TopView with support from Startup Salzburg and ESA BIC Austria.

Outside work I like travelling, food and the outdoors, mostly hiking and biking. :)

[CV](/cv/) · [ORCID](https://orcid.org/0009-0009-6648-964X) · [PURE](https://uni-salzburg.elsevierpure.com/en/persons/carla-mae-arellano/)

{% comment %}
Detailed skill lists, hidden Dec 2026 (data still in _data/skills-ai.yml, skills-eo.yml, other-skills.yml, programming-skills.yml):
<div class="row">
{% include about/skills.html title="Deep learning & AI" source=site.data.skills-ai %}
{% include about/skills.html title="Earth observation" source=site.data.skills-eo %}
</div>
<div class="row">
{% include about/skills.html title="Programming" source=site.data.other-skills %}
{% include about/skills.html title="EO & GIS software" source=site.data.programming-skills %}
</div>
Project list, now covered on the Research page:
LEONA (FFG ASAP, 2024-2027), CopPhil (ESA, 2024-2025), HOT (StartClim, 2024-2025), ALP-Shore (2026), XAI-LAND (from 2027)
{% endcomment %}

<div class="row">
{% include about/timeline.html %}
</div>

{% comment %}
Previous About text (before Dec 2026 refresh), kept for reference. Not rendered.

# **About Me**

<br>*Mabuhay!* My name is Carla :sparkles:<br><br>  

I enjoy creating maps and solving problems.<br>

I started my career as an Academic Researcher upon graduation because I am inspired by the value and impact of geospatial data in the development and monitoring of our businesses, community, and environment. Specializing in Remote Sensing and Geographic Information Systems (GIS), I have worked on government-funded research projects in the Philippines and Europe for agricultural and forest applications. <br>

Currently, I am co-founding the EO thermal analysis startup [Termatics](https://termatics.com) with my amazing colleagues [Max](https://maxaragon.com/) and [Jose](https://jegomezg.github.io/portfolio/) - after completing our master's under the double-degree mobility programme “[Copernicus Master in Digital Earth](https://master-cde.eu/)” - specializing in GeoData Science. In parallel, I am also part of the [Risk, Hazard, & Climate](https://www.plus.ac.at/geoinformatik/research/research-areas/risk-hazard-climate/?lang=en) research group at Üniversitat Salzburg.

I hope to further and apply my skills and competencies in the fields of EO and GI in order to turn more data into meaningful insights and actionable information.

<div class="row">
{% include about/skills.html title="Softwares" source=site.data.programming-skills %}
{% include about/skills.html title="Programming" source=site.data.other-skills %}
</div>

<div class="row">
{% include about/timeline.html %}
</div>
{% endcomment %}
