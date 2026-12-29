# Within-environment grain yield prediction across a ten-year maize field network

Status: **proposal with frozen criteria, recalibrated 2026-12-28.**

**The first release of this task published an understated frontier, and with it a threshold that sat
below its own separation bar.** The declared roster omitted a legal arm: `hybrid_mean`, the hybrid's
mean within-environment deviation, learned from the shipped development table `app/input/trait.tsv`
with a groupby and no genotype at all — an arm the handout invites in as many words. Composed with
the genomic kernels it raises the frontier, and U is bootstrapped on whichever predictor is the
frontier, so U rose with it. The first release published F 0.3425, U 0.0227 and t 0.4107; corrected
2026-12-28, they are **F 0.3513, U 0.0233 and t 0.4212**, with C and the null unchanged. A solver
scoring between the two thresholds would have been passed on a bar they had not cleared. Every
figure in this document is the corrected one unless its own line marks itself as history; the cause,
the arithmetic and what it cost are in §3a's first subsection and in
`docs/findings/20261228_every_published_threshold_was_too_low.md`.

The four numbers, the calibration arithmetic, the per-arm roster, all 63 compositions, the
non-trivial null, the all-environment ceiling, the decomposability screen and the reaction-norm arm
of §3a were measured by this lane on 2026-12-27 on its own rebuild of the data and recalibrated on
2026-12-28. The items that are *not* measured are marked `TODO(measurement pending)` where the
template expects them and listed in §12, and are not smoothed over anywhere else. The frozen-split
learning curve and the tree-ensemble arms were measured on 2026-12-27 after this document's first
draft and are folded into §3a; the curve was measured on the frontier arm of the day, the superseded
pair `g05 + g20`, and has not been re-run on the corrected composition (§12 item 4). **The curve is
still rising at the full training set, so the plateau requirement is not closed here** — unlike the
sibling test weight task, where a measured curve closes it (§3a, §12 item 4). **The package has been
rebuilt under the corrected numbers** — handout, `task.json`, shipped tables, reference artifact and
refrozen manifest, 2026-12-28 — and three things still predate the correction: the two release
archives, `packages/yield/README.md`, and the one graded reference run, so **the re-grade is pending**
(§9, §12 item 15). No expert confirmation has been received (§14).
Slug: `biology_within_environment_grain_yield_maize_field_network`
Language of this document: English
Author: Attribution and contact unconfirmed · Field: Biology, quantitative genetics / agronomy
Agreement to share with the Last Exam team: not requested
Last updated: 2026-12-28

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
6. **Passing means clearing one frozen threshold**, `t = 0.4212`, fixed before release and
   recalibrated once, on 2026-12-28, when the frontier it is computed from was corrected (§3a).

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
two-replicate ceiling is accordingly **0.6778**. The frontier is **0.3513** — the strongest of six
arms, five genomic kernels and the hybrid main effect, and of all 63 compositions of them — which is
**51.8 %** of that ceiling, the widest headroom of the two grain endpoints. The gap from the frontier
to the threshold is a full **3 U** and no composition of the arms closes it, nor does the explicit
reaction-norm model a reviewer would reach for first (§3a). A solver has to find genotype ×
environment structure that a single genomic kernel does not already carry. The hybrid's own average
yield — the cheap component, and since the correction of 2026-12-28 one of the four declared terms of
the frontier — scores **+0.2556** when it is built from every development plot row the handout
ships, which is 72.8 % of the frontier and
0.1656 short of the threshold; rebuilt from the frozen split's training units alone it scores
+0.2155 (§3a). **The frontier has not stopped improving with training environments**: the
frozen-split learning curve rises by +0.0133 over its final 41 environments and is still rising
where the development years run out (§3a). That rise is 0.57 U at the corrected U, below one
standard error, so the frontier is not demonstrably understated by it — but the statement the test
weight task can make, that more trials of this kind would not raise the frontier, cannot be made
here.

**Where it comes from in practice.** Grain yield is the decision variable of a commercial breeding
programme: a hybrid is advanced, restricted to a region or dropped on what it yields and where. The
Genomes to Fields network exists to supply exactly this kind of multi-environment evidence, and yield
is the trait every one of its collaborators records on every plot.

**Best existing result.** Unlike test weight, this endpoint's trait *does* have published prediction
results on this release, and they are the strongest external check any task in this family has.
Leave-one-year-out grain-yield accuracy on this release is reported at **0.25–0.28**; within-year
random environment folds reach about **0.39**; and reaction-norm CV00 schemes reach **0.60**, but
those predict the environment mean, which this target deletes. This task's split is the
leave-one-year-out one, and the arm suite here reaches **0.3513** on it — *above* the published figure
for the same split — so the declared frontier is not understated relative to the field, with one
qualification the correction of 2026-12-28 adds: the declared composition now includes a
main-effect term that carries no genotype, while the published figures are genomic predictions. Those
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
| Compute tier, one solving attempt | **CPU only**, proposed C1: ≤ 4 CPU-hours, no GPU | The reference arm is the four-term composition of §3a — the kernels `g05` and `g20`, the four-kernel average `multikernel`, and the hybrid main effect `hybrid_mean` — factorised and tuned on the same shared loader the sibling tasks use; its wall cost on this trait is **TODO(measurement pending)**. |
| Compute tier, one grading | Proposed C1: ≤ 15 CPU-minutes, no GPU | Inference only, 11,945 units, frozen parameters. The reference program was graded once inside this budget and its budget item passed, on 2026-12-27 and therefore before the correction of 2026-12-28 (§9); the wall time and peak RSS of that run were not recorded — **TODO(measurement pending)**. |
| Host memory and disk | Proposed 32 GiB RAM, 32 GiB disk, 2 GiB submission | The genotype table is 5,899 × 2,425; the trait table is 173,960 plot rows. Peak resident memory on this trait was not measured; the test weight document records 1.6 GiB for the sibling lane's heaviest arm on this same pipeline, which is a sibling figure and not a measurement here. |
| Grading mode (Rule 10) | **(c)** submitted program run offline on withheld inputs | The scored labels are public (§8), so mode (c) plus a compliance audit is the only available control. |
| Expected agent time | Estimate 4 wall hours for a first attempt | Small tables, standard genomic-prediction tooling. |
| Human review after grading | Estimate 20 minutes | Check the submission's bundled files against the public trait table. |

---

## 3a. Acceptance screen

All figures below were measured by this lane on the **frozen split** defined in §5 — train =
environments of 2014–2020, test = environments of 2021–2023 — unless the row says otherwise. They
were measured on 2026-12-27; the roster, F, U and the threshold were corrected on 2026-12-28, and
the subsection that follows is that correction.

### The correction of 2026-12-28

**The first release of this task published an understated frontier, and therefore a threshold below
its own separation bar.** The declared roster held five arms — four genomic kernels and their
equal-weight average — and omitted the laziest legal arm on this substrate: `hybrid_mean`, each
hybrid's mean within-environment deviation, learned from the shipped development table
`app/input/trait.tsv` with a groupby and no genotype at all. The handout invites it in as many
words: `folds.tsv` "lists **exactly** the development environments that survive steps 1 to 5 … It is
therefore **not** a partition of every environment you may train on: development environments
outside `folds.tsv` are legitimate training data in every fold, and discarding them throws away
records for nothing" (`instruction.md`, quoted; §4 of this document carries the same invitation in
shorter form). An arm the handout invites is a legal arm, and F is the maximum over the legal arms.

What it changed, on the same frozen split and the same rebuild of the data:

| Quantity | What the correction did |
|---|---|
| **F** | the first release published **0.3425**, the composition `g05 + g20`; corrected to **0.3513**, the composition `g05 + g20 + hybrid_mean + multikernel` |
| **U** | the first release published **0.0227**; corrected to **0.0233** — U is the bootstrap of whichever predictor is the frontier, so it moves when F does |
| **t** | the first release published **0.4107**; corrected to **0.4212**, which is `F + 3U` on both corrected inputs |
| **C**, **B** | unchanged at 0.6778 and 0.0000: neither depends on the roster |
| margin `C − 6U − F` | +8.76 U before the correction, **+8.01 U** after it: 6U rises faster than F |

**The consequence is this project's own kill number one, "the pass threshold is too low", in shipped
work.** A solver scoring between the superseded 0.4107 and the corrected 0.4212 would have been
passed on a bar they had not cleared. Nothing else in the calibration moved: the construction, the
split, the metric, the null and the ceiling are untouched. Beyond the calibration the correction
reaches the package, which has been rebuilt under it, with the release archives, the README and the
graded reference run still to follow (§9, §12 item 15).

**Why screening the cheap arm alone did not catch it.** On this trait the arm scores **0.255628** by
itself, which is 3.83 U *below* the frontier the first release declared, so a check that asks only
whether the cheap arm beats F clears this task — and cleared stalk lodging and test weight too. That
is the wrong comparison. The frontier is the best *composition*, and this arm carries information
the genomic kernels do not: measured non-additive behaviour for the hybrids the development years
actually tested. Composed with the kernels it raises F on every task of this family. **The
generalisation worth keeping is that screening the cheapest legal arm alone does not establish a
frontier**; it has to be composed with every other arm
(`docs/findings/20261228_every_published_threshold_was_too_low.md`).

**Of the four G2F tasks this task is the one the correction costs least.** Stalk lodging
recalibrates to F 0.1886 / U 0.0332 / t 0.2883, admissible at +7.38 U; test weight to F 0.4574 /
U 0.0257 / t 0.5346, admissible at +5.32 U; and **maize root lodging does not survive** — its margin
fell to +0.09 U and the task is **retired**, so this family now has three delivered members and not
four (sibling figures, quoted from the finding above). This task loses 0.75 U of margin and keeps
every clause it held before.

### The four numbers

| Number | Value | How it was measured |
|---|---|---|
| **B** (null) | **0.0000** by construction | Any predictor constant within an environment has zero within-environment variance after centring, so its correlation with the centred target is identically zero. A random *hybrid-level* control predictor, which is not environment-constant, scores **−0.0003** over the 11,945 scored units — mean of 200 draws, sd 0.0291, 95 % interval [−0.0533, +0.0591] (`yield_screen.log`). The null does not depend on the environment-constant argument alone. |
| **F** (frontier) | **0.3513** | The strongest legal composition on the frozen split, trained on the 2014–2020 environments only and scored on 2021–2023: the equal-weight z-score **composition `g05 + g20 + hybrid_mean + multikernel`** — the Gaussian RKHS kernels at bandwidths 0.5 and 2.0, the four-kernel average, and the hybrid main effect built from the shipped development table — scoring 0.3512850069674835. Six arms and **all 63 compositions of them** were scored; this is the maximum, ahead of `g05 + hybrid_mean + multikernel` at 0.351223 and `g05 + g20 + hybrid_mean` at 0.349811. The strongest composition that uses no main effect is `g05 + g20` at 0.342545, which the first release declared as F and which the subsection above withdraws. Per-arm and per-composition tables below (`yield_compose.log`, recalibrated 2026-12-28). The tree-ensemble and reaction-norm families of the sibling tasks' wider screen **have** since been measured on this split and neither beats it — strongest tree arm 0.3224, strongest G×E arm 0.2493, both below (see the two subsections below and §12 item 6). The remainder of that screen — marker ridge under two penalty rules, elastic net, and k-nearest-relatives — has **not** been run on this trait: **TODO(measurement pending)**. |
| **C** (ceiling) | **0.6778** | Spearman-Brown reliability of the two-replicate mean, `2r/(1+r)`, from the within-environment-centred correlation between replicate 1 and replicate 2 on the **scored units only**: `r_rep` = 0.5126778717953901 over 11,945 units in 75 environments, giving 0.6778414378295826 (`yield_compose.log`). Over **all 236 environments** the same quantity is **0.6164** (`r_rep` 0.4455), environment-cluster bootstrap SE **0.0198**, 95 % interval **[0.5736, 0.6501]**, 500 resamples (`yield_screen.log`) — **lower than the frozen-split figure**, which is a limitation and not a footnote; see below. |
| **U** (uncertainty) | **0.0233** | Standard deviation of the frontier score over **500 bootstrap resamples of the 75 test environments** (whole environments resampled, so within-environment correlation is carried), 0.023307143909188564, measured on the corrected frontier composition (`yield_compose.log`, recalibrated 2026-12-28). The first release's 0.0227 (0.022711866556070787) was the bootstrap of `g05 + g20`, and is superseded with it: U is always resampled on whichever predictor is the frontier. U was **not** re-measured on an all-environment screening frame — **TODO(measurement pending)** — so every row of the sensitivity table below uses this frozen-split U, including the rows that vary C. |

### The calibration arithmetic

| Clause | Arithmetic | Result |
|---|---|---|
| Admissibility `F ≤ C − 6U` | 0.3513 ≤ 0.6778 − 6(0.0233) = **0.537999** | **PASS, margin +0.1867 = 8.01 U** |
| Resolution `U ≤ (C − F)/6` | 0.0233 ≤ (0.6778 − 0.3513)/6 = 0.054426 | ok, by 2.34× |
| Saturation `F/C` | 0.3513 / 0.6778 | **0.5182** (the register kills at > 0.7) |
| Unexplained share `1 − F²/C²` | 1 − (0.5182)² | **0.7314** — 73.1 % of the explainable variance is unexplained |
| Threshold | `t = F + max(0.15(C−F), 3U)` = 0.3513 + max(0.048983, **0.069921**) | **t = 0.4212** (3U binds) |
| Admissible window `[F+3U, C−3U]` | [0.4212, 0.6079] | non-empty |

The **3U branch binds**, as it does in every sibling task, and it binds comfortably: 3U = 0.069921
against 0.15(C−F) = 0.048983, so the losing branch is 29.9 % below the one in force and no small
revision of C could swap them.

**The published threshold rounds down, as both surviving siblings' do.** `t = 0.4212` is the rule's
output rounded to four decimals, and it lands **6.4e-6 BELOW** the exact value 0.4212064386950492,
so a submission scoring exactly at the published number sits 2.9997 U above F rather than 3.0000.
The first release of this document claimed the opposite for its own gate — that
the published threshold 0.4107 landed 1.94e-5 *above* the exact 0.41068064237795016 and was therefore
conservative where
stalk and test weight both rounded below — and that claim is withdrawn with the threshold it
described: all three surviving tasks now round down. The shortfall, 6.4e-6, is well inside the
**1.1e-4** rounding tolerance that `tools/alepkg/spec.py:check` and `tests/grade.py` have always
allowed on this clause, and allowed for exactly this reason: the grader gates on the published
four-decimal number, which is the one §6 step 3 freezes, and a four-decimal rounding of `F + 3U` can
land on either side of the exact value, so a tighter bound would reject a correctly calibrated task
over the fourth decimal place of its own threshold.

### The learning curve and the all-environment ceiling

The admissibility rule asks whether the frontier has stopped moving with training data: a frontier
still rising when the data runs out is not a frontier. The measurement is structured as the sibling
tasks' is — the test set is drawn **once** and held fixed across every training size, so successive
points differ only in how many training environments were used, and the kernel rank and penalty are
retuned at every k on the frontier arm, because a curve measured on one half of the frontier is not a
curve of F.

**This curve is history: it is the one measurement in §3a that the correction of 2026-12-28 left
behind.** It
was measured on 2026-12-27 on the frontier arm of that day, the two-kernel composition `g05 + g20`,
which the correction demoted to two of the corrected composition's four terms. Its endpoint therefore
reproduces the superseded F and not the declared one, and the curve has not been re-run on
`g05 + g20 + hybrid_mean + multikernel` (§12 item 4). The numbers below are left as measured.

Measured 2026-12-27 (`yield_curve.log`, `yield_curve.json`). Rank q = 1500 was selected at every k for
both arms; the penalties rise with the training size and reach the then-frontier roster's own values
at the full set.

| k (training environments) | training units | composition r | step | α (`g05` / `g20`) |
|---:|---:|---:|---:|---|
| 20 | 3,549 | 0.2461 | — | 0.3162 / 1.0 |
| 40 | 6,891 | 0.2660 | +0.0199 | 0.3162 / 1.0 |
| 80 | 13,752 | 0.3065 | +0.0405 | 0.3162 / 3.1623 |
| 120 | 19,307 | 0.3292 | +0.0227 (a step, not the superseded U) | 1.0 / 3.1623 |
| 161 (all) | 26,607 | **0.3425**, the superseded F | +0.0133 | 1.0 / 3.1623 |

The k = 161 point reproduces the superseded frontier, 0.3425, the composition `g05 + g20`, as it was
declared on the day the curve was measured — which was then the curve's internal consistency check:
the same composition, tuned the same way on the same full training set, returns the same number.
Against the corrected frontier of 0.3513 the endpoint falls 0.0087 short, which is exactly what the
two further terms of the corrected composition add, not a failure of the curve.

**The curve is still rising at the end. The last step is +0.0133 over the final 41 environments, and
nothing in its shape says it has stopped.** The increments decelerate —
+0.0199, +0.0405, +0.0227 and +0.0133 on the superseded arm's curve, which is roughly +0.0010,
+0.0010, +0.0006 and +0.0003 per added environment — but every one
of them is positive, and a decelerating rise is still a rise. This is the sharpest honest difference
between this task and the test weight sibling, whose curve **peaks at k = 80 and declines by −0.0057
over its final 31 environments**, closing the plateau requirement there. None of that curve is
transferable here: different trait, different arm.

Three readings follow, and all three belong in the record.

**The rise is not statistically significant.** +0.0133 is **0.57 U** at the corrected U of 0.0233
(0.59 U at the superseded 0.0227 in force when it was measured), below one standard error of the
graded score, so an environment-cluster bootstrap of this size cannot distinguish 0.3292 from the
curve's endpoint, let alone resolve where the curve is heading. F is therefore not *demonstrably*
understated by the curve — it **was** understated, but by an arm the roster had left out rather than
by a training set that ran out, and that is the subsection above.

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

Each row substitutes one contestable input and recomputes the whole calibration, on the corrected
F, U and threshold. U is the frozen-split U = 0.0233 throughout, because it was not re-measured on an
all-environment frame. F is the declared composition in every row, and no alternative F has to be
carried: the test weight document needs rows for its curve maximum because that maximum sits above
its declared F, whereas this curve's maximum — 0.3425, measured on the superseded frontier arm —
sits *below* the declared F of 0.3513 (above).

| What is assumed | F | C | C − 6U | t | Margin | F/C |
|---|---:|---:|---:|---:|---:|---:|
| **Declared** — frozen-split ceiling | 0.3513 | 0.6778 | 0.5380 | 0.4212 | **+8.01 U** | 0.5182 |
| Declared F, all-environment ceiling | 0.3513 | 0.6164 | 0.4766 | 0.4212 | +5.37 U | 0.5699 |
| Declared F, lower 95 % bound of that ceiling | 0.3513 | 0.5736 | 0.4338 | 0.4212 | +3.54 U | 0.6124 |

**Admissibility holds in every row, and reachability holds in every row** — the replicate oracle on
the scored units is 0.5127, above the threshold of 0.4212, which the pessimistic rows do not move
because `t` depends on C only through the 0.15(C−F) branch and the 3U branch binds in all three. The
threshold is therefore identical in every row, and the margin never falls below 3.5 U. Before the
correction of 2026-12-28 the same three rows read +8.76, +6.06 and +4.17 U: the correction costs
about 0.7 U of margin in every corner and changes no verdict in any of them.

**The single best property of this task is in the last column.** `F/C` runs 0.5182 → 0.5699 → 0.6124
and **never crosses the register's 0.7 saturation line at any corner**, reaching only 0.6124 under the
most pessimistic ceiling on the list. The sibling test weight task reached **0.7175** in the
equivalent corner of its own table before the recalibration and crossed the line there, which that
document records as the clause it is nearest to failing; its declared `F/C` has since risen from
0.5873 to 0.6109, so the corner can only be worse, but the corrected corner is that document's to
measure and is not re-derived here. On every statistical axis that can be checked from these three
rows — margin, threshold stability and saturation — this is the stronger of the two tasks. What the
two tasks trade is not statistics but evidence: test weight has the thinner geometry and a learning
curve that plateaus, and this task has the wider geometry, a published frontier to check F against,
and a curve that was still rising when the development years ran out.

### Reachability

By the corrected standard (`docs/findings/20261223_reachability_standard_corrected.md`): the question
is whether the information is present in the legal inputs, shown by an illegal or in-sample fit on
those same features clearing t.

| Probe on the scored units | value | vs t = 0.4212 |
|---|---|---|
| In-sample ridge on the markers alone (no held-out environment) | **TODO(measurement pending)** | not yet assessable |
| In-sample ridge on markers + covariates + G×E + all-environment main effects | **TODO(measurement pending)** | not yet assessable |
| Replicate oracle: one field replicate predicting the other | **0.5127** | clears, by 1.22× |

The replicate oracle clears the threshold, so the information needed to beat t is present in the
measurement itself and the threshold is not above what two field blocks can agree on. **The two
in-sample probes on the legal feature sets have not been run on this trait**, so the stronger
reachability statement the sibling lodging documents make — that no privileged channel is needed,
because a fit on the *legal features* clears t — is **not yet established here** (§12 item 8). The gap
from F = 0.3513 to t = 0.4212 is 0.0699, which is 3.0 U by construction of the threshold formula —
2.9997 U at the published four-decimal threshold, which rounds down.

### Leakage detection rule, applied first

Following this project's own rule (`docs/findings/20261223_g2f_two_candidates.md`), the illegal
in-sample bounds must be computed **before any legal arm is fitted** and printed at the top of the
log, so that any comparator above the highest bound is treated as a defect rather than a result. On
this trait those bounds are **TODO(measurement pending)**, so the check cannot be reported as passed
and is listed in §12. What *is* established, and it is now weaker than the first release claimed: the
five genomic-kernel arms take the marker table and nothing else and are fitted on the training
environments alone, through the shared loader that rebuilds any hybrid main effect inside its own
fold or split (`tools/g2f/lane.py`). **The sixth arm, and the declared frontier with it, does use a
main-effect feature.** `hybrid_mean` is a per-hybrid average of within-environment deviations, which
is the feature class this rule watches. It is computed from plot rows of 2020 and earlier only
(`tools/g2f/lane.py:hybrid_table`, which defines the arm once for the calibration run, the builder
and the fixtures), so no withheld environment enters it and the leak this rule exists to catch is
excluded by the arm's construction rather than by the absence of the feature class — which is the
argument the first release did not have to make, and the numeric check has still not been run.

### Decomposability

Cheap-component arms on the frozen split (`yield_screen.log`, 2026-12-27; the last row added by the
recalibration of 2026-12-28). The first four were measured by that screen on main effects rebuilt
from the development environments; re-measurement reproduces its own-trait row to four decimals when
the effect is rebuilt from the frozen split's own training units — 161 environments, 3,556 hybrids —
which is therefore the frame the screen used. The last row rebuilds the same own-trait effect from
**every development plot row `app/input/trait.tsv` ships** — 189 environments, 4,506 hybrids — which
is the frame §4 actually permits, and on that frame it is the strongest cheap arm there is here:

| Cheap arm | r | R² | r / C |
|---|---:|---:|---:|
| Other-trait main effects (9 traits), ridge | +0.1423 | 0.0203 | 0.2100 |
| All-trait main effects, ridge | +0.2155 | 0.0464 | 0.3180 |
| Own-trait main effect only | +0.2155 | 0.0464 | 0.3179 |
| All-trait main effects, gradient boosting | +0.2176 | 0.0474 | 0.3211 |
| **Own-trait main effect over the whole shipped development table (`hybrid_mean`)** | **+0.2556** | 0.0653 | **0.3771** |

Both frames were re-measured against the package's own `private/truth.tsv` on 2026-12-28: 0.255628 on
the shipped frame and 0.215552 on the training-unit frame, the second reproducing the screen's own
+0.2155 to four decimals. The 0.0401 between them is not shrinkage or a different learner — a ridge on
one feature cannot change a correlation — it is 28 more development environments and 950 more hybrids
with a value, which cuts the scored units that get no prediction from 6,821 (57.1 %) to 6,533 (54.7 %).
**That difference is why the arm looked too weak to matter.** The defect the subsection at the top of
§3a records is not the frame, though: it is that the roster never composed this arm at all, on either
frame.

The register's dead endpoints recovered 68–101 % of their ceilings from a cheap component. **On this
trait the figure is 37.7 %** (0.2556 / 0.6778) — far from the band that killed endpoints in the
register, and cheap ÷ F = 0.73, against the > 1.0 that retired root lodging and six other traits from
this release. The sibling percentages the first release of this document quoted here (stalk 15.8 %,
test weight 46.4 %, root lodging 28.4 %) were measured on their own screens' narrower frames and are
understated in the same way; they are not re-derived here, and root lodging has been retired.

Three readings matter more than the headline. **The other nine traits do not carry this one.** Their
nine main effects together reach 0.1423, well below even the own-trait arm, so a hybrid's yield
deviation is not a restatement of its stand count, flowering dates, height, lodging, moisture or grain
density. **Adding them to the own-trait arm adds nothing**: 0.2155 against 0.2155 for the own-trait
feature by itself, a ridge that has effectively discarded the other nine, and gradient boosting
recovers +0.0021 over the same single feature, which is a tenth of U. And **the genomic kernels are
doing real work, but they are no longer doing it alone.** The strongest composition that uses no main
effect — `g05 + g20`, the frontier the first release declared — reaches 0.342545, which stands 0.0869
= **3.73 U** above the cheap arm; the declared frontier of 0.3513 stands 0.0957 = **4.10 U** above it
and *contains* it, gaining 0.0087 = 0.37 U over the kernel-only maximum. A solver still cannot reach
the threshold by predicting a hybrid's average: the cheap arm alone falls 0.1656 short of t. What has
changed is that the cheap arm is inside the frontier rather than clear of it, so the honest statement
is that genotype is necessary but not sufficient, not that the cheap component is irrelevant.

**One qualification a reviewer should see, because it is not visible in the table.** A previous lane
measured the cheap component for this trait on a different frame — a hybrid main effect estimated
leave-one-environment-out across all 236 environments rather than from development years only — and
there it reached 0.4455 against that frame's ceiling of 0.6245, a ratio of **0.7134**
(`docs/closed/20261223_cl15_organismal/EVIDENCE.md`, quoted, not re-measured). That frame inflates the
cheap component for every trait it was applied to — root lodging (now retired) 0.3142 and stalk lodging
0.3662 on the same frame, against those tasks' own frozen-split screens — because it lets a hybrid's
average be estimated from the same years it is scored in. The frozen split is the frame this task is
graded on, and 37.7 % is its answer; but the gap between the two frames is itself the reason the cheap
component is weak here, and it is measured: **37.0 %** of the withheld hybrids (552 of 1,492), carrying
**57.1 %** of the withheld units (6,821 of 11,945), were never grown in a *training* environment at
all, and **24.3 %** of them (363 of 1,492), carrying **54.7 %** of the units (6,533 of 11,945), appear
nowhere in the shipped development table either (re-measured 2026-12-28), so for most of the scored
batch a main-effect arm has no main effect to use.

### Headroom and saturation

F/C = **0.5182**. **The frontier is a composition**, as every surviving task's in this family now is:
the recalibration of 2026-12-28 put the hybrid main effect into all three
(`docs/findings/20261228_every_published_threshold_was_too_low.md`). The six legal arms on the frozen
split, with each kernel's rank and penalty chosen by environment-grouped cross-validation inside the
training years (`yield_compose.log`):

| Arm | q | α | pooled r | unrounded |
|---|---:|---:|---:|---|
| Gaussian RKHS, h = 0.5 (`g05`) — the strongest single arm | 1500 | 1.0 | **0.3396** | 0.3395974782453837 |
| Gaussian RKHS, h = 2.0 (`g20`) | 1500 | 3.1623 | 0.3382 | 0.33823286261290153 |
| Four-kernel z-score average (`multikernel`) | — | — | 0.3382 | 0.33820668582372226 |
| Gaussian RKHS, h = 1.0 (`g10`) | 1500 | 1.0 | 0.3274 | 0.3274420802828437 |
| GBLUP, linear genomic kinship (`lin`) | 1500 | 0.3162 | 0.2758 | 0.2758003613282645 |
| Hybrid main effect from the shipped development table (`hybrid_mean`) | — | — | 0.2556 | 0.255628 |

**All 63 compositions were scored** — every non-empty subset of the six z-scored terms above: the four
kernels, their equal-weight average, and the hybrid main effect — and the best is a quadruple. The
three strongest, measured 2026-12-28 (`yield_compose.log`):

| Composition | pooled r |
|---|---:|
| `g05 + g20 + hybrid_mean + multikernel` — **the frontier** | **0.351285** |
| `g05 + hybrid_mean + multikernel` | 0.351223 |
| `g05 + g20 + hybrid_mean` | 0.349811 |

Only those three are on record from the recalibration; the individual scores of the other 60 subsets
were not transcribed and this document does not state them. The eight strongest among the 31 subsets
that use **no** main effect were measured on 2026-12-27 and are the first release's own ranking,
complete for that half of the search (`yield_compose.log`):

| Composition using no main effect | pooled r |
|---|---:|
| `g05 + g20` — the frontier the first release declared, now superseded | 0.342545 |
| `g05 + g20 + multikernel` | 0.342432 |
| `g20 + multikernel` | 0.341412 |
| `g05 + multikernel` | 0.340497 |
| `g05` | 0.339597 |
| `g05 + g10 + g20 + multikernel` | 0.339393 |
| `lin + g05 + g20` | 0.339074 |
| `lin + g05 + g20 + multikernel` | 0.338996 |

The gain over the best single arm is **+0.011688, which is 0.50 U**, and over the strongest
composition that uses no main effect **+0.008740, which is 0.37 U** — neither is a difference a solver
would notice, and neither is one this task's own uncertainty can resolve. The maximum is declared as
the frontier anyway, because an understated F inflates the admissibility margin and lowers the
threshold, and that is the dangerous direction of the error — the direction this task's first release
actually erred in, by declaring the maximum of a roster that was missing an arm. The shipped reference
composition is therefore the four-element tuple `STAGE2 = ('g05', 'g20', 'hybrid_mean', 'multikernel')`
in `packages/yield/build.py`, where the test weight and the stalk package each ship three elements,
both ending in `hybrid_mean`. The arms here span 0.256 to 0.340, a narrower spread than test
weight's 0.264–0.440, which is why averaging several of them helps at all and why averaging in the weak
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
| This task's declared frontier, for reference | **+0.3513** |

Two things are worth stating because they are what the reviewer will ask about. **Adding environment
main effects changes nothing** (+0.2493 → +0.2459): within-environment centring has already removed
the environment main effect, which is what an environment description mostly carries. And **the
interaction features actively hurt** — every reaction-norm variant lands 0.055 to 0.061 below genotype
PCs alone, and all of them land 0.157 or more below the declared frontier, with genotype PCs alone
0.102 below it. The same pattern is reported
independently in both sibling lodging documents, where the covariate and G×E arms are the worst in a
16-arm screen. This is the one place where this task's evidence is stronger than the test weight
task's rather than weaker: there the claim is transferred, here it is measured on the graded endpoint.

### The tree-ensemble arms, and the previous lane's F = 0.4603

A previous lane killed its own yield candidate on the saturation rule with **F = 0.4603** from a
random forest on genotype PCs and EC PCs (`docs/closed/20261223_cl15_organismal/EVIDENCE.md`, quoted,
not re-measured). That figure sits **above this task's threshold of 0.4212**, so if it reproduced on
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

The strongest tree arm reaches **0.3224**, which is **0.0289 = 1.24 U below** the declared frontier of
0.3513 and **0.0988 below** the threshold; against the superseded frontier of 0.3425 the same arm was
0.88 U below, so the correction of 2026-12-28 widened this gap rather than narrowing it. **The
declared frontier is therefore not understated by this arm family, and the declared composition beats
every member of it.**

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
the panel, comes within 1.24 U of the frontier.

### Independent units and the power calculation

- Scored units: **11,945** hybrid × environment pairs over **75** environments, covering **1,492**
  distinct hybrids (`yield_screen.log`). Units within one environment share a field, a year and a
  weather record, so the independent unit for inference is the **environment**, which is why U is an
  environment-cluster bootstrap and not a unit bootstrap.
- Requirement: `U ≤ (C − F)/6 = 0.054426`. Measured U = 0.0233 at 75 test environments, which
  satisfies it by 2.34×.
- Since U scales as `1/√(n_env)`, the minimum test-environment count that still satisfies resolution
  is `75 × (0.023307/0.054426)² = 13.8`, i.e. **≥ 14 environments**. The frozen split provides 75,
  which is **5.45×** the minimum. The sibling multiples quoted here before the recalibration (root
  2.7×, test weight 4.9×, stalk 8.4×) were computed from those tasks' own pre-correction U, and every
  one of them moved on 2026-12-28; root lodging is retired, and the other two documents' re-derived
  multiples are theirs to publish, so they are not restated here.
- For threshold separation the task needs `t − F ≥ 3U`; here `t − F = 3U` by construction of the
  threshold formula, and 2.9997 U at the published four-decimal threshold, which rounds down.

### Differentiation from the 43 reviewed tasks and from the register

- **Against the register's 18 constructions** (`docs/CLOSED_TASKS.md` §3): sixteen of those died
  because interactions are small relative to main effects in molecular assays, which makes residuals
  unreliable and levels reconstructable. This endpoint is **not a residual** — it is a measured plot
  yield, centred by a quantity (the environment mean) that is estimated from hundreds of other plots
  in the same field, not fitted on the scored unit. Entry #5's failure mode, "residuals fitted on the
  scored pairs are identically zero", cannot arise.
- **Against the units kills**: 11,945 units over 75 independent environments, against
  37–47 units there, and a replicate structure that exists by design rather than by luck. This is the
  largest scored batch of the three surviving G2F tasks, as it was of the four.
- **Against the reachability kills**: the replicate oracle clears t at 0.5127, so no
  privileged channel is needed to reach the threshold *in principle*; the in-sample bounds on the legal
  features that would make this the sibling documents' stronger claim are **TODO(measurement
  pending)**.
- **Against the saturation kills** (and the clonal-fate and riboswitch candidates):
  F/C = 0.5182, where those died at 0.85–1.01, and — the property no other task in this family has —
  **F/C stays below the 0.7 kill line in every row of the sensitivity table**, reaching at worst
  0.6124 under the lower bound of the release-wide ceiling. `1 − F²/C²` leaves 73.1 % of the
  explainable variance unexplained. The decomposability screen settles the substantive question behind
  the clause: the strongest cheap arm reaches 0.2556, recovering 37.7 % of the ceiling, and the
  frontier stands 4.10 U above it while composing it, so what the ratio measures is genomic signal on
  top of a hybrid average and not a restatement of one.
- **Against the shipped signature task T3**: different scale (organismal field trial, not a reporter
  assay), different replication structure (field blocks plus independent trial series, not library
  replicates), a single scored metric rather than a joint prediction-plus-portfolio gate, and a null
  that is zero by construction rather than by centring convention.
- **Against the published G2F competitions, which score this very trait**: this is the one point where
  this task needs a sharper answer than its siblings, and it has one. The competitions and the
  published prediction literature score **yield**, but they score the plot value or the environment
  mean — the quantity this construction deletes before scoring. Under leave-one-year-out, the split
  used here, published accuracy is 0.25–0.28 and this roster reaches 0.3513 on the deviation target;
  reaction-norm CV00 schemes reach 0.60 by predicting environment means, which score exactly 0.0000
  here. A previous lane's own yield measurement on this pipeline died on the saturation rule at
  F/C = 0.7371 with F = 0.4603 from a random forest on genotype PCs and EC PCs over all 236
  environments under five-fold environment-grouped cross-validation
  (`docs/closed/20261223_cl15_organismal/EVIDENCE.md`, quoted, not re-measured). That arm has now been
  re-measured on this document's split, where it reaches **0.3224** — 1.24 U *below* the declared
  frontier and 0.0988 below the threshold — so the earlier figure is a property of its easier
  validation frame and not evidence against this task's F (§3a, tree-ensemble arms; §12 item 6).
- **Against the sibling candidates** (stalk lodging, `TASK_DOC_STALK.md`; grain test weight,
  `TASK_DOC_TWT.md`; and root lodging, `TASK_DOC_ROOT.md`, **retired on 2026-12-28** and therefore no
  longer a delivered sibling): the two lodging traits were shown
  independent of each other by measurement — hybrid main effects correlating at r = +0.1039 and
  unit-level deviations at −0.0390 (sibling figures, quoted). **No equivalent measurement exists
  between yield and any of the others**, and for this pairing it matters more than for any other:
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

**Pass when the score is at or above `t = 0.4212`.** Nothing else gates.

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

Pass when `S ≥ t`, with **`t = 0.4212`** frozen before release and re-frozen once, on 2026-12-28,
when the understated frontier it is computed from was corrected (§3a). Reward
`g = clip((S − B)/(t − B), 0, 1)`
with `B = 0.0000`.

### Pre-release calibration protocol

1. **Freeze the comparator roster.** The six frozen-split arms of §3a and all 63 compositions of
   them, every one of which produces the submission end to end under the task's own caps. **This step
   is the one the first release got wrong**: the roster it froze held five arms and omitted the
   hybrid main effect, so step 3 took the maximum over an incomplete roster (§3a).
2. **Compute the illegal in-sample bounds first** and record them. On this trait they are
   **TODO(measurement pending)**; the rule still stands, and any comparator above the highest bound is
   a defect, not a result.
3. **Measure F** as the maximum over the roster: 0.3513, the composition
   `g05 + g20 + hybrid_mean + multikernel`. The first release published 0.3425 here, the maximum over
   the five-arm roster, and that is the defect §3a records.
4. **Measure C** on the scored units only: 0.6778.
5. **Measure U** by resampling whole test environments, 500 times, on whichever predictor step 3
   returned: 0.0233 on the corrected frontier, against the superseded 0.0227 on `g05 + g20`.
6. **Check the learning curve** with the test set fixed, and put the plateau into the arithmetic
   (§3a). Done, and the answer is the one the rule does not want: on the superseded frontier arm
   `g05 + g20` the superseded curve runs 0.2461 → 0.2660 → 0.3065 → 0.3292 → 0.3425 over
   k = 20, 40, 80, 120 and 161 training environments and is **still rising**, by +0.0133 = 0.57 U at
   the corrected U over its final 41. It has not been re-run on the corrected composition (§12 item
   4). The rise is below one standard error and cannot be
   extended — 161 is every development-year environment the release holds — but it is not the observed
   plateau this step asks for, so the step is **not satisfied**, unlike in the test weight and both
   lodging tasks. §13 says so, and the threshold is calibrated on F as measured at the full training
   set.
7. **Set `t = F + max(0.15(C−F), 3U)`** and check `F ≤ C − 6U`, `U ≤ (C−F)/6` and that
   `[F+3U, C−3U]` is non-empty. All three hold: margin +8.01 U, resolution ok by 2.34×, window
   [0.4212, 0.6079].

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

An equal-weight average of four z-scored terms. Three are genomic: the Gaussian RKHS kernel arms on
the markers at bandwidths 0.5 and 2.0 × the median squared genomic distance (`g05` and `g20`), and the
equal-weight average of all four kernels (`multikernel`). Each kernel arm takes its rank and ridge
penalty from three-fold **environment-grouped** cross-validation inside the training years and is
fitted through the exact reduction of the hybrid-constant design to one weighted row per hybrid;
selected rank q = 1500 with penalty α = 1.0 for `g05` and q = 1500 with α = 3.1623 for `g20`. The
fourth term carries no genotype at all: `hybrid_mean`, each hybrid's mean within-environment deviation
over every development plot row the handout ships, with zero for a hybrid the development years never
tested. The composition scores **0.3513**.

The same kernel construction at bandwidth 1.0 scores 0.3274 and GBLUP on the linear genomic kinship
scores 0.2758; the equal-weight z-score average of all four kernels scores 0.3382, the strongest single
arm, `g05`, scores 0.3396, and `hybrid_mean` alone scores 0.2556. **The composition improves on the
best single arm by +0.011688, which is 0.50 U, and on the strongest composition that uses no main
effect by +0.008740, which is 0.37 U** — all 63 compositions were scored and
`g05 + g20 + hybrid_mean + multikernel` is the maximum (`yield_compose.log`, recalibrated 2026-12-28),
so the shipped reference is that quadruple (`packages/yield/build.py`,
`STAGE2 = ('g05', 'g20', 'hybrid_mean', 'multikernel')`). The shipped artifact is the kernel arms'
dual coefficients, which reproduce their primal arms to between 1.9e-13 and 9.5e-13 (§9, measured at
the 2026-12-27 build), together with the per-hybrid lookup the fourth term needs. **The reference
still reproduces F and still fails the threshold by design, by 3 U**, which is what `t = F + 3U`
means.

**The first release shipped `STAGE2 = ("g05", "g20")` and a reference that scored 0.3425.** That pair
is still the strongest composition which uses no main effect; it is not the strongest legal
composition, and F has to be the second (§3a). Total wall cost of one solving attempt on this trait:
**TODO(measurement pending)**.

---

## 8. Shortcuts and how they are blocked

| Shortcut | Blocked by |
|---|---|
| Predict the environment mean, the site's history, the weather or the soil | Scores exactly 0 by construction: the target is centred within environment. This is the shortcut that matters most on this trait, because the environment mean is most of a yield trial's variance and is what much of the published literature predicts |
| Predict the hybrid's average yield | Legal — and since 2026-12-28 **one of the four declared terms of the frontier**, because an arm the handout invites is an arm F has to be the maximum over (§3a). Built from every development plot row the handout ships it scores **+0.2556**, 72.8 % of the frontier, and falls 0.1656 short of the threshold; rebuilt from the frozen split's training units alone it scores +0.2155. It falls short partly because 54.7 % of the withheld units (6,533 of 11,945) carry a hybrid that appears nowhere in the shipped development table and receive zero. It is a floor to beat and a term to compose, not a baseline to ignore |
| Use another trait measured on the same withheld plots, including grain moisture, stand count and both lodging counts | Those columns are withheld for every withheld environment. Measured from the development years, the other nine traits' main effects predict this one at only 0.1423 (§3a) |
| Fit the main effects on all environments including the test ones | This is the leak the project's own rule catches; the in-sample bound it produces on this trait is **TODO(measurement pending)**, and the grader recomputes the frontier under the same rule |
| **Look the answer up** | **Not structurally blocked.** The scored labels are in a public 50 MB CSV that fits inside the 2 GiB submission cap. Mode (c) removes the network, but the only control on a bundled copy is the compliance audit in §9, which has been run on this package's reference bundle and passed, before the correction of 2026-12-28 and again on the bundle rebuilt after it. This is the task's weakest point and is listed in §12 |

---

## 9. Grader checks

**What has been run on this package, and when.** This package exists and has been **rebuilt under the
corrected numbers**: `packages/yield/build.py` was re-run on 2026-12-28, so the shipped tables, the
handout, `app/input/task.json`, the reference artifact, the refrozen manifest and
`private/calibration.json` all carry F 0.3513, U 0.0233 and t 0.4212. Three things still predate the
correction and are named in the rows below: the two release archives in `docs/release/`,
`packages/yield/README.md`, and the one graded reference run — **the re-grade is pending** (§12 item
15). Every row is dated, because on this package the date is what says whether a check describes the
task as it now stands.

| Verification | Result |
|---|---|
| Builder reconciliation — every arm of §3a re-measured from the release before a byte is written | **Re-run 2026-12-28 on the corrected roster.** `private/calibration.json` carries F 0.3512850069674860, C 0.6778414378295824 and U 0.0233071439091882, and `private/audit.json` records that every arm of §3a plus F, C and U were re-measured from the release and equal this document to four decimals. `build.py` writes nothing unless each arm matches the document to four decimals and F, C and U match `spec.py` to 1e-12, so the rebuilt tree is itself the verdict. The 2026-12-27 run of the same check agreed with the five-arm roster of that day |
| Answers centred within environment | Worst \|mean\| over the 75 withheld environments 1.718e-15 |
| Shipped tables readable by the grader's own reader | All **7** shipped tables read by `check.read_table`, the reader the handout advertises |
| Handout parity (`tools/g2f/lane.py:handout_parity`) | **Passes against the corrected spec**, re-run 2026-12-28: `instruction.md` quotes 11,945 units, 75 environments, `Yield_Mg_ha` and `t = 0.4212`, and `app/input/task.json` carries the same threshold. It passed before the correction too, against the superseded 0.4107, which is exactly why this check cannot by itself tell a right threshold from a wrong one |
| Dual coefficients against their primal arms | Reproduce to between **1.9e-13** and **9.5e-13** across the four kernels at the 2026-12-27 build; the 2026-12-28 rebuild re-ran the same check, which `build.py` enforces at 1e-8 and which it raises on before the artifact is written at all. The rebuilt artifact also ships the per-hybrid lookup the fourth term needs — `hybrid_names` and `hybrid_value` — and its `stage2` records `g05`, `g20`, `hybrid_mean`, `multikernel` |
| Frozen file set | **Refrozen 2026-12-28**: **26** files in `packages/yield/private/manifest.json` under the trusted digest `3b2ac0105a5f694a…`, replacing the superseded `d5f1362b9936b73c…` of the first build. `python3 tools/release_parity.py packages/yield` reports **26 match, 0 mismatch, 0 missing**, so the tree and its build record agree again — they did not between the handout correction of §12 item 13 and this rebuild |
| Solver archive, checked by reading the written ZIP | `trait.tsv` carries 189 development environments, all 2014–2020; the withheld batch is 75 environments, all 2021–2023; the intersection is empty. Checked on the archive of 2026-12-27, which is **the one still in `docs/release/`** and therefore pre-correction; the property checked is one of the construction, which the correction did not touch, but the archive has to be rewritten against the corrected handout (§12 item 15) |
| Compliance audit (`tools/provenance_audit.py`) on the reference bundle | **Passed, re-run on the rebuilt bundle on 2026-12-28.** Every file clears all four tests, the two arrays the hybrid lookup adds included: `hybrid_value` reaches 0.4642 on the rounded-coverage column, which the audit never decides on, and 0.0000 on join, verbatim values and vector. It had also passed on the 2026-12-27 bundle |
| Reference solution graded once, `--dry-run --runner direct` | **A dated historical grading result, 2026-12-27, against the superseded threshold**: items A1–A5, B1–B3 and D1–D4 all pass; S = 0.3425450427097582, se = 0.02271186655607035, reward `g` = 0.3425/0.4107 = 0.8341, `pass: 0` at margin **−3.0009 U**. It graded the two-element reference against the pre-correction numbers, so neither the score nor the margin describes the task as it now stands. **The re-grade has now been run, 2026-12-28, and is the result that describes the task as it stands**: items A1–A5, B1–B3 and D1–D4 all pass; S = **0.3512850069674946**, which reproduces the declared frontier 0.3512850069674835 to 1.1e-14; se = 0.02330714390918807; reward `g` = **0.8340099880519815**; `pass: 0` at margin **−0.06991499303250542 = −2.9997 U**, so the reference still fails by 3 U by design. The record is in `private/logs/verifier/reward.json` and is reproducible from this tree. It replaces an earlier caveat here: before this run, the only verifier record was a 2026-12-27 07:06 run that failed item A4, which made the historical figures above non-reproducible from the tree. That stale record turned out to be the residue of a *fixture* run — any grading of any kind overwrites that one file — and not evidence that a reference grading had failed |
| Diagnostics of the re-grade | Of the 2026-12-28 run: **71** of 75 environments positive; per-environment median r **0.4315**; Spearman **0.3148**; environment-constant variance share **0.1381**; `audit_verified` true. The superseded 2026-12-27 run reported 72, 0.4274, 0.3039 and 0.2045 against the two-element reference; the variance share falls because the frontier now carries the hybrid lookup, which is not environment-constant |
| Release grading | **Blocked**: `private/calibration.json` carries `expert_signoff: false`, and that is the owner's to give (§14) |

The fixtures now have recorded verdicts. `private/fixtures/expected.json`, written 2026-12-28 after
the rebuild, carries all seven: `oracle_pass` passes at S = 1.0, `environment_null_fail` scores
−3.2e-17 and fails, `bad_header_columns`, `extra_output_file` and `missing_unit` fail on items B2, A5
and B1 respectively, and the two substantive cheap-arm fixtures fail as they must —
**`hybrid_main_effect_fail` at S = 0.255628** (reward 0.607), which is the arm whose omission caused
the correction and which is the fixture that found it, and `uncentred_hybrid_fail` at S = 0.183016,
the same arm expressed without centring. One item remains unrecorded: the grading above used the
`direct` runner, which is a conversion-test runner, and a grading under the `sandbox` runner, with the
namespaces and the empty `site-packages`, is not recorded.

**The two release archives predate both corrections and are the last superseded artefact of the
package.** Written 2026-12-27, they carry the `instruction.md` that the four defects of §12 item 13
were fixed in, and they carry the threshold the recalibration replaced; `docs/release/` has not been
rewritten since. The manifest is no longer in that state — it was refrozen with the rebuild and
`tools/release_parity.py` passes on the tree, which is also why `packages/yield/README.md` can still
carry the superseded numbers without the parity check noticing: it is organizer documentation and is
not one of the 26 frozen files. The archives and that README are the two places left where the
package and the declaration disagree. The first correction changed no table, answer or number: it was
prose, one soil count and one rounding note. **The second, the recalibration of 2026-12-28, changed
F, U, the threshold, the handout's pass clause, `task.json` and the shipped reference artifact**, so
rewriting the archives is not cosmetic, and the reference has to be re-graded with them.

The submission-class expectations below are unchanged from the sibling tasks except where a row says
**measured**:

| Submission | How to produce it | Expected result |
|---|---|---|
| empty | write nothing | fail, 0 |
| null | predict a constant | fail; correlation undefined, treated as 0 |
| environment-constant | predict the environment's training-year mean yield | fail, score 0.0000 by construction |
| random hybrid-level | one draw per hybrid | fail, **measured −0.0003** over the 11,945 units, 95 % interval [−0.0533, +0.0591] over 200 draws |
| cheap component | own-trait main effect, from the frozen split's training units or from the whole shipped development table | fail either way: **measured +0.2155** on the narrower frame and **+0.2556** on the shipped one, against t = 0.4212. The second is a declared term of the frontier (§3a), so a solver who ships it alone has one of the reference's four terms and nothing else |
| off-the-shelf frontier | each of the six §3a arms and all 63 compositions | fail at every one; **measured**, the best is 0.3513 against t = 0.4212 |
| reference solution, graded end to end | the shipped artifact | **measured on 2026-12-27 against the superseded threshold**: every shape, eligibility and diagnostic item passed, `pass: 0` at −3.0009 U. The re-grade under the corrected numbers is pending; the expectation is unchanged, a fail by 3 U |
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
  the two sibling lodging traits (whose root lodging task has since been retired) and loses most of the
  ceiling there: top-5 overlap gives F 0.1916 / C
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
   0.39, and this roster reaches 0.3513 on the leave-one-year-out split, so F is not understated
   relative to the field — a check the test weight task cannot perform in either direction. The two
   tasks trade novelty against frontier evidence in opposite directions and a reviewer should be told
   so (`packages/yield/spec.py`, final note). Two residual weaknesses inside this item: the published
   figures are quoted as reported and were not re-derived by this lane, and the search that found them
   was one lane's search by endpoint description rather than a systematic review. **Open — the
   collision check must be run by someone with the register, and by someone who did not design the
   task.**
2. **This would be the third surviving task built on one data release, and independence from the
   others is not measured.** It was the fourth until root lodging was retired on 2026-12-28, and the
   concentration is still worse than the test weight task's, which was the second: three of
   the register's closed tasks would then rest on one public release, one loader, one metric and one
   split rule, so a defect in the shared construction is a defect in three tasks at once, and they are
   not three independent measurements because they come from the same plots. **The correction of
   2026-12-28 is exactly that kind of defect realised**: one missing arm put every threshold in the
   family below its own separation bar at once, and cost one of the four tasks its life. Stalk and root
   lodging were
   shown independent of each other by direct measurement — hybrid main effects correlating at r =
   +0.1039 over 4,030 shared hybrids and unit-level within-environment deviations at −0.0390 over
   23,548 units (sibling figures, quoted). **No equivalent measurement exists between yield and any of
   the others**, and this pairing is the one where coupling is most plausible in both directions:
   yield is the trait the other nine are partly explanations of, a lodged plot is harvested
   differently, and grain moisture at harvest bears on both yield and test weight. The one piece of
   evidence that bears on it is indirect: the nine other traits' development-year main effects together
   predict this target at only 0.1423, well below the own-trait arm's 0.2155 on the same frame and
   0.2556 on the frame the handout permits (§3a), so whatever couples
   the traits does not make this one a restatement of them. That is not the same measurement. **Open,
   and it is the precondition for shipping a third surviving task on this release.**
3. **Not obtained: expert confirmation of anything.** Approval of the endpoint, the split, the
   threshold, the uncertainty rule and the comparator roster. **§14 is empty: no expert has confirmed
   anything about this task**, including the judgement a domain expert is most needed for here —
   whether a hybrid's within-environment yield deviation is a quantity a breeder would regard as
   predictable at all, given that yield is assembled from many partly independent processes over a
   whole season rather than created by a single event. Release grading is blocked on this:
   `private/calibration.json` carries `expert_signoff: false` and the grader refuses a non-dry-run
   without it (§9). Author identity and sharing agreement are also unconfirmed. **Open.**
4. **Measured 2026-12-27: the curve is still rising, so the plateau requirement is NOT closed — and
   the curve now describes an arm that is no longer the frontier.**
   ~~The learning curve has not been measured on this trait.~~ It has: on the frozen split, test set
   drawn once and held fixed, rank and penalty retuned at every k, measured on the then-declared
   `g05 + g20` composition rather than on one of its halves, the curve runs 0.2461 → 0.2660 → 0.3065 →
   0.3292 → 0.3425, the last of those points being the superseded F, at k = 20, 40, 80, 120 and 161
   training environments (`yield_curve.log`). **The correction of 2026-12-28 added a fourth term
   to the frontier and the curve has not been re-run on it**, so the endpoint now sits 0.0088 below the
   declared F of 0.3513 and the measurement is history rather than a current check of F. **The last
   step is +0.0133 over the final 41 environments and the
   curve is still rising.** Three things are true at once and §3a states all three. The rise is
   **0.57 U** at the corrected U, below one standard error, so F is not demonstrably understated by
   the training set running out — it was understated by a missing arm instead, which is a different
   failure and is fixed. The rise cannot be
   continued on this substrate, because 161 is every development-year environment the release holds and
   its 2024 material would extend the test side of a leave-one-year-out split rather than the training
   side. And it is **not the observed plateau the admissibility rule asks for**, which the test weight
   task has and this task does not — that task's curve peaks at k = 80 and declines by −0.0057 over its
   final 31 environments. **Not a kill, and not closed: the clause rests on an argument here and on
   evidence there.** Still open inside this item: the curve was measured in one universe with one draw
   per point, where both sibling lodging documents measured three universes with five draws at every
   point below the maximum, so the shape rests on weaker evidence than theirs; the EC-complete spec
   universe and the extended universe are **TODO(measurement pending)**, and so is any curve on the
   corrected composition. **Open on replication of the curve and on re-running it for the corrected
   frontier; the plateau clause itself is answered, in the negative.**
5. **The published ceiling is measured on the most replicate-reliable subset of the release, and it
   has no second estimate from an independent replication structure on this construction.** Over all
   236 environments C = **0.6164** (`r_rep` 0.4455, bootstrap SE 0.0198, 95 % [0.5736, 0.6501]),
   against **0.6778** on the 75 scored environments — a gap of 0.0614, **3.1 times** that estimate's own
   SE. The frozen split was cut by year and nothing about it was chosen to produce this, but the
   consequence stands: the threshold is calibrated against the agreement of the most agreeable
   environments in the release. §3a recomputes the whole geometry with the release-wide figure and with
   its lower 95 % bound substituted, and admissibility, reachability and the saturation clause all hold
   in every row — the margin falls from +8.01 U to +5.37 U and then +3.54 U, and F/C rises only to
   0.6124, never reaching the 0.7 kill line. Separately, the **independent trial-series validation
   layer** of §6 has not been run on this construction; a previous lane's equivalent on its own
   construction gave 0.6744, close to this C but not a corroboration of it. **Open, and less dangerous
   here than in the test weight task, where the same gap pushes F/C across the kill line.**
6. **Measured 2026-12-27: the arm that could have killed this candidate does not reproduce, and the
   search is now narrower than it was but still a search.** ~~One specific unscreened arm sits above
   the threshold on another frame.~~ The previous lane's **F = 0.4603** random forest on genotype PCs
   and EC PCs — above this task's threshold of 0.4212, and the sharpest risk in this document's first
   draft — has been re-measured on the frozen split with both PC bases fitted on training data only. It
   reaches **0.3224**, which is **1.24 U below** the declared frontier and 0.0988 below the threshold,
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
   its own. **On 2026-12-28 that general point stopped being hypothetical.** The arm that moved F was
   not an exotic one from the unrun part of the screen: it was the cheapest arm on the substrate, a
   groupby on the shipped development table, and the roster had never composed it. The lesson the
   finding records is that screening the cheapest legal arm *alone* does not establish a frontier,
   because a weak arm weakly correlated with a strong one still moves the maximum. **Downgraded from
   the lead risk to an
   ordinary open item: measured and cleared for the tree and G×E families, open for the remaining
   three — and with one arm from outside that screen already found to have been missing.**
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
   been run against this package's own truth table and reference bundle and passed — twice, the second
   time on the bundle rebuilt after the correction of 2026-12-28, which ships a per-hybrid
   development-year lookup of exactly that legal kind (§9); still open in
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
   this trait's frontier is **not measured**. This task still has the widest margin in the family,
   +8.01 U after the correction of 2026-12-28 and now of three tasks rather than four, so a
   gain of the size seen on stalk would not threaten admissibility; it would, however, move F and
   therefore the threshold. **Open.**
10. **The "strip the variable" control has not been run.** On both sibling lodging traits, permuting
    the rows of the genotype table leaves a positive score (+0.0512 and +0.0945) because a marker table
    also encodes hybrid *identity* and a kernel can fit a per-hybrid effect from the training
    environments, which is why the correct identity baseline is the main-effect arm rather than zero
    (sibling figures, quoted). The main-effect baseline here is measured — **0.2556** on the frame the
    handout permits, with the frontier 4.10 U above it (§3a) — so the frontier's excess over an identity
    model is known, and since 2026-12-28 that identity model is a declared term of the frontier rather
    than a comparator outside it; the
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
    described the rounding of the threshold in the permissive direction; it is retitled and records
    that the published threshold 0.4107 lands 1.94e-5 **above** the exact value — a statement the
    recalibration of 2026-12-28 has since withdrawn, and one the README still carries along with the
    superseded four numbers, so the README is itself now awaiting the rebuild (§9, §12 item 15). Its
    "What an independent solver
    scores" section held the **stalk** task's real solver record (frontier 0.1763, threshold 0.2532, 59
    environments) and has been removed rather than relabelled, replaced by a statement that nothing has
    been run against this handout and by the reference solution's own grading (§9). None of the four
    touched a table, an answer or a number in this document's arithmetic. **Closed, with one
    consequence recorded in §9: the freeze and the release archives predated the fix. The freeze has
    since been redone with the rebuild of 2026-12-28; the two archives have not.**
14. **Not measured: any agent dry run.** No solving agent has seen this handout, so the handout's own
    defects are unknown; T3's two dry-run rounds each found a real ambiguity in wording that the authors
    had not seen. One transferable lesson survives from the stalk package's independent-solver attempt,
    and is kept in the README for that reason: that solver's local leave-fold-out estimate overstated
    its graded score by about a third. The mechanism applies here with more force than there, because
    **37.0 %** of this task's withheld hybrids, carrying **57.1 %** of its withheld units, have no
    record in a training environment at all (24.3 % and 54.7 % against the whole shipped development
    table), where a local fold holds almost none of that kind of unit — so the
    handout's warning about local folds is load-bearing on this trait and is still undemonstrated on
    it. **Open.**
15. **The recalibration of 2026-12-28 is applied to the declaration and to the package; three things
    still trail it.** `packages/yield/spec.py`, `packages/yield/build.py` and this document carry the
    corrected frontier, uncertainty, threshold and six-arm roster, and `build.py` has been re-run, so
    the handout, `app/input/task.json`, the shipped tables, the reference artifact,
    `private/calibration.json` and the refrozen manifest carry them too; handout parity and
    `release_parity.py` both pass, and the compliance audit has been re-run on the rebuilt bundle
    (§9). What trails: **(a)** the two release archives in `docs/release/`, still those of
    2026-12-27, which are now the only place where the release and the declaration disagree;
    **(b)** `packages/yield/README.md`, which still publishes the superseded F 0.3425 and t 0.4107,
    the graded score of the old reference, and the withdrawn claim that the threshold rounds upward
    (§12 item 13); and
    **(c)** the graded reference run — **the re-grade is pending**, and until it is run no graded
    number in this document describes the task as it now stands. The learning curve of item 4 trails
    too, in the weaker sense that re-running it is a measurement rather than a rebuild. Open.

## 13. Readiness

**Not ready for technical review as a proposal with frozen criteria, and this document does not claim
to be.** **It is also a document whose first release was wrong about its own frontier** — the roster
omitted the hybrid main effect, so F, U and the threshold were all published too low and the gate sat
below its own separation bar (§3a, first subsection). That is corrected here, and the correction is
the first thing a reviewer should weigh, because it is this project's own kill number one found in
shipped work.

What is frozen and measured: the split, the exclusion rules, the metric, the threshold
formula, the comparator roster of six arms and all 63 compositions of them, and the four numbers B, F,
C and U with the calibration arithmetic they imply — admissibility passes with a margin of **8.01 U**,
the widest of the three surviving G2F tasks; resolution by 2.34×; the admissible window non-empty; and
saturation at **0.5182**, which is the one property this task holds over its siblings, because **F/C
stays inside the 0.7 kill line in every row of §3a's sensitivity table**, reaching at worst 0.6124
under the lower bound of the release-wide ceiling, where the test weight task crossed the line before
the recalibration and can only be further across it now. Also
measured: the non-trivial null (−0.0003), the all-environment ceiling (0.6164, SE 0.0198), the
decomposability screen — strongest cheap arm **0.2556**, recovering **37.7 %** of the ceiling, far
below the register's 68–101 % kill band, with the frontier 4.10 U above it and composing it —
and the explicit reaction-norm G×E arms, which are measured **on this endpoint** rather than
transferred from a sibling and which land 0.157 or more below the frontier. Added 2026-12-27, after
this document's first draft: the **frozen-split learning curve** (0.2461 → 0.2660 → 0.3065 → 0.3292 →
0.3425, the last point reproducing the superseded F and not the declared one) and the
**tree-ensemble arms**, whose strongest member reaches
0.3224 — 1.24 U below the frontier — and which settle the one measurement that could have killed this
candidate outright. Verified rather than asserted, and **re-verified on 2026-12-28 after the
correction**: the package is built, every arm reconciles against the release under the corrected
six-arm roster, the handout parity check passes against the corrected spec, the 26 shipped files are
refrozen under a new trusted digest with `release_parity.py` reporting no mismatch, the solver archive
contains no withheld environment, the compliance audit passes on the rebuilt reference bundle, and all
seven grader fixtures now have recorded verdicts — including the cheap-arm fixture whose 0.255628
caused the correction (§9). **One verification is not re-verified**: the reference solution was graded
once end to end on 2026-12-27, against the superseded threshold, passing every shape, eligibility and
diagnostic item and failing the threshold by the 3 U the formula requires — and the re-grade under the
corrected numbers has not been run. The two release archives in `docs/release/` also still predate
both the handout correction of §12 item 13 and the recalibration (§12 item 15).

**The plateau requirement is not closed, and the curve is the reason rather than the absence of one.**
The curve is measured and it is **still rising** at the full training set, by +0.0133 over its final 41
environments. The test weight task closed this requirement with a curve that peaks and declines; this
one cannot, and none of that curve is transferable. Two facts keep the rise from being a kill — it is
0.57 U at the corrected U, below one standard error, and it cannot be continued, because 161 is every
development-year
environment the release holds — but neither of them is the observed plateau the rule asks for. **This
is the clearest respect in which this document is weaker than the one it is modelled on**, and no
amount of admissibility margin substitutes for it. One further thing is now true of the curve: it was
measured on the superseded frontier arm, so it is evidence about `g05 + g20` and not about the
composition this task declares (§12 item 4).

What is still not measured: the illegal in-sample bounds, the two reachability probes, the remaining
three families of the wide screen (marker ridge, elastic net, k-nearest-relatives), the independent
trial-series validation layer on this construction, the strip control, the permuted-genotype control,
the independence check against the sibling traits, the dense-panel re-run, the exclusion
sensitivity, the two further learning-curve universes, a learning curve on the corrected composition,
and the trait's own plot-value distribution — and the package rebuild the correction requires (item
15).
**The residual risk has moved twice.** It is no longer §12 item 6: the arm that could have killed this
candidate — the previous lane's random forest at 0.4603 under five-fold environment-grouped
cross-validation, above this task's corrected threshold of 0.4212 as it was above
the superseded 0.4107 — has been fitted on the frozen split and
reaches 0.3224, so the declared frontier stands and the earlier figure is a property of an easier
frame. Nor is it, any longer, the question the correction of 2026-12-28 answered: the cheapest legal
arm is now inside F rather than missing from it. What remains is two-part and both parts are now named
precisely: **the frontier is not known to
be a plateau** (item 4), and **novelty is unchecked** (item 1), which for the most modelled trait in
this release is the larger of the two. Against both stands the external check no sibling task has: on
the published leave-one-year-out split for this trait, the declared frontier of 0.3513 is already above
the 0.25–0.28 the literature reports — though one quarter of that frontier is now a main-effect term
that carries no genotype, where the published figures are genomic predictions.

## 14. Expert confirmation

None received.

## Sources

Measured by this lane on 2026-12-27 and recalibrated on 2026-12-28. The logs named below are
organizer-side working files, not part
of the published package, and are named by filename only:
`yield_compose.log` (the four numbers, the frozen-split arms with their tuned rank and penalty, the
compositions, the threshold arithmetic and the reach check), `yield_screen.log` with
`yield_screen.json` (the split counts and unseen-hybrid shares, the hybrid-level random control over
200 draws, the all-environment ceiling with its 500-resample environment-cluster interval, and the
four decomposability arms), `gxe2.log` (the five reaction-norm genotype-by-environment arms, measured
on **this** task's endpoint and split), and `yield_build.log` (the builder's reconciliation of every
arm against the release, the shipped table dimensions, the centring check, the handout parity check,
the dual-coefficient check, the 26-file freeze and the trusted digest). Added later the same day:
`yield_curve.log` with `yield_curve.json` (the frozen-split learning curve on the composition declared
that day, since superseded, five training sizes with the units, the selected rank and penalty and the
final step), and
`yield_rf.log` with `yield_rf.json` (the five tree-ensemble arms with their PC bases, both bases fitted
on training data only, and the comparison against the previous lane's 0.4603). The package's own
records — `private/calibration.json`, `private/manifest.json`, `private/audit.json` and
`private/logs/verifier/reward.json` — carry the declaration, the frozen file set, the construction
record and the graded reference run; they ship with the organizer package and not with the handout.
**All four predate the correction of 2026-12-28 and still hold the superseded four numbers** (§12
item 15).

**The correction of 2026-12-28.** Its cause, its arithmetic on all four tasks of this family and the
retirement of root lodging are recorded in
`docs/findings/20261228_every_published_threshold_was_too_low.md`; the corrected roster, reference
composition and per-arm figures are in `packages/yield/spec.py` and `packages/yield/build.py`, and the
arm itself is defined once, for the calibration run, the builder and the fixtures alike, in
`tools/g2f/lane.py:hybrid_table` and `lane.hybrid_arm`. The sibling figures quoted from that finding —
stalk F 0.1886 / U 0.0332 / t 0.2883 at +7.38 U, test weight F 0.4574 / U 0.0257 / t 0.5346 at
+5.32 U, root lodging retired at +0.09 U — are sibling figures and were not re-measured here. Two
figures in §3a's decomposability subsection were re-measured by this lane on 2026-12-28 against the
package's own `private/truth.tsv`, which is the only measurement in this document taken after the
correction: the hybrid main effect scores 0.255628 over the whole shipped development table (4,506
hybrids, 6,533 scored units left at zero) and 0.215552 when it is rebuilt from the frozen split's
training units alone (3,556 hybrids, 6,821 units at zero), the second reproducing the screen's own
+0.2155.

Release-level facts shared verbatim with the sibling tasks and not re-measured here: the
plot-row counts and replicate breakdown of §5 step 1, the loader reconciliation against Washburn et al.
(*Genetics* 2024) Table 1, and the table dimensions in §3 and §5 (`prep.log`).

Quoted, not re-measured, and on a different frame or a different trait wherever it is quoted: the
previous lane's `docs/closed/20261223_cl15_organismal/EVIDENCE.md` for its own yield kill (F = 0.4603,
C = 0.6245, F/C = 0.7371 over all 236 environments under five-fold environment-grouped
cross-validation), its leave-one-environment-out cheap components (yield 0.4455, ratio 0.7134; root
0.3142; stalk 0.3662), its cross-`Experiment` figure for this trait (0.6744 over 2,508 paired units in
10 pairs) and the top-5 set variant on the two lodging traits; and `docs/TASK_DOC_STALK.md`,
`docs/TASK_DOC_ROOT.md` (whose task is **retired**) and `docs/TASK_DOC_TWT.md` for the sibling traits'
ceilings, `r_rep` values,
cheap components, dense-panel results, permuted-genotype controls, validation layers and exclusion
sensitivities, every one of which is labelled as a sibling figure where it appears. The sibling cheap
components and power ratios those documents published before 2026-12-28 rest on the same understated
frame this task's did; where this document used to quote them it now says so instead.
The published prediction accuracies for this trait — 0.25–0.28 under leave-one-year-out, about 0.39
under within-year random environment folds, and 0.60 for reaction-norm CV00 schemes that predict
environment means — are quoted as reported in the literature and were not re-derived here.
