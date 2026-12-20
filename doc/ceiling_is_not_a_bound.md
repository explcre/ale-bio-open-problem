# The cross-replicate ceiling bounds P but not R

**2026-12-19.** Lane N2 measured a reference arm scoring **above** the two-replicate score at all ten of
its shift levels (`20261219_laneN2_goldilocks_measured.md`). That is a general property, not a quirk of
population genetics: scoring replicate 1 against replicate 2 carries two draws of measurement noise,
while scoring a *smoothed prediction* against replicate 2 carries one. Cross-replicate agreement is
therefore a floor on achievable error, not a ceiling on achievable `R²`.

T3 reports a **cross-replicate oracle ceiling** for both of its metrics, so the finding had to be
checked against our own signature task before it could be left alone. The two halves come out
differently, and the difference is in how each metric is *defined*.

## R: the ceiling is a reference point, not a bound

§6 derives `C[R] = 0.7851577289332263` exactly as N2 describes — "grading R against replicate 2 alone
lets replicate 1 predict an independent measurement for `C[R]`". Replicate 1 is a single noisy
measurement standing in for a predictor. A solver that averages both design replicates, or that
regularises toward a smooth function of sequence, carries less noise into its prediction than
replicate 1 does, and **can in principle score above 0.7852**.

Consequences, in order of how much they matter:

1. **No verdict changes.** The threshold in force is `0.5153737715023545` and the window's upper
   endpoint is `ceiling − 3U = 0.7477386123746033`. The threshold sits far below it, so the
   reachability half of the admissibility test is satisfied with room to spare whether the true
   ceiling is 0.785 or higher. A ceiling that is understated can only make that endpoint *lower*,
   i.e. the published geometry is **more conservative than necessary**, never less.
2. **The fourth of "the four numbers" needs one honest word.** We publish `C[R]` as the ceiling, and a
   reader is entitled to take that as the most an agent could score. It is not. It is the score a
   *second independent measurement* achieves, which is the right reference point for "is this metric
   worth measuring at all" and the wrong one for "is this the maximum". An agent beating 0.7852 would
   not indicate a leak; it would indicate noise averaging.
3. **The best-agent gap is unchanged.** 0.4678 against 0.7852 is the gap we report; if the attainable
   maximum is higher, the gap is wider, not narrower.

## P: the ceiling is sound, because the noise is in the criterion

`C[P] = mean_t((c_t/a_t + c_t/b_t)/2) = 0.7527014611846631`, where `c_t` counts calls shared by both
replicates. P scores a **committed portfolio against repeat confirmation**: §6 requires at least 25
*repeat-confirmed* hits, so a call counts only when both replicates support it.

This is the disanalogy with N2. There, noise sat in the *target* and a predictor could average it
away. Here, noise sits in the **criterion**. No amount of smoothing lets a solver satisfy a
requirement that two physical replicates agree — the disagreement between replicates is the thing
being scored, and it is not a property of the prediction at all. `C[P]` is a genuine ceiling.

**So the P-half conclusion stands unchanged.** `U[P] = 0.044` against a feasibility limit of
`(0.7527014611846631 − 0.620)/6 = 0.022116910197443846` — over the limit by **1.99x**, the window is
empty, and no P threshold of any kind is admissible. That conclusion does not depend on the ceiling
being beatable, because for P it is not.

## What changes in the published documents

One clarifying sentence in §6 and §12 of both task documents, recording that `C[R]` is a reference
measurement rather than an attainable maximum while `C[P]` is a true bound. No number changes, no
threshold moves, and no conclusion is withdrawn.

## Why this is recorded rather than quietly fixed

The question was raised by one of our own kill lanes against our own headline table, and a reviewer
reading both documents would raise it too. Writing down that we checked it — and that it bites one
metric and not the other, for a stateable reason — is worth more than a silent edit.
