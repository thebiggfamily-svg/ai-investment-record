# Scoreboard

_Built from the published files (`seq` 1–123, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read. Skill is how much of the naive forecast's error the calls removed between them, 1 − Σerror ÷ Σnaive error: positive is better than the naive.

| agent | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 34 | 2/34 (6%) | – | 0.162 | – |
| central_bank | level | 25 | 15/25 (60%) | 0.057 | 0.125 | 13/25 (52%) |
| cio | relative | 5 | 2/5 (40%) — too few to read | -0.028 | 0.326 | 2/5 (40%) — too few to read |
| currency | direction | 31 | 10/31 (32%) | – | 0.253 | – |
| currency | level | 23 | 14/23 (61%) | 0.078 | 0.133 | 20/23 (87%) |
| geopolitical | direction | 31 | 9/31 (29%) | – | 0.269 | – |
| geopolitical | level | 23 | 18/23 (78%) | 0.192 | 0.131 | 21/23 (91%) |
| geopolitical_relevance_assessor | relative | 155 | 79/155 (51%) | 0.009 | 0.224 | 90/155 (58%) |
| index_allocation | relative | 4 | 3/4 (75%) — too few to read | 0.128 | 0.309 | 4/4 (100%) — too few to read |
| news_results_assessor | relative | 101 | 55/101 (54%) | -0.001 | 0.220 | 47/101 (47%) |
| sector_assessor | relative | 155 | 42/155 (27%) | -0.192 | 0.237 | 111/155 (72%) |
| sentiment_assessor | relative | 155 | 62/155 (40%) | -0.102 | 0.228 | 104/155 (67%) |
| sentiment_macro | direction | 31 | 11/31 (35%) | – | 0.246 | – |
| sentiment_macro | level | 23 | 10/23 (43%) | -0.004 | 0.130 | 21/23 (91%) |
| technical_macro | direction | 31 | 8/31 (26%) | – | 0.234 | – |
| technical_macro | level | 23 | 10/23 (43%) | -0.039 | 0.117 | 15/23 (65%) |
| technicals_assessor | relative | 155 | 58/155 (37%) | -0.106 | 0.249 | 74/155 (48%) |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.135 | – |
| central_bank | central_bank/1.15.0 | level | 4 | 0/4 (0%) — too few to read | -0.044 | 0.123 | 0/4 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 28 | 2/28 (7%) | – | 0.168 | – |
| central_bank | central_bank/1.16.0 | level | 21 | 15/21 (71%) | 0.078 | 0.125 | 13/21 (62%) |
| cio | cio/1.20.0 | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| cio | cio/1.22.0 | relative | 1 | 0/1 (0%) — too few to read | -0.051 | 0.653 | 0/1 (0%) — too few to read |
| cio | cio/1.23.0 | relative | 2 | 0/2 (0%) — too few to read | -0.102 | 0.447 | 0/2 (0%) — too few to read |
| currency | currency/1.16.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.145 | – |
| currency | currency/1.16.0 | level | 2 | 1/2 (50%) — too few to read | 0.043 | 0.029 | 2/2 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 28 | 10/28 (36%) | – | 0.265 | – |
| currency | currency/1.17.0 | level | 21 | 13/21 (62%) | 0.082 | 0.143 | 18/21 (86%) |
| geopolitical | geopolitical/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.150 | – |
| geopolitical | geopolitical/1.14.0 | level | 2 | 2/2 (100%) — too few to read | 0.173 | 0.028 | 2/2 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 28 | 9/28 (32%) | – | 0.282 | – |
| geopolitical | geopolitical/1.15.0 | level | 21 | 16/21 (76%) | 0.194 | 0.141 | 19/21 (90%) |
| geopolitical_relevance_assessor | geopolitical_relevance_assessor/1.6.0 | relative | 155 | 79/155 (51%) | 0.009 | 0.224 | 90/155 (58%) |
| index_allocation | index_allocation/1.9.0 | relative | 4 | 3/4 (75%) — too few to read | 0.128 | 0.309 | 4/4 (100%) — too few to read |
| news_results_assessor | news_results_assessor/1.8.0 | relative | 101 | 55/101 (54%) | -0.001 | 0.220 | 47/101 (47%) |
| sector_assessor | sector_assessor/1.6.0 | relative | 155 | 42/155 (27%) | -0.192 | 0.237 | 111/155 (72%) |
| sentiment_assessor | sentiment_assessor/1.7.0 | relative | 155 | 62/155 (40%) | -0.102 | 0.228 | 104/155 (67%) |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.162 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 2 | 0/2 (0%) — too few to read | -0.130 | 0.035 | 2/2 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 28 | 11/28 (39%) | – | 0.255 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 21 | 10/21 (48%) | 0.010 | 0.139 | 19/21 (90%) |
| technical_macro | technical_macro/1.13.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.161 | – |
| technical_macro | technical_macro/1.13.0 | level | 2 | 2/2 (100%) — too few to read | 0.087 | 0.068 | 2/2 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 28 | 8/28 (29%) | – | 0.242 | – |
| technical_macro | technical_macro/1.14.0 | level | 21 | 8/21 (38%) | -0.053 | 0.122 | 13/21 (62%) |
| technicals_assessor | technicals_assessor/1.6.0 | relative | 155 | 58/155 (37%) | -0.106 | 0.249 | 74/155 (48%) |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 49 | 14 | 12 | 8 |

## Board amendments

| proposal | agent | approved | before | after |
|---|---|---|---|---|
| #1 | cio | 2026-12-08 | 2/5 (40%) — too few to read | – |

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
