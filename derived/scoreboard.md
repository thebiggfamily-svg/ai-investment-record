# Scoreboard

_Built from the published files (`seq` 1–128, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read. Skill is how much of the naive forecast's error the calls removed between them, 1 − Σerror ÷ Σnaive error: positive is better than the naive.

| agent | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 35 | 2/35 (6%) | – | 0.161 | – |
| central_bank | level | 26 | 16/26 (62%) | 0.058 | 0.124 | 14/26 (54%) |
| cio | relative | 5 | 2/5 (40%) — too few to read | -0.028 | 0.326 | 2/5 (40%) — too few to read |
| currency | direction | 32 | 10/32 (31%) | – | 0.249 | – |
| currency | level | 24 | 15/24 (62%) | 0.083 | 0.129 | 21/24 (88%) |
| geopolitical | direction | 32 | 9/32 (28%) | – | 0.265 | – |
| geopolitical | level | 24 | 19/24 (79%) | 0.194 | 0.127 | 22/24 (92%) |
| geopolitical_relevance_assessor | relative | 155 | 79/155 (51%) | 0.009 | 0.224 | 90/155 (58%) |
| index_allocation | relative | 4 | 3/4 (75%) — too few to read | 0.128 | 0.309 | 4/4 (100%) — too few to read |
| news_results_assessor | relative | 101 | 55/101 (54%) | -0.001 | 0.220 | 47/101 (47%) |
| sector_assessor | relative | 155 | 42/155 (27%) | -0.192 | 0.237 | 111/155 (72%) |
| sentiment_assessor | relative | 155 | 62/155 (40%) | -0.102 | 0.228 | 104/155 (67%) |
| sentiment_macro | direction | 32 | 11/32 (34%) | – | 0.243 | – |
| sentiment_macro | level | 24 | 11/24 (46%) | 0.009 | 0.134 | 22/24 (92%) |
| technical_macro | direction | 32 | 8/32 (25%) | – | 0.231 | – |
| technical_macro | level | 24 | 11/24 (46%) | -0.034 | 0.115 | 16/24 (67%) |
| technicals_assessor | relative | 155 | 58/155 (37%) | -0.106 | 0.249 | 74/155 (48%) |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.135 | – |
| central_bank | central_bank/1.15.0 | level | 4 | 0/4 (0%) — too few to read | -0.044 | 0.123 | 0/4 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 29 | 2/29 (7%) | – | 0.167 | – |
| central_bank | central_bank/1.16.0 | level | 22 | 16/22 (73%) | 0.080 | 0.124 | 14/22 (64%) |
| cio | cio/1.20.0 | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| cio | cio/1.22.0 | relative | 1 | 0/1 (0%) — too few to read | -0.051 | 0.653 | 0/1 (0%) — too few to read |
| cio | cio/1.23.0 | relative | 2 | 0/2 (0%) — too few to read | -0.102 | 0.447 | 0/2 (0%) — too few to read |
| currency | currency/1.16.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.145 | – |
| currency | currency/1.16.0 | level | 2 | 1/2 (50%) — too few to read | 0.043 | 0.029 | 2/2 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 29 | 10/29 (34%) | – | 0.259 | – |
| currency | currency/1.17.0 | level | 22 | 14/22 (64%) | 0.088 | 0.138 | 19/22 (86%) |
| geopolitical | geopolitical/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.150 | – |
| geopolitical | geopolitical/1.14.0 | level | 2 | 2/2 (100%) — too few to read | 0.173 | 0.028 | 2/2 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 29 | 9/29 (31%) | – | 0.277 | – |
| geopolitical | geopolitical/1.15.0 | level | 22 | 17/22 (77%) | 0.196 | 0.136 | 20/22 (91%) |
| geopolitical_relevance_assessor | geopolitical_relevance_assessor/1.6.0 | relative | 155 | 79/155 (51%) | 0.009 | 0.224 | 90/155 (58%) |
| index_allocation | index_allocation/1.9.0 | relative | 4 | 3/4 (75%) — too few to read | 0.128 | 0.309 | 4/4 (100%) — too few to read |
| news_results_assessor | news_results_assessor/1.8.0 | relative | 101 | 55/101 (54%) | -0.001 | 0.220 | 47/101 (47%) |
| sector_assessor | sector_assessor/1.6.0 | relative | 155 | 42/155 (27%) | -0.192 | 0.237 | 111/155 (72%) |
| sentiment_assessor | sentiment_assessor/1.7.0 | relative | 155 | 62/155 (40%) | -0.102 | 0.228 | 104/155 (67%) |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.162 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 2 | 0/2 (0%) — too few to read | -0.130 | 0.035 | 2/2 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 29 | 11/29 (38%) | – | 0.252 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 22 | 11/22 (50%) | 0.024 | 0.143 | 20/22 (91%) |
| technical_macro | technical_macro/1.13.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.161 | – |
| technical_macro | technical_macro/1.13.0 | level | 2 | 2/2 (100%) — too few to read | 0.087 | 0.068 | 2/2 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 29 | 8/29 (28%) | – | 0.238 | – |
| technical_macro | technical_macro/1.14.0 | level | 22 | 9/22 (41%) | -0.047 | 0.120 | 14/22 (64%) |
| technicals_assessor | technicals_assessor/1.6.0 | relative | 155 | 58/155 (37%) | -0.106 | 0.249 | 74/155 (48%) |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 51 | 14 | 12 | 9 |

## Board amendments

| proposal | agent | approved | before | after |
|---|---|---|---|---|
| #1 | cio | 2026-12-08 | 2/5 (40%) — too few to read | – |

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
