# Scoreboard

_Built from the published files (`seq` 1–45, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read.

| agent | kind | resolved | beat the baseline | mean skill | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 6 | 0/6 (0%) — too few to read | – | 0.120 | – |
| central_bank | level | 6 | 4/6 (67%) — too few to read | 0.054 | 0.070 | 3/6 (50%) — too few to read |
| currency | direction | 5 | 1/5 (20%) — too few to read | – | 0.293 | – |
| currency | level | 5 | 3/5 (60%) — too few to read | 0.070 | 0.022 | 5/5 (100%) — too few to read |
| geopolitical | direction | 5 | 1/5 (20%) — too few to read | – | 0.281 | – |
| geopolitical | level | 5 | 3/5 (60%) — too few to read | 0.117 | 0.034 | 5/5 (100%) — too few to read |
| sentiment_macro | direction | 5 | 1/5 (20%) — too few to read | – | 0.279 | – |
| sentiment_macro | level | 5 | 2/5 (40%) — too few to read | -0.045 | 0.066 | 5/5 (100%) — too few to read |
| technical_macro | direction | 5 | 0/5 (0%) — too few to read | – | 0.288 | – |
| technical_macro | level | 5 | 2/5 (40%) — too few to read | -0.090 | 0.043 | 4/5 (80%) — too few to read |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | mean skill | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 2 | 0/2 (0%) — too few to read | – | 0.130 | – |
| central_bank | central_bank/1.15.0 | level | 2 | 0/2 (0%) — too few to read | -0.038 | 0.126 | 0/2 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 4 | 0/4 (0%) — too few to read | – | 0.116 | – |
| central_bank | central_bank/1.16.0 | level | 4 | 4/4 (100%) — too few to read | 0.100 | 0.042 | 3/4 (75%) — too few to read |
| currency | currency/1.16.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.144 | – |
| currency | currency/1.16.0 | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.028 | 1/1 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 4 | 1/4 (25%) — too few to read | – | 0.331 | – |
| currency | currency/1.17.0 | level | 4 | 3/4 (75%) — too few to read | 0.106 | 0.020 | 4/4 (100%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| geopolitical | geopolitical/1.14.0 | level | 1 | 1/1 (100%) — too few to read | 0.375 | 0.027 | 1/1 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 4 | 1/4 (25%) — too few to read | – | 0.311 | – |
| geopolitical | geopolitical/1.15.0 | level | 4 | 2/4 (50%) — too few to read | 0.052 | 0.035 | 4/4 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.030 | 1/1 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 4 | 1/4 (25%) — too few to read | – | 0.308 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 4 | 2/4 (50%) — too few to read | -0.037 | 0.075 | 4/4 (100%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.176 | – |
| technical_macro | technical_macro/1.13.0 | level | 1 | 1/1 (100%) — too few to read | 0.075 | 0.067 | 1/1 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 4 | 0/4 (0%) — too few to read | – | 0.316 | – |
| technical_macro | technical_macro/1.14.0 | level | 4 | 1/4 (25%) — too few to read | -0.131 | 0.037 | 3/4 (75%) — too few to read |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 21 | 5 | 4 | 0 |

## Board amendments

_none_

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
