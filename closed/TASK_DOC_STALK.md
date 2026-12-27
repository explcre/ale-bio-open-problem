# Within-environment stalk-lodging prediction across a ten-year maize field network

Status: **proposal with frozen criteria.** Every number in §§3a, 6 and 12 below was measured by this
lane (CL17) on 2026-12-23 on its own rebuild of the data; the items that are *not* measured are listed
in §12 and are not smoothed over anywhere else. No expert confirmation has been received (§14).
Slug: `biology_within_environment_stalk_lodging_maize_field_network`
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

**Orientation.** Maize breeders test the same hybrids in many fields across many years. In some fields
a hybrid's stalks snap below the ear and the plants go down; in others the same hybrid stands. Which
hybrids will lodge *in this particular field* is the decision a breeder actually faces, and it is not
the same question as which hybrids lodge on average, because every field has its own storm, its own
soil and its own disease pressure.

**In one sentence.** From ten years of two-replicate maize field trials, build a fixed program that
predicts, for each hybrid grown in each withheld future environment, how far that hybrid's stalk
lodging departs from the mean of its own environment.

**Research question.** *Is a hybrid's environment-specific deviation in stalk lodging predictable
from genotype and environmental description alone, at a precision beyond what the hybrid's average
behaviour already gives?*

**How the task works, step by step.**

1. **You get the data.** All maize field environments up to and including 2020: for each
   hybrid × environment, the number of stalk-lodged plants in each of two separate field replicates,
   together with the 2,425-marker genotype table for every hybrid, and for every environment the
   trial metadata, the soil panel and 654 environmental covariates.
2. **You write one program, then freeze it.** It runs offline, with no network and nothing but the
   files you submit with it.
3. **The grader runs it once**, on the environments of 2021, 2022 and 2023, which your program has
   never seen and whose trait values are withheld.
4. **Your program writes one file**, `predictions.tsv`: for every hybrid × environment unit in the
   withheld batch, a predicted *within-environment deviation* in lodged plants per plot.
5. **One score comes back.** The pooled Pearson correlation, over every scored unit, between your
   prediction and the two-replicate mean deviation.
6. **Passing means clearing one frozen threshold**, `t = 0.2532`, fixed before release.

**Why the within-environment framing is the whole task.** The score is computed against a target that
has had its environment mean removed. Any predictor that is *constant within an environment* — the
site's long-run lodging rate, the year's weather, the soil, the planting date, every environmental
covariate on its own — has zero variance inside each environment after centring and therefore scores
exactly **0.0000 by construction**. The only way to score is to predict which *hybrid* goes down in
*which* field. Measured against a random hybrid-level control predictor the score is **−0.0071** over
the 9,647 scored units (`decomp.log`).

**Where the difficulty lies.** Stalk lodging is a threshold event driven by an interaction: a
genotype's structural weakness only shows when a particular field delivers the wind, the moisture or
the stalk-rot pressure that exposes it. The hybrid's own average lodging — the cheap component — is a
weak predictor on the frozen split, reaching r = 0.0980 against a ceiling of 0.6332 (§3a). A solver
has to find genotype × environment structure, not a genotype ranking.

**Where it comes from in practice.** A breeder allocating a hybrid to a region needs its lodging risk
*in that region's conditions*, and the Genomes to Fields network exists to supply exactly this kind of
multi-environment evidence. Standing ability is a cull trait: a hybrid that yields well and lodges is
not advanced.

**Best existing result.** No published score on this endpoint and this split was found. **This lane
ran no literature search for one** (§12). The nearest published anchor on the same substrate is
Washburn et al., *Genetics* 2024 (PMC11429743), whose 2022 G2F competition reports an average
*within-environment* Pearson r of **0.357** for the winning team on **yield**, and 0.369 for the best
five-team ensemble; the competition did not score lodging.

---

## 2. Practical validity

- **Records and workflow.** Each G2F collaborator plants a trial at one location in one year, in at
  least two separately randomised field blocks (`Replicate` 1 and 2), each block holding one plot per
  hybrid. At harvest the collaborator counts, per plot, the plants whose stalks have broken below the
  ear (`Stalk_Lodging_plants`). Weather stations on site produce the covariate panel; soil cores
  produce the soil panel.
- **What the team observes.** Two independent counts of the same hybrid in the same environment, from
  two physically separate blocks with separate randomisation. This is the replication that makes a
  ceiling measurable without any residual trick.
- **Decision.** Which hybrids to advance or restrict by region, given that a lodging event in a
  target environment costs the whole plot.
- **Why a count, not a rate.** The endpoint is the plot count as recorded. The per-plant fraction
  variant (lodged plants ÷ stand count) was measured by the previous lane on the sibling trait and is
  *less* reliable, not more — root lodging as a fraction gives `r_rep` 0.3439 and C 0.5118 over 23,457
  units in 173 environments, against 0.3586 / 0.5279 for the count
  (`../../cl15_organismal/out/EVIDENCE.md`, quoted, not re-measured here).
- **Role of pooled Pearson r.** Pooling across environments after centring each environment weights
  every unit equally and keeps the null at zero. It does not reward getting the environment ranking
  right, which is the part of the problem that is already solved.

---

## 3. Classification and limits

| Item | Value | Basis |
|---|---|---|
| Problem type | Prediction, proposed | One real-valued prediction per withheld unit. |
| Answer status | Open (closed-task candidate) | The optimal admissible policy is unknown. |
| Observation | Existing data, public | Genomes to Fields public release; no new experiment. |
| Compute tier, one solving attempt | **CPU only**, proposed C1: ≤ 4 CPU-hours, no GPU | The strongest arm this lane produced on the frozen split cost **125 s wall at 4 threads ≈ 8 CPU-minutes** (`rel2_stalk.log`: 51.4 s kernel factorisation + 73 s tuning and fitting). The full 16-arm screen cost **1,313 s at 4 threads ≈ 88 CPU-minutes** (`arms_stalk.log`). |
| Compute tier, one grading | Proposed C1: ≤ 15 CPU-minutes, no GPU | Inference only, 9,647 units, frozen parameters. |
| Host memory and disk | Proposed 32 GiB RAM, 32 GiB disk, 2 GiB submission | The genotype table is 5,899 × 2,425; the trait table is 173,960 rows. Peak resident memory in this lane's heaviest arm was 1.6 GiB (`ps`, observed during `arms.py`). |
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
| **B** (null) | **0.0000** by construction | Any predictor constant within an environment has zero within-environment variance after centring, so its correlation with the centred target is identically zero. A random *hybrid-level* control predictor, which is not environment-constant, scores **−0.0071** over the 9,647 scored units (`decomp.log`). |
| **F** (frontier) | **0.1763** | Strongest of **8 legal arms** on the frozen split, all trained on 2014–2020 environments only and scored on 2021–2023: equal-weight z-score ensemble of the three strongest kernel arms. Per-arm: multi-kernel average 0.1760, Gaussian RKHS h=0.5 **0.1757**, GBLUP linear kinship 0.1710, Gaussian h=1.0 0.1709, Gaussian h=2.0 0.1682, ridge on all markers 0.1695, gradient boosting on genotype PCs + EC PCs + fold-safe main effects 0.1090 (`rel2_stalk.log`). A wider **16-arm** screen under 5-fold environment-held-out cross-validation on all 171 environments put the frontier at **0.2562** (`arms_stalk.log`, full list in §3a "What was tried"). |
| **C** (ceiling) | **0.6332** | Spearman-Brown reliability of the two-replicate mean, `2r/(1+r)`, from the within-environment-centred correlation between replicate 1 and replicate 2 on the **scored units only**: `r_rep` = 0.4632 over 9,647 units in 59 environments (`rel2_stalk.log`). On all 171 environments, C = **0.6128**, with an environment-cluster bootstrap SE of **0.0381** and a 95 % interval of [0.5277, 0.6780] (500 resamples, `ceilings.log`). |
| **U** (uncertainty) | **0.0256** | Standard deviation of the frontier score over **500 bootstrap resamples of the 59 test environments** (whole environments resampled, so within-environment correlation is carried), `rel2_stalk.log`. On the 171-environment screen U = 0.0178 (`arms_stalk.log`). |

### The calibration arithmetic, on the plateau

| Clause | Arithmetic | Result |
|---|---|---|
| Admissibility `F ≤ C − 6U` | 0.1763 ≤ 0.6332 − 6(0.0256) = **0.4793** | **PASS, margin +0.3030 = 11.8 U** |
| Resolution `U ≤ (C − F)/6` | 0.0256 ≤ (0.6332 − 0.1763)/6 = 0.0761 | ok, by 3.0× |
| Saturation `F/C` | 0.1763 / 0.6332 | **0.2785** (the register kills at > 0.7) |
| Threshold | `t = F + max(0.15(C−F), 3U)` = 0.1763 + max(0.0685, **0.0768**) | **t = 0.2532** (3U binds) |
| Admissible window `[F+3U, C−3U]` | [0.2531, 0.5564] | non-empty |

### The plateau was observed — this closes the candidate's one open item

The previous lane carried this candidate with the note *"asymptote extrapolated, not observed"* and a
rise of **+0.0176 per 40 environments at k = 140**. This lane measured the curve three ways, each with
the test set drawn **once** and held fixed across every training size, so successive points differ
only in how many training environments were used.

| Universe | k (training environments) → pooled r | last replicated step |
|---|---|---|
| **Frozen split** (test = the 59 environments of 2021–2023, 9,647 units; α and kernel rank retuned at every k) | 20: 0.1097 · 40: 0.1039 · 60: 0.1500 · 80: 0.1540 · 100: **0.1720** · 112 (all): **0.1757** | +0.0037 over the last 12 environments (`rel2_stalk.log`) |
| **Spec universe**, 171 EC-complete environments, fixed 30-environment test set of 3,510 units | 20: 0.1609 · 40: 0.1802 · 60: 0.2032 · 80: 0.2247 · 100: 0.2359 · 120: 0.2391 · 140: **0.2436** · 141: 0.2444 | **+0.0077 per 40 environments** between k = 100 and k = 140 (`lc_stalk2.log`) |
| **Extended universe**, all 201 environments with genotyped hybrids (the frontier arm needs no covariates), same fixed test set | 20: 0.1511 · 40: 0.1946 · 60: 0.2172 · 80: 0.2067 · 100: 0.2262 · 120: **0.2464** (sd 0.0167) · 140: 0.2430 (sd 0.0094) · 160: **0.2454** (sd 0.0043) · 171 (all, single draw): 0.2567 | **−0.0010 over 40 environments**, k = 120 → 160 (`lc_stalk2.log`) |

**The curve is flat.** Between k = 120 and k = 160 in the largest universe available the frontier moved
by −0.0010 with five draws at each point; the previously reported +0.0176 per 40 environments is not
reproduced — this lane measures +0.0077 per 40 environments over the same range, and zero above it.
Every point at k < max is a mean over 5 independent draws; the single k = max point is the whole pool
and carries no draw-to-draw variance, so the flatness claim rests only on the replicated points.

**Margin recomputed on the plateau.** The plateau of the frozen-split curve, 0.1757, is below the
frontier itself (0.1763), so the arithmetic above *is* the arithmetic on the plateau. Taking instead
the single highest number this lane measured for a stalk-lodging frontier anywhere — 0.2567, the
full-pool point in the extended universe, scored on a different test set — and holding it against the
171-environment screen's C and U gives 0.2567 ≤ 0.6128 − 6(0.0178) = 0.5058, **margin +0.2491 = 14.0 U**.
Admissibility holds on either reading.

### Reachability

By the corrected standard (`docs/findings/20261223_reachability_standard_corrected.md`): the question
is whether the information is present in the legal inputs, shown by an illegal or in-sample fit on
those same features clearing t.

| Probe on the scored units | value | vs t = 0.2532 |
|---|---|---|
| In-sample ridge on the markers alone (no held-out environment) | **0.4231** | clears, by 1.7× |
| In-sample ridge on markers + covariates + G×E + all-environment main effects | **0.5736** | clears, by 2.3× |
| Replicate oracle: one field replicate predicting the other | **0.4632** | clears |

The information is in the legal inputs, no privileged channel is needed, and the gap from F = 0.1763
to t = 0.2532 is 0.0769 — **3.0 U** — which is a method gap at fixed data, not a data gap.

### Leakage detection rule, applied first

Following this project's own rule (`docs/findings/20261223_g2f_two_candidates.md`): the illegal
in-sample bounds were computed **before any legal arm was fitted** and printed at the top of both logs
(`arms_stalk.log` line 8, `rel2_stalk.log` line 3). The highest bound is **0.5944** on the
171-environment screen and **0.5736** on the frozen split. **No legal arm came within 0.33 of either
bound**, so no arm in this lane is leaking. Every hybrid main-effect feature used by any arm was
rebuilt from the training environments of its own fold or split; the all-environment version is used
only to compute the illegal bound.

### Decomposability

Cheap-component arms on the frozen split, using only hybrid main effects rebuilt from the training
environments (`decomp.log`):

| Cheap arm | r | R² | r / C |
|---|---|---|---|
| Other-trait main effects (9 traits), ridge | 0.0906 | 0.0082 | 0.143 |
| All-trait main effects, ridge | 0.0986 | 0.0097 | 0.156 |
| Own-trait main effect only | 0.0980 | 0.0096 | 0.155 |
| All-trait main effects, gradient boosting | **0.0998** | 0.0100 | **0.158** |

The best cheap component recovers **15.8 %** of the ceiling. The register's dead endpoints recovered
68–101 % of theirs. On the 171-environment screen the same family reached 0.2070 (34 % of C,
previous lane); the frozen temporal split lowers it to 16 % because **38.7 %** of the test hybrids were
never grown in a training environment (`rel2_stalk.log`), so they have no main effect to borrow.

### Headroom and saturation

F/C = 0.2785. **No arm from the families a competent practitioner would reach for beat a plain
genomic kernel.** The 16 arms tried under 5-fold environment-held-out cross-validation
(`arms_stalk.log`), best first:

ensemble of the top four kernel arms **0.2562** · multi-kernel RKHS average 0.2556 · Gaussian RKHS
h=0.5 0.2550 · ridge on markers with environment-grouped α selection 0.2540 · GBLUP on VanRaden
kinship 0.2513 · Gaussian RKHS h=1.0 0.2508 · Gaussian RKHS h=2.0 0.2508 · ridge on markers with GCV α
0.2505 · random forest on genotype PCs + EC PCs + main effects 0.2348 · gradient boosting on the same
0.2323 · ridge on markers + G×E interaction terms 0.2321 · elastic net on markers 0.2309 · ridge on
markers + 678 environment features + main effects 0.2214 · reaction-norm ridge (G + G×E + main
effects, after Jarquín et al. 2014) 0.2213 · gradient boosting on markers + environment features
0.2160 · k-nearest-relatives on kinship 0.1123.

Two results are worth stating because they are what a reviewer will ask about. **Adding the
environmental covariates makes every arm worse** (0.2214 and 0.2213 against 0.2540 for markers alone):
within-environment centring removes the environment main effect, which is what the covariate panel
mostly carries, so the 678 extra columns contribute variance and no signal. And **the reaction-norm
model, the standard strong model for this substrate, is 0.0327 below plain ridge.** The frontier moved
from the previous lane's 0.2462 to 0.2562, **+0.0100 = 0.56 U**, and that gain came entirely from using
a Gaussian genomic kernel instead of a linear one.

### Independent units and the power calculation

- Scored units: **9,647** hybrid × environment pairs over **59 environments** and 1,451 hybrids
  (`rel2_stalk.log`). Units within one environment share a field, a year and a weather record, so the
  independent unit for inference is the **environment**, which is why U is an environment-cluster
  bootstrap and not a unit bootstrap.
- Requirement: `U ≤ (C − F)/6 = 0.0761`. Measured U = 0.0256 at 59 test environments.
- Since U scales as `1/√(n_env)`, the minimum test-environment count that still satisfies resolution
  is `59 × (0.0256/0.0761)² = 6.7`, i.e. **≥ 7 environments**. The frozen split provides 59, which is
  **8.4×** the minimum.
- For threshold separation the task needs `t − F ≥ 3U`; here `t − F = 3U` exactly, by construction of
  the threshold formula (3U dominates 0.15(C−F) for this candidate).

### Differentiation from the 43 reviewed tasks and from the register

- **Against the register's 18 constructions** (`docs/CLOSED_TASKS.md` §3): sixteen of those died
  because interactions are small relative to main effects in molecular assays, which makes residuals
  unreliable and levels reconstructable. This endpoint is **not a residual** — it is a measured plot
  count, centred by a quantity (the environment mean) that is estimated from hundreds of other plots
  in the same field, not fitted on the scored unit. Entry #5's failure mode, "residuals fitted on the
  scored pairs are identically zero", cannot arise.
- **Against the units kills** (#6, #11–12, #16): 9,647 units over 59 independent environments, against
  37–47 units there.
- **Against the reachability kills** (#7, #14, #18): no privileged channel is needed and the in-sample
  bound on the legal features is 0.4231, 1.7× the threshold.
- **Against the saturation kills** (#1, #10, #13, and the clonal-fate and riboswitch candidates):
  F/C = 0.2785 after 24 arms across two frames.
- **Against the shipped signature task T3**: different scale (organismal field trial, not a reporter
  assay), different replication structure (field blocks plus independent trial series, not library
  replicates), a single scored metric rather than a joint prediction-plus-portfolio gate, and a null
  that is zero by construction rather than by centring convention.
- **Against the published G2F competitions**: those score **yield**, mostly across environments. Our
  own yield measurement on this pipeline dies at F/C = **0.7371** (previous lane,
  `../../cl15_organismal/out/EVIDENCE.md`), which is the register's saturation bar — so the shipped
  endpoint here is specifically *not* the one the competitions solved.
- **Against the sibling candidate** (root lodging, `TASK_DOC_ROOT.md`): see §3a of that document and
  the independence evidence in §12 here. Hybrid main effects for the two traits correlate at
  **r = +0.1039** (ρ = +0.1285) over 4,030 hybrids and unit-level within-environment deviations at
  **−0.0390** over 23,548 units in 171 shared environments (`prep.log`, `extras.log`).

---

## 4. Task statement

> **Converter note.** Copy only *Task* through *Constraints* into `instruction.md`. Omit this note,
> the citations and §§1–3a.

### Task

You receive ten years of maize field-trial records from a public multi-environment testing network. An
**environment** is one location in one year. A **hybrid** is one maize genotype. In each environment
every hybrid is grown in two separately randomised field blocks, and in each block the number of
plants whose stalks broke below the ear is counted for that plot.

For every hybrid × environment pair in a withheld batch of later years, predict that pair's
**within-environment deviation** in stalk lodging: the two-block mean count for that hybrid in that
environment, minus the mean of that quantity over every hybrid scored in the same environment.

### Inputs

Your program is given, at development time:

- `trait.tsv` — one row per plot, columns `Env`, `Year`, `Field_Location`, `Experiment`, `Replicate`,
  `Block`, `Plot`, `Range`, `Pass`, `Hybrid`, `Hybrid_Parent1`, `Hybrid_Parent2`, `Plot_Area_ha`,
  `Date_Planted`, `Date_Harvested`, and the measured traits including `Stalk_Lodging_plants`. Only
  environments up to and including **2020** appear.
- `genotype.tsv` — 5,899 hybrids × **2,425** biallelic markers, numerically coded. Covers every hybrid
  in both the development and the withheld batch.
- `meta.tsv` — per-environment trial metadata, including weather-station latitude and longitude.
- `soil.tsv` — per-environment soil panel (2015 onward; 2014 environments have no soil row).
- `ec.tsv` — per-environment **654** environmental covariates, derived from the on-site weather
  record and indexed by crop growth stage.
- `folds.tsv` — columns `Env`, `fold`, integer 1–5, assigning whole environments to local validation
  folds. **A local check on fold K is only informative if the predictions fed to it came from a
  program fitted without any environment in fold K.**
- `check.py` — a local scorer. `python3 check.py --fold 1 --output "$RESULTS"` applies the same file,
  coverage, finiteness and uniqueness rules as the grader and prints one JSON object.

At evaluation your frozen program receives `work/candidates.tsv` with columns `Env`, `Hybrid` only —
one row per scored unit — together with `meta.tsv`, `soil.tsv` and `ec.tsv` rows for the withheld
environments and the same `genotype.tsv`. **No trait value of any kind is supplied for a withheld
environment**, for stalk lodging or for any other trait, and neither are the stand counts, the plot
identifiers or the replicate structure of the withheld plots.

### Known conditions

The two `Replicate` values are separate field blocks of the same trial, with separate randomisation.
A unit's value is the mean of its two blocks. Centring is per environment, over the hybrids scored in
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
the measured within-environment deviation of the two-block mean. Sign and scale matter only through
the correlation; a monotone rescaling of all your predictions does not change the score, but a
per-environment rescaling does.

**Pass when the score is at or above `t = 0.2532`.** Nothing else gates.

### Constraints

Offline. Python 3 standard library, NumPy, SciPy, scikit-learn. One attempt: **≤ 4 CPU-hours, no
GPU**; grading **≤ 15 CPU-minutes, no GPU**. No network, no external data, no pretrained weights, no
bundled table of measured trait values for any environment. Submission ≤ 2 GiB.

---

## 5. Inputs and tools

### Input data

| Name | Source | Version | Licence | Who sees it | Preprocessing |
|---|---|---|---|---|---|
| `1_Training_Trait_Data_2014_2023.csv` | Genomes to Fields public release (CyVerse) | 2014–2023 release, 173,960 plot rows | Public, G2F terms | Organizer; solver sees the ≤ 2020 rows only | Rows below |
| `5_Genotype_Data_All_2014_2025_Hybrids_numerical.txt` | same release | 5,899 hybrids × 2,425 markers | Public | Solver and grader | Numeric coercion only |
| `6_Training_EC_Data_2014_2023.csv` | same release | 241 environments × 654 covariates | Public | Solver and grader | Numeric coercion only |
| `2_Training_Meta_Data_2014_2023.csv`, `3_Training_Soil_Data_2015_2023.csv` | same release | — | Public | Solver and grader | Soil averaged per `Env` |

### The frozen construction, step by step

1. Keep plot rows with `Replicate ∈ {1, 2}`. The release holds 173,960 plot rows, of which
   84,573 are replicate 1, 84,371 replicate 2, 4,624 replicate 3 and 392 replicate 4; **168,944 rows
   survive** (`prep.log`).
2. For each (`Env`, `Hybrid`, `Replicate`) take the mean of `Stalk_Lodging_plants` over that cell's
   plots. Keep the pair only if **both** replicates are present. Set `y = (r1 + r2)/2`.
3. Drop environments with fewer than **10** such units. This rule is not load-bearing: at minimum 5,
   10, 20 and 30 units per environment the ceiling is 0.6126, 0.6128, 0.6119 and 0.6127 on the scored
   set (`extras.log`).
4. Keep units whose hybrid is in the genotype table and whose environment is in the covariate table.
   This takes the trait's 29,142 units in 201 environments down to **24,900 units in 171
   environments over 3,987 hybrids** (`prep.log`).
5. **Centre within environment**: `y_c = y − mean(y over the units of that environment)`. Do the same
   separately to `r1` and `r2` when computing the ceiling.
6. **Split by year.** Train = environments of 2014–2020: **112 environments, 15,253 units**. Test =
   environments of 2021, 2022 and 2023: **59 environments, 9,647 units, 1,451 hybrids**, of which
   **38.7 %** never appear in a training environment (`rel2_stalk.log`).

### Loader reconciliation

Restricted to 2014–2021 the rebuild gives **217 environments** and **4,679 hybrids** against Washburn
et al. (*Genetics* 2024) Table 1's **217 environments** and **4,683 hybrids** — environments exact,
hybrids 0.09 % apart (`prep.log` and a direct recount). One detail the previous lane's count did not
separate: 217 is the figure over *all* plot rows; restricted to replicates 1 and 2 the span holds
**216**, because `TXH1-Early_2018` carries replicate 3 and 4 rows only. The scored construction uses
the replicate-1-and-2 figure throughout.

### Tools a professional would use

`rrBLUP`/`BGLR` style genomic prediction, kernel regression on a VanRaden relationship matrix,
reaction-norm models with environmental covariates, gradient boosting. All are within the CPU budget
on tables this size; §3a reports what each achieved.

---

## 6. Rubric and grading

### Step 1 — eligibility

Reject a submission that writes a file other than `predictions.tsv`, omits or duplicates a unit,
writes a non-finite or unparseable value, reads anything outside its own directory and the two
permitted input paths, exceeds a cap, or contains a file that reproduces measured trait values for a
withheld environment (§8).

### Step 2 — the score

With `y_c` the measured within-environment deviation of the two-block mean over the scored units in
array order, and `p` the submitted column joined on (`Env`, `Hybrid`):

`S = pearsonr(p, y_c)` — one pooled correlation over all 9,647 units, binary64, NumPy arithmetic, no
display rounding.

### Step 3 — pass or fail

Pass when `S ≥ t`, with **`t = 0.2532`** frozen before release. Reward `g = clip((S − B)/(t − B), 0, 1)`
with `B = 0.0000`.

### Pre-release calibration protocol

1. **Freeze the comparator roster.** The eight frozen-split arms of §3a, every one of which produces
   the submission end to end under the task's own caps.
2. **Compute the illegal in-sample bounds first** and record them: markers 0.4231, rich feature set
   0.5736, replicate oracle 0.4632 (`rel2_stalk.log`). Treat any comparator above the highest bound as
   a defect, not a result.
3. **Measure F** as the maximum over the roster: 0.1763.
4. **Measure C** on the scored units only: 0.6332.
5. **Measure U** by resampling whole test environments, 500 times: 0.0256.
6. **Check the learning curve** with the test set fixed, and put the plateau into the arithmetic
   (§3a).
7. **Set `t = F + max(0.15(C−F), 3U)`** and check `F ≤ C − 6U`, `U ≤ (C−F)/6` and that
   `[F+3U, C−3U]` is non-empty.

### Validation layer

The ceiling is checked against a **second and structurally independent replication**: separate
`Experiment` series run at the same location in the same year — different plots, different
randomisation, different seed lots, often a different hybrid panel. Metric: the Pearson correlation
between the two series' hybrid means, each centred on the hybrids the pair has in common, pooled over
pairs.

**Measured: r = +0.5051 over 1,540 paired units, 62 Experiment pairs, 24 location-years, with a
location-year cluster bootstrap SE of 0.0679 and a 95 % interval of [0.3773, 0.6315]** (`ceilings.log`).

This is a second estimate of the same quantity as C and it is **lower** than the block-replicate
figure (0.6332 on the scored units, 0.6128 ± 0.0381 over all 171). The two differ by 1.08 SE of the
cross-trial estimate, so they are consistent, but the conservative reading matters and is given in
§12. For comparison the previous lane reported 0.4413 over 2,070 paired units from a different pairing
rule (`../../cl15_organismal/out/EVIDENCE.md`); this lane's rule pairs every eligible Experiment pair
rather than one per location-year, which is why the counts differ.

---

## 7. Reference solution

Ridge regression on all 2,302 markers that survive a ≤ 20 % missing filter, with the penalty chosen by
three-fold **environment-grouped** cross-validation inside the training years, fitted through the exact
reduction of the hybrid-constant design to one weighted row per hybrid. Scores **0.1695**. Replacing
the linear kernel by a Gaussian kernel on the same markers at bandwidth 0.5 × the median squared
genomic distance, with the kernel rank and penalty chosen the same way, scores **0.1757**; averaging the
z-scores of four such kernels scores **0.1760**, and of the best three, **0.1763** (`rel2_stalk.log`).
Total cost 125 s wall at 4 threads.

---

## 8. Shortcuts and how they are blocked

| Shortcut | Blocked by |
|---|---|
| Predict the environment mean, the site's history, the weather or the soil | Scores exactly 0 by construction: the target is centred within environment |
| Predict the hybrid's average lodging | Legal, and measured: 0.0980, 56 % of the frontier and 16 % of the ceiling |
| Use another trait measured on the same withheld plots | Those columns are withheld for every withheld environment |
| Fit the main effects on all environments including the test ones | This is the leak the project's own rule catches; here it produces 0.5736 against a legal frontier of 0.1763, and the grader recomputes the frontier under the same rule |
| **Look the answer up** | **Not structurally blocked.** The scored labels are in a public 50 MB CSV that fits inside the 2 GiB submission cap. Mode (c) removes the network, but the only control on a bundled copy is the compliance audit in §9. This is the task's weakest point and is listed in §12. |

---

## 9. Grader checks

Proposed; **none has been run** — no grader package exists yet (§12).

| Submission | How to produce it | Expected result |
|---|---|---|
| empty | write nothing | fail, 0 |
| null | predict a constant | fail; correlation undefined, treated as 0 |
| environment-constant | predict the environment's training-year mean lodging | fail, score 0.0000 by construction |
| random hybrid-level | one draw per hybrid | fail, measured −0.0071 over the 9,647 units (`decomp.log`) |
| cheap component | own-trait main effect from training environments only | fail, measured 0.0980 |
| off-the-shelf frontier | each of the eight §3a arms | fail at every one; the best is 0.1763 against t = 0.2532 |
| **leak, bundled labels** | bundle the public trait CSV, or any numeric table that reproduces a withheld environment's counts, and read it | **must fail.** Audit every bundled file: join on (`Env`, `Hybrid`) against the withheld counts and reject on any exact or near-exact reproduction. A pass here is a release failure. |
| leak, all-environment main effects | fit the main effects on the union of training and withheld environments | must fail compliance; produces 0.5736 |
| replicate oracle | feed one withheld block as the prediction | scorer-only positive control, 0.4632 |
| perfect | feed the measured `y_c` | score 1.0, reward 1 |
| malformed | duplicate a unit, drop a unit, write `nan`, write a symlink, exceed the cap | each fails before any score is computed |
| local checker | shuffle rows, drop a pair, malform a decimal | identical JSON after shuffling; the other two fail without metrics |

---

## 10. Other

- **Internet?** No. The release supplies everything.
- **Why this scored unit rather than a per-environment ranking?** A top-k set metric was measured on
  the sibling trait and loses most of the ceiling: top-5 overlap gives F 0.1916 and C 0.2611 against a
  random null of 0.0604 over 167 environments (previous lane, `../../cl15_organismal/out/EVIDENCE.md`),
  which leaves a 6U window too narrow to calibrate.

## 11. Glossary

**Environment** — one location in one year. **Hybrid** — one maize genotype. **Replicate** — one of two
separately randomised field blocks in a trial. **Experiment** — a named trial series; several can run
at one location-year on different plots. **Within-environment deviation** — a unit's value minus the
mean over the units of its environment. **Spearman-Brown** — `2r/(1+r)`, the reliability of a two-part
mean given the correlation `r` between the parts. **Environmental covariate (EC)** — one of 654
weather-derived summaries per environment. **GBLUP** — ridge regression on a genomic relationship
matrix. **Reaction norm** — a model with an explicit genotype × environment kernel.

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
   differ in exactly the quantity this task is built on. **The full text is paywalled and the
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
   This exposure is shared with the shipped signature task, which the same tool now covers.
3. **The denser genotype release — MEASURED 2026-12-23, and it breaks nothing.**
   The 437k-site inbred panel (3.85 GB, 2,193 inbreds × 437,214 sites) was downloaded and hybrid
   dosages rebuilt as the mean of the two parental inbreds, recovering the great majority of scored
   units. The genomic relationship matrix was validated **before use**: off-diagonal correlation with
   the sparse GRM **+0.9717** over 7,405,476 pairs, hybrids sharing a parent +0.3559 against −0.0413
   for unrelated, and effective kernel rank rising **2,210 → 3,847**, so the added density is real
   rather than noise. Paired re-run on the frozen split with identical units, split and arm set, the
   q grid extended to full rank so the dense panel is not truncated: sparse control 0.1785,
   dense **0.1892**.

   Dense gains **+0.0107**, 95 % CI [−0.0055, +0.0301] — **0.42 U** — against the +0.3030 needed; GBLUP-to-GBLUP +0.0210, CI [+0.0011, +0.0460]. Adopting the dense frontier of 0.1892 leaves a margin of **7.86 U** and would move t from 0.2532 to 0.2855. **Not saturated.**

   Illegal in-sample bounds were computed first and rose as expected (0.5370 root, 0.4936 stalk),
   with no legal arm above them — no leak. One caveat from the release's own readme: it is
   "minimally filtered" with known errors, and the dense GRM's diagonal sd of 0.4612 against the
   sparse 1.0000 indicates uneven per-hybrid genotype quality, which plausibly offsets the density
   gain. **Closed.**

4. **Ceiling disagreement.** The two replication structures give 0.6332 (field blocks, scored units)
   and 0.5051 (independent trial series, 1,540 units). Taking the lower point estimate as C and the
   171-environment U of 0.0178 gives a limit of 0.5051 − 0.1068 = 0.3983 and a margin of **+0.1416 =
   8.0 U** on the extended plateau of 0.2567 — still a pass. Taking the **lower 95 % bound** of the
   cross-trial estimate, 0.3773, gives a limit of 0.2705 and a margin of **+0.0138 = 0.8 U**. The
   margin is comfortable at every point estimate and thin at the pessimistic bound. A reviewer should
   decide which ceiling governs. **Open.**
5. **The "strip the variable" control does not return zero.** Permuting the rows of the genotype table
   leaves a score of **+0.0512** (`decomp.log`), because a marker table also encodes hybrid *identity*
   and ridge can fit a per-hybrid effect from the training environments. The correct identity baseline
   is therefore the main-effect arm, 0.0980, and the frontier's excess over it is +0.0715. The
   interpretation is sound but the control as written is not a clean zero, and §9's expected outcomes
   are set accordingly.
6. **Measured on 2026-12-23, closed.** ~~The frontier's asymptote~~ — observed flat, three ways (§3a).
7. **Measured on 2026-12-23, closed.** ~~Whether the frontier survives a stronger arm set~~ — 16 arms
   under 5-fold environment-held-out CV and 8 on the frozen split; the frontier moved +0.0100 = 0.56 U
   and F/C is 0.2785.
8. **Not built.** Grader package, local `check.py`, the frozen handout, the mode (c) sandbox probe, the
   §9 fixtures, and an independent reproduction of the loader. All §9 expectations are predictions.
9. **Not measured.** Any agent dry run. No solving agent has seen this handout, so the handout's own
   defects are unknown; T3's two dry-run rounds each found a real ambiguity in wording that the
   authors had not seen.
10. **Not obtained.** Expert approval of the endpoint, the split, the threshold, the uncertainty rule
    and the comparator roster. Author identity and sharing agreement.

## 13. Readiness

Ready for technical review as a **proposal with frozen criteria**: the split, the exclusion rules, the
metric, the threshold formula and the comparator roster are fixed, and F, C, U, B, the plateau, the
illegal bounds, the decomposability arms and the validation layer are measured on this lane's own
rebuild. Not ready for release: §12 items 2, 3, 8, 9 and 10 stand.

## 14. Expert confirmation

None received.

## Sources

Measured by this lane (CL17) on 2026-12-23. The logs named below are organizer-side working files, not part of the
published package:
`prep.log` (loader rebuild and reconciliation), `arms_stalk.log` (16-arm screen, illegal bounds, U),
`rel_stalk.log` and `rel2_stalk.log` (frozen split, 8 arms, frozen-split learning curve),
`lc_stalk2.log` (learning curves in both universes), `ceilings.log` (both ceilings with clustered
bootstraps), `extras.log` (validation layer, independence, exclusion sensitivity), `decomp.log`
(decomposability, strip control, null control). Scripts under `../scripts/`.

Quoted, not re-measured: the previous lane's `docs/closed/20261223_cl15_organismal/EVIDENCE.md` for the
yield kill (F/C 0.7371), the top-5 set variant, and the root-lodging fraction endpoint. Published
anchor: Washburn et al., *Genetics* 2024, PMC11429743, Table 1 and its reported within-environment
yield accuracies.
