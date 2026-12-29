# Every published threshold in the maize family was too low, and root lodging does not survive the fix

**Date:** 2026-12-28
**Found by:** a grader-exam fixture built for a different purpose
**Result:** all four G2F thresholds were below their own separation bar; three recalibrate and
survive, **root lodging collapses from +4.05 U to +0.09 U and is retired**.

## 1. How it was found, which matters more than what was found

The fixture `hybrid_main_effect_fail` exists to test the *grading program*: the review protocol
asks for a well-formed submission that makes exactly one substantive mistake, and we had none.
The mistake chosen was the laziest legal one — predict each hybrid's mean within-environment
deviation, learned from the development table, with no genotype at all.

On root lodging that "mistake" scored **0.228477 against a declared frontier of 0.215375**.

The arm is not a loophole. The handout invites it, in as many words:

> `folds.tsv` … lists **exactly** the development environments that survive steps 1 to 5 … It is
> therefore **not** a partition of every environment you may train on: development environments
> outside `folds.tsv` are legitimate training data in every fold, and discarding them throws away
> records for nothing.

So the frontier was understated, and the threshold `t = F + max(0.15(C − F), 3U)` was computed
from the understated `F`. **A solver scoring between the published threshold and the correct one
would have passed a bar they had not cleared** — which is tracker row 1's kill, *"the pass
threshold is too low"*, in our own shipped work.

## 2. The defect is not "the cheap arm beats F". It is the composition.

This is the part that nearly hid it. On stalk, test weight and grain yield the cheap arm scores
*below* the declared frontier, and a first pass therefore cleared them:

| package | cheap arm alone | declared F | alone vs F |
|---|---:|---:|---|
| stalk lodging | 0.154028 | 0.176309 | −0.87 U |
| root lodging | **0.228477** | 0.215375 | **+0.40 U** |
| test weight | 0.400697 | 0.439767 | −1.71 U |
| grain yield | 0.255628 | 0.342545 | −3.83 U |

That comparison is the wrong one. The frontier is the best *composition*, and the cheap arm
carries information the genomic kernels do not — measured non-additive effects for hybrids the
development years tested. Composed with the kernel arms it raises `F` on **all four**:

| package | declared t | corrected t | too low by | margin before → after |
|---|---:|---:|---:|---|
| stalk lodging | 0.2532 | **0.2883** | 0.0351 | +11.82 → **+7.38 U** |
| root lodging | 0.3125 | **0.3924** | 0.0799 | +4.05 → **+0.09 U** |
| test weight | 0.5082 | **0.5346** | 0.0264 | +7.54 → **+5.32 U** |
| grain yield | 0.4107 | **0.4212** | 0.0105 | +8.76 → **+8.01 U** |

**Generalisation worth keeping: screening the cheapest legal arm *alone* does not establish a
frontier.** It must be composed with every other arm, because a weak arm that is weakly correlated
with the strong one still moves the maximum. Three of these four tasks passed the alone-test and
failed the composition-test.

## 3. Why root dies and the other three live

`U` is bootstrapped on whichever predictor is the frontier, so folding in the cheap arm changes
`U` as well as `F`. On root it changes it a lot — from 0.0324 to 0.0479 — and the admissibility
condition `F ≤ C − 6U` is six times more sensitive to `U` than to `F`.

Per-environment behaviour explains it:

| arm | mean r per environment | SD | negative in |
|---|---:|---:|---:|
| cheap hybrid lookup | +0.176 | 0.214 | **14 of 55** |
| genomic multikernel | +0.224 | 0.182 | 7 of 55 |

Root lodging is zero-inflated: many environments record almost no lodging, so the lookup is noise
there. The arm is both weaker on average *and* far more erratic, and the erratic part is exactly
what a whole-environment bootstrap measures. Scored alone it already fails outright, at
**−0.32 U**.

With `C = 0.5407` the admissibility budget is `6U = 0.288` — **more than half the ceiling**. Root
lodging is too noisy a quantity for its own reliability, and no choice of frontier fixes that.

A margin of +0.09 U is not a margin. The bootstrap SD of 500 whole-environment resamples over 57
environments carries a relative standard error near 9%, so at `U + 1 SE` the task is inadmissible
outright. **Root lodging is retired**, by the same rule that retired six other traits from this
release: `cheap ÷ F = 1.06 > 1.0`.

## 4. What was changed

`tools/g2f/lane.py` gains `hybrid_table` and `hybrid_arm`, defined **once** so that the
calibration run, the builder and the fixtures cannot drift — the builder reconciles `F` to 1e-12.
It reproduces the independent `trait.tsv` parse that found the defect to within 1.8e-15 on all
three surviving packages. The shared reference program and `reproduce.py` carry the term, and the
reference artifact now ships the lookup, so the reference still reproduces `F` and still fails the
threshold by design.

## 5. What this says about the review protocol

The defect was found by writing a fixture the protocol asks for (*"考判卷程序：…只错一步的"* — a
submission wrong in exactly one step) and we had skipped. It was not found by reading the
documents, by `release_parity.py`, by the markdown validator, or by the six-spec admissibility
check — all of which passed, before and after, because all of them check that the numbers are
*consistent*, not that `F` is *maximal*.

**A frontier is the one quantity in the four numbers that no internal check can validate.**
Everything else is arithmetic on measurements; `F` is a claim that no legal arm does better, and
only an adversary who tries to beat it can test it. Budget one.
