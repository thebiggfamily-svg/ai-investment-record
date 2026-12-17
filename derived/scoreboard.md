# Scoreboard

_Built from the published files (`seq` 1–93, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read. Skill is how much of the naive forecast's error the calls removed between them, 1 − Σerror ÷ Σnaive error: positive is better than the naive.

| agent | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 16 | 0/16 (0%) — too few to read | – | 0.163 | – |
| central_bank | level | 13 | 8/13 (62%) — too few to read | 0.033 | 0.073 | 5/13 (38%) — too few to read |
| cio | relative | 1 | 1/1 (100%) — too few to read | 0.597 | 0.041 | 1/1 (100%) — too few to read |
| currency | direction | 13 | 2/13 (15%) — too few to read | – | 0.240 | – |
| currency | level | 11 | 6/11 (55%) — too few to read | 0.018 | 0.021 | 11/11 (100%) — too few to read |
| geopolitical | direction | 13 | 2/13 (15%) — too few to read | – | 0.244 | – |
| geopolitical | level | 11 | 6/11 (55%) — too few to read | 0.091 | 0.028 | 11/11 (100%) — too few to read |
| geopolitical_relevance_assessor | relative | 15 | 5/15 (33%) — too few to read | -0.119 | 0.230 | 11/15 (73%) — too few to read |
| news_results_assessor | relative | 11 | 8/11 (73%) — too few to read | 0.219 | 0.240 | 9/11 (82%) — too few to read |
| sector_assessor | relative | 15 | 8/15 (53%) — too few to read | -0.007 | 0.250 | 13/15 (87%) — too few to read |
| sentiment_assessor | relative | 15 | 10/15 (67%) — too few to read | 0.174 | 0.260 | 13/15 (87%) — too few to read |
| sentiment_macro | direction | 13 | 2/13 (15%) — too few to read | – | 0.224 | – |
| sentiment_macro | level | 11 | 4/11 (36%) — too few to read | 0.005 | 0.042 | 11/11 (100%) — too few to read |
| technical_macro | direction | 13 | 1/13 (8%) — too few to read | – | 0.250 | – |
| technical_macro | level | 11 | 6/11 (55%) — too few to read | -0.003 | 0.047 | 8/11 (73%) — too few to read |
| technicals_assessor | relative | 15 | 8/15 (53%) — too few to read | -0.020 | 0.245 | 10/15 (67%) — too few to read |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.135 | – |
| central_bank | central_bank/1.15.0 | level | 4 | 0/4 (0%) — too few to read | -0.044 | 0.123 | 0/4 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 10 | 0/10 (0%) — too few to read | – | 0.180 | – |
| central_bank | central_bank/1.16.0 | level | 9 | 8/9 (89%) — too few to read | 0.069 | 0.051 | 5/9 (56%) — too few to read |
| cio | cio/1.20.0 | relative | 1 | 1/1 (100%) — too few to read | 0.597 | 0.041 | 1/1 (100%) — too few to read |
| currency | currency/1.16.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.145 | – |
| currency | currency/1.16.0 | level | 2 | 1/2 (50%) — too few to read | 0.043 | 0.029 | 2/2 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 10 | 2/10 (20%) — too few to read | – | 0.268 | – |
| currency | currency/1.17.0 | level | 9 | 5/9 (56%) — too few to read | 0.012 | 0.019 | 9/9 (100%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.150 | – |
| geopolitical | geopolitical/1.14.0 | level | 2 | 2/2 (100%) — too few to read | 0.173 | 0.028 | 2/2 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 10 | 2/10 (20%) — too few to read | – | 0.272 | – |
| geopolitical | geopolitical/1.15.0 | level | 9 | 4/9 (44%) — too few to read | 0.072 | 0.028 | 9/9 (100%) — too few to read |
| geopolitical_relevance_assessor | geopolitical_relevance_assessor/1.6.0 | relative | 15 | 5/15 (33%) — too few to read | -0.119 | 0.230 | 11/15 (73%) — too few to read |
| news_results_assessor | news_results_assessor/1.8.0 | relative | 11 | 8/11 (73%) — too few to read | 0.219 | 0.240 | 9/11 (82%) — too few to read |
| sector_assessor | sector_assessor/1.6.0 | relative | 15 | 8/15 (53%) — too few to read | -0.007 | 0.250 | 13/15 (87%) — too few to read |
| sentiment_assessor | sentiment_assessor/1.7.0 | relative | 15 | 10/15 (67%) — too few to read | 0.174 | 0.260 | 13/15 (87%) — too few to read |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.162 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 2 | 0/2 (0%) — too few to read | -0.130 | 0.035 | 2/2 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 10 | 2/10 (20%) — too few to read | – | 0.243 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 9 | 4/9 (44%) — too few to read | 0.038 | 0.043 | 9/9 (100%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.161 | – |
| technical_macro | technical_macro/1.13.0 | level | 2 | 2/2 (100%) — too few to read | 0.087 | 0.068 | 2/2 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 10 | 1/10 (10%) — too few to read | – | 0.277 | – |
| technical_macro | technical_macro/1.14.0 | level | 9 | 4/9 (44%) — too few to read | -0.024 | 0.043 | 6/9 (67%) — too few to read |
| technicals_assessor | technicals_assessor/1.6.0 | relative | 15 | 8/15 (53%) — too few to read | -0.020 | 0.245 | 10/15 (67%) — too few to read |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 37 | 10 | 8 | 5 |

## Board amendments

| proposal | agent | approved | before | after |
|---|---|---|---|---|
| #1 | cio | 2026-12-08 | 1/1 (100%) — too few to read | – |

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
