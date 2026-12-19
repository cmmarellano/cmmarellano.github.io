---
layout: page
title: About
permalink: /about/
weight: 3
---

# **About**

*Mabuhay!* I'm Carla, a research scientist in AI for Earth Observation at the [Department of Geoinformatics (Z_GIS)](https://www.plus.ac.at/geoinformatik/?lang=en), University of Salzburg, where I work in the [Risk, Hazard & Climate Lab](https://www.plus.ac.at/geoinformatik/research/risk-hazard-climate/team/?lang=en).

### What I work on

My current research asks what it takes to *monitor* landforms from space apart from maping them. Satellites give us pixels at dates, meanwhile geomorphologists ask what happened to a feature *between* dates. I develop and test deep learning representations of evolving geomorphic objects (such as landslides and lava flows) in Sentinel-1/-2 and Landsat time series. Two questions drive it: when does temporal and multimodal information (optical, radar, thermal) actually help, and how can a model keep track of an object's identity as it grows, splits or merges? This work is part of the FWF-funded project **MorphEO** (2026–2028).

Alongside the PhD I work on applied EO projects that keep the methods honest:

- **LEONA** (FFG ASAP, 2024–2027): landslide information from Earth observation for humanitarian aid, with Médecins Sans Frontières Austria.
- **CopPhil** (ESA, 2024–2025): Copernicus capacity building and EO service development for the Philippines.
- **HOT** (StartClim, 2024–2025): thermal satellite data to study heat periods around Lake Neusiedl.
- **ALP-Shore** (2026): controls of alpine lake shore dynamics, with field work in the Ötztal.
- **XAI-LAND** (starting 2027): explainable AI for landslide forecasting.


<!--
### How I got here

I trained as a geodetic engineer at the University of the Philippines and spent four years there as a university researcher on national-scale rice monitoring with SAR ([MaPalay](https://philsa.gov.ph/wp-content/uploads/2021/02/volume1-2.pdf)) and LiDAR forest mapping (Phil-LiDAR II). I then did the Erasmus Mundus [Copernicus Master in Digital Earth](https://master-cde.eu/) in Salzburg and Vannes (Université Bretagne Sud), specialising in geodata science. My master's thesis used **diffusion models to inpaint clouds** in optical satellite imagery. Along the way I interned with the microwave remote sensing group at TU Wien and co-founded [Termatics](https://termatics.com), an EO thermal analytics startup.

-->



### Research interests

- Spatio-temporal deep learning for satellite image time series
- Multimodal EO: optical, SAR and thermal
- Geomorphic and natural hazard monitoring (landslides, volcanic and lake-shore change)
- Earth observation foundation models and how to evaluate them
- Generative models for EO (cloud removal, gap filling)
- Explainable and trustworthy AI for decision support

<!--I like work that is clear about what it shows and what it does not. If you are working on similar questions, I am always happy to talk.
-->


<div class="row">
{% include about/skills.html title="Deep learning & AI" source=site.data.skills-ai %}
{% include about/skills.html title="Earth observation" source=site.data.skills-eo %}
</div>

<div class="row">
{% include about/skills.html title="Programming" source=site.data.other-skills %}
{% include about/skills.html title="EO & GIS software" source=site.data.programming-skills %}
</div>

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
