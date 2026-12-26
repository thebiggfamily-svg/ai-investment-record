# Scoreboard

_Built from the published files (`seq` 1–119, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read. Skill is how much of the naive forecast's error the calls removed between them, 1 − Σerror ÷ Σnaive error: positive is better than the naive.

| agent | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 31 | 2/31 (6%) | – | 0.160 | – |
| central_bank | level | 23 | 13/23 (57%) | 0.045 | 0.109 | 11/23 (48%) |
| cio | relative | 5 | 2/5 (40%) — too few to read | -0.028 | 0.326 | 2/5 (40%) — too few to read |
| currency | direction | 28 | 9/28 (32%) | – | 0.251 | – |
| currency | level | 21 | 12/21 (57%) | 0.058 | 0.108 | 18/21 (86%) |
| geopolitical | direction | 28 | 9/28 (32%) | – | 0.276 | – |
| geopolitical | level | 21 | 16/21 (76%) | 0.179 | 0.106 | 19/21 (90%) |
| geopolitical_relevance_assessor | relative | 130 | 66/130 (51%) | 0.005 | 0.222 | 75/130 (58%) |
| index_allocation | relative | 4 | 3/4 (75%) — too few to read | 0.128 | 0.309 | 4/4 (100%) — too few to read |
| news_results_assessor | relative | 86 | 49/86 (57%) | 0.012 | 0.223 | 41/86 (48%) |
| sector_assessor | relative | 130 | 37/130 (28%) | -0.187 | 0.238 | 92/130 (71%) |
| sentiment_assessor | relative | 130 | 53/130 (41%) | -0.089 | 0.233 | 87/130 (67%) |
| sentiment_macro | direction | 28 | 10/28 (36%) | – | 0.249 | – |
| sentiment_macro | level | 21 | 8/21 (38%) | -0.020 | 0.108 | 19/21 (90%) |
| technical_macro | direction | 28 | 8/28 (29%) | – | 0.246 | – |
| technical_macro | level | 21 | 9/21 (43%) | -0.033 | 0.098 | 13/21 (62%) |
| technicals_assessor | relative | 130 | 48/130 (37%) | -0.116 | 0.254 | 63/130 (48%) |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.135 | – |
| central_bank | central_bank/1.15.0 | level | 4 | 0/4 (0%) — too few to read | -0.044 | 0.123 | 0/4 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 25 | 2/25 (8%) | – | 0.166 | – |
| central_bank | central_bank/1.16.0 | level | 19 | 13/19 (68%) — too few to read | 0.065 | 0.106 | 11/19 (58%) — too few to read |
| cio | cio/1.20.0 | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| cio | cio/1.22.0 | relative | 1 | 0/1 (0%) — too few to read | -0.051 | 0.653 | 0/1 (0%) — too few to read |
| cio | cio/1.23.0 | relative | 2 | 0/2 (0%) — too few to read | -0.102 | 0.447 | 0/2 (0%) — too few to read |
| currency | currency/1.16.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.145 | – |
| currency | currency/1.16.0 | level | 2 | 1/2 (50%) — too few to read | 0.043 | 0.029 | 2/2 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 25 | 9/25 (36%) | – | 0.264 | – |
| currency | currency/1.17.0 | level | 19 | 11/19 (58%) — too few to read | 0.059 | 0.117 | 16/19 (84%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.150 | – |
| geopolitical | geopolitical/1.14.0 | level | 2 | 2/2 (100%) — too few to read | 0.173 | 0.028 | 2/2 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 25 | 9/25 (36%) | – | 0.292 | – |
| geopolitical | geopolitical/1.15.0 | level | 19 | 14/19 (74%) — too few to read | 0.179 | 0.114 | 17/19 (89%) — too few to read |
| geopolitical_relevance_assessor | geopolitical_relevance_assessor/1.6.0 | relative | 130 | 66/130 (51%) | 0.005 | 0.222 | 75/130 (58%) |
| index_allocation | index_allocation/1.9.0 | relative | 4 | 3/4 (75%) — too few to read | 0.128 | 0.309 | 4/4 (100%) — too few to read |
| news_results_assessor | news_results_assessor/1.8.0 | relative | 86 | 49/86 (57%) | 0.012 | 0.223 | 41/86 (48%) |
| sector_assessor | sector_assessor/1.6.0 | relative | 130 | 37/130 (28%) | -0.187 | 0.238 | 92/130 (71%) |
| sentiment_assessor | sentiment_assessor/1.7.0 | relative | 130 | 53/130 (41%) | -0.089 | 0.233 | 87/130 (67%) |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.162 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 2 | 0/2 (0%) — too few to read | -0.130 | 0.035 | 2/2 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 25 | 10/25 (40%) | – | 0.259 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 19 | 8/19 (42%) — too few to read | -0.008 | 0.115 | 17/19 (89%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.161 | – |
| technical_macro | technical_macro/1.13.0 | level | 2 | 2/2 (100%) — too few to read | 0.087 | 0.068 | 2/2 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 25 | 8/25 (32%) | – | 0.256 | – |
| technical_macro | technical_macro/1.14.0 | level | 19 | 7/19 (37%) — too few to read | -0.047 | 0.101 | 11/19 (58%) — too few to read |
| technicals_assessor | technicals_assessor/1.6.0 | relative | 130 | 48/130 (37%) | -0.116 | 0.254 | 63/130 (48%) |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 45 | 14 | 12 | 8 |

## Board amendments

| proposal | agent | approved | before | after |
|---|---|---|---|---|
| #1 | cio | 2026-12-08 | 2/5 (40%) — too few to read | – |

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
