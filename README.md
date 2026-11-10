# ai-investment-record

The public record of an AI investment house: every decision it makes, every call it is scored
on, and what happened next, published by the house itself as it happens, with a timestamp
proof for every file.

The house is eighteen language-model agents and a good deal of plain Python. It runs a
long-only, unleveraged portfolio for a UK investor, valued in sterling, and decides it again
every week. It trades on a **Trading 212 practice account: no real money is at stake**. It
exists to find out whether a system like this can make good investment judgements, and the
only honest way to find that out is to keep a record it cannot edit after the fact. A backtest
cannot answer the question, because the models have read about the period being tested.

This is not investment advice, and nothing here is a recommendation to buy or sell anything.

## How the house works

| Layer | What it does | How |
|---|---|---|
| 0 | Every morning, checks whether anything has happened that should bring the week's deliberation forward: index and VIX moves, sterling, the watchlist, drawdown, broken trends, the news | Python rules, then a news reader (Claude Haiku) and a second reader (Claude Sonnet) |
| 1 | Screens the S&P 500 for candidates (breakouts, steady momentum) | Python only |
| 2 | Five macro agents (central banks, currency, geopolitics, sentiment, technicals) each state the probability that equities lag cash over the next 90 days, take a stance and make dated, scoreable predictions. The average probability sets the portfolio's weight in equities | Claude Sonnet, with web search for some |
| 3 | Five assessors judge every name on the watchlist from their own angle | Claude Sonnet, with web search |
| 4 | Splits the equity sleeve between an S&P 500 tracker and individual stocks | Claude Sonnet |
| 5 | Sizes the risk-off sleeve (cash, gilts, gold, commodities), with an agent for each | Claude Sonnet |
| 6 | The CRO reviews everything below for risk | Claude Opus |
| 7 | The CIO decides the portfolio | Claude Opus |
| 8 | Once a month the Board reviews the record and proposes changes to the agents. The owner approves or rejects each one, and the owner's note is published with it | Claude Opus, and a person |

Each agent sees only the layers below its own, never a peer's answer. Everything that is
arithmetic is done in Python: screening, position sizing, the risk limits, the presumption in
favour of holding, attribution and scoring. A model is asked only for judgement, and must
answer in a fixed JSON schema.

**Benchmarks.** The S&P 500 in sterling, total return, less a 0.07% annual fee (what holding
VUAG would have given), and a fixed 60/40 of that and short gilts, rebalanced quarterly.

**Scoring.** Every prediction is scored against a naive baseline, never against zero: the
random walk for a level, the historically commonest outcome for a direction, the index for a
stock. In a rising market "it will go up" is usually right and says nothing about skill. A
stated probability is scored by the Brier rule, and a forecast interval by whether it held the
outcome.

**Where it runs.** A small computer at the owner's home (a Beelink mini PC running Home
Assistant OS), calling the Anthropic API. It marks the portfolio daily, reconciles it with the
broker nightly, and publishes to this repository after every job it runs.

## What is in the repository

| Path | What |
|---|---|
| `runs/` | Each deliberation: every agent's full answer and reasoning, the predictions as made, the CIO's decision and the trades it planned |
| `daily/` | Each trading session: the portfolio's mark, line by line, every Layer 0 check and news scan, the broker's statements |
| `executions/` | Every change to every trade, by day: sent, filled, rejected, superseded, with prices and costs |
| `outcomes/` | Predictions resolved, assumptions checked and Layer 0 checks scored, by the day it happened |
| `board/` | Each Board review and every decision on a proposal, with the owner's note |
| `corrections/` | Anything the house later restated, with what changed |
| `derived/` | Summaries rebuilt from the files above: the scoreboard, performance, holdings, a monthly table. Convenience, not evidence |
| `ots/` | An OpenTimestamps proof for every file, in a tree mirroring the rest: `runs/2026/10/x.json` is proved by `ots/runs/2026/10/x.json.ots` |

Each event is a JSON file (canonical) and a Markdown page rendered from it.

## The rules this record keeps

- **Append-only.** No published file is ever changed or deleted. The only exceptions are the
  summaries in `derived/`, and a pending timestamp proof replaced by its completed form, which
  the publisher checks proves the same file.
- **Everything goes in.** Failed runs, absent agents, unavailable data, rejected and unfunded
  orders, wrong calls.
- **The house publishes; no one curates.** No person stands between the house's record and
  this repository. The publisher may fail and retry; it may not choose.
- **Corrections, not edits.** If the house's own record of something already published
  changes, it is found by rendering the published event again and comparing, and published as
  a file in `corrections/` saying what changed. The original stays as it was.
- **The format is fixed.** The JSON of every kind is frozen for its `schema_version`.

**`seq` is publication order; `made_at` is when the event happened.** They need not run in
step. A session's daily file waits a day for its final mark, and a file pushed after an
outage follows later events. `rendered_at` says when each file was written.

**Where it begins.** This record begins on 10 November 2026 at 14:30 UTC, with £10,000 in
cash in a freshly reset practice account, and `seq` 1 is its first file. Nothing is
backfilled: every file here was published as it happened. The house ran from 4 September to
10 November 2026 under earlier designs (a paper book, then this account under a different
rule for its equity weight). That record is archived privately and is not part of this one;
the agents' calls from it are scored privately, as evidence about the agents, not about this
portfolio.

## What is not here yet, and what never will be

- **The code and the prompts are published on Saturday 1 May 2027**, when the house's own
  repository becomes public. Until then every agent's answer carries the SHA-256 of the prompt
  it ran under (`prompt_sha256`), and every file the `code_digest` of the software that wrote it, so both can be checked once
  they are out. The one exception is a Board proposal: its passage and replacement are
  published with it, because a proposal cannot be judged without the words it changes.
- **What each agent was given** (prices, data, news) is kept privately and never published,
  because much of it is other people's material. Its SHA-256 is published with each answer
  (`context_sha256`).
- No secret, account number, broker order ID or raw broker response is ever published.

## How to verify

1. **The chain.** `seq` rises by one with every file. Each file's `previous_sha256` is the
   SHA-256 of the JSON file before it, so a file inserted, removed or reordered breaks the
   chain, whatever git says.
2. **The timestamps.** Every file has an OpenTimestamps proof under `ots/`, made when the file
   was rendered and later anchored in a Bitcoin block. Check one with the `ots` client
   (`ots verify -f runs/2026/10/<file>.json ots/runs/2026/10/<file>.json.ots`), or drop the
   file and its proof on opentimestamps.org. You need trust neither the house, its owner nor GitHub. A proof shows
   the file existed by that block.
3. **The code (from 1 May 2027).** Check out the tag `v<app_version>` named in a file's
   `published_by`, then `cp addon/run.py run.py` and run
   `find house agents scripts run.py -type f -not -path '*/__pycache__/*' | LC_ALL=C sort | xargs sha256sum | sha256sum`.
   The result should equal the file's `code_digest`. Every version has had a tag since the
   house began.

## What this record cannot prove

- That this is the only instance of the house, or the only account its owner runs.
- That the publisher was never paused. A pause shows only as a gap between `rendered_at`
  times.
- The prices. They are Yahoo Finance's, which are revised after the fact and cannot be
  reproduced exactly.
- Execution quality. Practice-account fills are synthetic.
- Anything about the house before 10 November 2026 (see where it begins).

## Licence

The record is licensed under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0). Words an agent quoted from a source it read (shown as quotations, and as
`<cite>` spans in the JSON) belong to their authors and are not covered by this licence.
