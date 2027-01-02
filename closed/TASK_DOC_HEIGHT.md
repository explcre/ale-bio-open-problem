# Untested-hybrid plant-height prediction across a ten-year maize field network

**Slug** `biology_untested_hybrid_plant_height_maize_field_network`
**Track** biology · closed · compute tier C0 (CPU only)
**Package** `packages/height` · **Handout** `height_solver_package.zip`

**In one sentence.** Given ten years of public maize field trials, an agent must rank the plant
height of hybrids inside fields where neither the hybrid nor the field has ever been measured —
scored only on crosses that appear nowhere in the development data it is given.

**Research question.** Can an agent predict the field performance of a cross that has never been
grown, from genotype and environment alone, when the lookup table that makes this trait look easy has
been removed by construction?

| | value | what it is |
|---|---|---|
| **B** | 0.0000 | the lazy null: predict a constant. Zero by construction after within-environment centring |
| **F** | **0.4406** | off-the-shelf frontier: the best composition of standard arms, measured not estimated |
| **T** | **0.4771** | the published threshold, `F + 3U` rounded to four decimals |
| **C** | **0.6435** | two-replicate Spearman–Brown reliability of the measurement itself |
| **U** | **0.0122** | sd of the frontier over 500 resamples of whole withheld environments |

Admissibility `F ≤ C − 6U` holds with a margin of **+10.66 U**, the widest in this family
(stalk +7.38 U, twt +5.32 U, yield +8.01 U, escape +1.46 U).

---

## 1. Problem

A breeding programme's real question is not "how does this hybrid do in fields where we have grown
it", but "how will a cross we have never planted do in a field we have never planted it in". The
first question is a lookup. The second is the one that costs money to get wrong.

Plant height is among the most heritable traits in maize, which is exactly why it is a trap. **This
task was retired from this data release on 2026-12-23** because a hybrid's own mean deviation —
computed from the development years with no genotype at all, by a single group-by — reached **93 % of
the measurement's own reliability.** The trait was not being predicted; it was being remembered.

The repair is not a harder model but a different scored set. **Every unit scored here names a hybrid
that appears nowhere in the development table the solver is handed.** On those units the hybrid lookup
is not merely weak, it is *identically zero*, and `build.py` asserts that on all 6,112 of them rather
than assuming it. What remains is the question the lookup was hiding.

What replaces the lookup is **general combining ability**: each parent's own mean deviation, averaged
over the cross's two parents. Every scored hybrid shares at least one parent with the development
years, and 69 share both — so the arm is live, and it was fitted *before* the frontier was declared
rather than discovered after. That ordering is the standing lesson of
[`findings/20261228_every_published_threshold_was_too_low.md`](findings/20261228_every_published_threshold_was_too_low.md),
where four thresholds in this family were published too low precisely because a cheap arm the handout
invites had been left out of `F`.

## 2. Practical validity

The decision this mirrors is the one a maize programme makes every season: which untested single
crosses to advance. Published work on untested-cross schemes reports that when **neither** parent has
been tested, genomic accuracies can go negative (Godoy dos Santos et al. 2026, *G3* 16(9):jkag163). No
scored unit here is in that case, and the document says so rather than leaving it implied — the task
is the *tested-parents* regime, which is the regime a programme actually operates in.

The environment side is equally real: 45 withheld environments across 2021–2023, none of which appear
in the development table, each with soil and weather covariates but no trait measurements.

## 3. Classification and limits

- **Closed task.** One frozen split, one metric, one threshold, offline grading of a submitted program.
- **Compute tier C0.** CPU only. 900 seconds and 4 cores for one grading, 32 GiB memory, 2 GiB
  submission cap. Well inside the closed-task ceiling of 8 GPU-hours, which this task does not
  approach because it uses no GPU at all.
- **No foundation-model training.** Not permitted and not needed.
- **Allowed libraries** `numpy`, `scipy`, `sklearn`, `joblib`, `threadpoolctl`.

## 3a. Acceptance screen

Every arm below was refit from the release by `build.py`, which **stops unless each reproduces this
document to four decimals** and unless F, C and U equal `spec.py`'s unrounded values to 1e-12.

| arm | score |
|---|---|
| linear kernel | 0.1519 |
| Gaussian kernel, bandwidth 0.5 | 0.3831 |
| Gaussian kernel, bandwidth 1.0 | 0.3289 |
| Gaussian kernel, bandwidth 2.0 | 0.3803 |
| parent mean (general combining ability) | 0.3756 |
| multi-kernel | 0.3446 |
| **hybrid mean (the retired lookup)** | **identically zero on every scored unit** |

Best compositions, which is where `F` comes from:

| composition | score |
|---|---|
| **g05 + parent_mean** | **0.440600 ← F** |
| g05 + g20 + parent_mean | 0.437349 |
| g20 + parent_mean | 0.433973 |

`F/C = 0.6847`, so the frontier reaches roughly two thirds of what the measurement itself supports and
a third of the span is unclaimed.

**Threshold arithmetic.** `T = F + max(0.15 × (C − F), 3U)`. Here `0.15 × (C − F) = 0.0304` and
`3U = 0.0365`, so **3U binds**. The exact threshold is `0.47712640412724694`; the published value
**`t = 0.4771`** is that rounded to four decimals, landing 2.6e-5 **below** exact. The grader gates on
the published number. `tools/alepkg/spec.py` and `tests/grade.py` both allow a 1.1e-4 tolerance on the
`T ≥ F + 3U` clause for this reason.

## 4. Task statement

Predict `Plant_Height_cm` for each unit in `candidates.tsv`, as a ranking within each environment.

You are scored on **6,112** units — the scored unit count — across **45** environments — the scored
environment count — covering 359 distinct hybrids. **Every hybrid you are scored on is one that does
not appear anywhere in `trait.tsv`.** You can verify that yourself, and you should.

Your submission is a program directory containing `predict.py`. It is run offline, with no network,
on inputs it has not seen. It may ship fitted parameters. It may **not** ship a table of measured
trait values for any environment.

Pass when your pooled within-environment Pearson correlation is at least `t = 0.4771`.

## 5. Inputs and tools

Nine files under `app/input/`:

| file | what it is |
|---|---|
| `trait.tsv` | one row per plot for the development years, through 2020 — 189 environments, 24,979 units, the ten measured traits including the graded trait column `Plant_Height_cm` |
| `genotype.tsv` | 2,425 markers, coded as **allele frequencies in {0, 0.5, 1}** — not {0, 1, 2} dosages; a VanRaden `2p` centring written for dosages is wrong by a factor of two |
| `meta.tsv`, `soil.tsv`, `ec.tsv` | environment metadata, soil, and weather-derived environmental covariates |
| `folds.tsv` | five folds over the 149 development environments that survive the build's steps 1–5 |
| `candidates.tsv` | the withheld batch's unit table, so you can validate locally |
| `check.py` | the shared scorer, so your local metric is the graded metric |
| `task.json` | the graded trait, metric, threshold and counts |

`folds.tsv` partitions **development** environments and has nothing to do with the scored set. Its
rule is frozen in `tools/g2f/lane.py:folds` — order development environments by a salted SHA-256 of
the name, deal round-robin into five folds — and depends on nothing but the environment names.

**Local folds will overstate your graded score.** The folds share hybrids with the development data;
the scored set shares none. This warning is load-bearing.

## 6. Rubric and grading

- **Metric** pooled within-environment Pearson r: `pearsonr(p, y_c)` over the scored units, with `y_c`
  centred within environment.
- **Pass** `S ≥ 0.4771`.
- **Reward** `(S − B) / (T − B)`, clipped to [0, 1], with `B = 0`.
- **Centring follows the scored set.** `y_c`, `r1_c` and `r2_c` are re-centred over the units that
  survive the restriction, so the null stays zero by construction and the ceiling is measured on the
  same rows that are graded. The three unrestricted tasks on this release do not re-centre, because
  for them the scored set *is* the environment. **This task's ceiling is therefore not comparable with
  theirs**, and this sentence is the disclosure.

Diagnostics recorded but not gated: per-environment median r (D1), Spearman (D2), environment-constant
variance share (D3), answer audit (D4).

## 7. Reference solution

The organizers' own frontier arm — `g05 + parent_mean` — graded by `tests/grade.py` on the frozen
split, 2027-01-01:

| | value |
|---|---|
| graded score S | `0.43933097601238713` |
| standard error | `0.011991383609231552` |
| margin against t | −0.037769 = **−3.102 U** |
| per-environment median r | 0.4590 |
| environments with r > 0 | 44 of 45 |
| Spearman (D2) | 0.3940 |
| environment-constant variance share (D3) | 0.0042 |
| pass | **0** |

**It does not pass, by construction** — the threshold is `F + 3U`, so the arm the task is calibrated
against must land about three standard errors short of it. A reference that passed would mean the task
was reachable by off-the-shelf method, which is the one thing it is designed not to be.

Two honest notes. `S` reproduces `F` to **1.3e-3** (0.10 U), not to machine precision, because the
shipped reference is a fitted `model.npz` evaluated by the grader rather than the builder's in-memory
refit; the sibling tasks' references reproduce theirs to 1e-10 because they refit. The margin is
−3.102 U rather than exactly −3 U for the same reason. Both are well inside `U`.

**D3 = 0.0042** is an order of magnitude below the siblings' 0.12–0.14. Almost none of this task's
score can be obtained by guessing an environment's mean — which is what restricting the scored set to
unseen hybrids was for, and is the clearest single piece of evidence that the restriction worked.

## 8. Shortcuts and how they are blocked

| shortcut | why it fails here |
|---|---|
| **hybrid mean lookup** — the arm that retired this trait | identically zero on every scored unit, by construction; `build.py` asserts it on all 6,112 |
| guessing the environment mean | removed by within-environment centring; D3 = 0.0042 confirms it empirically |
| shipping measured trait values | forbidden by section 4 and checked by the submission audit |
| reading the withheld labels | not present in the handout; no path reaches the organizer's sources at grading time |
| network lookup of the public release | grading is offline; DNS, raw TCP and HTTPS all fail in the sandbox |

A per-parent or per-hybrid mean deviation is **pooled across environments and reproduces none of
them**, so it is a fitted parameter and may be shipped. `instruction.md` says so in as many words. The
hybrid lookup is useless here in any case.

**The exclusion is defined by absence from the shipped `trait.tsv`, not from the builder's training
rows.** Those are narrowed to genotyped hybrids in covariate-complete environments, and building the
exclusion from them would leave a hybrid scoreable that a solver can look up. That mistake was made
once, on 2026-12-27, and it understated the very arm the restriction exists to remove.

## 9. Grader checks

Shape and eligibility items A1–A5 and B1–B3, diagnostics D1–D4. On the 2027-01-01 reference run
**every item returned true** and `audit_verified` was true.

Release grading is **blocked** until the section 14 expert sign-off is recorded; the reference run
above used `--dry-run`, which permits provisional calibration and is marked as such in the record.

## 10. Other

- **Integrity.** `private/manifest.json` carries a sha256 per file, 26 entries; `private/trusted.sha256`
  is the digest of that manifest: `e336b3bcbf82f30afc04c28ea038ba3011dd30ca37b36f7845e8c862fb2fbd9b`.
- **Replicate structure.** Plot counts per replicate index: 1 → 84,573; 2 → 84,371; 3 → 4,624;
  4 → 392. The ceiling uses the two-replicate Spearman–Brown reliability, `r_rep = 0.4743778498352308`.
- **Markers.** 2,425 shipped, 2,302 used after the build's filters.

## 11. Glossary

**General combining ability** — a parent's average contribution to its offspring's performance,
estimated here as that parent's mean within-environment deviation. **Within-environment centring** —
subtracting each environment's mean from its units, so that no part of the score can come from ranking
environments against each other. **Spearman–Brown** — the formula relating the reliability of a mean of
`k` measurements to the reliability of one.

## 12. Unverified

1. **No agent has attempted this handout.** The task is calibrated and graded against the reference
   arm only. Until an independent agent runs it, "solvable" rests on the frontier reaching 0.4406
   against a ceiling of 0.6435, not on a demonstration.
2. **No published figure is directly comparable to this frontier.** The nearest plant-height result for
   an untested-cross scheme is Kadam et al. 2016 (*G3* 6(11):3443–3453, accuracy 0.53–0.91), but that is
   `r` divided by the square root of entry-mean heritability, computed against **across-environment
   BLUPs** — inflated on both counts relative to a within-environment correlation against a
   two-replicate mean. Recorded as an open comparison, not quoted as corroboration.
3. **The ceiling is not comparable with the sibling tasks'**, because this task re-centres over the
   restricted scored set and they do not. Stated in section 6; repeated here because a reader
   comparing the four tasks' C values would otherwise be misled.
4. **Section 14 is unsigned**, so no release grading has occurred.

## 13. Readiness

Built, calibrated, and verified: 26 of 26 files match the frozen manifest; every arm in section 3a
reproduces to four decimals; the hybrid lookup is asserted identically zero on all 6,112 scored units;
the parent arm is non-zero on all 6,112; the reference grades at −3.102 U with `pass` 0 and every item
true. `tools/task_doc_parity.py` checks this document and the package README against `spec.py`.

**Not ready for release grading** until section 14 is signed.

## 14. Expert confirmation

None received. `expert_signoff: false` in `private/calibration.json`. Release grading is blocked until
it is recorded.

## Sources

Genomes to Fields public release, 2014–2023, as downloaded 2026-12-23. Digests in
`packages/height/README.md`.

- Godoy dos Santos et al. 2026, *G3* 16(9):jkag163 — untested single crosses; negative accuracies when
  neither parent is tested.
- Kadam et al. 2016, *G3* 6(11):3443–3453 — plant height under an untested-cross scheme; see §12.2 for
  why it is not comparable.
