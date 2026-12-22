# Scoreboard

_Built from the published files (`seq` 1–104, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read. Skill is how much of the naive forecast's error the calls removed between them, 1 − Σerror ÷ Σnaive error: positive is better than the naive.

| agent | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 24 | 2/24 (8%) | – | 0.169 | – |
| central_bank | level | 18 | 10/18 (56%) — too few to read | 0.038 | 0.125 | 9/18 (50%) — too few to read |
| cio | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| currency | direction | 21 | 7/21 (33%) | – | 0.255 | – |
| currency | level | 16 | 8/16 (50%) — too few to read | 0.021 | 0.123 | 15/16 (94%) — too few to read |
| geopolitical | direction | 21 | 7/21 (33%) | – | 0.265 | – |
| geopolitical | level | 16 | 11/16 (69%) — too few to read | 0.177 | 0.122 | 15/16 (94%) — too few to read |
| geopolitical_relevance_assessor | relative | 34 | 13/34 (38%) | -0.091 | 0.214 | 23/34 (68%) |
| index_allocation | relative | 1 | 1/1 (100%) — too few to read | 0.260 | 0.241 | 1/1 (100%) — too few to read |
| news_results_assessor | relative | 24 | 16/24 (67%) | 0.046 | 0.240 | 17/24 (71%) |
| sector_assessor | relative | 34 | 15/34 (44%) | -0.077 | 0.228 | 28/34 (82%) |
| sentiment_assessor | relative | 34 | 21/34 (62%) | 0.093 | 0.241 | 29/34 (85%) |
| sentiment_macro | direction | 21 | 8/21 (38%) | – | 0.257 | – |
| sentiment_macro | level | 16 | 6/16 (38%) — too few to read | -0.012 | 0.136 | 16/16 (100%) — too few to read |
| technical_macro | direction | 21 | 6/21 (29%) | – | 0.261 | – |
| technical_macro | level | 16 | 8/16 (50%) — too few to read | -0.024 | 0.117 | 11/16 (69%) — too few to read |
| technicals_assessor | relative | 34 | 17/34 (50%) | -0.041 | 0.248 | 21/34 (62%) |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.135 | – |
| central_bank | central_bank/1.15.0 | level | 4 | 0/4 (0%) — too few to read | -0.044 | 0.123 | 0/4 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 18 | 2/18 (11%) — too few to read | – | 0.180 | – |
| central_bank | central_bank/1.16.0 | level | 14 | 10/14 (71%) — too few to read | 0.065 | 0.126 | 9/14 (64%) — too few to read |
| cio | cio/1.20.0 | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| currency | currency/1.16.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.145 | – |
| currency | currency/1.16.0 | level | 2 | 1/2 (50%) — too few to read | 0.043 | 0.029 | 2/2 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 18 | 7/18 (39%) — too few to read | – | 0.274 | – |
| currency | currency/1.17.0 | level | 14 | 7/14 (50%) — too few to read | 0.018 | 0.136 | 13/14 (93%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.150 | – |
| geopolitical | geopolitical/1.14.0 | level | 2 | 2/2 (100%) — too few to read | 0.173 | 0.028 | 2/2 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 18 | 7/18 (39%) — too few to read | – | 0.285 | – |
| geopolitical | geopolitical/1.15.0 | level | 14 | 9/14 (64%) — too few to read | 0.177 | 0.135 | 13/14 (93%) — too few to read |
| geopolitical_relevance_assessor | geopolitical_relevance_assessor/1.6.0 | relative | 34 | 13/34 (38%) | -0.091 | 0.214 | 23/34 (68%) |
| index_allocation | index_allocation/1.9.0 | relative | 1 | 1/1 (100%) — too few to read | 0.260 | 0.241 | 1/1 (100%) — too few to read |
| news_results_assessor | news_results_assessor/1.8.0 | relative | 24 | 16/24 (67%) | 0.046 | 0.240 | 17/24 (71%) |
| sector_assessor | sector_assessor/1.6.0 | relative | 34 | 15/34 (44%) | -0.077 | 0.228 | 28/34 (82%) |
| sentiment_assessor | sentiment_assessor/1.7.0 | relative | 34 | 21/34 (62%) | 0.093 | 0.241 | 29/34 (85%) |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.162 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 2 | 0/2 (0%) — too few to read | -0.130 | 0.035 | 2/2 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 18 | 8/18 (44%) — too few to read | – | 0.273 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 14 | 6/14 (43%) — too few to read | 0.008 | 0.150 | 14/14 (100%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.161 | – |
| technical_macro | technical_macro/1.13.0 | level | 2 | 2/2 (100%) — too few to read | 0.087 | 0.068 | 2/2 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 18 | 6/18 (33%) — too few to read | – | 0.277 | – |
| technical_macro | technical_macro/1.14.0 | level | 14 | 6/14 (43%) — too few to read | -0.042 | 0.124 | 9/14 (64%) — too few to read |
| technicals_assessor | technicals_assessor/1.6.0 | relative | 34 | 17/34 (50%) | -0.041 | 0.248 | 21/34 (62%) |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 39 | 11 | 9 | 7 |

## Board amendments

| proposal | agent | approved | before | after |
|---|---|---|---|---|
| #1 | cio | 2026-12-08 | 2/2 (100%) — too few to read | – |

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
