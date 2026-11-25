# Scoreboard

_Built from the published files (`seq` 1–31, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read.

| agent | kind | resolved | beat the baseline | mean skill | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 3 | 0/3 (0%) — too few to read | – | 0.125 | – |
| central_bank | level | 3 | 1/3 (33%) — too few to read | 0.006 | 0.107 | 1/3 (33%) — too few to read |
| currency | direction | 2 | 1/2 (50%) — too few to read | – | 0.240 | – |
| currency | level | 2 | 0/2 (0%) — too few to read | -0.075 | 0.030 | 2/2 (100%) — too few to read |
| geopolitical | direction | 2 | 1/2 (50%) — too few to read | – | 0.248 | – |
| geopolitical | level | 2 | 2/2 (100%) — too few to read | 0.289 | 0.033 | 2/2 (100%) — too few to read |
| sentiment_macro | direction | 2 | 1/2 (50%) — too few to read | – | 0.237 | – |
| sentiment_macro | level | 2 | 1/2 (50%) — too few to read | 0.092 | 0.028 | 2/2 (100%) — too few to read |
| technical_macro | direction | 2 | 0/2 (0%) — too few to read | – | 0.168 | – |
| technical_macro | level | 2 | 2/2 (100%) — too few to read | 0.084 | 0.062 | 2/2 (100%) — too few to read |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | mean skill | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 2 | 0/2 (0%) — too few to read | – | 0.130 | – |
| central_bank | central_bank/1.15.0 | level | 2 | 0/2 (0%) — too few to read | -0.038 | 0.126 | 0/2 (0%) — too few to read |
| central_bank | central_bank/1.16.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.116 | – |
| central_bank | central_bank/1.16.0 | level | 1 | 1/1 (100%) — too few to read | 0.092 | 0.069 | 1/1 (100%) — too few to read |
| currency | currency/1.16.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.144 | – |
| currency | currency/1.16.0 | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.028 | 1/1 (100%) — too few to read |
| currency | currency/1.17.0 | direction | 1 | 1/1 (100%) — too few to read | – | 0.336 | – |
| currency | currency/1.17.0 | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.032 | 1/1 (100%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| geopolitical | geopolitical/1.14.0 | level | 1 | 1/1 (100%) — too few to read | 0.375 | 0.027 | 1/1 (100%) — too few to read |
| geopolitical | geopolitical/1.15.0 | direction | 1 | 1/1 (100%) — too few to read | – | 0.336 | – |
| geopolitical | geopolitical/1.15.0 | level | 1 | 1/1 (100%) — too few to read | 0.204 | 0.040 | 1/1 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.030 | 1/1 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.15.0 | direction | 1 | 1/1 (100%) — too few to read | – | 0.314 | – |
| sentiment_macro | sentiment_macro/1.15.0 | level | 1 | 1/1 (100%) — too few to read | 0.260 | 0.025 | 1/1 (100%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.176 | – |
| technical_macro | technical_macro/1.13.0 | level | 1 | 1/1 (100%) — too few to read | 0.075 | 0.067 | 1/1 (100%) — too few to read |
| technical_macro | technical_macro/1.14.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| technical_macro | technical_macro/1.14.0 | level | 1 | 1/1 (100%) — too few to read | 0.092 | 0.057 | 1/1 (100%) — too few to read |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 14 | 3 | 2 | 0 |

## Board amendments

_none_

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
