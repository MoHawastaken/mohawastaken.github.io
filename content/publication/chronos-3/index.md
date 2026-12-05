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

projects: []
---

Chronos-3 is the first family of time series foundation models that can be steered with text. Chronos-3 (tiny) is just 37MB (without the optional sum/max/min aggregation head) and beats Chronos-2 on ≈73% of tasks in fev-bench, GIFT-Eval and TIME! Our large model achieves the best performance across the board while still fitting on a single GPU.

But Chronos-3 makes a more fundamental contribution: For time series with limited context, there are several plausible continuations, and sometimes accurate forecasting is simply impossible without the right context. This is why Chronos-3 lets you include textual context that may describe expected events, jumps, trend changes, hard bounds, etc. Now, the overall quality of the forecast depends on the quality of the additional context you can provide!
