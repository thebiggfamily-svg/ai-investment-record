# Scoreboard

_Built from the published files (`seq` 1–24, with the correction in `seq` 11) and rebuilt whenever one is published. Not evidence itself: the files it is built from are._

Each call against its naive baseline — the random walk for a level, the commonest class for a direction, the index for a stock — never against zero. Fewer than 20 resolved calls in a cell is too few to read.

| agent | kind | resolved | beat the baseline | mean skill | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|
| central_bank | direction | 2 | 0/2 (0%) — too few to read | – | 0.130 | – |
| central_bank | level | 2 | 0/2 (0%) — too few to read | -0.038 | 0.126 | 0/2 (0%) — too few to read |
| currency | direction | 1 | 0/1 (0%) — too few to read | – | 0.144 | – |
| currency | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.028 | 1/1 (100%) — too few to read |
| geopolitical | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| geopolitical | level | 1 | 1/1 (100%) — too few to read | 0.375 | 0.027 | 1/1 (100%) — too few to read |
| sentiment_macro | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| sentiment_macro | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.030 | 1/1 (100%) — too few to read |
| technical_macro | direction | 1 | 0/1 (0%) — too few to read | – | 0.176 | – |
| technical_macro | level | 1 | 1/1 (100%) — too few to read | 0.075 | 0.067 | 1/1 (100%) — too few to read |

<details>
<summary>By version of each agent</summary>

| agent | version | kind | resolved | beat the baseline | mean skill | mean Brier | 80% interval covered |
|---|---|---|---|---|---|---|---|
| central_bank | central_bank/1.15.0 | direction | 2 | 0/2 (0%) — too few to read | – | 0.130 | – |
| central_bank | central_bank/1.15.0 | level | 2 | 0/2 (0%) — too few to read | -0.038 | 0.126 | 0/2 (0%) — too few to read |
| currency | currency/1.16.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.144 | – |
| currency | currency/1.16.0 | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.028 | 1/1 (100%) — too few to read |
| geopolitical | geopolitical/1.14.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| geopolitical | geopolitical/1.14.0 | level | 1 | 1/1 (100%) — too few to read | 0.375 | 0.027 | 1/1 (100%) — too few to read |
| sentiment_macro | sentiment_macro/1.14.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.160 | – |
| sentiment_macro | sentiment_macro/1.14.0 | level | 1 | 0/1 (0%) — too few to read | -0.075 | 0.030 | 1/1 (100%) — too few to read |
| technical_macro | technical_macro/1.13.0 | direction | 1 | 0/1 (0%) — too few to read | – | 0.176 | – |
| technical_macro | technical_macro/1.13.0 | level | 1 | 1/1 (100%) — too few to read | 0.075 | 0.067 | 1/1 (100%) — too few to read |

</details>


## Layer 0

| checks | fired | cascades caused | changed the book |
|---|---|---|---|
| 11 | 2 | 1 | 0 |

## Board amendments

_none_

_Before and after: calls that beat their baseline, under the versions before the amendment and under it or any later version._
