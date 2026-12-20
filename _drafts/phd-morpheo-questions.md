---
title: "What my PhD is asking: geomorphic objects through time"
description: "The three research questions behind my PhD on spatio-temporal deep learning for geomorphic monitoring."
tags: [PhD, Spatio-temporal Deep Learning, Landslides]
---

<!-- DRAFT (not published: files in _drafts/ are not built). Move to _posts/ as YYYY-MM-DD-title.md when ready.
     Drafted from MorphEO_PhD/README_3.md. Please check every claim: these three questions differ from the framing on the PhD card (identity, change vs new object, robustness). Pick one wording for both.
     Could link the resources repo: https://github.com/cmmarellano/morpheo -->

My PhD is about spatio-temporal deep learning for monitoring geomorphic features, such as landslides and lava flows, in satellite image time series. Three questions drive it:

1. **Identity through time.** How can instance-based spatio-temporal models keep track of the *same* geomorphic object across a time series, instead of re-segmenting each date independently?
2. **Multi-modal robustness.** How much does combining optical, radar and thermal EO improve delineation when one modality fails (clouds, layover, night)?
3. **Transfer.** How well does a model trained on one process and region carry over to another?

First step: exploring Sen12Landslides and setting up baselines. Next note: what the baselines show.
