# Scoreboard

_Built from the published files (`seq` 1–100, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read. Skill is how much of the naive forecast's error the calls removed between them, 1 − Σerror ÷ Σnaive error: positive is better than the naive.

| agent | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 22 | 2/22 (9%) | – | 0.170 | – |
| central_bank | level | 17 | 9/17 (53%) — too few to read | 0.016 | 0.131 | 8/17 (47%) — too few to read |
| cio | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| currency | direction | 19 | 6/19 (32%) — too few to read | – | 0.257 | – |
| currency | level | 15 | 7/15 (47%) — too few to read | -0.025 | 0.116 | 14/15 (93%) — too few to read |
| geopolitical | direction | 19 | 6/19 (32%) — too few to read | – | 0.264 | – |
| geopolitical | level | 15 | 10/15 (67%) — too few to read | 0.096 | 0.121 | 14/15 (93%) — too few to read |
| geopolitical_relevance_assessor | relative | 34 | 13/34 (38%) | -0.091 | 0.214 | 23/34 (68%) |
| index_allocation | relative | 1 | 1/1 (100%) — too few to read | 0.260 | 0.241 | 1/1 (100%) — too few to read |
| news_results_assessor | relative | 24 | 16/24 (67%) | 0.046 | 0.240 | 17/24 (71%) |
| sector_assessor | relative | 34 | 15/34 (44%) | -0.077 | 0.228 | 28/34 (82%) |
| sentiment_assessor | relative | 34 | 21/34 (62%) | 0.093 | 0.241 | 29/34 (85%) |
| sentiment_macro | direction | 19 | 7/19 (37%) — too few to read | – | 0.256 | – |
| sentiment_macro | level | 15 | 5/15 (33%) — too few to read | -0.062 | 0.130 | 15/15 (100%) — too few to read |
| technical_macro | direction | 19 | 5/19 (26%) — too few to read | – | 0.260 | – |
| technical_macro | level | 15 | 8/15 (53%) — too few to read | -0.017 | 0.123 | 11/15 (73%) — too few to read |
| technicals_assessor | relative | 34 | 17/34 (50%) | -0.041 | 0.248 | 21/34 (62%) |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.135 | – |
| central_bank | central_bank/1.15.0 | level | 4 | 0/4 (0%) — too few to read | -0.044 | 0.123 | 0/4 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 16 | 2/16 (12%) — too few to read | – | 0.184 | – |
| central_bank | central_bank/1.16.0 | level | 13 | 9/13 (69%) — too few to read | 0.039 | 0.134 | 8/13 (62%) — too few to read |
| cio | cio/1.20.0 | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| currency | currency/1.16.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.145 | – |
| currency | currency/1.16.0 | level | 2 | 1/2 (50%) — too few to read | 0.043 | 0.029 | 2/2 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 16 | 6/16 (38%) — too few to read | – | 0.278 | – |
| currency | currency/1.17.0 | level | 13 | 6/13 (46%) — too few to read | -0.038 | 0.129 | 12/13 (92%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.150 | – |
| geopolitical | geopolitical/1.14.0 | level | 2 | 2/2 (100%) — too few to read | 0.173 | 0.028 | 2/2 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 16 | 6/16 (38%) — too few to read | – | 0.286 | – |
| geopolitical | geopolitical/1.15.0 | level | 13 | 8/13 (62%) — too few to read | 0.081 | 0.135 | 12/13 (92%) — too few to read |
| geopolitical_relevance_assessor | geopolitical_relevance_assessor/1.6.0 | relative | 34 | 13/34 (38%) | -0.091 | 0.214 | 23/34 (68%) |
| index_allocation | index_allocation/1.9.0 | relative | 1 | 1/1 (100%) — too few to read | 0.260 | 0.241 | 1/1 (100%) — too few to read |
| news_results_assessor | news_results_assessor/1.8.0 | relative | 24 | 16/24 (67%) | 0.046 | 0.240 | 17/24 (71%) |
| sector_assessor | sector_assessor/1.6.0 | relative | 34 | 15/34 (44%) | -0.077 | 0.228 | 28/34 (82%) |
| sentiment_assessor | sentiment_assessor/1.7.0 | relative | 34 | 21/34 (62%) | 0.093 | 0.241 | 29/34 (85%) |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.162 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 2 | 0/2 (0%) — too few to read | -0.130 | 0.035 | 2/2 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 16 | 7/16 (44%) — too few to read | – | 0.273 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 13 | 5/13 (38%) — too few to read | -0.049 | 0.144 | 13/13 (100%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.161 | – |
| technical_macro | technical_macro/1.13.0 | level | 2 | 2/2 (100%) — too few to read | 0.087 | 0.068 | 2/2 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 16 | 5/16 (31%) — too few to read | – | 0.278 | – |
| technical_macro | technical_macro/1.14.0 | level | 13 | 6/13 (46%) — too few to read | -0.036 | 0.131 | 9/13 (69%) — too few to read |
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
