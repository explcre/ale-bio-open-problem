# The portfolio half cannot carry a defensible gate at the current U[P]

**2026-12-19.** A short arithmetic finding about §6's threshold rule, and a correction to a
recommendation made earlier the same day.

## The rule and the two halves

§6 sets each threshold at `max(0.15 × span, 3 × U)` above the comparator, where `span` is the distance
to the calibration ceiling and `U` is the seed standard deviation of the metric. Applied to the measured
agent frontier:

| | frontier | ceiling | headroom | U | headroom / U | branch the rule picks | threshold |
|---|---:|---:|---:|---:|---:|---|---:|
| **R** | 0.4525661378196308 | 0.7851577289332263 | 0.3325915911135955 | 0.012473038852874357 | **26.66** | span (0.04989 > 0.03742) | **0.5024548764866701** |
| **P** | 0.620 | 0.7527014611846631 | 0.1327014611846631 | 0.039999999999999994 | **3.32** | uncertainty (0.12 > 0.01991) | 0.74 |

The tabled revision in §6.3c gives R 0.5025 and P 0.64. The R figure is right and takes the span branch
legitimately. The P figure of 0.64 takes the span branch too, but the rule says `max`, and for P the
uncertainty branch is six times larger. So P 0.64 is not what §6's own rule returns.

## The correction

Applying the rule literally returns **P = 0.74** (`Vmin` = 185 exactly, since 0.74 × 250 = 185), which is
below the 0.7527 ceiling and therefore looked legal. **That recommendation was wrong**, and the reason is
geometric rather than arithmetic.

A threshold must clear the comparator by enough to be meaningful *and* sit far enough below the ceiling to
be reachable. Requiring 3U on both sides needs 6U of headroom:

```
P: need T >= 0.620 + 0.12 = 0.740000      (3U above the frontier)
   need T <= 0.7527 - 0.12 = 0.632701     (3U below the ceiling)
   0.740000 > 0.632701  ->  the window is EMPTY
   shortfall 0.107299; 6U = 0.2400 required, 0.1327 available
```

P = 0.74 clears the frontier by 3U but sits only **0.32 U** below the ceiling. **No P threshold satisfies
§6's own uncertainty rule at the current `U[P]`.** The R half, with 26.66 U of headroom, has a wide legal
window of [0.489985, 0.747739] and the proposed 0.5025 sits comfortably inside it.

This is not a defect in the tabled numbers. It is a defect in the **portfolio half's measurement
precision relative to its headroom**, and no choice of threshold fixes it.

## Why U[P] is the lever — and the answer, measured over 32 seeds

**Correction to the first version of this note.** It said `U[P]` is "the sample standard deviation of P
across three seeds." That is wrong. §6 defines

```text
U[m] = max(
    max over i in M          of seed_SD(i,m),
    max over i in M, s in K  of bootstrap_SD(i,s,m),
    max over i in M, s in K  of sensitivity(i,s,m)
)
```

with `sensitivity(i,s,P) = abs(P[1] - P[2])/2` — half the disagreement between the two replicates. U is
the **maximum of three terms**, and the hypothesis that `U[P] = 0.04` was a three-draw artefact of the
seed term was simply the wrong diagnosis.

Lane UP reproduced both recorded values exactly, then extended to **32 seeds**:

| Quantity | 3 seeds | 32 seeds | 95 % bootstrap interval |
|---|---:|---:|---|
| §6 `U[P]` (the max) | 0.040000 | **0.044000** | [0.040, 0.044] (resampling range of the observed maximum) |
| P seed SD (margin policy) | 0.009238 | 0.016014 | [0.011760, 0.019523] |
| R seed SD | 0.001524 | 0.001769 | [0.001359, 0.002096] |

**More seeds made it worse, not better.** `U[P]` rose to 0.044, and the feasibility window is emptier
than before: the rule now requires `T >= 0.752` (188 votes) while permitting at most `T <= 0.620701`
(155 votes).

The decisive point is *which* term binds. `U[P]` is set by **replicate sensitivity**, not by seed
variability — the seed SD is only 0.016. Since P is quantised at 1/250, a sensitivity of 0.044 means the
two replicates disagree by at least 22 votes on the same portfolio. That is a property of the measurement,
not of the sampling, so **no amount of further computation can shrink it.** The lever this note was
looking for does not exist.

Using the seed SD alone would open a window of 0.672 to 0.704, but doing so discards two independently
blocking uncertainty sources, and §6 takes a maximum precisely to stop that.

## What follows

The portfolio half **cannot carry a hard gate**, and this is now measured rather than suspected. The
honest options are:

1. **Gate on R alone and publish P as a diagnostic**, reporting its value and its replicate sensitivity.
   This is lane UP's recommendation and the one this note endorses.
2. **Replace the portfolio metric** with one whose replicate sensitivity is smaller — a different
   aggregation, or a gate on confirmed yield pooled across replicates rather than per replicate.
3. **State in §6 that P's threshold takes the span branch by exception**, with this geometry as the
   written reason. Silently taking the span branch, which is the current state of the tabled revision, is
   not among the options.

Either way §6 must say what happens when the rule's window is empty. It currently does not, and a rule
that can return an infeasible threshold without saying so is a defect in the specification independent of
this task's numbers.

The R half is unaffected throughout: 26.66 U[R] of headroom, a legal window of [0.489985, 0.747739], and
the proposed 0.5024548764866701 sitting comfortably inside it. R seed SD barely moved across 32 seeds
(0.001524 to 0.001769), so the R threshold rests on a stable number.

## Addendum, 2026-12-19, later the same day: recomputed at the settled frontier

The R row above was computed against the frontier of the first six arms, 0.4525661378196308. Two further
arms were then run to a larger budget and moved it to **0.4677648378380831** (`neon-xhigh_20`, the last
attempt graded, with the arm still rising). Recomputing the R half at the settled frontier:

| | frontier | ceiling | headroom | U | headroom / U | branch | threshold |
|---|---:|---:|---:|---:|---:|---|---:|
| **R** | 0.4677648378380831 | 0.7851577289332263 | 0.3173928910951432 | 0.012473038852874357 | **25.45** | span (0.04761 > 0.03742) | **0.5153737715023545** |

The legal window moves to **[0.5051839543967062, 0.7477386123746033]** and the recomputed threshold sits
inside it with 4.24x the feasibility headroom the geometry requires. Every conclusion of this note about
the **P** half is unchanged: its window is still empty, and `U[P]` is still 1.99x the limit a legal P
threshold would need. The option this note endorsed — gate on R, publish P as a diagnostic — is the one
taken, and the P threshold has been withdrawn from the task document rather than silently relaxed.
