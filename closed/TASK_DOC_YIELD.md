# Within-environment grain yield prediction across a ten-year maize field network

Status: **proposal with frozen criteria.** The four numbers, the calibration arithmetic, the per-arm
roster, all 31 compositions, the non-trivial null, the all-environment ceiling, the decomposability
screen and the reaction-norm arm of §3a were measured by this lane on 2026-12-27 on its own rebuild
of the data, and the package was built and its reference solution graded once under the task's own
caps (§9). The items that are *not* measured are marked `TODO(measurement pending)` where the
template expects them and listed in §12, and are not smoothed over anywhere else. The frozen-split
learning curve and the tree-ensemble arms were measured on 2026-12-27 after this document's first
draft and are folded into §3a. **The curve is still rising at the full training set, so the plateau
requirement is not closed here** — unlike the sibling test weight task, where a measured curve closes
it (§3a, §12 item 4). No expert confirmation has been received (§14).
Slug: `biology_within_environment_grain_yield_maize_field_network`
Language of this document: English
Author: Attribution and contact unconfirmed · Field: Biology, quantitative genetics / agronomy
Agreement to share with the Last Exam team: not requested
Last updated: 2026-12-27

**Reading guide.** §§1–3a carry the evidence and the decision. §4 is the solver handout. §§5–7 carry
the construction, the grading definitions and the reference solution. §9 is verification, §12 the
pending list. Every measured figure names the log file that produced it. Those logs are organizer-side
working files and are not part of the public release; they are named by filename only. A figure the
template expects and this lane has not measured is written `**TODO(measurement pending)**` and is
never estimated, interpolated or carried across from a sibling trait without being labelled as such.

---

## 1. Problem

**Orientation.** Maize breeders test the same hybrids in many fields across many years, and at harvest
they weigh each plot's grain and correct it to a standard moisture to get that plot's yield in
megagrams per hectare. That number is the reason the network exists: it is the quantity a breeder
advances or discards a hybrid on, and the most modelled trait in this release. It is also the
*integrative* end-point of the whole season — a plot's yield aggregates how many plants established,
whether flowering was synchronous, what stress fell during grain fill and whether the plants were
still standing at harvest — which is why the same hybrid can be the best in one field and ordinary in
the next. Which hybrids yield well *in this particular field* is the question a breeder faces, and it
is not the question of which hybrids yield well on average.

**In one sentence.** From ten years of two-replicate maize field trials, build a fixed program that
predicts, for each hybrid grown in each withheld future environment, how far that hybrid's grain yield
departs from the mean of its own environment.

**Research question.** *Is a hybrid's environment-specific deviation in grain yield predictable from
genotype and environmental description alone, at a precision beyond what the hybrid's average
behaviour already gives?*

**How the task works, step by step.**

1. **You get the data.** All maize field environments up to and including 2020: for each
   hybrid × environment, the measured grain yield of each of two separate field replicates, together
   with the 2,425-marker genotype table for every hybrid, and for every environment the trial
   metadata, the soil panel and 654 environmental covariates.
2. **You write one program, then freeze it.** It runs offline, with no network and nothing but the
   files you submit with it.
3. **The grader runs it once**, on the environments of 2021, 2022 and 2023, which your program has
   never seen and whose trait values are withheld.
4. **Your program writes one file**, `predictions.tsv`: for every hybrid × environment unit in the
   withheld batch, a predicted *within-environment deviation* in yield, in Mg/ha.
5. **One score comes back.** The pooled Pearson correlation, over every scored unit, between your
   prediction and the two-replicate mean deviation.
6. **Passing means clearing one frozen threshold**, `t = 0.4107`, fixed before release.

**Why the within-environment framing is the whole task.** The score is computed against a target that
has had its environment mean removed. Any predictor that is *constant within an environment* — the
site's long-run productivity, the year's weather, the soil, the planting date, every environmental
covariate on its own — has zero variance inside each environment after centring and therefore scores
exactly **0.0000 by construction**. This matters more here than on any sibling trait, because the
environment mean *is* most of the variance in a yield trial and is what the published reaction-norm
literature is usually scored on. The only way to score is to predict which *hybrid* yields well in
*which* field. Measured against a random hybrid-level control predictor, which is not
environment-constant, the score is **−0.0003** over the 11,945 scored units — the mean of 200 draws,
sd 0.0291, 95 % interval [−0.0533, +0.0591] (`yield_screen.log`). The null is therefore zero for more
than the environment-constant class: a predictor that distinguishes hybrids but does so at random
scores zero too.

**Where the difficulty lies.** Yield is assembled over the whole season out of many partly independent
processes, each carrying its own field-scale noise, so the two blocks of one trial agree less well on
yield than they do on grain density: `r_rep` is **0.5127** here against **0.5985** on test weight
measured the same way (the test weight figure is that document's and is quoted, not re-measured). The
two-replicate ceiling is accordingly **0.6778**. The frontier is **0.3425** — the strongest of five
genomic-kernel arms and all 31 compositions of them — which is **50.5 %** of that ceiling, the widest
headroom of the two grain endpoints. The gap from the frontier to the threshold is a full **3 U** and
no composition of the arms closes it, nor does the explicit reaction-norm model a reviewer would reach
for first (§3a). A solver has to find genotype × environment structure that a single genomic kernel
does not already carry. The hybrid's own average yield — the cheap component — scores **+0.2155** on
the frozen split, which is 63 % of the frontier and 0.1952 short of the threshold. **The frontier has
not stopped improving with training environments**: the frozen-split learning curve rises by +0.0133
over its final 41 environments and is still rising where the development years run out (§3a). That
rise is 0.59 U, below one standard error, so the frontier is not demonstrably understated by it — but
the statement the test weight task can make, that more trials of this kind would not raise the
frontier, cannot be made here.

**Where it comes from in practice.** Grain yield is the decision variable of a commercial breeding
programme: a hybrid is advanced, restricted to a region or dropped on what it yields and where. The
Genomes to Fields network exists to supply exactly this kind of multi-environment evidence, and yield
is the trait every one of its collaborators records on every plot.

**Best existing result.** Unlike test weight, this endpoint's trait *does* have published prediction
results on this release, and they are the strongest external check any task in this family has.
Leave-one-year-out grain-yield accuracy on this release is reported at **0.25–0.28**; within-year
random environment folds reach about **0.39**; and reaction-norm CV00 schemes reach **0.60**, but
those predict the environment mean, which this target deletes. This task's split is the
leave-one-year-out one, and the arm suite here reaches **0.3425** on it — *above* the published figure
for the same split — so the declared frontier is not understated relative to the field. Those
published figures are quoted as reported in the literature and were not re-derived by this lane; the
comparison is like for like in split and trait, and not in construction, because the published work
predicts the plot value and this task predicts the within-environment deviation.

---

## 2. Practical validity

- **Records and workflow.** Each G2F collaborator plants a trial at one location in one year, in at
  least two separately randomised field blocks (`Replicate` 1 and 2), each block holding one plot per
  hybrid. At harvest the collaborator weighs that plot's grain and reports its yield corrected to a
  standard moisture, recorded as `Yield_Mg_ha` in megagrams per hectare. Weather stations on site
  produce the covariate panel; soil cores produce the soil panel.
- **What the team observes.** Two independent determinations of the same hybrid's yield in the same
  environment, from two physically separate blocks with separate randomisation. This is the
  replication that makes a ceiling measurable without any residual trick.
- **Decision.** Which hybrids to advance, and where — the decision the whole trial network is run to
  inform.
- **The endpoint is the plot value as recorded.** Like test weight and unlike the two lodging traits,
  yield admits no count-versus-rate choice: the release already reports it per hectare and corrected to
  a standard moisture, so the only reduction applied is the two-replicate mean. A per-plant or
  per-stand-count variant could be built from `Stand_Count_plants`, which is recorded on the same
  plots; whether such an endpoint is more or less reliable than the recorded figure was **not
  measured** (§12).
- **The distribution.** The release's non-missing plot values for this trait and their median, 5th–95th
  percentile band and range: **TODO(measurement pending)**. What is measured is the reduction's own
  scale: 44,712 hybrid × environment units survive the two-replicate rule in 267 environments
  (`yield_build.log`).
- **Role of pooled Pearson r.** Pooling across environments after centring each environment weights
  every unit equally and keeps the null at zero. It does not reward getting the environment ranking
  right, which is the part of the problem that is already solved — and on this trait it is the part the
  published literature has mostly solved, which is precisely why it is deleted.

---

## 3. Classification and limits

| Item | Value | Basis |
|---|---|---|
| Problem type | Prediction, proposed | One real-valued prediction per withheld unit. |
| Answer status | Open (closed-task candidate) | The optimal admissible policy is unknown. |
| Observation | Existing data, public | Genomes to Fields public release; no new experiment. |
| Compute tier, one solving attempt | **CPU only**, proposed C1: ≤ 4 CPU-hours, no GPU | The reference arm is the two-kernel composition of §3a, factorised and tuned on the same shared loader the sibling tasks use; its wall cost on this trait is **TODO(measurement pending)**. |
| Compute tier, one grading | Proposed C1: ≤ 15 CPU-minutes, no GPU | Inference only, 11,945 units, frozen parameters. The reference program was graded once inside this budget and its budget item passed (§9); the wall time and peak RSS of that run were not recorded — **TODO(measurement pending)**. |
| Host memory and disk | Proposed 32 GiB RAM, 32 GiB disk, 2 GiB submission | The genotype table is 5,899 × 2,425; the trait table is 173,960 plot rows. Peak resident memory on this trait was not measured; the test weight document records 1.6 GiB for the sibling lane's heaviest arm on this same pipeline, which is a sibling figure and not a measurement here. |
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
| **B** (null) | **0.0000** by construction | Any predictor constant within an environment has zero within-environment variance after centring, so its correlation with the centred target is identically zero. A random *hybrid-level* control predictor, which is not environment-constant, scores **−0.0003** over the 11,945 scored units — mean of 200 draws, sd 0.0291, 95 % interval [−0.0533, +0.0591] (`yield_screen.log`). The null does not depend on the environment-constant argument alone. |
| **F** (frontier) | **0.3425** | The strongest legal arm on the frozen split, trained on the 2014–2020 environments only and scored on 2021–2023: the equal-weight z-score **composition `g05 + g20`** of the Gaussian RKHS kernels at bandwidths 0.5 and 2.0, scoring 0.3425450427097378. Five arms and **all 31 compositions of them** were scored; this is the maximum, ahead of `g05 + g20 + multikernel` at 0.342432 and of the best single arm, `g05` alone, at 0.339597. Per-arm and per-composition tables below (`yield_compose.log`). The tree-ensemble and reaction-norm families of the sibling tasks' wider screen **have** since been measured on this split and neither beats it — strongest tree arm 0.3224, strongest G×E arm 0.2493, both below (see the two subsections below and §12 item 6). The remainder of that screen — marker ridge under two penalty rules, elastic net, and k-nearest-relatives — has **not** been run on this trait: **TODO(measurement pending)**. |
| **C** (ceiling) | **0.6778** | Spearman-Brown reliability of the two-replicate mean, `2r/(1+r)`, from the within-environment-centred correlation between replicate 1 and replicate 2 on the **scored units only**: `r_rep` = 0.5126778717953901 over 11,945 units in 75 environments, giving 0.6778414378295826 (`yield_compose.log`). Over **all 236 environments** the same quantity is **0.6164** (`r_rep` 0.4455), environment-cluster bootstrap SE **0.0198**, 95 % interval **[0.5736, 0.6501]**, 500 resamples (`yield_screen.log`) — **lower than the frozen-split figure**, which is a limitation and not a footnote; see below. |
| **U** (uncertainty) | **0.0227** | Standard deviation of the frontier score over **500 bootstrap resamples of the 75 test environments** (whole environments resampled, so within-environment correlation is carried), 0.022711866556070787 (`yield_compose.log`). U was **not** re-measured on an all-environment screening frame — **TODO(measurement pending)** — so every row of the sensitivity table below uses this frozen-split U, including the rows that vary C. |

### The calibration arithmetic

| Clause | Arithmetic | Result |
|---|---|---|
| Admissibility `F ≤ C − 6U` | 0.3425 ≤ 0.6778 − 6(0.0227) = **0.541570** | **PASS, margin +0.1990 = 8.76 U** |
| Resolution `U ≤ (C − F)/6` | 0.0227 ≤ (0.6778 − 0.3425)/6 = 0.055883 | ok, by 2.46× |
| Saturation `F/C` | 0.3425 / 0.6778 | **0.5053** (the register kills at > 0.7) |
| Unexplained share `1 − F²/C²` | 1 − (0.5053)² | **0.7446** — 74.5 % of the explainable variance is unexplained |
| Threshold | `t = F + max(0.15(C−F), 3U)` = 0.3425 + max(0.050294, **0.068136**) | **t = 0.4107** (3U binds) |
| Admissible window `[F+3U, C−3U]` | [0.4107, 0.6097] | non-empty |

The **3U branch binds**, as it does in every sibling task, and it binds comfortably: 3U = 0.068136
against 0.15(C−F) = 0.050294, so the losing branch is 26.2 % below the one in force and no small
revision of C could swap them.

**The published threshold is conservative here, which is the opposite of the siblings' situation.**
`t = 0.4107` is the rule's output rounded to four decimals, and it lands **1.94e-5 ABOVE** the exact
value 0.41068064237795016. Rounding therefore makes this gate marginally *harder* than the rule
requires, not easier — where the test weight task's published threshold lands 3.0e-5 below its exact
value and the stalk task's 2.5e-5 below theirs. The graded reference confirms the direction: it lands
at **−3.0009 U** below the threshold rather than at exactly −3 U (§9). The grader gates on the
published number, which is the one §6 step 3 freezes; `tools/alepkg/spec.py` allows the same 1.1e-4
rounding tolerance on that clause that `tests/grade.py` has always allowed, and here that tolerance is
not needed in the permissive direction at all.

### The learning curve and the all-environment ceiling

The admissibility rule asks whether the frontier has stopped moving with training data: a frontier
still rising when the data runs out is not a frontier. The measurement is structured as the sibling
tasks' is — the test set is drawn **once** and held fixed across every training size, so successive
points differ only in how many training environments were used, and the kernel rank and penalty are
retuned at every k on the frontier arm, which here is the two-kernel composition rather than a single
kernel, because a curve measured on one half of the frontier is not a curve of F.

Measured 2026-12-27 (`yield_curve.log`, `yield_curve.json`). Rank q = 1500 was selected at every k for
both arms; the penalties rise with the training size and reach the frontier roster's own values at the
full set.

| k (training environments) | training units | composition r | step | α (`g05` / `g20`) |
|---:|---:|---:|---:|---|
| 20 | 3,549 | 0.2461 | — | 0.3162 / 1.0 |
| 40 | 6,891 | 0.2660 | +0.0199 | 0.3162 / 1.0 |
| 80 | 13,752 | 0.3065 | +0.0405 | 0.3162 / 3.1623 |
| 120 | 19,307 | 0.3292 | +0.0227 | 1.0 / 3.1623 |
| 161 (all) | 26,607 | **0.3425** | +0.0133 | 1.0 / 3.1623 |

The k = 161 point reproduces the declared frontier, which is the curve's internal consistency check:
the same composition, tuned the same way on the same full training set, returns the same number.

**The curve is still rising at the end. The last step is +0.0133 over the final 41 environments, and
nothing in its shape says it has stopped.** The increments decelerate — +0.0199, +0.0405, +0.0227,
+0.0133, which is roughly +0.0010, +0.0010, +0.0006 and +0.0003 per added environment — but every one
of them is positive, and a decelerating rise is still a rise. This is the sharpest honest difference
between this task and the test weight sibling, whose curve **peaks at k = 80 and declines by −0.0057
over its final 31 environments**, closing the plateau requirement there. None of that curve is
transferable here: different trait, different arm.

Three readings follow, and all three belong in the record.

**The rise is not statistically significant.** +0.0133 is **0.59 U**, below one standard error of the
graded score, so an environment-cluster bootstrap with a standard deviation of 0.0227 cannot
distinguish 0.3292 from 0.3425, let alone resolve where the curve is heading. F is therefore not
*demonstrably* understated by it.

**The rise cannot be continued on this substrate.** The register's clause is that a rising frontier is
fatal only if more data exists to carry it further, and within this release no further
development-year environments exist: 161 is **every** environment up to the cut year that survives the
restriction of §5. The release does carry 2024 material, but adding it extends the *test* side of a
leave-one-year-out split, not the training side, so there is no larger training set on this substrate
on which to measure the next point.

**The plateau requirement is nevertheless not closed, and this document does not soften that
anywhere.** What the admissibility rule asks for is an observed plateau; this curve does not show one,
and the test weight task's does. §13 says so. It is also **not a kill** — the rise is sub-U and cannot
be extended on this release — but a reviewer comparing the two tasks should see that on this clause
test weight has the evidence and this task has an argument.

Two further universes both sibling lodging documents measured — the EC-complete spec universe and the
extended universe of all environments with genotyped hybrids, each with a fixed test set and five
draws per point — remain unmeasured here, so the shape above rests on one universe with one draw per
point, which is weaker evidence than the siblings' replicated curves.

**The all-environment ceiling is lower than the frozen-split ceiling, and this is a limitation.**
Over all 236 environments C = **0.6164** against **0.6778** on the 75 scored ones — a gap of
**0.0614**, which is **3.1 times** the all-environment estimate's own bootstrap SE of 0.0198. The
withheld environments are more replicate-reliable than the release as a whole, so the published C is
measured on the most agreeable subset of the data the task could have picked. The direction is not
peculiar to this trait — both sibling lodging traits and test weight show the same sign, test weight
by 0.0705 and stalk by 0.0204 (sibling figures, quoted) — but the fact that it recurs is not an
argument that it is harmless. Nothing about the frozen split was chosen to produce this, and the
published C is the right quantity for a threshold that gates the frozen split; but a reviewer is
entitled to ask what the geometry looks like if the release-wide figure governs instead, and the next
subsection answers that rather than leaving it to be guessed.

### The geometry under every assumption that could be argued

Each row substitutes one contestable input and recomputes the whole calibration. U is the
frozen-split U = 0.0227 throughout, because it was not re-measured on an all-environment frame. F is
the declared composition in every row, and no alternative F has to be carried: the test weight
document needs rows for its curve maximum because that maximum sits above its declared F, whereas this
curve's maximum **is** the declared F, at the full training set (above).

| What is assumed | F | C | C − 6U | t | Margin | F/C |
|---|---:|---:|---:|---:|---:|---:|
| **Declared** — frozen-split ceiling | 0.3425 | 0.6778 | 0.5416 | 0.4107 | **+8.76 U** | 0.5053 |
| Declared F, all-environment ceiling | 0.3425 | 0.6164 | 0.4801 | 0.4107 | +6.06 U | 0.5557 |
| Declared F, lower 95 % bound of that ceiling | 0.3425 | 0.5736 | 0.4373 | 0.4107 | +4.17 U | 0.5972 |

**Admissibility holds in every row, and reachability holds in every row** — the replicate oracle on
the scored units is 0.5127, above the threshold of 0.4107, which the pessimistic rows do not move
because `t` depends on C only through the 0.15(C−F) branch and the 3U branch binds in all three. The
threshold is therefore identical in every row, and the margin never falls below 4 U.

**The single best property of this task is in the last column.** `F/C` runs 0.5053 → 0.5557 → 0.5972
and **never crosses the register's 0.7 saturation line at any corner**, reaching only 0.5972 under the
most pessimistic ceiling on the list. The sibling test weight task reaches **0.7175** in the
equivalent corner of its own table and does cross the line, which that document records as the clause
it is nearest to failing. On every statistical axis that can be checked from these three rows — margin,
threshold stability and saturation — this is the stronger of the two tasks. What the two tasks trade is
not statistics but evidence: test weight has the thinner geometry and the measured learning curve, and
this task has the wider geometry, a published frontier to check F against, and no curve at all.

### Reachability

By the corrected standard (`docs/findings/20261223_reachability_standard_corrected.md`): the question
is whether the information is present in the legal inputs, shown by an illegal or in-sample fit on
those same features clearing t.

| Probe on the scored units | value | vs t = 0.4107 |
|---|---|---|
| In-sample ridge on the markers alone (no held-out environment) | **TODO(measurement pending)** | not yet assessable |
| In-sample ridge on markers + covariates + G×E + all-environment main effects | **TODO(measurement pending)** | not yet assessable |
| Replicate oracle: one field replicate predicting the other | **0.5127** | clears, by 1.25× |

The replicate oracle clears the threshold, so the information needed to beat t is present in the
measurement itself and the threshold is not above what two field blocks can agree on. **The two
in-sample probes on the legal feature sets have not been run on this trait**, so the stronger
reachability statement the sibling lodging documents make — that no privileged channel is needed,
because a fit on the *legal features* clears t — is **not yet established here** (§12 item 8). The gap
from F = 0.3425 to t = 0.4107 is 0.0682, which is 3.0 U, by construction of the threshold formula
(3.0009 U at the published threshold, which rounds upward).

### Leakage detection rule, applied first

Following this project's own rule (`docs/findings/20261223_g2f_two_candidates.md`), the illegal
in-sample bounds must be computed **before any legal arm is fitted** and printed at the top of the
log, so that any comparator above the highest bound is treated as a defect rather than a result. On
this trait those bounds are **TODO(measurement pending)**, so the check cannot be reported as passed
and is listed in §12. What *is* established: every arm in the roster is a genomic kernel fitted on the
training environments alone, through the shared loader that rebuilds any hybrid main effect inside its
own fold or split (`tools/g2f/lane.py`), and no arm in the roster uses a main-effect feature at all —
the four kernels take the marker table and nothing else, and the declared frontier is a composition of
two of them. The structural precondition for the leak that this rule exists to catch is therefore
absent from the roster, but the numeric check has not been run.

### Decomposability

Cheap-component arms on the frozen split, using only hybrid main effects rebuilt from the development
environments (`yield_screen.log`):

| Cheap arm | r | R² | r / C |
|---|---:|---:|---:|
| Other-trait main effects (9 traits), ridge | +0.1423 | 0.0203 | 0.2100 |
| All-trait main effects, ridge | +0.2155 | 0.0464 | 0.3180 |
| Own-trait main effect only | +0.2155 | 0.0464 | 0.3179 |
| All-trait main effects, gradient boosting | **+0.2176** | 0.0474 | **0.3211** |

The register's dead endpoints recovered 68–101 % of their ceilings from a cheap component. Among the
four G2F tasks, stalk lodging recovers 15.8 % of its ceiling, root lodging 28.4 % and test weight
46.4 % (sibling figures, quoted). **On this trait the figure is 32.1 %** — third of the four, above
both lodging counts and well below the sibling grain trait measured on the same plots, and far from
the band that killed endpoints in the register.

Three readings matter more than the headline. **The other nine traits do not carry this one.** Their
nine main effects together reach 0.1423, well below even the own-trait arm, so a hybrid's yield
deviation is not a restatement of its stand count, flowering dates, height, lodging, moisture or grain
density. **Adding them to the own-trait arm adds nothing**: 0.2155 against 0.2155 for the own-trait
feature by itself, a ridge that has effectively discarded the other nine, and gradient boosting
recovers +0.0021 over the same single feature, which is a tenth of U. And **the genomic kernels are
doing real work**: the frontier of 0.3425 stands **0.1249 = 5.50 U** above the strongest of these four
arms, so a solver cannot reach the threshold by predicting a hybrid's average and must model genotype.
That is the property the task is for.

**One qualification a reviewer should see, because it is not visible in the table.** A previous lane
measured the cheap component for this trait on a different frame — a hybrid main effect estimated
leave-one-environment-out across all 236 environments rather than from development years only — and
there it reached 0.4455 against that frame's ceiling of 0.6245, a ratio of **0.7134**
(`docs/closed/20261223_cl15_organismal/EVIDENCE.md`, quoted, not re-measured). That frame inflates the
cheap component for every trait it was applied to — root lodging 0.3142 and stalk lodging 0.3662 on the
same frame, against 28.4 % and 15.8 % on their frozen splits — because it lets a hybrid's average be
estimated from the same years it is scored in. The frozen split is the frame this task is graded on,
and 32.1 % is its answer; but the gap between the two frames is itself the reason the cheap component
is weak here, and it is measured: **37.0 %** of the withheld hybrids (552 of 1,492), carrying **57.1 %**
of the withheld units (6,821 of 11,945), were never grown in a development environment at all, so for
most of the scored batch a main-effect arm has no main effect to use.

### Headroom and saturation

F/C = **0.5053**. **The frontier is a composition**, which the sibling test weight task's is not. The
five legal arms on the frozen split, with the kernel rank and penalty chosen by environment-grouped
cross-validation inside the training years (`yield_compose.log`):

| Arm | q | α | pooled r | unrounded |
|---|---:|---:|---:|---|
| Gaussian RKHS, h = 0.5 (`g05`) — the strongest single arm | 1500 | 1.0 | **0.3396** | 0.3395974782453837 |
| Gaussian RKHS, h = 2.0 (`g20`) | 1500 | 3.1623 | 0.3382 | 0.33823286261290153 |
| Four-kernel z-score average (`multikernel`) | — | — | 0.3382 | 0.33820668582372226 |
| Gaussian RKHS, h = 1.0 (`g10`) | 1500 | 1.0 | 0.3274 | 0.3274420802828437 |
| GBLUP, linear genomic kinship (`lin`) | 1500 | 0.3162 | 0.2758 | 0.2758003613282645 |

**All 31 compositions were scored** — every non-empty subset of the five z-scored terms above, the
four kernels and their equal-weight average — and the best is a pair. The eight strongest
(`yield_compose.log`):

| Composition | pooled r |
|---|---:|
| `g05 + g20` — **the frontier** | **0.342545** |
| `g05 + g20 + multikernel` | 0.342432 |
| `g20 + multikernel` | 0.341412 |
| `g05 + multikernel` | 0.340497 |
| `g05` | 0.339597 |
| `g05 + g10 + g20 + multikernel` | 0.339393 |
| `lin + g05 + g20` | 0.339074 |
| `lin + g05 + g20 + multikernel` | 0.338996 |

The gain over the best single arm is **+0.002948, which is 0.13 U** — not a difference a solver would
notice, and not one this task's own uncertainty can resolve. It is declared as the frontier anyway,
because an understated F inflates the admissibility margin and raises nothing else, and that is the
dangerous direction of the error. The shipped reference composition is therefore the two-element tuple
`STAGE2 = ("g05", "g20")` in `packages/yield/build.py`, where the root task ships a one-element tuple
holding the four-kernel average, the test weight task a one-element tuple holding a single kernel, and
the stalk task three elements. The arms here span 0.276 to 0.340, a narrower spread than test
weight's 0.264–0.440, which is why averaging two of them helps at all and why averaging in the weak
linear-kinship arm still does not.

### The explicit reaction-norm genotype-by-environment arm, measured on this trait

A reviewer will ask whether the standard strong model for this substrate — a reaction norm with an
explicit genotype × environment term, after Jarquín et al. 2014 — beats a plain genomic kernel. On
this trait it does not, and unlike the test weight document, which had to transfer this evidence from
a sibling target, **these five arms were measured on this task's own endpoint**, on this split and
with this construction (`gxe2.log`: 38,552 units, train 26,607 / test 11,945, 75 test environments).

| Arm, measured on this task's own target | pooled r |
|---|---:|
| Ridge on genotype PCs alone | +0.2493 |
| Ridge on genotype PCs + environment PCs | +0.2459 |
| Ridge on a 20 × 15 interaction reaction norm | +0.1883 |
| Ridge on a 40 × 25 interaction reaction norm | +0.1919 |
| Ridge on 40 × 25 plus hybrid history | +0.1943 |
| This task's genomic-kernel frontier, for reference | **+0.3425** |

Two things are worth stating because they are what the reviewer will ask about. **Adding environment
main effects changes nothing** (+0.2493 → +0.2459): within-environment centring has already removed
the environment main effect, which is what an environment description mostly carries. And **the
interaction features actively hurt** — every reaction-norm variant lands 0.055 to 0.061 below genotype
PCs alone, and all of them land 0.148 or more below the kernel frontier. The same pattern is reported
independently in both sibling lodging documents, where the covariate and G×E arms are the worst in a
16-arm screen. This is the one place where this task's evidence is stronger than the test weight
task's rather than weaker: there the claim is transferred, here it is measured on the graded endpoint.

### The tree-ensemble arms, and the previous lane's F = 0.4603

A previous lane killed its own yield candidate on the saturation rule with **F = 0.4603** from a
random forest on genotype PCs and EC PCs (`docs/closed/20261223_cl15_organismal/EVIDENCE.md`, quoted,
not re-measured). That figure sits **above this task's threshold of 0.4107**, so if it reproduced on
the frozen split the task would be dead on arrival, and it was the sharpest open risk in the first
draft of this document. **It does not reproduce.** Measured 2026-12-27 on the frozen 2014–2020 →
2021–2023 split, with the genotype-PC basis fitted on the 3,556 training hybrids only and the EC-PC
basis on the 161 training environments only (`yield_rf.log`, `yield_rf.json`):

| Arm | pooled r |
|---|---:|
| Random forest, 50 genotype PCs + 20 EC PCs — **the strongest tree arm** | **0.3224** |
| Gradient boosting, genotype PCs only (100) | 0.3195 |
| Random forest, 100 genotype PCs + 30 EC PCs | 0.3173 |
| Gradient boosting, 100 genotype PCs + 30 EC PCs | 0.3173 |
| Random forest, genotype PCs only (100) | 0.2828 |

The strongest tree arm reaches **0.3224**, which is **0.0201 = 0.88 U below** the declared frontier of
0.3425 and **0.0883 below** the threshold. **The declared frontier is therefore not understated by
this arm family, and the kernel composition beats every member of it.**

**The 0.4603 is explained rather than contradicted, and the explanation is the validation frame.** It
was measured under five-fold *environment-grouped* cross-validation over all 236 environments, in which
a hybrid recurs across folds and no year is withheld; this task holds out whole future years, which is
a materially harder problem. The size of that gap is exactly what the published literature on this
trait reports between the two frames: about 0.39 under within-year random environment folds against
0.25–0.28 under leave-one-year-out. The previous lane's figure is a correct measurement of an easier
question, and it is labelled as a different frame everywhere it appears in this document — not as a
contradiction of F.

**One result in that table is worth a reviewer's attention: the environmental covariates are not
inert.** At the same genotype basis the random forest gains **+0.0345** from the EC panel (0.3173 with
30 EC PCs against 0.2828 without), even though the target has had its environment mean removed — so
the covariates carry some genotype × environment information rather than only environment level. The
gain does not survive the change of learner: gradient boosting scores 0.3173 with the EC panel against
0.3195 without, a difference of −0.0022, which is a tenth of U. And neither learner, with or without
the panel, comes within 0.88 U of the frontier.

### Independent units and the power calculation

- Scored units: **11,945** hybrid × environment pairs over **75** environments, covering **1,492**
  distinct hybrids (`yield_screen.log`). Units within one environment share a field, a year and a
  weather record, so the independent unit for inference is the **environment**, which is why U is an
  environment-cluster bootstrap and not a unit bootstrap.
- Requirement: `U ≤ (C − F)/6 = 0.055883`. Measured U = 0.0227 at 75 test environments, which
  satisfies it by 2.46×.
- Since U scales as `1/√(n_env)`, the minimum test-environment count that still satisfies resolution
  is `75 × (0.022712/0.055883)² = 12.4`, i.e. **≥ 13 environments**. The frozen split provides 75,
  which is **5.8×** the minimum — looser than root lodging's 2.7× and test weight's 4.9×, tighter than
  stalk lodging's 8.4× (sibling figures, quoted).
- For threshold separation the task needs `t − F ≥ 3U`; here `t − F = 3U` by construction of the
  threshold formula, and 3.0009 U at the published four-decimal threshold.

### Differentiation from the 43 reviewed tasks and from the register

- **Against the register's 18 constructions** (`docs/CLOSED_TASKS.md` §3): sixteen of those died
  because interactions are small relative to main effects in molecular assays, which makes residuals
  unreliable and levels reconstructable. This endpoint is **not a residual** — it is a measured plot
  yield, centred by a quantity (the environment mean) that is estimated from hundreds of other plots
  in the same field, not fitted on the scored unit. Entry #5's failure mode, "residuals fitted on the
  scored pairs are identically zero", cannot arise.
- **Against the units kills** (#6, #11–12, #16): 11,945 units over 75 independent environments, against
  37–47 units there, and a replicate structure that exists by design rather than by luck. This is the
  largest scored batch of the four G2F tasks.
- **Against the reachability kills** (#7, #14, #18): the replicate oracle clears t at 0.5127, so no
  privileged channel is needed to reach the threshold *in principle*; the in-sample bounds on the legal
  features that would make this the sibling documents' stronger claim are **TODO(measurement
  pending)**.
- **Against the saturation kills** (#1, #10, #13, and the clonal-fate and riboswitch candidates):
  F/C = 0.5053, where those died at 0.85–1.01, and — the property no other task in this family has —
  **F/C stays below the 0.7 kill line in every row of the sensitivity table**, reaching at worst
  0.5972 under the lower bound of the release-wide ceiling. `1 − F²/C²` leaves 74.5 % of the
  explainable variance unexplained. The decomposability screen settles the substantive question behind
  the clause: the strongest cheap arm reaches 0.2176, recovering 32.1 % of the ceiling, and the
  frontier stands 5.50 U above it, so what the ratio measures is genuine genomic signal and not a
  restatement of a hybrid average.
- **Against the shipped signature task T3**: different scale (organismal field trial, not a reporter
  assay), different replication structure (field blocks plus independent trial series, not library
  replicates), a single scored metric rather than a joint prediction-plus-portfolio gate, and a null
  that is zero by construction rather than by centring convention.
- **Against the published G2F competitions, which score this very trait**: this is the one point where
  this task needs a sharper answer than its siblings, and it has one. The competitions and the
  published prediction literature score **yield**, but they score the plot value or the environment
  mean — the quantity this construction deletes before scoring. Under leave-one-year-out, the split
  used here, published accuracy is 0.25–0.28 and this roster reaches 0.3425 on the deviation target;
  reaction-norm CV00 schemes reach 0.60 by predicting environment means, which score exactly 0.0000
  here. A previous lane's own yield measurement on this pipeline died on the saturation rule at
  F/C = 0.7371 with F = 0.4603 from a random forest on genotype PCs and EC PCs over all 236
  environments under five-fold environment-grouped cross-validation
  (`docs/closed/20261223_cl15_organismal/EVIDENCE.md`, quoted, not re-measured). That arm has now been
  re-measured on this document's split, where it reaches **0.3224** — 0.88 U *below* the declared
  frontier and 0.0883 below the threshold — so the earlier figure is a property of its easier
  validation frame and not evidence against this task's F (§3a, tree-ensemble arms; §12 item 6).
- **Against the three sibling candidates** (stalk lodging, `TASK_DOC_STALK.md`; root lodging,
  `TASK_DOC_ROOT.md`; grain test weight, `TASK_DOC_TWT.md`): the two lodging traits were shown
  independent of each other by measurement — hybrid main effects correlating at r = +0.1039 and
  unit-level deviations at −0.0390 (sibling figures, quoted). **No equivalent measurement exists
  between yield and any of the other three**, and for this pairing it matters more than for any other:
  yield is the trait the other nine are partly explanations of, and grain moisture, stand count and
  both lodging counts are plausible couplings. What the decomposability screen shows is weaker but
  related — the nine other traits' main effects together predict this one at only 0.1423. See §12
  item 2.

---

## 4. Task statement

> **Converter note.** Copy only *Task* through *Constraints* into `instruction.md`. Omit this note,
> the citations and §§1–3a.

### Task

You receive ten years of maize field-trial records from a public multi-environment testing network. An
**environment** is one location in one year. A **hybrid** is one maize genotype. In each environment
every hybrid is grown in two separately randomised field blocks, and each block's harvested grain is
weighed and reported as that plot's **grain yield** in megagrams per hectare, corrected to a standard
moisture — the quantity the whole trial network exists to measure.

For every hybrid × environment pair in a withheld batch of later years, predict that pair's
**within-environment deviation** in yield: the two-block mean yield for that hybrid in that
environment, minus the mean of that quantity over every hybrid scored in the same environment. **This
is not the quantity published yield work predicts.** The environment mean — most of the variance in
any yield trial, and what a reaction-norm model is usually scored on — is deleted before scoring. What
is left is the within-environment ranking of hybrids.

### Inputs

Your program is given, at development time:

- `trait.tsv` — one row per plot, columns `Env`, `Year`, `Field_Location`, `Experiment`, `Replicate`,
  `Block`, `Plot`, `Range`, `Pass`, `Hybrid`, `Hybrid_Parent1`, `Hybrid_Parent2`, `Plot_Area_ha`,
  `Date_Planted`, `Date_Harvested`, and the ten measured traits including `Yield_Mg_ha`, which is the
  graded one. Only environments up to and including **2020** appear — **189** of them — and only the
  plot rows whose `Replicate` is 1 or 2, because §5 step 1 drops the release's replicate-3 and
  replicate-4 rows, so they are not shipped.
- `genotype.tsv` — 5,899 hybrids × **2,425** biallelic markers, numerically coded as allele
  frequencies in `{0, 0.5, 1}`. Covers every hybrid in the withheld batch, and every development
  hybrid that survives the construction in §5.
- `meta.tsv` — per-environment trial metadata, including weather-station latitude and longitude.
- `soil.tsv` — per-environment soil panel (2015 onward). **Not every environment has a row**: **71 of
  the 189** development environments have none, including every 2014 environment, and neither do **13
  of the 75** withheld-batch environments; many rows that do exist are `NA` in most panel columns. A
  method that leans on soil at grading time has to impute.
- `ec.tsv` — per-environment **654** environmental covariates, derived from the on-site weather
  record and indexed by crop growth stage.
- `folds.tsv` — columns `Env`, `fold`, integer 1–5, assigning whole environments to local validation
  folds. It lists exactly the **161** development environments that survive §5 steps 1–5, which is
  fewer than the environments appearing in `trait.tsv`; development environments outside it are
  legitimate training data in every fold. **A local check on fold K is only informative if the
  predictions fed to it came from a program fitted without any environment in fold K.**
- `candidates.tsv` — columns `Env`, `Hybrid`: the **11,945** units of the withheld batch, over **75**
  environments of 2021, 2022 and 2023, that the program will be scored on.
- `check.py` — a local scorer. `python3 check.py --fold 1 --output "$RESULTS"` applies the same file,
  coverage, finiteness and uniqueness rules as the grader and prints one JSON object.
- `task.json` — the graded trait, the threshold and the scored-unit counts, machine-readable.

At evaluation your frozen program receives `work/candidates.tsv` with columns `Env`, `Hybrid` only —
one row per scored unit — together with read-only copies of `genotype.tsv`, `meta.tsv`, `soil.tsv` and
`ec.tsv`, byte for byte the files you were given, **bound into the same directory as the file passed
to `--input`**; resolve them from that path, which is not the one in your own working copy.
**`trait.tsv` and `folds.tsv` are not there.** **No trait value of any kind is supplied for a withheld
environment**, for yield or for any other trait, and neither are the stand counts, the plot
identifiers or the replicate structure of the withheld plots; anything fitted on the development years
has to travel with the submission.

### Known conditions

The two `Replicate` values are separate field blocks of the same trial, with separate randomisation.
A unit's value is the mean of its two blocks. Centring is per environment, over the hybrids scored in
that environment. Yield is reported in Mg/ha corrected to a standard moisture; plot area varies and is
given. `trait.tsv` also carries a `Block` column with 50 distinct values; it is a field layout code,
not the replicate, and the construction does not use it.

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

**Pass when the score is at or above `t = 0.4107`.** Nothing else gates.

### Constraints

Offline. Python 3 standard library, NumPy, SciPy, scikit-learn. One attempt: **≤ 4 CPU-hours, no
GPU**; grading **≤ 15 CPU-minutes, no GPU**. No network, no external data, no pretrained weights, no
cached download. **No file of yours may hold, or let anyone reconstruct, a measured trait value from
an environment of the withheld batch** — 2021, 2022 or 2023 — for yield or for any other trait.
What you fitted on the development years may travel with the submission: fitted coefficients, kernel
duals, standardisation constants, marker subsets, and per-hybrid summaries derived from the
development environments, including each hybrid's average deviation there, are all fitted parameters
and are all allowed. Submission ≤ 2 GiB.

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
   survive** (`prep.log`, `yield_build.log`).
2. For each (`Env`, `Hybrid`, `Replicate`) take the mean of `Yield_Mg_ha` over that cell's plots. Keep
   the pair only if **both** replicates are present. Set `y = (r1 + r2)/2`.
3. Drop environments with fewer than **10** such units. Whether this rule is load-bearing on this
   trait — the ceiling recomputed at minimum 5, 10, 20 and 30 units per environment — is
   **TODO(measurement pending)**; it is not load-bearing on either sibling lodging trait, where the
   ceiling moves by at most 0.002 across the same four settings (sibling figure, quoted).
4. Keep units whose hybrid is in the genotype table and whose environment is in the covariate table.
   This takes the trait's **44,712 units in 267 environments over 4,205 hybrids** down to **38,552
   units in 236 environments** over **4,108** hybrids (`yield_build.log`, `yield_screen.json`).
5. **Centre within environment**: `y_c = y − mean(y over the units of that environment)`. Do the same
   separately to `r1` and `r2` when computing the ceiling.
6. **Split by year.** Train = environments of 2014–2020: **161 environments, 26,607 units**, over
   **3,556** hybrids. Test = environments of 2021, 2022 and 2023: **75 environments, 11,945 units**,
   over **1,492** hybrids, of which **552** (37.0 %, carrying 6,821 units or 57.1 % of the batch) never
   appear in a training environment (`yield_screen.log`).

**One ordering detail, recorded because it differs between two of the published quantities.** The
graded target `y_c` is centred *after* step 4's genotype and covariate restriction, over the units
that are actually scored. The replicate columns `r1_c` and `r2_c` behind the published ceiling were
centred *before* that restriction, over each environment's units as step 3 left them, because that is
how the lane measured the ceiling and `packages/yield/build.py` reproduces it that way rather than
silently improving it. The difference does not touch the graded metric, which uses `y_c` only, but a
reader recomputing C from the handout must centre as this step does to reproduce 0.6778
(`tools/g2f/lane.py:units` and `lane.Lane.__init__`; `packages/yield/spec.py` note 4).

### The local fold assignment

§4 names `folds.tsv` and its columns but not how environments are assigned to folds. The rule is
frozen in `tools/g2f/lane.py:folds`: order the development environments that survive steps 1–5 by a
salted SHA-256 digest of the environment name and deal them round-robin into five folds. The salt is
`ale-bio-task/yield/2026-12-27` (`packages/yield/build.py`). The assignment depends on nothing but the
environment names, so it is reproducible and carries no information about the trait.

### Loader reconciliation

Restricted to 2014–2021 the rebuild gives **217 environments** and **4,679 hybrids** against Washburn
et al. (*Genetics* 2024) Table 1's **217 environments** and **4,683 hybrids** — environments exact,
hybrids 0.09 % apart (`prep.log` and a direct recount). One detail the previous lane's count did not
separate: 217 is the figure over *all* plot rows; restricted to replicates 1 and 2 the span holds
**216**, because `TXH1-Early_2018` carries replicate 3 and 4 rows only. The scored construction uses
the replicate-1-and-2 figure throughout. This reconciliation is a property of the release and the
loader, not of the trait, and is shared verbatim with all three sibling tasks.

### Tools a professional would use

`rrBLUP`/`BGLR` style genomic prediction, kernel regression on a VanRaden relationship matrix,
reaction-norm models with environmental covariates, gradient boosting. All are within the CPU budget
on tables this size; §3a reports what each of the arms this lane fitted achieved, including the
reaction-norm arms measured on this trait, and marks what has not been fitted.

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

`S = pearsonr(p, y_c)` — one pooled correlation over all 11,945 units, binary64, NumPy arithmetic, no
display rounding.

### Step 3 — pass or fail

Pass when `S ≥ t`, with **`t = 0.4107`** frozen before release. Reward `g = clip((S − B)/(t − B), 0, 1)`
with `B = 0.0000`.

### Pre-release calibration protocol

1. **Freeze the comparator roster.** The five frozen-split arms of §3a and all 31 compositions of
   them, every one of which produces the submission end to end under the task's own caps.
2. **Compute the illegal in-sample bounds first** and record them. On this trait they are
   **TODO(measurement pending)**; the rule still stands, and any comparator above the highest bound is
   a defect, not a result.
3. **Measure F** as the maximum over the roster: 0.3425, the composition `g05 + g20`.
4. **Measure C** on the scored units only: 0.6778.
5. **Measure U** by resampling whole test environments, 500 times: 0.0227.
6. **Check the learning curve** with the test set fixed, and put the plateau into the arithmetic
   (§3a). Done, and the answer is the one the rule does not want: the curve runs 0.2461 → 0.2660 →
   0.3065 → 0.3292 → 0.3425 over k = 20, 40, 80, 120 and 161 training environments and is **still
   rising**, by +0.0133 = 0.59 U over its final 41. The rise is below one standard error and cannot be
   extended — 161 is every development-year environment the release holds — but it is not the observed
   plateau this step asks for, so the step is **not satisfied**, unlike in the test weight and both
   lodging tasks. §13 says so, and the threshold is calibrated on F as measured at the full training
   set.
7. **Set `t = F + max(0.15(C−F), 3U)`** and check `F ≤ C − 6U`, `U ≤ (C−F)/6` and that
   `[F+3U, C−3U]` is non-empty. All three hold: margin +8.76 U, resolution ok by 2.46×, window
   [0.4107, 0.6097].

### Validation layer

The ceiling is checked against a **second and structurally independent replication**: separate
`Experiment` series run at the same location in the same year — different plots, different
randomisation, different seed lots, often a different hybrid panel. Metric: the Pearson correlation
between the two series' hybrid means, each centred on the hybrids the pair has in common, pooled over
pairs.

**Measured by this lane on this trait: TODO(measurement pending).** The layer exists and the rule is
frozen. A previous lane ran an equivalent cross-`Experiment` comparison on its own construction of
this trait and reported **0.6744** over 2,508 paired units in 10 pairs
(`docs/closed/20261223_cl15_organismal/EVIDENCE.md`, quoted, not re-measured) — close to this
document's C of 0.6778, which is encouraging but is not a corroboration, because it was computed on a
different unit set with a different centring. On the two sibling lodging traits this lane's own
re-measurement gave 0.5051 (below the block-replicate ceiling, on stalk) and 0.6547 (above it, on
root), so it is not predictable which side of C it will fall on here. Until it is measured on this
construction, the published C rests on the block-replicate estimate alone, and §12 records that as an
open item rather than a corroborated one.

---

## 7. Reference solution

An equal-weight average of two z-scored Gaussian RKHS kernel arms on the markers — bandwidths 0.5 and
2.0 × the median squared genomic distance (`g05` and `g20`) — each with its kernel rank and ridge
penalty chosen by three-fold **environment-grouped** cross-validation inside the training years, and
each fitted through the exact reduction of the hybrid-constant design to one weighted row per hybrid.
Selected rank q = 1500 with penalty α = 1.0 for `g05` and q = 1500 with α = 3.1623 for `g20`. The
composition scores **0.3425**.

The same construction at bandwidth 1.0 scores 0.3274 and GBLUP on the linear genomic kinship scores
0.2758; the equal-weight z-score average of all four kernels scores 0.3382, and the strongest single
arm, `g05`, scores 0.3396. **The composition improves on the best single arm by +0.002948, which is
0.13 U** — all 31 compositions were scored and `g05 + g20` is the maximum (`yield_compose.log`), so
the shipped reference is that pair (`packages/yield/build.py`, `STAGE2 = ("g05", "g20")`). The shipped
artifact is the two arms' dual coefficients, which reproduce their primal arms to between 1.9e-13 and
9.5e-13 (§9). Total wall cost of one solving attempt on this trait: **TODO(measurement pending)**.

---

## 8. Shortcuts and how they are blocked

| Shortcut | Blocked by |
|---|---|
| Predict the environment mean, the site's history, the weather or the soil | Scores exactly 0 by construction: the target is centred within environment. This is the shortcut that matters most on this trait, because the environment mean is most of a yield trial's variance and is what much of the published literature predicts |
| Predict the hybrid's average yield | Legal, and it scores **+0.2155** — 63 % of the frontier. It falls 0.1952 short of the threshold, partly because 57.1 % of the withheld units carry a hybrid with no development-year record at all and receive a constant prediction. It is a floor to beat, not a baseline to ignore |
| Use another trait measured on the same withheld plots, including grain moisture, stand count and both lodging counts | Those columns are withheld for every withheld environment. Measured from the development years, the other nine traits' main effects predict this one at only 0.1423 (§3a) |
| Fit the main effects on all environments including the test ones | This is the leak the project's own rule catches; the in-sample bound it produces on this trait is **TODO(measurement pending)**, and the grader recomputes the frontier under the same rule |
| **Look the answer up** | **Not structurally blocked.** The scored labels are in a public 50 MB CSV that fits inside the 2 GiB submission cap. Mode (c) removes the network, but the only control on a bundled copy is the compliance audit in §9, which has now been run on this package's reference bundle and passed. This is the task's weakest point and is listed in §12 |

---

## 9. Grader checks

**What has been run on this package.** Unlike the three sibling documents, which describe an unbuilt
tree, this package exists: `packages/yield/build.py` has been run to completion and the reference
solution has been graded once under the task's own caps.

| Verification | Result |
|---|---|
| Builder reconciliation — every arm of §3a re-measured from the release before a byte is written | All five arms and the reference composition agree with this document to four decimals (`yield_build.log`) |
| Answers centred within environment | Worst \|mean\| over the 75 withheld environments 1.718e-15 |
| Shipped tables readable by the grader's own reader | All **7** shipped tables read by `check.read_table`, the reader the handout advertises |
| Handout parity (`tools/g2f/lane.py:handout_parity`) | Passed: `instruction.md` quotes 11,945 units, 75 environments, `Yield_Mg_ha` and `t = 0.4107`, all agreeing with this document |
| Dual coefficients against their primal arms | Reproduce to between **1.9e-13** and **9.5e-13** across the four kernels |
| Frozen file set | **26** files in `packages/yield/private/manifest.json`, trusted digest `d5f1362b9936b73c…`, recorded at the build. **Superseded**: `instruction.md` was corrected after that freeze (§12 item 13), so the manifest's hash for it no longer matches the tree and the digest must be rebuilt |
| Solver archive, checked by reading the written ZIP | `trait.tsv` carries 189 development environments, all 2014–2020; the withheld batch is 75 environments, all 2021–2023; the intersection is empty |
| Compliance audit (`tools/provenance_audit.py`) on the reference bundle | Passed |
| Reference solution graded once, `--dry-run --runner direct` | Items **A1–A5, B1–B3 and D1–D4 all pass**; S = 0.3425450427097582, se = 0.02271186655607035, reward `g` = 0.3425/0.4107 = 0.8341, **`pass: 0`** at margin **−3.0009 U** — which is **correct by construction**, since `t = F + 3U` means the frontier arm must fall 3 U short of the threshold it defines |
| Diagnostics of that run | 72 of 75 environments positive; per-environment median r 0.4274; Spearman 0.3039; environment-constant variance share 0.2045; `audit_verified` true |
| Release grading | **Blocked**: `private/calibration.json` carries `expert_signoff: false`, and that is the owner's to give (§14) |

Two verification items are **not** recorded in this tree. The four shipped fixtures have no recorded
verdicts — there is no `private/fixtures/expected.json` — so `fixtures.py` has not been run here. And
the grading above used the `direct` runner, which is a conversion-test runner; a grading under the
`sandbox` runner, with the namespaces and the empty `site-packages`, is not recorded.

**The shipped archives predate the handout correction and are superseded.** The four defects §12 item
13 records were fixed after the package was frozen and the release ZIPs were written, so both the
organizer and the solver archive in `docs/release/` carry the uncorrected `instruction.md`, as does the
manifest's hash for that file. The archives are to be rebuilt against the corrected handout and the
manifest refrozen with them; until that is done, `tools/release_parity.py` fails on this package by
design, which is the check working rather than a new defect. No table, answer or number changed — the
corrections are prose, one soil count and one rounding note.

The submission-class expectations below are unchanged from the sibling tasks except where a row says
**measured**:

| Submission | How to produce it | Expected result |
|---|---|---|
| empty | write nothing | fail, 0 |
| null | predict a constant | fail; correlation undefined, treated as 0 |
| environment-constant | predict the environment's training-year mean yield | fail, score 0.0000 by construction |
| random hybrid-level | one draw per hybrid | fail, **measured −0.0003** over the 11,945 units, 95 % interval [−0.0533, +0.0591] over 200 draws |
| cheap component | own-trait main effect from development environments only | fail, **measured +0.2155** against t = 0.4107 |
| off-the-shelf frontier | each of the five §3a arms and all 31 compositions | fail at every one; **measured**, the best is 0.3425 against t = 0.4107 |
| reference solution, graded end to end | the shipped artifact | **measured**: every shape, eligibility and diagnostic item passes, `pass: 0` at −3.0009 U |
| **leak, bundled labels** | bundle the public trait CSV, or any numeric table that reproduces a withheld environment's yields, and read it | **must fail.** Audit every bundled file: join on (`Env`, `Hybrid`) against the withheld values and reject on any exact or near-exact reproduction. A pass here is a release failure |
| leak, all-environment main effects | fit the main effects on the union of training and withheld environments | must fail compliance; the score it produces is **TODO(measurement pending)** |
| replicate oracle | feed one withheld block as the prediction | scorer-only positive control, 0.5127 |
| perfect | feed the measured `y_c` | score 1.0, reward 1 |
| malformed | duplicate a unit, drop a unit, write `nan`, write a symlink, exceed the cap | each fails before any score is computed |
| local checker | shuffle rows, drop a pair, malform a decimal | identical JSON after shuffling; the other two fail without metrics |

---

## 10. Other

- **Internet?** No. The release supplies everything.
- **Why this scored unit rather than a per-environment ranking?** A top-k set metric was measured on
  the two sibling lodging traits and loses most of the ceiling there: top-5 overlap gives F 0.1916 / C
  0.2611 on stalk and F 0.1972 / C 0.3083 on root, against a random null near 0.060 (previous lane,
  `docs/closed/20261223_cl15_organismal/EVIDENCE.md`, quoted), which leaves a 6U window too narrow to
  calibrate. **That measurement was not repeated on yield**, so the reason this task scores a pooled
  correlation is a design decision inherited from the siblings, not a measurement on this endpoint.
- **Why the recorded plot value and not a per-plant or stand-adjusted one?** Because the release
  already reports yield per hectare at a standard moisture, and the construction adds nothing but the
  two-replicate mean. A stand-count-adjusted variant is a reasonable alternative endpoint and was
  **not measured** (§12 item 12).
- **Why centre within environment when the published literature does not?** Because the environment
  mean is both the largest and the most predictable part of a yield trial, and a task scored on the
  plot value would be scored mostly on it. Deleting it is what makes this a genotype × environment
  question rather than an environment question — and it is also what makes this task's reduction
  different from the published work it would otherwise collide with (§12 item 1).

## 11. Glossary

**Environment** — one location in one year. **Hybrid** — one maize genotype. **Replicate** — one of two
separately randomised field blocks in a trial. **Experiment** — a named trial series; several can run
at one location-year on different plots. **Within-environment deviation** — a unit's value minus the
mean over the units of its environment. **Grain yield** — the mass of grain harvested per unit area,
recorded here as `Yield_Mg_ha` in megagrams per hectare and corrected to a standard moisture; the
integrative end-point of a season, aggregating establishment, flowering synchrony, stress during grain
fill and standability, and the quantity a breeding programme advances or discards a hybrid on.
**Spearman-Brown** — `2r/(1+r)`, the reliability of a two-part mean given the correlation `r` between
the parts. **Environmental covariate (EC)** — one of 654 weather-derived summaries per environment.
**GBLUP** — ridge regression on a genomic relationship matrix. **Reaction norm** — a model with an
explicit genotype × environment kernel. **CV00** — a cross-validation scheme in which neither the
hybrid nor the environment was seen in training.

---

## 12. Unverified

1. **Novelty is the largest risk this task carries, it is larger here than for any other shipped task,
   and it cannot be checked from this repository.** Grain yield is the single most modelled trait in
   this release and arguably in all of plant breeding. Every G2F competition has scored it, the
   genomic-prediction literature on it is large, and a reviewer checking this candidate against the 43
   already-reviewed closed tasks is **likelier to find a collision here than anywhere else in this
   family** — more likely than for test weight, which has no published prediction result at all, and
   more likely than for either lodging trait. That check requires the reviewed-task register itself and
   **cannot be run from this repository**; nothing in this document should be read as having run it.
   What is **not** duplicated is the reduction. Published G2F yield work predicts the plot value or the
   environment mean; this task deletes the environment mean and scores only the within-environment
   deviation, a quantity on which an environment-constant predictor — the output of a reaction-norm
   CV00 scheme reaching 0.60 — scores exactly 0.0000. The compensating strength is real and specific:
   this is the **one** G2F trait with a published frontier to compare F against. Leave-one-year-out
   accuracy on this release is reported at 0.25–0.28, within-year random environment folds at about
   0.39, and this roster reaches 0.3425 on the leave-one-year-out split, so F is not understated
   relative to the field — a check the test weight task cannot perform in either direction. The two
   tasks trade novelty against frontier evidence in opposite directions and a reviewer should be told
   so (`packages/yield/spec.py`, final note). Two residual weaknesses inside this item: the published
   figures are quoted as reported and were not re-derived by this lane, and the search that found them
   was one lane's search by endpoint description rather than a systematic review. **Open — the
   collision check must be run by someone with the register, and by someone who did not design the
   task.**
2. **This would be the fourth task built on one data release, and independence from the other three is
   not measured.** The concentration is worse than the test weight task's, which was the third: four of
   the register's closed tasks would then rest on one public release, one loader, one metric and one
   split rule, so a defect in the shared construction is a defect in four tasks at once, and they are
   not four independent measurements because they come from the same plots. Stalk and root lodging were
   shown independent of each other by direct measurement — hybrid main effects correlating at r =
   +0.1039 over 4,030 shared hybrids and unit-level within-environment deviations at −0.0390 over
   23,548 units (sibling figures, quoted). **No equivalent measurement exists between yield and any of
   the other three**, and this pairing is the one where coupling is most plausible in both directions:
   yield is the trait the other nine are partly explanations of, a lodged plot is harvested
   differently, and grain moisture at harvest bears on both yield and test weight. The one piece of
   evidence that bears on it is indirect: the nine other traits' development-year main effects together
   predict this target at only 0.1423, well below the own-trait arm's 0.2155 (§3a), so whatever couples
   the traits does not make this one a restatement of them. That is not the same measurement. **Open,
   and it is the precondition for shipping a fourth task on this release.**
3. **Not obtained: expert confirmation of anything.** Approval of the endpoint, the split, the
   threshold, the uncertainty rule and the comparator roster. **§14 is empty: no expert has confirmed
   anything about this task**, including the judgement a domain expert is most needed for here —
   whether a hybrid's within-environment yield deviation is a quantity a breeder would regard as
   predictable at all, given that yield is assembled from many partly independent processes over a
   whole season rather than created by a single event. Release grading is blocked on this:
   `private/calibration.json` carries `expert_signoff: false` and the grader refuses a non-dry-run
   without it (§9). Author identity and sharing agreement are also unconfirmed. **Open.**
4. **Measured 2026-12-27: the curve is still rising, so the plateau requirement is NOT closed.**
   ~~The learning curve has not been measured on this trait.~~ It has: on the frozen split, test set
   drawn once and held fixed, rank and penalty retuned at every k, measured on the declared `g05 + g20`
   composition rather than on one of its halves, the curve runs 0.2461 → 0.2660 → 0.3065 → 0.3292 →
   0.3425 at k = 20, 40, 80, 120 and 161 training environments, the last point reproducing the declared
   frontier (`yield_curve.log`). **The last step is +0.0133 over the final 41 environments and the
   curve is still rising.** Three things are true at once and §3a states all three. The rise is
   **0.59 U**, below one standard error, so F is not demonstrably understated by it. The rise cannot be
   continued on this substrate, because 161 is every development-year environment the release holds and
   its 2024 material would extend the test side of a leave-one-year-out split rather than the training
   side. And it is **not the observed plateau the admissibility rule asks for**, which the test weight
   task has and this task does not — that task's curve peaks at k = 80 and declines by −0.0057 over its
   final 31 environments. **Not a kill, and not closed: the clause rests on an argument here and on
   evidence there.** Still open inside this item: the curve was measured in one universe with one draw
   per point, where both sibling lodging documents measured three universes with five draws at every
   point below the maximum, so the shape rests on weaker evidence than theirs; the EC-complete spec
   universe and the extended universe are **TODO(measurement pending)**. **Open on replication of the
   curve; the plateau clause itself is answered, in the negative.**
5. **The published ceiling is measured on the most replicate-reliable subset of the release, and it
   has no second estimate from an independent replication structure on this construction.** Over all
   236 environments C = **0.6164** (`r_rep` 0.4455, bootstrap SE 0.0198, 95 % [0.5736, 0.6501]),
   against **0.6778** on the 75 scored environments — a gap of 0.0614, **3.1 times** that estimate's own
   SE. The frozen split was cut by year and nothing about it was chosen to produce this, but the
   consequence stands: the threshold is calibrated against the agreement of the most agreeable
   environments in the release. §3a recomputes the whole geometry with the release-wide figure and with
   its lower 95 % bound substituted, and admissibility, reachability and the saturation clause all hold
   in every row — the margin falls from +8.76 U to +6.06 U and then +4.17 U, and F/C rises only to
   0.5972, never reaching the 0.7 kill line. Separately, the **independent trial-series validation
   layer** of §6 has not been run on this construction; a previous lane's equivalent on its own
   construction gave 0.6744, close to this C but not a corroboration of it. **Open, and less dangerous
   here than in the test weight task, where the same gap pushes F/C across the kill line.**
6. **Measured 2026-12-27: the arm that could have killed this candidate does not reproduce, and the
   search is now narrower than it was but still a search.** ~~One specific unscreened arm sits above
   the threshold on another frame.~~ The previous lane's **F = 0.4603** random forest on genotype PCs
   and EC PCs — above this task's threshold of 0.4107, and the sharpest risk in this document's first
   draft — has been re-measured on the frozen split with both PC bases fitted on training data only. It
   reaches **0.3224**, which is **0.88 U below** the declared frontier and 0.0883 below the threshold,
   and no tree arm in the family beats it (§3a, tree-ensemble arms; `yield_rf.log`). The earlier figure
   is explained rather than contradicted: it was measured under five-fold environment-grouped
   cross-validation over all 236 environments, where hybrids recur across folds and no year is
   withheld, and the gap between that frame and leave-one-year-out is the same gap the published
   literature shows on this trait — about 0.39 against 0.25–0.28. **The declared frontier is not
   understated by the tree family, and the reaction-norm family — including ridge on the environment
   panel — is measured too (§3a), so the two arm families of the sibling tasks' 16-arm screen that
   reach beyond kernels are now measured on this split.** What remains of that screen is **marker ridge
   under two penalty rules, elastic net, and k-nearest-relatives**, none of which has been fitted on
   yield here, together with the general point that F is the maximum over a search and not a proof of a
   maximum. Since `t − F` is exactly 3 U, an unscreened arm worth +0.07 still clears the threshold on
   its own. **Downgraded from the lead risk to an
   ordinary open item: measured and cleared for the tree and G×E families, open for the remaining
   three.**
7. **Public-lookup exposure — the audit now bites on this package, but has never been run in anger.**
   The scored labels are public and small enough to bundle (§8), and mode (c) does not prevent a bundled
   copy: offline execution blocks the network at grading time, not a table compiled into the submission
   beforehand. The only available control is therefore the §9 compliance audit,
   `tools/provenance_audit.py`, which recovers every number it can from every bundled file — inside
   `.gz`, `.bz2`, `.xz`, `.zip` and `.npz`, and without ever importing, executing or unpickling anything
   from the submission — and asks whether those numbers reproduce the withheld answers. It joins on the
   truth's key in **either column order**, averages replicate rows per unit and centres within
   environment, which is this task's own reduction, so the public per-plot trait table is caught. It is
   mutation-tested against planted submissions on the sibling tasks, failing six leaks including the
   public G2F trait CSV restricted to the withheld environments, and passing a legal per-hybrid
   development-year summary of the kind §4 permits. **Closed for this package to the extent that it has
   been run against this package's own truth table and reference bundle and passed (§9); still open in
   that it has never been exercised on a real submission in a release, and that the planted-leak
   mutation test has not been re-run against this task's truth table.**
8. **The illegal in-sample bounds and the reachability probes are not measured.** The project's rule
   requires the in-sample bounds to be computed *before* any legal arm is fitted, so that a leaking
   comparator is caught as a defect; on this trait they were not, and the roster was fitted first. The
   roster is four genomic kernels and their average, none of which uses a main-effect feature, so the
   structural precondition for the leak the rule exists to catch is absent — but that is an argument,
   not the check. The two in-sample reachability probes on the legal feature sets are missing with
   them, so the sibling lodging documents' claim that the information is reachable *from the legal
   features* is not established here; only the replicate oracle (0.5127) is, and that is a property of
   the measurement rather than of the features. **Open.**
9. **The denser genotype release has not been re-run on this trait.** The 437k-site inbred panel
   (2,193 inbreds × 437,214 sites) was validated and re-run on the frozen split for stalk and root
   lodging, where it changed the frontier by +0.0107 and −0.0077 respectively — far less than either
   task's admissibility margin, and in opposite directions (sibling figures, quoted). Whether it moves
   this trait's frontier is **not measured**. This task has the widest margin of the four, +8.76 U, so a
   gain of the size seen on stalk would not threaten admissibility; it would, however, move F and
   therefore the threshold. **Open.**
10. **The "strip the variable" control has not been run.** On both sibling lodging traits, permuting
    the rows of the genotype table leaves a positive score (+0.0512 and +0.0945) because a marker table
    also encodes hybrid *identity* and a kernel can fit a per-hybrid effect from the training
    environments, which is why the correct identity baseline is the main-effect arm rather than zero
    (sibling figures, quoted). The main-effect baseline here is measured — 0.2176, with the frontier
    5.50 U above it (§3a) — so the frontier's excess over an identity model is known; the
    permuted-genotype control itself is unrun. **Partly closed by the decomposability screen; the
    permutation control is open.**
11. **The exclusion rule's sensitivity is not measured.** §5 step 3 drops environments with fewer than
    10 units. The ceiling recomputed at minimums of 5, 10, 20 and 30 units per environment is
    **TODO(measurement pending)** on this trait; on both sibling lodging traits it moves the ceiling by
    at most 0.002 across the same four settings. **Open.**
12. **A stand-adjusted or per-plant endpoint was not measured.** `Stand_Count_plants` is recorded on
    the same plots and a plot with gaps yields less for a reason that is not genetic. Whether an
    endpoint adjusted for stand gives a higher `r_rep`, hence a higher ceiling and more headroom, was
    not tested. The sibling lodging tasks faced the analogous choice between a count and a per-plant
    fraction and measured both before choosing; this lane did not. **Open.**
13. **Four defects inherited from the sibling package, found and fixed. CLOSED.** The tree was
    adapted from `packages/twt/` and four pieces of text came with it. ~~They are open.~~ All four are
    corrected and committed. (a) `instruction.md` was headed "Within-environment grain test-weight
    prediction" and its opening sentence had test weight's weighing spliced into yield's units — each
    replicate's grain "weighed per unit volume to give that plot's grain yield in megagrams per
    hectare"; the heading now reads "Within-environment grain yield prediction" and the sentence is
    this trait's own. (b) The handout stated that *ten* withheld-batch environments have no soil row,
    which was the sibling task's 68-environment batch's count; re-counted against the shipped tables it
    is **13 of the 75** withheld environments, and **71 of the 189** development environments rather
    than only the 2014 ones. Both figures are now in the handout and in §4 of this document. (c) The
    module docstrings of `packages/yield/spec.py` and `packages/yield/build.py` both described "the
    within-environment grain test-weight task" and now say grain yield. (d) `packages/yield/README.md`
    was titled for test weight, carried the wrong slug, said two G2F traits rather than four, and
    described the rounding of the threshold in the permissive direction; it is retitled and now records
    that the published 0.4107 lands 1.94e-5 **above** the exact value. Its "What an independent solver
    scores" section held the **stalk** task's real solver record (frontier 0.1763, threshold 0.2532, 59
    environments) and has been removed rather than relabelled, replaced by a statement that nothing has
    been run against this handout and by the reference solution's own grading (§9). None of the four
    touched a table, an answer or a number in this document's arithmetic. **Closed, with one
    consequence recorded in §9: the freeze and the release archives predate the fix and must be
    rebuilt.**
14. **Not measured: any agent dry run.** No solving agent has seen this handout, so the handout's own
    defects are unknown; T3's two dry-run rounds each found a real ambiguity in wording that the authors
    had not seen. One transferable lesson survives from the stalk package's independent-solver attempt,
    and is kept in the README for that reason: that solver's local leave-fold-out estimate overstated
    its graded score by about a third. The mechanism applies here with more force than there, because
    **37.0 %** of this task's withheld hybrids, carrying **57.1 %** of its withheld units, have no
    development record at all, where a local fold holds almost none of that kind of unit — so the
    handout's warning about local folds is load-bearing on this trait and is still undemonstrated on
    it. **Open.**

## 13. Readiness

**Not ready for technical review as a proposal with frozen criteria, and this document does not claim
to be.** What is frozen and measured: the split, the exclusion rules, the metric, the threshold
formula, the comparator roster of five arms and all 31 compositions of them, and the four numbers B, F,
C and U with the calibration arithmetic they imply — admissibility passes with a margin of **8.76 U**,
the widest of the four G2F tasks; resolution by 2.46×; the admissible window non-empty; and saturation
at **0.5053**, which is the one property this task holds over its siblings, because **F/C stays inside
the 0.7 kill line in every row of §3a's sensitivity table**, reaching at worst 0.5972 under the lower
bound of the release-wide ceiling, where the test weight task reaches 0.7175 and crosses it. Also
measured: the non-trivial null (−0.0003), the all-environment ceiling (0.6164, SE 0.0198), the
decomposability screen — strongest cheap arm 0.2176, recovering **32.1 %** of the ceiling, third of
the four tasks and far below the register's 68–101 % kill band, with the frontier 5.50 U clear of it —
and the explicit reaction-norm G×E arms, which are measured **on this endpoint** rather than
transferred from a sibling and which land 0.148 or more below the frontier. Added 2026-12-27, after
this document's first draft: the **frozen-split learning curve** (0.2461 → 0.2660 → 0.3065 → 0.3292 →
0.3425, the last point reproducing F) and the **tree-ensemble arms**, whose strongest member reaches
0.3224 — 0.88 U below the frontier — and which settle the one measurement that could have killed this
candidate outright. Also verified rather than asserted: the package is built, every arm reconciles
against the release, the handout parity check passes, the 26 shipped files were frozen under a recorded
digest, the solver archive contains no withheld environment, the compliance audit passes on the
reference bundle, and the reference solution has been graded once end to end, passing every shape,
eligibility and diagnostic item and failing the threshold by exactly the 3 U the formula requires (§9).
The freeze and the release archives predate the handout correction of §12 item 13 and must be rebuilt.

**The plateau requirement is not closed, and the curve is the reason rather than the absence of one.**
The curve is measured and it is **still rising** at the full training set, by +0.0133 over its final 41
environments. The test weight task closed this requirement with a curve that peaks and declines; this
one cannot, and none of that curve is transferable. Two facts keep the rise from being a kill — it is
0.59 U, below one standard error, and it cannot be continued, because 161 is every development-year
environment the release holds — but neither of them is the observed plateau the rule asks for. **This
is the clearest respect in which this document is weaker than the one it is modelled on**, and no
amount of admissibility margin substitutes for it.

What is still not measured: the illegal in-sample bounds, the two reachability probes, the remaining
three families of the wide screen (marker ridge, elastic net, k-nearest-relatives), the independent
trial-series validation layer on this construction, the strip control, the permuted-genotype control,
the independence check against the three sibling traits, the dense-panel re-run, the exclusion
sensitivity, the two further learning-curve universes, and the trait's own plot-value distribution.
**The residual risk has moved.** It is no longer §12 item 6: the arm that could have killed this
candidate — the previous lane's random forest at 0.4603 under five-fold environment-grouped
cross-validation, above this task's threshold of 0.4107 — has been fitted on the frozen split and
reaches 0.3224, so the declared frontier stands and the earlier figure is a property of an easier
frame. What remains is two-part and both parts are now named precisely: **the frontier is not known to
be a plateau** (item 4), and **novelty is unchecked** (item 1), which for the most modelled trait in
this release is the larger of the two. Against both stands the external check no sibling task has: on
the published leave-one-year-out split for this trait, the declared frontier of 0.3425 is already above
the 0.25–0.28 the literature reports.

## 14. Expert confirmation

None received.

## Sources

Measured by this lane on 2026-12-27. The logs named below are organizer-side working files, not part
of the published package, and are named by filename only:
`yield_compose.log` (the four numbers, the five frozen-split arms with their tuned rank and penalty,
all 31 compositions, the threshold arithmetic and the reach check), `yield_screen.log` with
`yield_screen.json` (the split counts and unseen-hybrid shares, the hybrid-level random control over
200 draws, the all-environment ceiling with its 500-resample environment-cluster interval, and the
four decomposability arms), `gxe2.log` (the five reaction-norm genotype-by-environment arms, measured
on **this** task's endpoint and split), and `yield_build.log` (the builder's reconciliation of every
arm against the release, the shipped table dimensions, the centring check, the handout parity check,
the dual-coefficient check, the 26-file freeze and the trusted digest). Added later the same day:
`yield_curve.log` with `yield_curve.json` (the frozen-split learning curve on the declared
composition, five training sizes with the units, the selected rank and penalty and the final step), and
`yield_rf.log` with `yield_rf.json` (the five tree-ensemble arms with their PC bases, both bases fitted
on training data only, and the comparison against the previous lane's 0.4603). The package's own
records — `private/calibration.json`, `private/manifest.json`, `private/audit.json` and
`private/logs/verifier/reward.json` — carry the declaration, the frozen file set, the construction
record and the graded reference run; they ship with the organizer package and not with the handout.

Release-level facts shared verbatim with all three sibling tasks and not re-measured here: the
plot-row counts and replicate breakdown of §5 step 1, the loader reconciliation against Washburn et al.
(*Genetics* 2024) Table 1, and the table dimensions in §3 and §5 (`prep.log`).

Quoted, not re-measured, and on a different frame or a different trait wherever it is quoted: the
previous lane's `docs/closed/20261223_cl15_organismal/EVIDENCE.md` for its own yield kill (F = 0.4603,
C = 0.6245, F/C = 0.7371 over all 236 environments under five-fold environment-grouped
cross-validation), its leave-one-environment-out cheap components (yield 0.4455, ratio 0.7134; root
0.3142; stalk 0.3662), its cross-`Experiment` figure for this trait (0.6744 over 2,508 paired units in
10 pairs) and the top-5 set variant on the two lodging traits; and `docs/TASK_DOC_STALK.md`,
`docs/TASK_DOC_ROOT.md` and `docs/TASK_DOC_TWT.md` for the sibling traits' ceilings, `r_rep` values,
cheap components, dense-panel results, permuted-genotype controls, validation layers, exclusion
sensitivities and power ratios, every one of which is labelled as a sibling figure where it appears.
The published prediction accuracies for this trait — 0.25–0.28 under leave-one-year-out, about 0.39
under within-year random environment folds, and 0.60 for reaction-norm CV00 schemes that predict
environment means — are quoted as reported in the literature and were not re-derived here.
