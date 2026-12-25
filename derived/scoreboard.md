# Scoreboard

_Built from the published files (`seq` 1–118, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read. Skill is how much of the naive forecast's error the calls removed between them, 1 − Σerror ÷ Σnaive error: positive is better than the naive.

| agent | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 30 | 2/30 (7%) | – | 0.161 | – |
| central_bank | level | 22 | 12/22 (55%) | 0.040 | 0.111 | 11/22 (50%) |
| cio | relative | 5 | 2/5 (40%) — too few to read | -0.028 | 0.326 | 2/5 (40%) — too few to read |
| currency | direction | 27 | 9/27 (33%) | – | 0.244 | – |
| currency | level | 20 | 11/20 (55%) | 0.058 | 0.112 | 18/20 (90%) |
| geopolitical | direction | 27 | 9/27 (33%) | – | 0.273 | – |
| geopolitical | level | 20 | 15/20 (75%) | 0.185 | 0.110 | 18/20 (90%) |
| geopolitical_relevance_assessor | relative | 130 | 66/130 (51%) | 0.005 | 0.222 | 75/130 (58%) |
| index_allocation | relative | 4 | 3/4 (75%) — too few to read | 0.128 | 0.309 | 4/4 (100%) — too few to read |
| news_results_assessor | relative | 82 | 46/82 (56%) | 0.003 | 0.225 | 37/82 (45%) |
| sector_assessor | relative | 130 | 37/130 (28%) | -0.187 | 0.238 | 92/130 (71%) |
| sentiment_assessor | relative | 130 | 53/130 (41%) | -0.089 | 0.233 | 87/130 (67%) |
| sentiment_macro | direction | 27 | 10/27 (37%) | – | 0.250 | – |
| sentiment_macro | level | 20 | 7/20 (35%) | -0.029 | 0.112 | 18/20 (90%) |
| technical_macro | direction | 27 | 8/27 (30%) | – | 0.250 | – |
| technical_macro | level | 20 | 8/20 (40%) | -0.040 | 0.101 | 13/20 (65%) |
| technicals_assessor | relative | 130 | 48/130 (37%) | -0.116 | 0.254 | 63/130 (48%) |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.135 | – |
| central_bank | central_bank/1.15.0 | level | 4 | 0/4 (0%) — too few to read | -0.044 | 0.123 | 0/4 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 24 | 2/24 (8%) | – | 0.168 | – |
| central_bank | central_bank/1.16.0 | level | 18 | 12/18 (67%) — too few to read | 0.060 | 0.108 | 11/18 (61%) — too few to read |
| cio | cio/1.20.0 | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| cio | cio/1.22.0 | relative | 1 | 0/1 (0%) — too few to read | -0.051 | 0.653 | 0/1 (0%) — too few to read |
| cio | cio/1.23.0 | relative | 2 | 0/2 (0%) — too few to read | -0.102 | 0.447 | 0/2 (0%) — too few to read |
| currency | currency/1.16.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.145 | – |
| currency | currency/1.16.0 | level | 2 | 1/2 (50%) — too few to read | 0.043 | 0.029 | 2/2 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 24 | 9/24 (38%) | – | 0.256 | – |
| currency | currency/1.17.0 | level | 18 | 10/18 (56%) — too few to read | 0.059 | 0.121 | 16/18 (89%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.150 | – |
| geopolitical | geopolitical/1.14.0 | level | 2 | 2/2 (100%) — too few to read | 0.173 | 0.028 | 2/2 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 24 | 9/24 (38%) | – | 0.289 | – |
| geopolitical | geopolitical/1.15.0 | level | 18 | 13/18 (72%) — too few to read | 0.187 | 0.119 | 16/18 (89%) — too few to read |
| geopolitical_relevance_assessor | geopolitical_relevance_assessor/1.6.0 | relative | 130 | 66/130 (51%) | 0.005 | 0.222 | 75/130 (58%) |
| index_allocation | index_allocation/1.9.0 | relative | 4 | 3/4 (75%) — too few to read | 0.128 | 0.309 | 4/4 (100%) — too few to read |
| news_results_assessor | news_results_assessor/1.8.0 | relative | 82 | 46/82 (56%) | 0.003 | 0.225 | 37/82 (45%) |
| sector_assessor | sector_assessor/1.6.0 | relative | 130 | 37/130 (28%) | -0.187 | 0.238 | 92/130 (71%) |
| sentiment_assessor | sentiment_assessor/1.7.0 | relative | 130 | 53/130 (41%) | -0.089 | 0.233 | 87/130 (67%) |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.162 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 2 | 0/2 (0%) — too few to read | -0.130 | 0.035 | 2/2 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 24 | 10/24 (42%) | – | 0.261 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 18 | 7/18 (39%) — too few to read | -0.017 | 0.121 | 16/18 (89%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.161 | – |
| technical_macro | technical_macro/1.13.0 | level | 2 | 2/2 (100%) — too few to read | 0.087 | 0.068 | 2/2 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 24 | 8/24 (33%) | – | 0.262 | – |
| technical_macro | technical_macro/1.14.0 | level | 18 | 6/18 (33%) — too few to read | -0.055 | 0.105 | 11/18 (61%) — too few to read |
| technicals_assessor | technicals_assessor/1.6.0 | relative | 130 | 48/130 (37%) | -0.116 | 0.254 | 63/130 (48%) |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 45 | 14 | 12 | 7 |

## Board amendments

| proposal | agent | approved | before | after |
|---|---|---|---|---|
| #1 | cio | 2026-12-08 | 2/5 (40%) — too few to read | – |

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
