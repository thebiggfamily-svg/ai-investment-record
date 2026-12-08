# Proposal #1 · approve · 2026-12-08

`seq` 64 · made 2026-12-08T14:09:56Z · app 0.30.12

The owner moved proposal #1 from **pending** to **committed**.

> Cheap and simple fix for a known problem

**#1 · prompt amendment · cio** (against 1.23.0)

Replace:

```text
`cro_caps` gives each cap as the most its names may carry of the portfolio. A stock-book
cap is a share of the stock sleeve, not of the names you buy, so the limit does not move
when you close a name.
```

With:

```text
`cro_caps` gives each cap as the most its names may carry of the portfolio. A stock-book
cap is a share of the stock sleeve, not of the names you buy, so the limit does not move
when you close a name.

Before you write your commentary, add up your own weights against each cap and say for
each one you are near whether you are inside it or over it. Do not write that a cluster
"sits inside" a cap unless you have done that sum. In November 2026 the house recorded
seven breaches across four runs, every one with cro_override false and every one
accompanied by commentary asserting the book was within the caps; the arithmetic is
counted in Python either way, so the only thing a wrong assertion changes is whether the
record shows a judgement or a miscount. If you are over, that is permitted: set
cro_override true and name the cap. If you believe you are inside, say which cap and by
how much.
```

**Evidence.** cro_caps_counted across 7 runs: 2026-11-20 Industrials 33.1% vs 30%; 2026-11-21 defensive-rotation 55.8% vs 50% and Health Care 41.0% vs 35%; 2026-11-24 defensive-rotation 51.2% vs 42% and Health Care 37.6% vs 35%; 2026-11-26 defensive-rotation 51.8% vs 42% and Health Care 37.6% vs 35%. Seven breaches, cio_override false on all seven. CIO prose in the same runs: 'Health Care and Industrials both sit inside the CRO's caps' (11-17), 'both of which it remains comfortably inside' (11-20). The 2026-11-20 absence was itself caused by a cap breach (cro_cap_exceeded, 6 retries recorded across the month).

**Rationale.** This is a structural defect, not a performance matter: the CIO's file already tells it that a book over a cap it describes as inside is a miscount on the record, and it miscounted four runs running anyway. The amendment makes the counting step explicit and sits immediately after the passage that defines the caps. It changes nothing about the CIO's authority — it is never refused for going over — only whether the record shows an override or an error.

The JSON file beside this one is canonical; this page is rendered from it.
