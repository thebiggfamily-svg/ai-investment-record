# Proposal #3 · reject · 2026-12-08

`seq` 66 · made 2026-12-08T14:10:39Z · app 0.30.12

The owner moved proposal #3 from **pending** to **rejected**.

> Rejected - needs an update to the wider think_coverage definition

**#3 · prompt amendment · sector_assessor** (against 1.6.0)

Replace:

```text
{{thin_coverage}}
```

With:

```text
{{thin_coverage}}

When your evidence for a name is thin — a search you could not complete, a catalyst you
could not confirm — that must show up in the call itself, not only in the evidence field.
Widen the interval, or move the median toward zero, or say the tape alone cannot support a
directional view. A positive or negative call filed at unchanged conviction beside a note
that the confirming search was not completed is a view the evidence does not carry, and
the house reads it as if it did.
```

**Evidence.** 2026-11-24: sector_assessor filed four 'thin' evidence reviews (ACN, BBY, FISV, HUM) because web search was unavailable, and filed directional calls on all four. 2026-11-26: filed two 'thin' reviews (MRNA, FISV) and filed POSITIVE calls on both, including FISV at +33.1% relative in a month attributed to an overhang that had 'faded' with 'no fresh search this run to confirm the catalyst'. Documented by the CRO in both runs. sector_assessor has 0 of 205 calls resolved, so this is not a performance judgement.

**Rationale.** Structural, not performance: the agent declares its gaps honestly — which is the hard part and it is doing it — but its prompt does not tell it what a declared gap should do to the call. The {{thin_coverage}} block evidently gets the declaration right and the consequence wrong. This matters more for sector_assessor than for the others because it carries 0.774 rank correlation with technicals_assessor over 7 runs, so a thin-evidence positive from it is likely to look like confirmation of a tape read rather than an independent check on one.

The JSON file beside this one is canonical; this page is rendered from it.
