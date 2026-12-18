# Scoreboard

_Built from the published files (`seq` 1–94, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read. Skill is how much of the naive forecast's error the calls removed between them, 1 − Σerror ÷ Σnaive error: positive is better than the naive.

| agent | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 17 | 0/17 (0%) — too few to read | – | 0.160 | – |
| central_bank | level | 14 | 8/14 (57%) — too few to read | 0.029 | 0.073 | 5/14 (36%) — too few to read |
| cio | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| currency | direction | 14 | 2/14 (14%) — too few to read | – | 0.235 | – |
| currency | level | 12 | 6/12 (50%) — too few to read | 0.008 | 0.021 | 11/12 (92%) — too few to read |
| geopolitical | direction | 14 | 2/14 (14%) — too few to read | – | 0.237 | – |
| geopolitical | level | 12 | 7/12 (58%) — too few to read | 0.092 | 0.029 | 11/12 (92%) — too few to read |
| geopolitical_relevance_assessor | relative | 34 | 13/34 (38%) | -0.091 | 0.214 | 23/34 (68%) |
| index_allocation | relative | 1 | 1/1 (100%) — too few to read | 0.260 | 0.241 | 1/1 (100%) — too few to read |
| news_results_assessor | relative | 24 | 16/24 (67%) | 0.046 | 0.240 | 17/24 (71%) |
| sector_assessor | relative | 34 | 15/34 (44%) | -0.077 | 0.228 | 28/34 (82%) |
| sentiment_assessor | relative | 34 | 21/34 (62%) | 0.093 | 0.241 | 29/34 (85%) |
| sentiment_macro | direction | 14 | 3/14 (21%) — too few to read | – | 0.230 | – |
| sentiment_macro | level | 12 | 5/12 (42%) — too few to read | 0.023 | 0.041 | 12/12 (100%) — too few to read |
| technical_macro | direction | 14 | 1/14 (7%) — too few to read | – | 0.241 | – |
| technical_macro | level | 12 | 7/12 (58%) — too few to read | 0.012 | 0.048 | 8/12 (67%) — too few to read |
| technicals_assessor | relative | 34 | 17/34 (50%) | -0.041 | 0.248 | 21/34 (62%) |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.135 | – |
| central_bank | central_bank/1.15.0 | level | 4 | 0/4 (0%) — too few to read | -0.044 | 0.123 | 0/4 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 11 | 0/11 (0%) — too few to read | – | 0.174 | – |
| central_bank | central_bank/1.16.0 | level | 10 | 8/10 (80%) — too few to read | 0.059 | 0.053 | 5/10 (50%) — too few to read |
| cio | cio/1.20.0 | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| currency | currency/1.16.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.145 | – |
| currency | currency/1.16.0 | level | 2 | 1/2 (50%) — too few to read | 0.043 | 0.029 | 2/2 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 11 | 2/11 (18%) — too few to read | – | 0.260 | – |
| currency | currency/1.17.0 | level | 10 | 5/10 (50%) — too few to read | 0.000 | 0.020 | 9/10 (90%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.150 | – |
| geopolitical | geopolitical/1.14.0 | level | 2 | 2/2 (100%) — too few to read | 0.173 | 0.028 | 2/2 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 11 | 2/11 (18%) — too few to read | – | 0.260 | – |
| geopolitical | geopolitical/1.15.0 | level | 10 | 5/10 (50%) — too few to read | 0.075 | 0.029 | 9/10 (90%) — too few to read |
| geopolitical_relevance_assessor | geopolitical_relevance_assessor/1.6.0 | relative | 34 | 13/34 (38%) | -0.091 | 0.214 | 23/34 (68%) |
| index_allocation | index_allocation/1.9.0 | relative | 1 | 1/1 (100%) — too few to read | 0.260 | 0.241 | 1/1 (100%) — too few to read |
| news_results_assessor | news_results_assessor/1.8.0 | relative | 24 | 16/24 (67%) | 0.046 | 0.240 | 17/24 (71%) |
| sector_assessor | sector_assessor/1.6.0 | relative | 34 | 15/34 (44%) | -0.077 | 0.228 | 28/34 (82%) |
| sentiment_assessor | sentiment_assessor/1.7.0 | relative | 34 | 21/34 (62%) | 0.093 | 0.241 | 29/34 (85%) |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.162 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 2 | 0/2 (0%) — too few to read | -0.130 | 0.035 | 2/2 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 11 | 3/11 (27%) — too few to read | – | 0.248 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 10 | 5/10 (50%) — too few to read | 0.055 | 0.042 | 10/10 (100%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.161 | – |
| technical_macro | technical_macro/1.13.0 | level | 2 | 2/2 (100%) — too few to read | 0.087 | 0.068 | 2/2 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 11 | 1/11 (9%) — too few to read | – | 0.263 | – |
| technical_macro | technical_macro/1.14.0 | level | 10 | 5/10 (50%) — too few to read | -0.004 | 0.044 | 6/10 (60%) — too few to read |
| technicals_assessor | technicals_assessor/1.6.0 | relative | 34 | 17/34 (50%) | -0.041 | 0.248 | 21/34 (62%) |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 37 | 10 | 8 | 6 |

## Board amendments

| proposal | agent | approved | before | after |
|---|---|---|---|---|
| #1 | cio | 2026-12-08 | 2/2 (100%) — too few to read | – |

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
