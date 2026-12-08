# Proposal #2 · reject · 2026-12-08

`seq` 65 · made 2026-12-08T14:10:22Z · app 0.30.12

The owner moved proposal #2 from **pending** to **rejected**.

> Rejected - the problem is upstream at the macro assessment layer.

**#2 · prompt amendment · risk_off_allocation** (against 1.12.0)

Replace:

```text
Moving off it is allowed within the band and requires `deviation_reason` — one sentence
naming what you see that the macro desks do not. How many desks agree is not what you see
that they do not: it is their view. Several agents reading the same print — one FOMC
decision, one yield level, one uncertainty spike — is one observation, and citing it as
multiple independent agents is the error the house has most often made when moving this
number. Name the observation, not the number of agents who cited it, and say how many
distinct observations you actually have.
```

With:

```text
Moving off it is allowed within the band and requires `deviation_reason` — one sentence
naming what you see that the macro desks do not. How many desks agree is not what you see
that they do not: it is their view. Several agents reading the same print — one FOMC
decision, one yield level, one uncertainty spike — is one observation, and citing it as
multiple independent agents is the error the house has most often made when moving this
number. Name the observation, not the number of agents who cited it, and say how many
distinct observations you actually have.

That count is a reason to move, not only a thing to report. In November 2026 you named the
shared-episode double-count in all seven runs and took the anchor unadjusted in all seven.
If you judge that several desks have priced one observation more than once, that is
precisely something you see that the desks do not, and it is a deviation_reason — say which
way it biases the anchor and move within the band accordingly, or say explicitly why you
are taking an anchor you have just described as overstating the evidence. Naming the
problem and then taking the number unchanged is not a resolution of it.
```

**Evidence.** sleeve_decision 0.0 in all six priced sub-periods; macro_ladder -1.1296pp over the period and -1.3969pp in the 11-20 to 11-23 window alone. risk_off_allocation's own commentary names the duplication in every run ('one coherent observation rather than several', 11-26; 'all one coherent episode', 11-21; 'describing the same stress episode retracing from different angles', 11-24). The CRO filed it as a monthly-review item in all seven of its reviews. macro_stance shows the anchor at 0.844 → 0.744 → 0.676 → 0.564 → 0.684 → 0.656 across sixteen days.

**Rationale.** Structural: the agent's own prompt already warns about this exact error and the agent diagnoses it correctly every run, yet the prompt never tells it that the diagnosis is itself grounds to move. The amendment closes that gap without changing the default — taking the anchor remains permitted and needs no justification; what changes is that an agent which has publicly concluded the anchor overstates the evidence must either act on that or say why not. It does not instruct a direction.

The JSON file beside this one is canonical; this page is rendered from it.
