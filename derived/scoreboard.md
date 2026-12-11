# Scoreboard

_Built from the published files (`seq` 1–75, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read. Skill is how much of the naive forecast's error the calls removed between them, 1 − Σerror ÷ Σnaive error: positive is better than the naive.

| agent | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 13 | 0/13 (0%) — too few to read | – | 0.169 | – |
| central_bank | level | 11 | 6/11 (55%) — too few to read | 0.023 | 0.071 | 5/11 (45%) — too few to read |
| cio | relative | 1 | 1/1 (100%) — too few to read | 0.597 | 0.041 | 1/1 (100%) — too few to read |
| currency | direction | 10 | 1/10 (10%) — too few to read | – | 0.254 | – |
| currency | level | 9 | 6/9 (67%) — too few to read | 0.064 | 0.020 | 9/9 (100%) — too few to read |
| geopolitical | direction | 10 | 1/10 (10%) — too few to read | – | 0.244 | – |
| geopolitical | level | 9 | 6/9 (67%) — too few to read | 0.160 | 0.029 | 9/9 (100%) — too few to read |
| geopolitical_relevance_assessor | relative | 15 | 5/15 (33%) — too few to read | -0.119 | 0.230 | 11/15 (73%) — too few to read |
| news_results_assessor | relative | 11 | 8/11 (73%) — too few to read | 0.219 | 0.240 | 9/11 (82%) — too few to read |
| sector_assessor | relative | 15 | 8/15 (53%) — too few to read | -0.007 | 0.250 | 13/15 (87%) — too few to read |
| sentiment_assessor | relative | 15 | 10/15 (67%) — too few to read | 0.174 | 0.260 | 13/15 (87%) — too few to read |
| sentiment_macro | direction | 10 | 1/10 (10%) — too few to read | – | 0.229 | – |
| sentiment_macro | level | 9 | 2/9 (22%) — too few to read | -0.053 | 0.046 | 9/9 (100%) — too few to read |
| technical_macro | direction | 10 | 0/10 (0%) — too few to read | – | 0.259 | – |
| technical_macro | level | 9 | 5/9 (56%) — too few to read | -0.012 | 0.043 | 8/9 (89%) — too few to read |
| technicals_assessor | relative | 15 | 8/15 (53%) — too few to read | -0.020 | 0.245 | 10/15 (67%) — too few to read |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | skill (pooled) | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.135 | – |
| central_bank | central_bank/1.15.0 | level | 4 | 0/4 (0%) — too few to read | -0.044 | 0.123 | 0/4 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 7 | 0/7 (0%) — too few to read | – | 0.198 | – |
| central_bank | central_bank/1.16.0 | level | 7 | 6/7 (86%) — too few to read | 0.071 | 0.041 | 5/7 (71%) — too few to read |
| cio | cio/1.20.0 | relative | 1 | 1/1 (100%) — too few to read | 0.597 | 0.041 | 1/1 (100%) — too few to read |
| currency | currency/1.16.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.145 | – |
| currency | currency/1.16.0 | level | 2 | 1/2 (50%) — too few to read | 0.043 | 0.029 | 2/2 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 7 | 1/7 (14%) — too few to read | – | 0.301 | – |
| currency | currency/1.17.0 | level | 7 | 5/7 (71%) — too few to read | 0.071 | 0.018 | 7/7 (100%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.150 | – |
| geopolitical | geopolitical/1.14.0 | level | 2 | 2/2 (100%) — too few to read | 0.173 | 0.028 | 2/2 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 7 | 1/7 (14%) — too few to read | – | 0.284 | – |
| geopolitical | geopolitical/1.15.0 | level | 7 | 4/7 (57%) — too few to read | 0.154 | 0.029 | 7/7 (100%) — too few to read |
| geopolitical_relevance_assessor | geopolitical_relevance_assessor/1.6.0 | relative | 15 | 5/15 (33%) — too few to read | -0.119 | 0.230 | 11/15 (73%) — too few to read |
| news_results_assessor | news_results_assessor/1.8.0 | relative | 11 | 8/11 (73%) — too few to read | 0.219 | 0.240 | 9/11 (82%) — too few to read |
| sector_assessor | sector_assessor/1.6.0 | relative | 15 | 8/15 (53%) — too few to read | -0.007 | 0.250 | 13/15 (87%) — too few to read |
| sentiment_assessor | sentiment_assessor/1.7.0 | relative | 15 | 10/15 (67%) — too few to read | 0.174 | 0.260 | 13/15 (87%) — too few to read |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.162 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 2 | 0/2 (0%) — too few to read | -0.130 | 0.035 | 2/2 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 7 | 1/7 (14%) — too few to read | – | 0.258 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 7 | 2/7 (29%) — too few to read | -0.024 | 0.049 | 7/7 (100%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 3 | 0/3 (0%) — too few to read | – | 0.161 | – |
| technical_macro | technical_macro/1.13.0 | level | 2 | 2/2 (100%) — too few to read | 0.087 | 0.068 | 2/2 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 7 | 0/7 (0%) — too few to read | – | 0.301 | – |
| technical_macro | technical_macro/1.14.0 | level | 7 | 3/7 (43%) — too few to read | -0.048 | 0.035 | 6/7 (86%) — too few to read |
| technicals_assessor | technicals_assessor/1.6.0 | relative | 15 | 8/15 (53%) — too few to read | -0.020 | 0.245 | 10/15 (67%) — too few to read |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 30 | 7 | 6 | 4 |

## Board amendments

| proposal | agent | approved | before | after |
|---|---|---|---|---|
| #1 | cio | 2026-12-08 | 1/1 (100%) — too few to read | – |

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
