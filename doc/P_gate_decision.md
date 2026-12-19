# Decision: R gates, P is published as a diagnostic

Date: 2026-12-19. Inputs: 80 honest graded submissions across eight arms (the out-of-competition
full-table adversary excluded), the 32-seed uncertainty measurement
(`20261219_seed_uncertainty.md`), the admissibility geometry
(`20261219_threshold_geometry.md`), and `tools/thresholds.py`, which applies both.

## The constraint

§6 sets a threshold at `T = frontier + max(0.15 x span, 3 x U)` with `span = ceiling - frontier`.
The geometry finding adds the two requirements that make a threshold meaningful at all:

* **separation** — `T >= frontier + 3U`, or a current agent passes it on measurement noise;
* **reachability** — `T <= ceiling - 3U`, or passing it is a coin flip against the ceiling's own
  wobble.

Those two together give a test that does not depend on how the margin is chosen:

> a legal threshold exists **iff** `U <= (ceiling - frontier) / 6`.

## The two halves, at the frozen frontier

| | frontier | ceiling | span | U | `U` limit = span/6 | verdict |
|---|---|---|---|---|---|---|
| **R** | 0.4677648378380831 (`neon-xhigh_20`) | 0.7851577289332263 | 0.3173929 | 0.012473038852874357 | 0.0528988 | **admissible, 4.24x headroom** |
| **P** | 0.620 (`neon_04`) | 0.7527014611846631 | 0.1327015 | 0.044 | 0.0221169 | **window empty, U is 1.99x the limit** |

For P the rule returns `T = 0.752` (188 votes of 250) while reachability caps it at
0.6207014611846631 (155 votes). The legal window is empty by 33 votes.

## Why more work cannot fix the P half

`U[P] = 0.044` is not an estimation error that shrinks with seeds or compute. §6 defines `U` as
`max(seed SD, bootstrap SD, replicate sensitivity)`, and the binding term here is **replicate
sensitivity**: at target-only seed 22 the two replicates of the same ground truth yield 16 and 27
supporting votes out of 125, a sensitivity of 11/250 = 0.044. That is disagreement *between the
assay's own replicates*, so it is a property of the measurement, not of the estimator. Dropping
seed 22 leaves 0.0407, and even the smallest measured margin bootstrap SD, 0.0355, still exceeds
the 0.0221 limit. The infeasibility is robust to every subset we measured.

The verdict is also **monotone and therefore final**: the frontier is a maximum over a frozen
attempt set, so it can only rise, and a rising frontier shrinks the span and makes P *more*
infeasible. No further arm can reopen the window.

## Decision

**T3 ships gating on R alone. P is computed, reported per submission, and published as a
diagnostic, with no pass/fail role.** This is the only option that preserves the task's own
stated standard for a gate. The two alternatives are recorded, not chosen:

* **Gate P anyway, with weaker guarantees.** A gate at or just above 155 votes is reachable but
  sits at or below the current frontier, so the best observed agent already passes it. It would
  discriminate nothing while looking like a bar. Rejected: a gate that the frontier already
  clears is worse than no gate, because it misreports the task's difficulty.
* **Redefine P to shrink `U`.** The variance enters through the half-credit-on-disagreement rule,
  so a definition that pools replicates before voting, or scores expected yield rather than a
  committed count, would have a smaller `U`. This changes what the task measures and would
  invalidate the calibration, the ceiling and all 80 graded scores. It is a different task, and a
  defensible one; it is the owner's call, not a repair we can make inside this revision.

Keeping P as a published diagnostic costs nothing and keeps the distinctive part of the design
visible: the committed portfolio and the cross-replicate confirmation are still measured and
still reported, they simply do not gate. The number stays interpretable precisely because its
uncertainty is now documented rather than hidden inside a threshold.

## What this does not change

The R threshold is still **not adopted** by this document. It is admissible at the current
frontier and `tools/thresholds.py` returns 0.5153737715023545 there, but the value follows the
frontier, and the frontier is a measurement. Adoption waits on the last graded attempts and on
the §14 expert confirmation.
