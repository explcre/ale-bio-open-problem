# Lane UP · Seed variability and the T3 portfolio gate

**No P threshold clears both requested margins.** The measured §6 U[P] rose from **0.039999999999999994** on the original three seeds to **0.044** when applying the same rule to 32 seeds. The new lower bound is **188 votes** and the upper bound is **155 votes**. Both recorded U values reproduced exactly before the extension.

The measured **P seed SD** for the higher-scoring `margin` policy rose from **0.00923760** to **0.01601411**. Its estimated 95% bootstrap confidence interval is **[0.01176038, 0.01952294]**. Replicate disagreement determines U[P] in both seed sets.

**Recommendation.** Keep P as a reported outcome and defer a hard gate under the two-sided rule. Correct the label in §6 and decide explicitly how to handle replicate disagreement and within-run uncertainty before setting a cutoff. A seed-only calculation would permit a gate, but would omit both sources of uncertainty that independently block it here.

Scores, sample SDs and U values are measured on the frozen data. The frontier and ceiling are supplied measurements. Threshold bounds are calculations from measurements. Confidence intervals and bootstrap ranges are estimates. Seed IDs, counts in the analysis plan, code references and rule constants are fixed settings.

## Pipeline established before scoring

The calibration uses **both** `margin` and `target-only` on original seeds 0, 1 and 2. For each seed, `package/calibrate.py:20–54` runs validation and then fits one full-design model for both policies. In `package/solution/train.py:35–46`, each fit resets NumPy’s generator to the supplied seed and averages five bootstrap ridge fits. The fold fits are diagnostics and do not feed the full fit.

Each seed affects **fitting directly** and **portfolio selection indirectly**. The policies share residual predictions, hence R. They rank the fitted activity predictions differently and use deterministic tie-breaking and quota filling. Only the uniform diagnostic draws a random portfolio (`package/solution/predict.py:38–69`). R is the median line R² against replicate 2. P is the number of supporting votes divided by 250 (`package/tests/grade.py:103–115`).

### Reproduction criterion

The §6 protocol, step 3, and `package/calibrate.py:72–91` define U per metric as the largest of the following quantities, including both policies.

- Within-policy sample SD over seeds, using NumPy binary64 with `ddof=1`.
- Within-run bootstrap SD from the grader, which resets its own generator to 2026 for each metric. It resamples families for R and fixed portfolio slots within targets for P.
- Within-run replicate sensitivity, half the absolute difference between replicate scores.

The §6 step 3c table calls the maximum “seed uncertainty.” The reproduction check below separates the implemented U from its seed SD component.

## Reproduction check

**Exact match under the package definition.** I copied Lane S with `cp -a`, used CPU-only dry-run grading and refit seeds 0, 1 and 2. All six new scores including diagnostics, all three validation reports, both policies’ program scripts and the original model arrays matched. Passing the fresh runs through unmodified `calibrate.derive` gave exact binary64 equality for both U values and matched the archived stats and thresholds.

| Metric | Recorded U | Measured U from refits | Measured maximum seed SD | Term setting U |
|---|---:|---:|---:|---|
| R | 0.012473038852874357 | 0.012473038852874357 | 0.001524167811139332 | Family bootstrap, both policies, seed 2 |
| P | 0.039999999999999994 | 0.039999999999999994 | 0.009237604307034021 | Replicate sensitivity, target-only, seed 2 |

Neither value reproduces as an across-seed SD. The measured target-only seed 2 replicate yields were 0.136 and 0.216. Half the absolute difference is 0.039999999999999994 in binary64. I used exact equality of both package U values as the condition for extending the run. The across-seed SDs are reported separately.

## Method for the extension

After reproduction, I chose the full set of seeds 0–31 before starting the extension. Each seed uses the same design validation, full fit, policy artifacts, isolated inference, and dry-run scorer as the original runs. The training CLI and `calibrate.derive` fix the original seed roster. For extra seeds, `measure.py` calls the same underlying functions directly and `summarize.py` applies the §6 maximum to the larger roster. The frozen package calibration remains unchanged.

For the estimated 95% confidence intervals I use a percentile bootstrap with 200,000 draws from NumPy `default_rng(20261218)`. Each draw resamples 32 complete seed rows with replacement and recomputes each within-policy sample SD and the larger policy SD. I take linear 2.5th and 97.5th percentiles. Resampling paired rows preserves the shared model across policies. This estimates seed variability on fixed data. The grader’s separate within-run bootstrap uses 1,000 resamples and a fixed seed of 2026.

## Across-seed variability

| Metric | Measured SD, original 3 | Measured SD, all 32 | Estimated 95% CI for SD, all 32 | Original SD inside? | Recorded §6 U inside? |
|---|---:|---:|---:|:---:|:---:|
| R · both policies | 0.001524167811139332 | 0.0017686108194422132 | [0.00135949, 0.00209579] | yes | no |
| P · margin | 0.009237604307034021 | 0.01601410668452118 | [0.01176038, 0.01952294] | no | no |
| P · target-only | 0.008326663997864537 | 0.010994866837492553 | [0.00785350, 0.01336280] | yes | no |
| P · larger policy SD | 0.009237604307034021 | 0.01601410668452118 | [0.01180487, 0.01952294] | no | no |

The original R seed SD is inside its expanded interval. The original margin P seed SD is below its interval, so the first three seeds **understated** margin P variability. The original target-only P SD is inside its interval. Both recorded §6 values exceed all corresponding seed SD intervals. The original seeds are part of the expanded sample, so these are descriptive comparisons.

Margin has the larger measured P SD in both samples. The last row recomputes the larger SD within each bootstrap draw, allowing the winning policy to change. That is why its estimated lower limit differs slightly from the margin row.

## What sets §6 U

All entries in the table are measured maxima over the indicated seed set and both policies. The seed SD compares refits. Each bootstrap SD and replicate half-gap holds one fit fixed.

| Seeds | Metric | Max seed SD | Max grader bootstrap SD | Max replicate half-gap | U |
|---|:---:|---:|---:|---:|---:|
| 0–2 | R | 0.001524167811139332 | 0.012473038852874357 | 0.002292828008770925 | **0.012473038852874357** |
| 0–2 | P | 0.009237604307034021 | 0.0386512117814199 | 0.039999999999999994 | **0.039999999999999994** |
| 0–31 | R | 0.0017686108194422132 | 0.012994709815407665 | 0.0030280244415690216 | **0.012994709815407665** |
| 0–31 | P | 0.01601410668452118 | 0.0407298688706239 | 0.044 | **0.044** |

- **R** is set by the test-family bootstrap at seed 24 for both policies in the expanded set.
- **P** is set by target-only seed 22. Its measured replicate yields are 0.128 and 0.216, or 16 and 27 supporting votes out of 125. The sensitivity is 11/250 = 0.044. Among the 32 target-only runs, 15 have a gap of exactly 10 votes and one has a gap of 11.
- Omitting seed 22 leaves measured U[P] at 0.0407298688706239 from the margin seed 30 slot bootstrap. In fact, even the **smallest** measured margin bootstrap SD, 0.03550792605620346, exceeds the feasibility limit below.

Recomputing the whole §6 maximum on the same paired bootstrap draws gives estimated central 95% resampling ranges of **[0.01270881, 0.01299471]** for U[R] and **[0.040, 0.044]** for U[P]. These show how the observed maximum changes when seed rows repeat or drop out. They cannot bound unseen extremes and should not be interpreted as confidence intervals for a population maximum. The “Across-seed variability” table gives the confidence intervals for SD itself.

## Two-sided P feasibility

The measured frontier F = 0.620 and ceiling C = 0.7527014611846631 come from T3 §6 step 3c. I applied the requested inequalities `F + 3U ≤ T ≤ C − 3U` and checked every integer vote count. The 15% branch gives a calculated floor of 0.6399052191776995, below all three lower bounds here. Vote minima round up and maxima round down using unrounded inputs.

| Uncertainty used | Measured U or SD | T must be ≥ | T must be ≤ | Minimum votes | Maximum votes | Feasible grid window |
|---|---:|---:|---:|---:|---:|---|
| Original §6 U | 0.039999999999999994 | 0.740000000 | 0.632701461 | 185 | 158 | Empty |
| Expanded §6 U | 0.044 | 0.752000000 | 0.620701461 | 188 | 155 | Empty |
| Seed SD alone, hypothetical | 0.01601410668452118 | 0.668042320 | 0.704659141 | 168 | 176 | 0.672 to 0.704 |

The calculated continuous limit on U is (C − F)/6 = 0.022116910197443846. On the vote grid the largest feasible U is 0.021567153728221045, attained at 172 votes. The expanded U[P] is **1.99x** that continuous limit (0.044 / 0.022116910197443846 = 1.9894279809973312), and **2.04x** the largest grid-feasible value. Recomputed independently by `tools/thresholds.py`, which now applies the same geometry test.

**Why T3 calls 0.740 legal.** The package uses the comparator baseline B and requires T ≤ C on the upper side. T3 step 3c discusses replacing B with the frontier. Its calculation of 0.740 uses the original U and still checks T ≤ C. This lane also reserves 3U below C. Under that additional condition, both the original and expanded windows are empty.

**If the rule explicitly used seed SD alone**, the larger measured P SD would give a calculated window of 168–176 votes, or **0.672–0.704** in increments of 0.004. Upward rounding of the lower bound gives 0.672. Even using the estimated upper 95% endpoint for the larger policy SD gives 170–173 votes. These are hypothetical windows under a changed definition. The proposed 0.640 fails even the seed-only point estimate.

## Three main uncertainties

1. The seed SDs describe the two supplied comparators on a fixed test set. A solver near the frontier could have different variability.
2. The empirical maximum depends on the roster and number of runs. A single run sets the new maximum. Its removal still leaves the gate infeasible.
3. The frontier is the best observed result and the ceiling is a replicate-agreement proxy. The calculation holds both fixed. The seed bootstrap captures neither future frontier changes nor uncertainty in the ceiling.

## Measured scores

R is identical across policies at every seed. Each P was checked against the integer vote total. The first three rows are the fresh reproduction runs.

| Seed | Measured R, both policies | Measured margin P | Measured target-only P |
|---:|---:|---:|---:|
| 0 | 0.23256387110351728 | 0.400 | 0.172 |
| 1 | 0.2295493970481406 | 0.384 | 0.188 |
| 2 | 0.23144902696138547 | 0.400 | 0.176 |
| 3 | 0.23076343127186644 | 0.384 | 0.168 |
| 4 | 0.23170528028081588 | 0.384 | 0.172 |
| 5 | 0.2328379714628951 | 0.372 | 0.176 |
| 6 | 0.2322256593600256 | 0.352 | 0.184 |
| 7 | 0.23006176776680626 | 0.400 | 0.184 |
| 8 | 0.2319622963275691 | 0.412 | 0.168 |
| 9 | 0.23006197390215183 | 0.424 | 0.188 |
| 10 | 0.22986485932431672 | 0.376 | 0.172 |
| 11 | 0.23176887092370974 | 0.364 | 0.176 |
| 12 | 0.23372146576937297 | 0.384 | 0.196 |
| 13 | 0.23099099863822575 | 0.392 | 0.172 |
| 14 | 0.22844747153668804 | 0.404 | 0.176 |
| 15 | 0.2311007835502697 | 0.368 | 0.200 |
| 16 | 0.2336231493438342 | 0.388 | 0.184 |
| 17 | 0.23157347169721315 | 0.372 | 0.164 |
| 18 | 0.2318562543388109 | 0.384 | 0.180 |
| 19 | 0.22864408856631213 | 0.420 | 0.204 |
| 20 | 0.23260765331110134 | 0.396 | 0.168 |
| 21 | 0.22973568551417411 | 0.404 | 0.160 |
| 22 | 0.2279230164913758 | 0.392 | 0.172 |
| 23 | 0.22677512741219474 | 0.404 | 0.168 |
| 24 | 0.2334403828154244 | 0.376 | 0.180 |
| 25 | 0.2309729771960377 | 0.392 | 0.172 |
| 26 | 0.22933661783580628 | 0.388 | 0.168 |
| 27 | 0.22770477729406474 | 0.400 | 0.160 |
| 28 | 0.22960694728480918 | 0.404 | 0.192 |
| 29 | 0.22950557773016572 | 0.396 | 0.176 |
| 30 | 0.22968813689971357 | 0.408 | 0.172 |
| 31 | 0.23134408872031492 | 0.396 | 0.164 |

## Interval sensitivity check

As a secondary calculation, the chi-square intervals below use `(n−1)s²/σ²` with `n−1` degrees of freedom for each individual policy. Exact coverage requires independent normal scores. The P grid and the small original sample make this assumption uncertain. The paired bootstrap above is the primary analysis.

| Metric | Estimated 95% CI for SD, original 3 | Estimated 95% CI for SD, all 32 |
|---|---:|---:|
| R · both policies | [0.00079357, 0.00957899] | [0.00141790, 0.00235133] |
| P · margin | [0.00480964, 0.05805589] | [0.01283856, 0.02129043] |
| P · target-only | [0.00433535, 0.05233087] | [0.00881462, 0.01461745] |

## Audit trail

The original archive is in the Lane S copy under `package/private/calibration/`. The outer sandbox blocked the grader’s nested Bubblewrap startup on the first attempt. The CLI dry-run retry matched the archived margin seed 0 score byte for byte. The successful runs used the grader’s own offline isolation, with CPU only, one thread and scratch space under this lane.

The following commands from the lane directory specify the sequence. The driver passes `--dry-run` to the grader through `Key(dry_run=True)`. The extension verifies the original runs again before processing any further seeds.

```sh
export PATH="<conda-prefix>/bin:$PATH"
export CUDA_VISIBLE_DEVICES="" OMP_NUM_THREADS=1 OPENBLAS_NUM_THREADS=1 MKL_NUM_THREADS=1
export HOME="$PWD/scratch/home" TMPDIR="$PWD/scratch/tmp" XDG_CACHE_HOME="$PWD/scratch/cache"
export PYTHONDONTWRITEBYTECODE=1 PYTHONNOUSERSITE=1
python3 -B measure.py --dry-run
python3 -B measure.py --dry-run --extend-to 32
python3 -B summarize.py
python3 -B verify.py
```

[Per-run components](20261219_seed_components.tsv) include scores, vote counts, replicate yields, grader bootstrap SDs and half-gaps, and are published with this note. The reproduction run and the expanded statistics retain full precision; they stay with the measuring lane's working files and are not part of this release. The independent check uses exact vote-count variances, a second SD implementation and rational arithmetic for grid enumeration. All checks passed.
