# Scoreboard

_Built from the published files (`seq` 1–115, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read. Skill is how much of the naive forecast's error the calls removed between them, 1 − Σerror ÷ Σnaive error: positive is better than the naive.

| agent | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 28 | 2/28 (7%) | – | 0.163 | – |
| central_bank | level | 21 | 11/21 (52%) | 0.032 | 0.114 | 10/21 (48%) |
| cio | relative | 4 | 2/4 (50%) — too few to read | -0.009 | 0.293 | 2/4 (50%) — too few to read |
| currency | direction | 25 | 8/25 (32%) | – | 0.244 | – |
| currency | level | 19 | 10/19 (53%) — too few to read | 0.051 | 0.117 | 17/19 (89%) — too few to read |
| geopolitical | direction | 25 | 8/25 (32%) | – | 0.275 | – |
| geopolitical | level | 19 | 14/19 (74%) — too few to read | 0.180 | 0.115 | 17/19 (89%) — too few to read |
| geopolitical_relevance_assessor | relative | 105 | 54/105 (51%) | 0.007 | 0.220 | 57/105 (54%) |
| index_allocation | relative | 3 | 2/3 (67%) — too few to read | 0.099 | 0.298 | 3/3 (100%) — too few to read |
| news_results_assessor | relative | 67 | 39/67 (58%) | 0.006 | 0.230 | 29/67 (43%) |
| sector_assessor | relative | 105 | 28/105 (27%) | -0.197 | 0.240 | 69/105 (66%) |
| sentiment_assessor | relative | 105 | 44/105 (42%) | -0.080 | 0.235 | 68/105 (65%) |
| sentiment_macro | direction | 25 | 9/25 (36%) | – | 0.249 | – |
| sentiment_macro | level | 19 | 7/19 (37%) — too few to read | -0.015 | 0.117 | 17/19 (89%) — too few to read |
| technical_macro | direction | 25 | 7/25 (28%) | – | 0.248 | – |
| technical_macro | level | 19 | 8/19 (42%) — too few to read | -0.034 | 0.104 | 12/19 (63%) — too few to read |
| technicals_assessor | relative | 105 | 38/105 (36%) | -0.129 | 0.257 | 48/105 (46%) |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.135 | – |
| central_bank | central_bank/1.15.0 | level | 4 | 0/4 (0%) — too few to read | -0.044 | 0.123 | 0/4 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 22 | 2/22 (9%) | – | 0.171 | – |
| central_bank | central_bank/1.16.0 | level | 17 | 11/17 (65%) — too few to read | 0.051 | 0.111 | 10/17 (59%) — too few to read |
| cio | cio/1.20.0 | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| cio | cio/1.22.0 | relative | 1 | 0/1 (0%) — too few to read | -0.051 | 0.653 | 0/1 (0%) — too few to read |
| cio | cio/1.23.0 | relative | 1 | 0/1 (0%) — too few to read | -0.116 | 0.436 | 0/1 (0%) — too few to read |
| currency | currency/1.16.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.145 | – |
| currency | currency/1.16.0 | level | 2 | 1/2 (50%) — too few to read | 0.043 | 0.029 | 2/2 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 22 | 8/22 (36%) | – | 0.258 | – |
| currency | currency/1.17.0 | level | 17 | 9/17 (53%) — too few to read | 0.052 | 0.128 | 15/17 (88%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.150 | – |
| geopolitical | geopolitical/1.14.0 | level | 2 | 2/2 (100%) — too few to read | 0.173 | 0.028 | 2/2 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 22 | 8/22 (36%) | – | 0.292 | – |
| geopolitical | geopolitical/1.15.0 | level | 17 | 12/17 (71%) — too few to read | 0.181 | 0.125 | 15/17 (88%) — too few to read |
| geopolitical_relevance_assessor | geopolitical_relevance_assessor/1.6.0 | relative | 105 | 54/105 (51%) | 0.007 | 0.220 | 57/105 (54%) |
| index_allocation | index_allocation/1.9.0 | relative | 3 | 2/3 (67%) — too few to read | 0.099 | 0.298 | 3/3 (100%) — too few to read |
| news_results_assessor | news_results_assessor/1.8.0 | relative | 67 | 39/67 (58%) | 0.006 | 0.230 | 29/67 (43%) |
| sector_assessor | sector_assessor/1.6.0 | relative | 105 | 28/105 (27%) | -0.197 | 0.240 | 69/105 (66%) |
| sentiment_assessor | sentiment_assessor/1.7.0 | relative | 105 | 44/105 (42%) | -0.080 | 0.235 | 68/105 (65%) |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.162 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 2 | 0/2 (0%) — too few to read | -0.130 | 0.035 | 2/2 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 22 | 9/22 (41%) | – | 0.261 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 17 | 7/17 (41%) — too few to read | -0.001 | 0.127 | 15/17 (88%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.161 | – |
| technical_macro | technical_macro/1.13.0 | level | 2 | 2/2 (100%) — too few to read | 0.087 | 0.068 | 2/2 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 22 | 7/22 (32%) | – | 0.260 | – |
| technical_macro | technical_macro/1.14.0 | level | 17 | 6/17 (35%) — too few to read | -0.050 | 0.108 | 10/17 (59%) — too few to read |
| technicals_assessor | technicals_assessor/1.6.0 | relative | 105 | 38/105 (36%) | -0.129 | 0.257 | 48/105 (46%) |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 44 | 13 | 11 | 7 |

## Board amendments

| proposal | agent | approved | before | after |
|---|---|---|---|---|
| #1 | cio | 2026-12-08 | 2/4 (50%) — too few to read | – |

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
