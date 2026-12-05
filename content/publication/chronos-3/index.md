---
title: 'Chronos-3: Steering forecasts with natural language'

authors:
  - Chronos Team

date: '2026-12-04T00:00:00Z'
doi: ''

publishDate: '2026-12-04T00:00:00Z'

publication: '*Open-weight model release, Amazon Science 2026*'

featured: true
share: false

links:
- name: Blog
  url: https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language

url_pdf: ''
url_code: 'https://github.com/amazon-science/chronos-forecasting'
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

image:
  caption: 'Hourly electricity load in Austria (ENTSO-E), from a public dataset, in the days before Easter Monday, April 22, 2019. Without text, Chronos-3 forecast an ordinary Monday (gray). Given a note that Monday is Easter Monday and information on how far load fell on the last two Easter Mondays, it forecast the holiday dip (purple) and cut its forecast error by 53%.'
  focal_point: ''
  preview_only: false

projects: []
---

At the time of its release, Chronos-3 beats all other open-weight time series foundation models on fev-bench, GIFT-Eval and TIME. Our tiny model gives you better forecasting performance than Chronos-2 and Toto-2 in just 37MB (without the optional aggregation head); our large model the best performance across the board while still fitting on a single GPU.

But Chronos-3 makes a more fundamental contribution: For every time series with limited context, there are several plausible continuations, and sometimes correct forecasting is simply impossible without the right context. This is why Chronos-3 allows to include textual context that may describe expected events, dependencies between covariates, trend onsets, etc. Now, the model takes care of predicting the patterns available in the time series as good as possible, but the overall quality of the forecast depends on the quality of the additional context you can provide.
