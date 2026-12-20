---
name: "Correlation of radar backscatter, soil moisture, and leaf area index (LAI) for drought monitoring"
image: /assets/img/projects/rossihni-soil-moisture-anomalies.jpg
group: msc
order: 8
tools: [Sentinel-1, Soil Moisture, LAI, ESA CCI Land Cover, Python]
description: "TU Wien internship: how Sentinel-1 backscatter and vegetation (LAI) co-vary across land cover in drought-prone Mozambique."
---

# ROSSIHNI: Remote Sensing and Social Interest for Humanitarian Insights

**Microwave Remote Sensing Intern, TU Wien, 2022** (FFG project [ROSSIHNI](https://projekte.ffg.at/projekt/4373929))
Supervisors: Dr. Wolfgang Wagner, Dr. Mariette Vreugdenhil

![Yearly soil moisture anomalies over Gaza and Inhambane, Mozambique, 2015–2018](/assets/img/projects/rossihni-soil-moisture-anomalies.jpg)
*Yearly soil moisture anomalies, Gaza and Inhambane provinces (2015 wet, 2016 dry).*

**Question.** Can radar tell us how vegetation responds to drought, per land cover type, in regions where humanitarian decisions depend on it?

**Data.** Sentinel-1 sigma-nought backscatter (500 m, VV and VH), leaf area index (LAI, 500 m), ESA CCI land cover, and soil moisture anomalies 2007–2021, for Gaza, Inhambane and Sofala in Mozambique.

**Method.** I used the soil moisture anomaly grid as sample locations, extracted Sentinel-1 and LAI time series per point, and computed the correlation between the VH/VV cross-ratio (CR) and LAI, then summarised it per land cover class.

**Findings.** The CR–LAI correlation differs clearly between land cover classes, so a single radar–vegetation relationship does not hold across the landscape; per-class sample time series show where backscatter and LAI move together and where they decouple. Sofala was still in processing when the internship ended.

<!-- CHECK(Carla): findings paragraph is a cautious reading of the boxplots in the story map; please confirm. -->
