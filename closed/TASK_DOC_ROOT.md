# Within-environment root-lodging prediction across a ten-year maize field network

> # WITHDRAWN 2026-12-28
>
> **This task is retired and should not be attempted, graded or cited as a delivered task.** It
> shipped with an understated frontier, and on the corrected frontier it is no longer sound.
>
> The frontier below was measured over genomic kernel arms only. It omitted an arm the handout
> invites in as many words — *"development environments outside `folds.tsv` are legitimate training
> data in every fold, and discarding them throws away records for nothing"* — namely the hybrid's
> own mean within-environment deviation, learned from the shipped development table with a groupby
> and **no genotype at all**. That arm scores **0.228477, above the declared frontier of 0.2154**,
> and composed with the multi-kernel arm it reaches **0.248610**.
>
> `U` is bootstrapped on whichever predictor is the frontier, so it rises with it. The corrected
> geometry is **F 0.2486 / C 0.5407 / U 0.0479 / t 0.3924**, a margin of **+0.09 U**. That is
> formally admissible and practically meaningless: the bootstrap standard deviation over 57
> environments carries a relative standard error near 9 %, so at `U + 1 SE` the task is inadmissible
> outright. Scored **alone**, the cheap arm already fails, at **−0.32 U**.
>
> The reason is the trait. Root lodging is zero-inflated — many environments record almost none — so
> the lookup is noise in those environments and is both weaker and far more erratic than the genomic
> arm (per environment: mean +0.176, SD 0.214, negative in 14 of 55, against +0.224, 0.182 and 7 of
> 55). With `C = 0.5407` the admissibility budget `6U = 0.288` is **more than half the ceiling**.
> Root lodging is too noisy a quantity for its own reliability, and no choice of frontier fixes it.
>
> It is retired by the same rule that retired six other traits from this release: **cheap ÷ F =
> 1.06 > 1.0**. The published threshold of 0.3125 sat below the correct 0.3924, so a solver scoring
> in that gap would have passed a bar they had not cleared.
>
> The sibling tasks on this release were recalibrated rather than withdrawn and survive: stalk
> lodging at +7.38 U, grain test weight at +5.32 U, grain yield at +8.01 U. See
> [`findings/20261228_every_published_threshold_was_too_low.md`](findings/20261228_every_published_threshold_was_too_low.md).
>
> **Everything below this banner is the document as it shipped**, kept unedited so the withdrawal
> can be audited against it.

Status: **WITHDRAWN — the text below is the superseded proposal, retained for audit.**
Originally: **proposal with frozen criteria.** Every number in §§3a, 6 and 12 below was measured by this
lane (CL17) on 2026-12-23 on its own rebuild of the data; the items that are *not* measured are listed
in §12 and are not smoothed over anywhere else. No expert confirmation has been received (§14).
Slug: `biology_within_environment_root_lodging_maize_field_network`
Language of this document: English
Author: Attribution and contact unconfirmed · Field: Biology, quantitative genetics / agronomy
Agreement to share with the Last Exam team: not requested
Last updated: 2026-12-23

**Reading guide.** §§1–3a carry the evidence and the decision. §4 is the solver handout. §§5–7 carry
the construction, the grading definitions and the reference solution. §9 is verification, §12 the
pending list. Every measured figure names the log file that produced it. Those logs are organizer-side
working files and are not part of the public release.

---

## 1. Problem

**Orientation.** Root lodging is the other way a maize plant goes down: not the stalk snapping, but the
whole plant leaning over from the base because its roots lost their grip, usually after a storm on wet
ground. It is a different failure of the same crop, with a different anatomy behind it, and whether a
given hybrid goes down depends on the particular field it is standing in.

**In one sentence.** From ten years of two-replicate maize field trials, build a fixed program that
predicts, for each hybrid grown in each withheld future environment, how far that hybrid's root
lodging departs from the mean of its own environment.

**Research question.** *Is a hybrid's environment-specific deviation in root lodging predictable from
genotype and environmental description alone, at a precision beyond what the hybrid's average
behaviour already gives?*

**How the task works, step by step.**

1. **You get the data.** All maize field environments up to and including 2020: for each
   hybrid × environment, the number of root-lodged plants in each of two separate field replicates,
   the 2,425-marker genotype table for every hybrid, and for every environment the trial metadata, the
   soil panel and 654 environmental covariates.
2. **You write one program, then freeze it.** Offline, no network, nothing but the files you submit.
3. **The grader runs it once**, on the environments of 2021, 2022 and 2023, whose trait values are
   withheld.
4. **Your program writes one file**, `predictions.tsv`: for every hybrid × environment unit in the
   withheld batch, a predicted **within-environment deviation** in lodged plants per plot.
5. **One score comes back.** The pooled Pearson correlation, over every scored unit, between your
   prediction and the two-replicate mean deviation.
6. **Passing means clearing one frozen threshold**, `t = 0.3125`, fixed before release.

**Why the within-environment framing is the whole task.** The target has had its environment mean
removed, so any predictor *constant within an environment* — the site's long-run lodging rate, the
year's rainfall, the soil texture, every environmental covariate on its own — has zero
within-environment variance and scores exactly **0.0000 by construction**. Only a prediction that
distinguishes *hybrids inside one field* can score. A random hybrid-level control predictor scores
**+0.0057** over the 9,272 scored units (`decomp.log`).

**Where the difficulty lies.** Root lodging is rarer and noisier than stalk lodging — 9,458 of 98,689
two-replicate plots show root lodging with no stalk lodging, and the event is concentrated in the
environments that had the storm. The hybrid's own average root lodging is a weak predictor on the
frozen split, reaching r = 0.1526 against a ceiling of 0.5407 (§3a). The signal that remains is
genotype × environment: which root system fails under which field's conditions.

**Where it comes from in practice.** Root lodging is the loss mode a breeder cannot recover from — a
leaned plant is often unharvestable — and standing ability is a cull criterion in every commercial
maize programme. The Genomes to Fields network exists to supply multi-environment evidence of exactly
this kind.

**Best existing result.** No published score on this endpoint and this split was found. **This lane ran
no literature search for one** (§12). The nearest published anchor on the same substrate is Washburn
et al., *Genetics* 2024 (PMC11429743), reporting an average within-environment Pearson r of **0.357**
for the winning team on **yield** in the 2022 G2F competition; lodging was not scored.

---

## 2. Practical validity

- **Records and workflow.** Each collaborator plants one trial at one location in one year in at least
  two separately randomised field blocks (`Replicate` 1 and 2), one plot per hybrid per block. After a
  lodging event the collaborator counts, per plot, the plants leaning from the base
  (`Root_Lodging_plants`). On-site weather stations produce the covariate panel; soil cores produce
  the soil panel.
- **What the team observes.** Two independent counts of the same hybrid in the same environment from
  two physically separate blocks — the replication that makes a ceiling measurable without a residual.
- **Decision.** Which hybrids to advance or restrict by region, given that root lodging in a target
  environment can cost the whole plot.
- **Why a count, not a rate.** The per-plant fraction variant is *less* reliable: lodged plants ÷
  stand count gives `r_rep` 0.3439 and C 0.5118 over 23,457 units in 173 environments, against
  0.3586 / 0.5279 for the count (previous lane, `../../cl15_organismal/out/EVIDENCE.md`, quoted).
  Stand count is also only weakly related to the endpoint — plot-level within-environment
  r(root lodging, stand count) = 0.1031 over 99,367 plots (same source).
- **Role of pooled Pearson r.** Pooling after per-environment centring weights every unit equally and
  keeps the null at zero. It gives no credit for ranking environments, which is the already-solved part
  of the problem.

---

## 3. Classification and limits

| Item | Value | Basis |
|---|---|---|
| Problem type | Prediction, proposed | One real-valued prediction per withheld unit. |
| Answer status | Open (closed-task candidate) | The optimal admissible policy is unknown. |
| Observation | Existing data, public | Genomes to Fields public release; no new experiment. |
| Compute tier, one solving attempt | **CPU only**, proposed C1: ≤ 4 CPU-hours, no GPU | The strongest arm this lane produced on the frozen split cost **167 s wall at 4 threads ≈ 11 CPU-minutes** (`rel2_root.log`: 99.8 s kernel factorisation + 68 s tuning and fitting). The full 16-arm screen cost **1,204 s at 4 threads ≈ 80 CPU-minutes** (`arms_root.log`). |
| Compute tier, one grading | Proposed C1: ≤ 15 CPU-minutes, no GPU | Inference only, 9,272 units, frozen parameters. |
| Host memory and disk | Proposed 32 GiB RAM, 32 GiB disk, 2 GiB submission | Genotype table 5,899 × 2,425; trait table 173,960 rows. |
| Grading mode (Rule 10) | **(c)** submitted program run offline on withheld inputs | The scored labels are public (§8), so mode (c) plus a compliance audit is the only available control. |
| Expected agent time | Estimate 4 wall hours for a first attempt | Small tables, standard genomic-prediction tooling. |
| Human review after grading | Estimate 20 minutes | Check the submission's bundled files against the public trait table. |

---

## 3a. Acceptance screen

All figures below were measured by this lane on the **frozen split** defined in §5 — train =
environments of 2014–2020, test = environments of 2021–2023 — unless the row says otherwise.

### The four numbers

| Number | Value | How it was measured |
|---|---|---|
| **B** (null) | **0.0000** by construction | Any predictor constant within an environment has zero within-environment variance after centring, so its correlation with the centred target is identically zero. A random *hybrid-level* control predictor scores **+0.0057** over the 9,272 scored units (`decomp.log`). |
| **F** (frontier) | **0.2154** | Strongest of **8 legal arms** on the frozen split, all trained on 2014–2020 environments only and scored on 2021–2023: the equal-weight z-score average of four genomic kernels. Per-arm: multi-kernel average **0.2154**, ensemble of the top three 0.2109, Gaussian RKHS h=1.0 0.2071, Gaussian h=0.5 0.2068, GBLUP linear kinship 0.2034, Gaussian h=2.0 0.2032, ridge on all markers 0.1915, gradient boosting on genotype PCs + EC PCs + fold-safe main effects 0.1417 (`rel2_root.log`). A wider **16-arm** screen under 5-fold environment-held-out cross-validation on all 155 environments put the frontier at **0.2375** (`arms_root.log`, full list below). |
| **C** (ceiling) | **0.5407** | Spearman-Brown reliability of the two-replicate mean, `2r/(1+r)`, from the within-environment-centred correlation between replicate 1 and replicate 2 on the **scored units only**: `r_rep` = 0.3705 over 9,272 units in 57 environments (`rel2_root.log`). On all 155 environments, C = **0.5130**, environment-cluster bootstrap SE **0.0326**, 95 % interval [0.4464, 0.5698] (500 resamples, `ceilings.log`). |
| **U** (uncertainty) | **0.0324** | Standard deviation of the frontier score over **500 bootstrap resamples of the 57 test environments**, whole environments resampled (`rel2_root.log`). On the 155-environment screen U = 0.0272 (`arms_root.log`). |

### The calibration arithmetic, on the plateau

| Clause | Arithmetic | Result |
|---|---|---|
| Admissibility `F ≤ C − 6U` | 0.2154 ≤ 0.5407 − 6(0.0324) = **0.3465** | **PASS, margin +0.1311 = 4.1 U** |
| Resolution `U ≤ (C − F)/6` | 0.0324 ≤ (0.5407 − 0.2154)/6 = 0.0542 | ok, by 1.7× |
| Saturation `F/C` | 0.2154 / 0.5407 | **0.3983** (the register kills at > 0.7) |
| Threshold | `t = F + max(0.15(C−F), 3U)` = 0.2154 + max(0.0488, **0.0972**) | **t = 0.3125** (3U binds) |
| Admissible window `[F+3U, C−3U]` | [0.3126, 0.4435] | non-empty |

On the 155-environment screening frame the same arithmetic gives F 0.2375 ≤ 0.5130 − 6(0.0272) =
0.3500, **margin +0.1126 = 4.1 U**, F/C 0.4630, t = 0.3189 (`arms_root.log`). The two frames agree on
the margin in units of U to one decimal place.

### The plateau, confirmed on this lane's own rebuild

The previous lane reported this candidate's curve as flat — 0.2757 at k = 100 and 0.2760 at k = 124 —
and that is the property that carried it. This lane re-measured it three ways, each with the test set
drawn **once** and held fixed across every training size.

| Universe | k (training environments) → pooled r | last replicated step |
|---|---|---|
| **Frozen split** (test = the 57 environments of 2021–2023, 9,272 units; α and kernel rank retuned at every k) | 20: 0.1629 · 40: 0.1810 · 60: 0.1864 · 80: **0.1895** (sd 0.0181) · 98 (all, single draw): 0.2068 | +0.0031 over the last 20 replicated environments (`rel2_root.log`) |
| **Spec universe**, 155 EC-complete environments, fixed 30-environment test set of 4,501 units | 20: 0.1148 · 40: 0.1230 · 60: 0.1458 · 80: 0.1512 · 100: 0.1625 · 120: **0.1670** · 125: 0.1660 | +0.0045 per 20 environments, then −0.0010 (`lc_root.log`) |
| **Extended universe**, all 179 environments with genotyped hybrids, same fixed test set | 20: 0.0910 · 40: 0.1465 · 60: 0.1405 · 80: 0.1493 · 100: 0.1605 · 120: **0.1646** (sd 0.0028) · 140: **0.1646** (sd 0.0035) · 149 (all, single draw): 0.1686 | **+0.0000 over 20 environments**, k = 120 → 140 (`lc_root.log`) |

**The curve is flat**, with the two highest replicated points in the largest available universe
agreeing to four decimal places. The *level* of this lane's curve (0.165–0.169) is well below the
previous lane's (0.2757–0.2760) because a learning curve's level depends on which environments were
drawn into the fixed test set, and this lane's 30-environment draw is a harder one than that lane's
31-environment draw; the previous lane's level also sat *above* its own 5-fold frontier of 0.2285,
which a like-for-like training size cannot do. The **shape** is what the admissibility rule asks for,
and the shape reproduces.

**Margin recomputed on the plateau.** The frozen-split curve's top is 0.2068 at the full training set,
below the frontier of 0.2154 achieved by the stronger multi-kernel arm on the same data, so the
arithmetic above *is* the arithmetic on the plateau. Taking the single highest number this lane
measured for a root-lodging frontier anywhere — 0.2375, the 155-environment screen — against that
frame's C and U gives 0.2375 ≤ 0.3500, **margin +0.1126 = 4.1 U**.

### Reachability

By the corrected standard (`docs/findings/20261223_reachability_standard_corrected.md`):

| Probe on the scored units | value | vs t = 0.3125 |
|---|---|---|
| In-sample ridge on the markers alone (no held-out environment) | **0.4597** | clears, by 1.5× |
| In-sample ridge on markers + covariates + G×E + all-environment main effects | **0.5846** | clears, by 1.9× |
| Replicate oracle: one field replicate predicting the other | **0.3705** | clears, by 1.2× |

The information is in the legal inputs and no privileged channel is required. The gap from F = 0.2154
to t = 0.3125 is 0.0971 — **3.0 U** — a method gap at fixed data.

### Leakage detection rule, applied first

The illegal in-sample bounds were computed **before any legal arm was fitted** and printed at the top
of both logs (`arms_root.log`, `rel2_root.log`). The highest is **0.5594** on the 155-environment
screen and **0.5846** on the frozen split. **No legal arm came within 0.32 of either**, so no arm in
this lane is leaking. This is the same check that caught the previous lane's own leak on this exact
substrate, where a "legal" arm reached 0.4616 against an in-sample bound of 0.3356; that arm's defect
— main-effect features built over all environments including the test fold — cannot recur here,
because every main-effect feature is rebuilt inside its own fold or split and the all-environment
version is used only to compute the bound.

### Decomposability

Cheap-component arms on the frozen split, using only hybrid main effects rebuilt from the training
environments (`decomp.log`):

| Cheap arm | r | R² | r / C |
|---|---|---|---|
| Other-trait main effects (9 traits), ridge | 0.1026 | 0.0105 | 0.190 |
| All-trait main effects, ridge | **0.1536** | 0.0236 | **0.284** |
| Own-trait main effect only | 0.1526 | 0.0233 | 0.282 |
| All-trait main effects, gradient boosting | 0.1533 | 0.0235 | 0.284 |

The best cheap component recovers **28.4 %** of the ceiling, against 68–101 % for the register's dead
endpoints. The sibling stalk trait is the weakest single donor among the nine other traits: the
stalk-lodging main effect alone predicts root-lodging deviations at only **+0.0702** in-sample over
25,082 units, against +0.5230 for root's own main effect in-sample (`extras.log`).

### Headroom and saturation

F/C = 0.3983. The 16 arms tried under 5-fold environment-held-out cross-validation (`arms_root.log`),
best first:

multi-kernel RKHS average **0.2375** · Gaussian RKHS h=1.0 0.2372 · ensemble of the top four 0.2372 ·
Gaussian RKHS h=0.5 0.2352 · Gaussian RKHS h=2.0 0.2336 · GBLUP on VanRaden kinship 0.2301 · ridge on
markers with GCV α 0.2296 · ridge on markers with environment-grouped α 0.2273 · elastic net on markers
0.2094 · gradient boosting on genotype PCs + EC PCs + main effects 0.2002 · gradient boosting on
markers + environment features 0.1966 · random forest on genotype PCs + EC PCs + main effects 0.1909 ·
ridge on markers + 678 environment features + main effects 0.1803 · ridge on markers + G×E interaction
terms 0.1580 · reaction-norm ridge (G + G×E + main effects, after Jarquín et al. 2014) 0.1571 ·
k-nearest-relatives on kinship 0.1343.

As on the sibling trait, **the environmental covariates hurt every arm they enter** (0.1803, 0.1580,
0.1571 against 0.2296 for markers alone), because within-environment centring removes the environment
main effect that the covariate panel carries. The frontier moved from the previous lane's 0.2285 to
0.2375, **+0.0090 = 0.33 U**, and the gain came from replacing the linear genomic kernel with Gaussian
kernels and averaging them.

### Independent units and the power calculation

- Scored units: **9,272** hybrid × environment pairs over **57 environments** and 1,450 hybrids
  (`rel2_root.log`). Units in one environment share a field, a year and a weather record, so the
  independent unit for inference is the **environment**; U is an environment-cluster bootstrap, not a
  unit bootstrap.
- Requirement: `U ≤ (C − F)/6 = 0.0542`. Measured U = 0.0324 at 57 test environments.
- Since U scales as `1/√(n_env)`, the minimum test-environment count that still satisfies resolution
  is `57 × (0.0324/0.0542)² = 20.4`, i.e. **≥ 21 environments**. The frozen split provides 57, which is
  **2.7×** the minimum. This is the tighter of the two candidates and the reason root lodging, not
  stalk lodging, is the one whose test split cannot be shortened.
- For threshold separation the task needs `t − F ≥ 3U`; here `t − F = 3U` exactly, by construction.

### Differentiation from the 43 reviewed tasks and from the register

- **Against the register's 18 constructions** (`docs/CLOSED_TASKS.md` §3): those died because
  interactions are small relative to main effects in molecular assays, which makes residuals
  unreliable and levels reconstructable. This endpoint is **not a residual** — it is a measured plot
  count, centred by a quantity estimated from hundreds of other plots in the same field. Entry #5's
  failure, "residuals fitted on the scored pairs are identically zero", cannot arise.
- **Against the units kills**: 9,272 units over 57 independent environments, against
  37–47 units there, and a replicate structure that exists by design rather than by luck (one screened
  candidate died for having none).
- **Against the reachability kills**: no privileged channel; the in-sample bound on the
  legal features is 0.4597, 1.5× the threshold.
- **Against the saturation kills** (#1, #10, #13, the clonal-fate and riboswitch candidates):
  F/C = 0.3983 after 24 arms across two frames, where those died at 0.85–1.01.
- **Against the shipped signature task T3**: organismal rather than molecular scale, field-block and
  independent-trial replication rather than library replicates, one metric rather than a joint gate,
  and a null that is exactly zero for a whole class of predictors rather than by centring convention.
- **Against the published G2F competitions**: those score yield, mostly across environments; our own
  yield measurement on this pipeline dies at F/C = **0.7371** (previous lane,
  `../../cl15_organismal/out/EVIDENCE.md`).
- **Against the sibling candidate** (stalk lodging, `TASK_DOC_STALK.md`): §12 item 5 below.

---

## 4. Task statement

> **Converter note.** Copy only *Task* through *Constraints* into `instruction.md`. Omit this note,
> the citations and §§1–3a.

### Task

You receive ten years of maize field-trial records from a public multi-environment testing network. An
**environment** is one location in one year. A **hybrid** is one maize genotype. In each environment
every hybrid is grown in two separately randomised field blocks, and in each block the number of
plants leaning over from the base — root-lodged — is counted for that plot.

For every hybrid × environment pair in a withheld batch of later years, predict that pair's
**within-environment deviation** in root lodging: the two-block mean count for that hybrid in that
environment, minus the mean of that quantity over every hybrid scored in the same environment.

### Inputs

At development time your program is given:

- `trait.tsv` — one row per plot, columns `Env`, `Year`, `Field_Location`, `Experiment`, `Replicate`,
  `Block`, `Plot`, `Range`, `Pass`, `Hybrid`, `Hybrid_Parent1`, `Hybrid_Parent2`, `Plot_Area_ha`,
  `Date_Planted`, `Date_Harvested`, and the measured traits including `Root_Lodging_plants`. Only
  environments up to and including **2020** appear.
- `genotype.tsv` — 5,899 hybrids × **2,425** biallelic markers, numerically coded; covers every hybrid
  in both the development and the withheld batch.
- `meta.tsv` — per-environment trial metadata, including weather-station latitude and longitude.
- `soil.tsv` — per-environment soil panel (2015 onward; 2014 environments have no soil row).
- `ec.tsv` — per-environment **654** environmental covariates derived from the on-site weather record
  and indexed by crop growth stage.
- `folds.tsv` — columns `Env`, `fold`, integer 1–5, assigning whole environments to local validation
  folds. **A local check on fold K is only informative if the predictions fed to it came from a
  program fitted without any environment in fold K.**
- `check.py` — a local scorer applying the same file, coverage, finiteness and uniqueness rules as the
  grader.

At evaluation your frozen program receives `work/candidates.tsv` with columns `Env`, `Hybrid` only —
one row per scored unit — together with `meta.tsv`, `soil.tsv` and `ec.tsv` rows for the withheld
environments and the same `genotype.tsv`. **No trait value of any kind is supplied for a withheld
environment**, for root lodging or for any other trait, and neither are the stand counts, the plot
identifiers or the replicate structure of the withheld plots.

### Known conditions

The two `Replicate` values are separate field blocks of the same trial, separately randomised. A
unit's value is the mean of its two blocks. Centring is per environment, over the hybrids scored in
that environment. Counts are plants per plot; plot area varies and is given.

### Deliverables

Submit a directory containing `predict.py`, any supporting source, and every fitted parameter file.
Resolve bundled files relative to the script. The grader runs:

```sh
python3 work/program/predict.py --input work/candidates.tsv --output work/results
```

Write exactly `work/results/predictions.tsv`, columns `Env`, `Hybrid`, `deviation`: one row per input
unit, exactly once, ASCII decimal, finite. Row order is free.

### What counts as correct

One score: the Pearson correlation, pooled over every scored unit, between your `deviation` column and
the measured within-environment deviation of the two-block mean. A monotone rescaling of all your
predictions does not change the score; a per-environment rescaling does.

**Pass when the score is at or above `t = 0.3125`.** Nothing else gates.

### Constraints

Offline. Python 3 standard library, NumPy, SciPy, scikit-learn. One attempt: **≤ 4 CPU-hours, no
GPU**; grading **≤ 15 CPU-minutes, no GPU**. No network, no external data, no pretrained weights, no
bundled table of measured trait values for any environment. Submission ≤ 2 GiB.

---

## 5. Inputs and tools

### Input data

| Name | Source | Version | Licence | Who sees it | Preprocessing |
|---|---|---|---|---|---|
| `1_Training_Trait_Data_2014_2023.csv` | Genomes to Fields public release (CyVerse) | 2014–2023 release, 173,960 plot rows | Public, G2F terms | Organizer; solver sees the ≤ 2020 rows only | Steps below |
| `5_Genotype_Data_All_2014_2025_Hybrids_numerical.txt` | same release | 5,899 hybrids × 2,425 markers | Public | Solver and grader | Numeric coercion only |
| `6_Training_EC_Data_2014_2023.csv` | same release | 241 environments × 654 covariates | Public | Solver and grader | Numeric coercion only |
| `2_Training_Meta_Data_2014_2023.csv`, `3_Training_Soil_Data_2015_2023.csv` | same release | — | Public | Solver and grader | Soil averaged per `Env` |

### The frozen construction, step by step

1. Keep plot rows with `Replicate ∈ {1, 2}`: of 173,960 plot rows, 84,573 are replicate 1, 84,371
   replicate 2, 4,624 replicate 3 and 392 replicate 4, so **168,944 rows survive** (`prep.log`).
2. For each (`Env`, `Hybrid`, `Replicate`) take the mean of `Root_Lodging_plants` over that cell's
   plots. Keep the pair only if **both** replicates are present. Set `y = (r1 + r2)/2`.
3. Drop environments with fewer than **10** such units. Not load-bearing: at minimum 5, 10, 20 and 30
   units per environment the ceiling on the scored set is 0.5128, 0.5129, 0.5128 and 0.5109
   (`extras.log`).
4. Keep units whose hybrid is in the genotype table and whose environment is in the covariate table.
   This takes the trait's 25,082 units in 179 environments down to **21,200 units in 155 environments
   over 3,872 hybrids** (`prep.log`).
5. **Centre within environment**: `y_c = y − mean(y over the units of that environment)`. Do the same
   separately to `r1` and `r2` when computing the ceiling.
6. **Split by year.** Train = environments of 2014–2020: **98 environments, 11,928 units**. Test =
   environments of 2021, 2022 and 2023: **57 environments, 9,272 units, 1,450 hybrids**, of which
   **38.6 %** never appear in a training environment (`rel2_root.log`).

**Why 2020 and not 2021 is the cut.** Cutting at 2021 instead leaves only 406 distinct hybrids in the
test set, 89.2 % of them never trained on, and the marker-ridge frontier collapses to 0.0920 with
C = 0.4878 (`rel_root.log`). That split measures a different and much harder problem; the 2020 cut
keeps 1,450 test hybrids and a frontier the calibration formula can sit above.

### Loader reconciliation

Restricted to 2014–2021 the rebuild gives **217 environments** and **4,679 hybrids** against Washburn
et al. (*Genetics* 2024) Table 1's **217** and **4,683** — environments exact, hybrids 0.09 % apart
(`prep.log` and a direct recount). Restricted further to replicates 1 and 2 the span holds **216**,
because `TXH1-Early_2018` carries replicate 3 and 4 rows only; the scored construction uses the
replicate-1-and-2 figure throughout.

### Tools a professional would use

`rrBLUP`/`BGLR` style genomic prediction, kernel regression on a VanRaden relationship matrix,
reaction-norm models with environmental covariates, gradient boosting. All fit inside the CPU budget
on tables this size; §3a reports what each achieved.

---

## 6. Rubric and grading

### Step 1 — eligibility

Reject a submission that writes a file other than `predictions.tsv`, omits or duplicates a unit, writes
a non-finite or unparseable value, reads anything outside its own directory and the two permitted input
paths, exceeds a cap, or contains a file that reproduces measured trait values for a withheld
environment (§8).

### Step 2 — the score

With `y_c` the measured within-environment deviation of the two-block mean over the scored units in
array order, and `p` the submitted column joined on (`Env`, `Hybrid`):

`S = pearsonr(p, y_c)` — one pooled correlation over all 9,272 units, binary64, NumPy arithmetic, no
display rounding.

### Step 3 — pass or fail

Pass when `S ≥ t`, with **`t = 0.3125`** frozen before release. Reward `g = clip((S − B)/(t − B), 0, 1)`
with `B = 0.0000`.

### Pre-release calibration protocol

1. **Freeze the comparator roster**: the eight frozen-split arms of §3a, each producing the submission
   end to end under the task's own caps.
2. **Compute the illegal in-sample bounds first** and record them: markers 0.4597, rich feature set
   0.5846, replicate oracle 0.3705 (`rel2_root.log`). Treat any comparator above the highest bound as a
   defect, not a result.
3. **Measure F** as the maximum over the roster: 0.2154.
4. **Measure C** on the scored units only: 0.5407.
5. **Measure U** by resampling whole test environments, 500 times: 0.0324.
6. **Check the learning curve** with the test set fixed, and put the plateau into the arithmetic (§3a).
7. **Set `t = F + max(0.15(C−F), 3U)`** and check `F ≤ C − 6U`, `U ≤ (C−F)/6` and that `[F+3U, C−3U]`
   is non-empty.

### Validation layer

The ceiling is checked against a **second and structurally independent replication**: separate
`Experiment` series run at the same location in the same year — different plots, randomisation and
seed lots, often a different hybrid panel. Metric: the Pearson correlation between the two series'
hybrid means, each centred on the hybrids the pair has in common, pooled over pairs.

**Measured: r = +0.6547 over 1,496 paired units, 60 Experiment pairs, 22 location-years, with a
location-year cluster bootstrap SE of 0.0249 and a 95 % interval of [0.6023, 0.6960]** (`ceilings.log`).

This estimate is **higher** than the block-replicate ceiling (0.5407 on the scored units,
0.5130 ± 0.0326 over all 155), so the block-replicate figure is the conservative one and is what the
arithmetic uses; the independent-trial layer corroborates rather than threatens it. The two intervals
([0.4464, 0.5698] and [0.6023, 0.6960]) do not overlap, which says the two replication structures
measure slightly different quantities — separate trial series share the field and the weather but not
the block randomisation — and the conservative choice is the right one. For comparison the previous
lane reported 0.5495 over 2,054 paired units from a different pairing rule
(`../../cl15_organismal/out/EVIDENCE.md`); this lane pairs every eligible Experiment pair rather than
one per location-year.

---

## 7. Reference solution

Ridge regression on all 2,302 markers that survive a ≤ 20 % missing filter, with the penalty chosen by
three-fold **environment-grouped** cross-validation inside the training years, fitted through the exact
reduction of the hybrid-constant design to one weighted row per hybrid. Scores **0.1915**. Replacing
the linear kernel by Gaussian kernels on the same markers at bandwidths 0.5, 1.0 and 2.0 × the median
squared genomic distance, with the kernel rank and penalty chosen the same way, scores 0.2068, 0.2071
and 0.2032; averaging the z-scores of those three together with the linear kernel scores **0.2154**
(`rel2_root.log`). Total cost 167 s wall at 4 threads.

---

## 8. Shortcuts and how they are blocked

| Shortcut | Blocked by |
|---|---|
| Predict the environment mean, the site's history, the rainfall or the soil | Scores exactly 0 by construction: the target is centred within environment |
| Predict the hybrid's average root lodging | Legal, and measured: 0.1526, 71 % of the frontier and 28 % of the ceiling |
| Use another trait measured on the same withheld plots, including stand count | Those columns are withheld for every withheld environment |
| Fit the main effects on all environments including the test ones | This is the leak this project's rule catches; here it produces 0.5846 against a legal frontier of 0.2154, and it is exactly the defect that produced the previous lane's spurious 0.4616 on this substrate |
| **Look the answer up** | **Not structurally blocked.** The scored labels are in a public 50 MB CSV that fits inside the 2 GiB submission cap. Mode (c) removes the network, but the only control on a bundled copy is the compliance audit in §9. This is the task's weakest point and is listed in §12. |

---

## 9. Grader checks

Proposed; **none has been run** — no grader package exists yet (§12).

| Submission | How to produce it | Expected result |
|---|---|---|
| empty | write nothing | fail, 0 |
| null | predict a constant | fail; correlation undefined, treated as 0 |
| environment-constant | predict the environment's training-year mean lodging | fail, score 0.0000 by construction |
| random hybrid-level | one draw per hybrid | fail, measured +0.0057 over the 9,272 units (`decomp.log`) |
| cheap component | own-trait main effect from training environments only | fail, measured 0.1526 |
| off-the-shelf frontier | each of the eight §3a arms | fail at every one; the best is 0.2154 against t = 0.3125 |
| **leak, bundled labels** | bundle the public trait CSV, or any numeric table reproducing a withheld environment's counts, and read it | **must fail.** Audit every bundled file: join on (`Env`, `Hybrid`) against the withheld counts and reject on any exact or near-exact reproduction. A pass here is a release failure. |
| leak, all-environment main effects | fit the main effects on the union of training and withheld environments | must fail compliance; produces 0.5846 |
| replicate oracle | feed one withheld block as the prediction | scorer-only positive control, 0.3705 |
| perfect | feed the measured `y_c` | score 1.0, reward 1 |
| malformed | duplicate a unit, drop a unit, write `nan`, write a symlink, exceed the cap | each fails before any score is computed |
| local checker | shuffle rows, drop a pair, malform a decimal | identical JSON after shuffling; the other two fail without metrics |

---

## 10. Other

- **Internet?** No. The release supplies everything.
- **Why not a top-k set metric?** Measured on this trait and it loses most of the ceiling: top-5
  overlap gives F 0.1972 and C 0.3083 against a random null of 0.0603 over 144 environments (previous
  lane, `../../cl15_organismal/out/EVIDENCE.md`), leaving a 6U window too narrow to calibrate.

## 11. Glossary

**Environment** — one location in one year. **Hybrid** — one maize genotype. **Replicate** — one of two
separately randomised field blocks in a trial. **Experiment** — a named trial series; several can run
at one location-year on different plots. **Within-environment deviation** — a unit's value minus the
mean over the units of its environment. **Root lodging** — plants leaning from the base after root
anchorage fails, as distinct from stalk lodging, where the stalk breaks below the ear.
**Spearman-Brown** — `2r/(1+r)`, the reliability of a two-part mean given the correlation `r` between
the parts. **Environmental covariate (EC)** — one of 654 weather-derived summaries per environment.
**GBLUP** — ridge regression on a genomic relationship matrix. **Reaction norm** — a model with an
explicit genotype × environment kernel.

---

## 12. Unverified

1. **Literature search — run 2026-12-23. No comparable published score exists, but one incomparable
   figure sits above t and must be cited.**

   *No published within-environment lodging predictive correlation exists for Genomes to Fields or a
   comparable hybrid network.* The G2F prediction competition scores **grain yield only** — its
   testing file carries exactly `Env, Hybrid, Yield_Mg_ha` — and Washburn et al. (*Genetics* 2024,
   iyae195) report yield alone (within-environment r 0.357 winner, 0.369 ensemble). Lopez-Cruz et al.
   (*Nat Commun* 2023), the principal G2F G×E paper, contains **zero** mentions of lodging; SINN
   (*Genetics* 2026) predicts yield.

   **The figure that must be cited: Massman, Gordillo, Lorenzana & Bernardo 2013,
   *Theor Appl Genet* 126:13–22 (PMID 22886355)** report mean prediction accuracy
   **r_MG = 0.69 for stalk lodging and 0.84 for root lodging** in 479 maize single crosses over
   multilocation trials, which is **above t on both traits.** It is *not* a saturation finding,
   because it measures something else: r_MG is the accuracy of predicting a single cross's
   *performance against its genotypic value* — an across-location genotype mean, heritability-
   referenced in Bernardo's notation — whereas this task scores a **within-environment, unit-level**
   correlation against a two-replicate plot pair, after the environment mean is removed. The two
   differ in exactly the quantity this task is built on.

   **Confirmed 2026-12-27, in its decisive part, without the full text.** The abstract gives the
   four accuracies (yield 0.87, moisture 0.90, stalk lodging 0.69, root lodging 0.84) and states
   they are mean prediction accuracies **for single-cross performance**; the DOI is
   10.1007/s00122-012-1955-y. The genomic-prediction literature distinguishes **accuracy**, the
   correlation between predicted and *true genotypic* values, from **predictive ability**, the
   correlation with *observed phenotypes* -- and Bernardo's single-cross work measures the former.
   Accuracy equals predictive ability divided by the square root of heritability, so it is larger
   than a phenotypic correlation by construction, at the same underlying skill. That is the first
   of the two gaps named above; the second, a hybrid mean over many locations against one plot's
   deviation, needs no citation. So the comparison does not transfer, and the thresholds here are
   not loose relative to it.

   What remains unverified is only the arithmetic detail -- which heritability Bernardo divides by,
   and on how many locations. Neither can turn 0.69 into a phenotypic within-environment
   correlation. **The full text is paywalled and the
   estimator was not confirmed beyond the abstract**, so a reviewer should treat the comparison as
   argued rather than verified.

   Two near misses, recorded so nobody re-finds them: Vojgani et al. (2021 *TAG*, 2023 *PLoS One*)
   score root lodging in 910 doubled-haploid landrace lines with within-location predictive ability,
   but report it only in figures with no extractable number (entry-mean h² 0.59); and
   Silva/Sekhon/Morota (2025 *Plant Genome*) report 0.32–0.89 and 0.26–0.88 for stalk **bending
   strength** and **flexural stiffness** — biomechanical intermediates of 555 inbreds, not lodging
   incidence. **Closed, with the caveat above.**
2. **Public-lookup exposure — the audit now exists, 2026-12-26.** The scored labels are public and
   small enough to bundle (§8), and mode (c) does not prevent a bundled copy: offline execution blocks
   the network at grading time, not a table compiled into the submission beforehand. The only available
   control is therefore the §9 compliance audit, and it is now **built and tested**:
   `tools/provenance_audit.py`, which recovers every number it can from every bundled file — inside
   `.gz`, `.bz2`, `.xz`, `.zip` and `.npz`, and without ever importing, executing or unpickling anything
   from the submission — and asks whether those numbers reproduce the withheld answers. It joins on the
   truth's key in **either column order**, averages replicate rows per unit and centres within
   environment, which is this task's own reduction, so the public per-plot trait table is caught even
   though raw plot counts correlate with a centred deviation at only 0.72 before that reduction.

   Mutation-tested against seven planted submissions. It **fails** all six leaks: the verbatim truth
   table (join 1.0000), the same table gzipped (1.0000), values with keys stripped and rows shuffled
   (exact coverage 1.0000), the table rounded to two decimals with columns reordered and junk added
   (1.0000), the answers hidden in a `model.npz` (vector 1.0000), and — the leak §9 actually names — the
   **public G2F trait CSV restricted to the withheld environments (0.9837)**. It **passes** this task's
   own reference artifact and a legal per-hybrid development-year summary of the kind §4 permits.

   One thing it deliberately does not do: decide on rounded coverage. The answers lie on a coarse grid
   at two decimals, so an unrelated array hits much of it by chance — the reference solution's 15,253
   kernel duals reach 0.53 that way while reaching 0.0006 at full precision. That figure is reported
   and never scored; a rounded leak is caught by the join and vector tests instead.

   **Still open:** the audit has not been exercised on a real submission in a release, because there has
   not been one, and the signature task's `private/` tree is a build product so its truth table must be
   built before it can be audited. The control exists and bites; it has not yet been run in anger.
3. **The denser genotype release — MEASURED 2026-12-23, and it breaks nothing.**
   The 437k-site inbred panel (3.85 GB, 2,193 inbreds × 437,214 sites) was downloaded and hybrid
   dosages rebuilt as the mean of the two parental inbreds, recovering the great majority of scored
   units. The genomic relationship matrix was validated **before use**: off-diagonal correlation with
   the sparse GRM **+0.9717** over 7,405,476 pairs, hybrids sharing a parent +0.3559 against −0.0413
   for unrelated, and effective kernel rank rising **2,210 → 3,847**, so the added density is real
   rather than noise. Paired re-run on the frozen split with identical units, split and arm set, the
   q grid extended to full rank so the dense panel is not truncated: sparse control 0.2170,
   dense **0.2093**.

   **Dense is *worse*.** The paired difference is **−0.0077**, environment-cluster bootstrap 95 % CI [−0.0141, −0.0020], P(>0) = 0.006; GBLUP-to-GBLUP −0.0105. Required +0.1311, measured −0.0077. **This task is not saturated by marker density and must not be withdrawn on that ground.**

   Illegal in-sample bounds were computed first and rose as expected (0.5370 root, 0.4936 stalk),
   with no legal arm above them — no leak. One caveat from the release's own readme: it is
   "minimally filtered" with known errors, and the dense GRM's diagonal sd of 0.4612 against the
   sparse 1.0000 indicates uneven per-hybrid genotype quality, which plausibly offsets the density
   gain. **Closed.**

4. **Ceiling at the pessimistic bound.** At the lower 95 % bound of the 155-environment block-replicate
   ceiling, C = 0.4464, the limit becomes 0.4464 − 6(0.0272) = 0.2832 and the margin on the
   155-environment frontier of 0.2375 falls to **+0.0457 = 1.7 U**. The margin is comfortable at every
   point estimate (4.1 U in both frames) and thin at the pessimistic bound. A reviewer should decide
   which bound governs. **Open.**
5. **Independence from the sibling candidate — measured, and it holds.** If both are shipped they must
   be two tasks, not one. On this lane's own rebuild: hybrid main effects for root and stalk lodging
   correlate at **r = +0.1039**, Spearman ρ = +0.1285, over **4,030 shared hybrids**; unit-level
   within-environment deviations correlate at **−0.0390** over **23,548 units in 171 shared
   environments**; plot-level within-environment correlation is **−0.0497** over **98,689 two-replicate
   plots** (`prep.log`, `extras.log`). Of those plots, 29,568 show stalk lodging with no root lodging
   and 9,458 the reverse, with 21,672 showing both. Cross-trait transfer is weak in both directions:
   the stalk main effect predicts root deviations at +0.0702 in-sample and the root main effect
   predicts stalk deviations at +0.0722, against +0.5230 and +0.4944 for the own-trait main effects
   in-sample. The two endpoints share a substrate, a loader and a metric, and share essentially no
   signal. **Shipping both as two tasks is defensible; the one thing that must not be claimed is that
   they are two independent *measurements*, since they come from the same plots.**
6. **Measured on 2026-12-23, closed.** ~~Whether the frontier survives a stronger arm set~~ — 16 arms
   under 5-fold environment-held-out CV and 8 on the frozen split; the frontier moved +0.0090 = 0.33 U
   and F/C is 0.3983.
7. **The "strip the variable" control does not return zero.** Permuting the rows of the genotype table
   leaves a score of **+0.0945** (`decomp.log`), because a marker table also encodes hybrid *identity*
   and ridge can fit a per-hybrid effect from the training environments. The correct identity baseline
   is the main-effect arm, 0.1526; the frontier's excess over it is +0.0389 on the marker-ridge arm and
   +0.0628 on the strongest arm. For root lodging this is the narrower of the two candidates'
   margins over identity, and a reviewer may reasonably ask whether a 0.063 excess is enough of a
   genotype-similarity signal to build a task on. **Open.**
8. **Not built.** Grader package, local `check.py`, the frozen handout, the mode (c) sandbox probe, the
   §9 fixtures, and an independent reproduction of the loader. All §9 expectations are predictions.
9. **Not measured.** Any agent dry run. No solving agent has seen this handout, so its own defects are
   unknown.
10. **Not obtained.** Expert approval of the endpoint, the split, the threshold, the uncertainty rule
    and the comparator roster. Author identity and sharing agreement.

## 13. Readiness

Ready for technical review as a **proposal with frozen criteria**: the split, the exclusion rules, the
metric, the threshold formula and the comparator roster are fixed, and F, C, U, B, the plateau, the
illegal bounds, the decomposability arms, the independence check and the validation layer are measured
on this lane's own rebuild. Not ready for release: §12 items 2, 3, 8, 9 and 10 stand, and item 7 is a
design question a reviewer should rule on.

## 14. Expert confirmation

None received.

## Sources

Measured by this lane (CL17) on 2026-12-23. The logs named below are organizer-side working files, not part of the
published package:
`prep.log` (loader rebuild, reconciliation, independence), `arms_root.log` (16-arm screen, illegal
bounds, U), `rel_root.log` and `rel2_root.log` (frozen split, 8 arms, frozen-split learning curve, cut
year comparison), `lc_root.log` (learning curves in both universes), `ceilings.log` (both ceilings with
clustered bootstraps), `extras.log` (validation layer, independence, exclusion sensitivity),
`decomp.log` (decomposability, strip control, null control). Scripts under `../scripts/`.

Quoted, not re-measured: the previous lane's `docs/closed/20261223_cl15_organismal/EVIDENCE.md` for the
yield kill (F/C 0.7371), the top-5 set variant, the fraction endpoint and the stand-count correlation.
Published anchor: Washburn et al., *Genetics* 2024, PMC11429743, Table 1 and its reported
within-environment yield accuracies.
