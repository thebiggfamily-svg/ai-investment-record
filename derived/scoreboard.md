# Scoreboard

_Built from the published files (`seq` 1–49, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read.

| agent | kind | resolved | beat the baseline | mean skill | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 7 | 0/7 (0%) — too few to read | – | 0.158 | – |
| central_bank | level | 7 | 5/7 (71%) — too few to read | 0.077 | 0.065 | 4/7 (57%) — too few to read |
| currency | direction | 6 | 1/6 (17%) — too few to read | – | 0.295 | – |
| currency | level | 6 | 4/6 (67%) — too few to read | 0.109 | 0.020 | 6/6 (100%) — too few to read |
| geopolitical | direction | 6 | 1/6 (17%) — too few to read | – | 0.281 | – |
| geopolitical | level | 6 | 4/6 (67%) — too few to read | 0.125 | 0.032 | 6/6 (100%) — too few to read |
| sentiment_macro | direction | 6 | 1/6 (17%) — too few to read | – | 0.277 | – |
| sentiment_macro | level | 6 | 2/6 (33%) — too few to read | -0.049 | 0.057 | 6/6 (100%) — too few to read |
| technical_macro | direction | 6 | 0/6 (0%) — too few to read | – | 0.291 | – |
| technical_macro | level | 6 | 3/6 (50%) — too few to read | -0.055 | 0.040 | 5/6 (83%) — too few to read |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | mean skill | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 2 | 0/2 (0%) — too few to read | – | 0.130 | – |
| central_bank | central_bank/1.15.0 | level | 2 | 0/2 (0%) — too few to read | -0.038 | 0.126 | 0/2 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 5 | 0/5 (0%) — too few to read | – | 0.169 | – |
| central_bank | central_bank/1.16.0 | level | 5 | 5/5 (100%) — too few to read | 0.123 | 0.041 | 4/5 (80%) — too few to read |
| currency | currency/1.16.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.144 | – |
| currency | currency/1.16.0 | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.028 | 1/1 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 5 | 1/5 (20%) — too few to read | – | 0.325 | – |
| currency | currency/1.17.0 | level | 5 | 4/5 (80%) — too few to read | 0.146 | 0.019 | 5/5 (100%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| geopolitical | geopolitical/1.14.0 | level | 1 | 1/1 (100%) — too few to read | 0.375 | 0.027 | 1/1 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 5 | 1/5 (20%) — too few to read | – | 0.305 | – |
| geopolitical | geopolitical/1.15.0 | level | 5 | 3/5 (60%) — too few to read | 0.075 | 0.033 | 5/5 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.030 | 1/1 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 5 | 1/5 (20%) — too few to read | – | 0.301 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 5 | 2/5 (40%) — too few to read | -0.043 | 0.062 | 5/5 (100%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.176 | – |
| technical_macro | technical_macro/1.13.0 | level | 1 | 1/1 (100%) — too few to read | 0.075 | 0.067 | 1/1 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 5 | 0/5 (0%) — too few to read | – | 0.314 | – |
| technical_macro | technical_macro/1.14.0 | level | 5 | 2/5 (40%) — too few to read | -0.081 | 0.035 | 4/5 (80%) — too few to read |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 22 | 6 | 5 | 1 |

## Board amendments

_none_

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
