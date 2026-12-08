# Scoreboard

_Built from the published files (`seq` 1–66, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read.

| agent | kind | resolved | beat the baseline | mean skill | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 8 | 0/8 (0%) — too few to read | – | 0.188 | – |
| central_bank | level | 8 | 6/8 (75%) — too few to read | 0.071 | 0.062 | 4/8 (50%) — too few to read |
| currency | direction | 7 | 1/7 (14%) — too few to read | – | 0.299 | – |
| currency | level | 7 | 5/7 (71%) — too few to read | 0.098 | 0.019 | 7/7 (100%) — too few to read |
| geopolitical | direction | 7 | 1/7 (14%) — too few to read | – | 0.284 | – |
| geopolitical | level | 7 | 5/7 (71%) — too few to read | 0.112 | 0.030 | 7/7 (100%) — too few to read |
| sentiment_macro | direction | 7 | 1/7 (14%) — too few to read | – | 0.258 | – |
| sentiment_macro | level | 7 | 2/7 (29%) — too few to read | -0.063 | 0.051 | 7/7 (100%) — too few to read |
| technical_macro | direction | 7 | 0/7 (0%) — too few to read | – | 0.297 | – |
| technical_macro | level | 7 | 4/7 (57%) — too few to read | -0.042 | 0.039 | 6/7 (86%) — too few to read |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | mean skill | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 2 | 0/2 (0%) — too few to read | – | 0.130 | – |
| central_bank | central_bank/1.15.0 | level | 2 | 0/2 (0%) — too few to read | -0.038 | 0.126 | 0/2 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.207 | – |
| central_bank | central_bank/1.16.0 | level | 6 | 6/6 (100%) — too few to read | 0.108 | 0.041 | 4/6 (67%) — too few to read |
| currency | currency/1.16.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.144 | – |
| currency | currency/1.16.0 | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.028 | 1/1 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 6 | 1/6 (17%) — too few to read | – | 0.325 | – |
| currency | currency/1.17.0 | level | 6 | 5/6 (83%) — too few to read | 0.127 | 0.018 | 6/6 (100%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| geopolitical | geopolitical/1.14.0 | level | 1 | 1/1 (100%) — too few to read | 0.375 | 0.027 | 1/1 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 6 | 1/6 (17%) — too few to read | – | 0.305 | – |
| geopolitical | geopolitical/1.15.0 | level | 6 | 4/6 (67%) — too few to read | 0.068 | 0.031 | 6/6 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.030 | 1/1 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 6 | 1/6 (17%) — too few to read | – | 0.275 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 6 | 2/6 (33%) — too few to read | -0.061 | 0.055 | 6/6 (100%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.176 | – |
| technical_macro | technical_macro/1.13.0 | level | 1 | 1/1 (100%) — too few to read | 0.075 | 0.067 | 1/1 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 6 | 0/6 (0%) — too few to read | – | 0.317 | – |
| technical_macro | technical_macro/1.14.0 | level | 6 | 3/6 (50%) — too few to read | -0.062 | 0.035 | 5/6 (83%) — too few to read |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 28 | 7 | 6 | 3 |

## Board amendments

| proposal | agent | approved | before | after |
|---|---|---|---|---|
| #1 | cio | 2026-12-08 | – | – |

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
