---
layout: page
title: About
permalink: /about/
weight: 3
---

# **About**

*Mabuhay!* I'm Carla, a research scientist in AI for Earth Observation at the [Department of Geoinformatics (Z_GIS)](https://www.plus.ac.at/geoinformatik/?lang=en), University of Salzburg, where I work in the [Risk, Hazard & Climate Lab](https://www.plus.ac.at/geoinformatik/research/risk-hazard-climate/team/?lang=en).

### What I work on

I develop deep learning methods to *monitor* landforms from space, not just map them: following landslides, lava flows and lake shores through Sentinel-1/-2 and Landsat time series as objects that change. I want to know when temporal and multimodal (optical, radar, thermal) information actually helps. This is my PhD work in the FWF project **MorphEO**. Applied projects on landslides for humanitarian aid, thermal monitoring and Copernicus capacity building keep it grounded; see [Research](/research/).

<img src="{{ '/assets/img/about/morpheo-framework.jpg' | relative_url }}" alt="From landslides, lava flows and glacial lakes in multimodal satellite image time series to linked, time-indexed geomorphic objects" style="width:100%; height:auto; margin: 0.5rem 0 0.25rem;">
<p class="text-muted small">The idea in one picture: landslides, lava flows and glacial lakes seen in multimodal image time series, encoded and decoded into objects that keep their identity through time. From my DocDay 2026 poster.</p>

### Research interests

- Spatio-temporal deep learning for satellite image time series
- Multimodal EO: optical, SAR and thermal
- Geomorphic and natural hazard monitoring
- EO foundation models and how to evaluate them
- Explainable AI for decision support

### Core competencies

**Deep learning for EO:** spatio-temporal models, segmentation and detection, generative models, EO foundation models, explainable AI<br>
**Earth observation:** optical, SAR and thermal data, object-based image analysis, LiDAR and photogrammetry, geodetic surveying<br>
**Tools:** Python (PyTorch, geospatial stack), Spark/Sedona, R, Google Earth Engine, SNAP, QGIS/ArcGIS, eCognition

<p>{% for logo in site.data.skill-logos %}<img src="{{ '/assets/img/logos/' | append: logo.file | append: '.svg' | relative_url }}" alt="{{ logo.name }}" title="{{ logo.name }}" width="24" height="24" style="margin: 0 12px 10px 0;">{% endfor %}</p>

### Beyond the lab

After our master's in the [Copernicus Master in Digital Earth](https://master-cde.eu/), I co-founded the EO thermal analytics startup [Termatics](https://termatics.com) with my amazing colleagues [Max](https://maxaragon.com/) and [Jose](https://jegomezg.github.io/portfolio/). It is where I learned to turn thermal imagery into something a city or a building owner can act on.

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
