# Scoreboard

_Built from the published files (`seq` 1–131, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read. Skill is how much of the naive forecast's error the calls removed between them, 1 − Σerror ÷ Σnaive error: positive is better than the naive.

| agent | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 36 | 2/36 (6%) | – | 0.161 | – |
| central_bank | level | 27 | 16/27 (59%) | 0.055 | 0.135 | 15/27 (56%) |
| cio | relative | 6 | 2/6 (33%) — too few to read | -0.038 | 0.291 | 3/6 (50%) — too few to read |
| currency | direction | 33 | 10/33 (30%) | – | 0.245 | – |
| currency | level | 25 | 15/25 (60%) | 0.080 | 0.151 | 22/25 (88%) |
| geopolitical | direction | 33 | 9/33 (27%) | – | 0.262 | – |
| geopolitical | level | 25 | 19/25 (76%) | 0.188 | 0.148 | 23/25 (92%) |
| geopolitical_relevance_assessor | relative | 180 | 93/180 (52%) | 0.011 | 0.226 | 108/180 (60%) |
| index_allocation | relative | 5 | 3/5 (60%) — too few to read | 0.089 | 0.311 | 5/5 (100%) — too few to read |
| news_results_assessor | relative | 115 | 62/115 (54%) | -0.013 | 0.220 | 54/115 (47%) |
| sector_assessor | relative | 180 | 53/180 (29%) | -0.175 | 0.243 | 132/180 (73%) |
| sentiment_assessor | relative | 180 | 74/180 (41%) | -0.098 | 0.232 | 125/180 (69%) |
| sentiment_macro | direction | 33 | 12/33 (36%) | – | 0.246 | – |
| sentiment_macro | level | 25 | 11/25 (44%) | 0.005 | 0.154 | 23/25 (92%) |
| technical_macro | direction | 33 | 8/33 (24%) | – | 0.227 | – |
| technical_macro | level | 25 | 11/25 (44%) | -0.036 | 0.130 | 17/25 (68%) |
| technicals_assessor | relative | 180 | 68/180 (38%) | -0.083 | 0.249 | 90/180 (50%) |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.135 | – |
| central_bank | central_bank/1.15.0 | level | 4 | 0/4 (0%) — too few to read | -0.044 | 0.123 | 0/4 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 30 | 2/30 (7%) | – | 0.166 | – |
| central_bank | central_bank/1.16.0 | level | 23 | 16/23 (70%) | 0.076 | 0.137 | 15/23 (65%) |
| cio | cio/1.20.0 | relative | 2 | 2/2 (100%) — too few to read | 0.450 | 0.041 | 2/2 (100%) — too few to read |
| cio | cio/1.22.0 | relative | 1 | 0/1 (0%) — too few to read | -0.051 | 0.653 | 0/1 (0%) — too few to read |
| cio | cio/1.23.0 | relative | 3 | 0/3 (0%) — too few to read | -0.106 | 0.336 | 1/3 (33%) — too few to read |
| currency | currency/1.16.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.145 | – |
| currency | currency/1.16.0 | level | 2 | 1/2 (50%) — too few to read | 0.043 | 0.029 | 2/2 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 30 | 10/30 (33%) | – | 0.255 | – |
| currency | currency/1.17.0 | level | 23 | 14/23 (61%) | 0.084 | 0.162 | 20/23 (87%) |
| geopolitical | geopolitical/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.150 | – |
| geopolitical | geopolitical/1.14.0 | level | 2 | 2/2 (100%) — too few to read | 0.173 | 0.028 | 2/2 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 30 | 9/30 (30%) | – | 0.273 | – |
| geopolitical | geopolitical/1.15.0 | level | 23 | 17/23 (74%) | 0.189 | 0.158 | 21/23 (91%) |
| geopolitical_relevance_assessor | geopolitical_relevance_assessor/1.6.0 | relative | 180 | 93/180 (52%) | 0.011 | 0.226 | 108/180 (60%) |
| index_allocation | index_allocation/1.9.0 | relative | 5 | 3/5 (60%) — too few to read | 0.089 | 0.311 | 5/5 (100%) — too few to read |
| news_results_assessor | news_results_assessor/1.8.0 | relative | 115 | 62/115 (54%) | -0.013 | 0.220 | 54/115 (47%) |
| sector_assessor | sector_assessor/1.6.0 | relative | 180 | 53/180 (29%) | -0.175 | 0.243 | 132/180 (73%) |
| sentiment_assessor | sentiment_assessor/1.7.0 | relative | 180 | 74/180 (41%) | -0.098 | 0.232 | 125/180 (69%) |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.162 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 2 | 0/2 (0%) — too few to read | -0.130 | 0.035 | 2/2 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 30 | 12/30 (40%) | – | 0.255 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 23 | 11/23 (48%) | 0.019 | 0.165 | 21/23 (91%) |
| technical_macro | technical_macro/1.13.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.161 | – |
| technical_macro | technical_macro/1.13.0 | level | 2 | 2/2 (100%) — too few to read | 0.087 | 0.068 | 2/2 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 30 | 8/30 (27%) | – | 0.234 | – |
| technical_macro | technical_macro/1.14.0 | level | 23 | 9/23 (39%) | -0.049 | 0.135 | 15/23 (65%) |
| technicals_assessor | technicals_assessor/1.6.0 | relative | 180 | 68/180 (38%) | -0.083 | 0.249 | 90/180 (50%) |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 52 | 14 | 12 | 10 |

## Board amendments

| proposal | agent | approved | before | after |
|---|---|---|---|---|
| #1 | cio | 2026-12-08 | 2/6 (33%) — too few to read | – |

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
