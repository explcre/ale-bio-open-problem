# Within-environment grain test-weight prediction across a ten-year maize field network

Status: **proposal with frozen criteria, recalibrated 2026-12-28.** The four numbers, the calibration
arithmetic, the per-arm roster, the non-trivial null, the all-environment ceiling and the learning
curve in §3a were measured by this lane on 2026-12-27 on its own rebuild of the data, and the roster,
F, U and the threshold were corrected on 2026-12-28 after the frontier was found to be understated —
the subsection at the head of §3a is that correction, and it is not buried; the
items that are *not* measured are marked `TODO(measurement pending)` where the template expects them
and listed in §12, and are not smoothed over anywhere else. No expert confirmation has been received
(§14).
Slug: `biology_within_environment_grain_test_weight_maize_field_network`
Language of this document: English
Author: Attribution and contact unconfirmed · Field: Biology, quantitative genetics / agronomy
Agreement to share with the Last Exam team: not requested
Last updated: 2026-12-28

**Reading guide.** §§1–3a carry the evidence and the decision. §4 is the solver handout. §§5–7 carry
the construction, the grading definitions and the reference solution. §9 is verification, §12 the
pending list. Every measured figure names the log file that produced it. Those logs are organizer-side and
are not part of the public release. A figure the
template expects and this lane has not measured is written `**TODO(measurement pending)**` and is
never estimated, interpolated or carried across from a sibling trait without being labelled as such.

---

## 1. Problem

**Orientation.** Maize breeders test the same hybrids in many fields across many years, and at harvest
they weigh each plot's grain per unit volume. That number — the grain's bulk density, called test
weight — is a standard grain-quality measure and one of the things a grain buyer pays on. It is not a
damage count like lodging: it is a continuous density that reflects how completely and how densely the
kernels filled. The same hybrid comes out denser in one field than in another, and which hybrids fill
well *in this particular field* is the question a breeder faces.

**In one sentence.** From ten years of two-replicate maize field trials, build a fixed program that
predicts, for each hybrid grown in each withheld future environment, how far that hybrid's grain test
weight departs from the mean of its own environment.

**Research question.** *Is a hybrid's environment-specific deviation in grain test weight predictable
from genotype and environmental description alone, at a precision beyond what the hybrid's average
behaviour already gives?*

**How the task works, step by step.**

1. **You get the data.** All maize field environments up to and including 2020: for each
   hybrid × environment, the measured test weight of the harvested grain in each of two separate
   field replicates, together with the 2,425-marker genotype table for every hybrid, and for every
   environment the trial metadata, the soil panel and 654 environmental covariates.
2. **You write one program, then freeze it.** It runs offline, with no network and nothing but the
   files you submit with it.
3. **The grader runs it once**, on the environments of 2021, 2022 and 2023, which your program has
   never seen and whose trait values are withheld.
4. **Your program writes one file**, `predictions.tsv`: for every hybrid × environment unit in the
   withheld batch, a predicted *within-environment deviation* in test weight, in kg/m³.
5. **One score comes back.** The pooled Pearson correlation, over every scored unit, between your
   prediction and the two-replicate mean deviation.
6. **Passing means clearing one frozen threshold**, `t = 0.5346`, fixed before release.

**Why the within-environment framing is the whole task.** The score is computed against a target that
has had its environment mean removed. Any predictor that is *constant within an environment* — the
site's long-run test weight, the year's weather, the soil, the planting date, every environmental
covariate on its own — has zero variance inside each environment after centring and therefore scores
exactly **0.0000 by construction**. The only way to score is to predict which *hybrid* fills densely in
*which* field. Measured against a random hybrid-level control predictor, which is not
environment-constant, the score is **−0.0011** over the 10,742 scored units — the mean of 200 draws,
95 % interval [−0.0715, +0.0501]. The null is therefore zero for more than the environment-constant
class: a predictor that distinguishes hybrids but does so at random scores zero too.

**Where the difficulty lies.** Test weight is a grain-quality trait assembled over the whole grain-fill
period rather than a single threshold event, so it is a steadier measurement than a lodging count: the
two-replicate ceiling is **0.7488**, the highest of the three endpoints this release has been
calibrated on. That steadiness cuts both ways. The frontier — two genomic kernels composed with the
hybrid's own mean deviation, an arm that uses no genotype at all — reaches **0.4574**, which is
**61.1 %** of the ceiling and the thinnest headroom of the family, so the task is not that no method
works, but that the gap from the best legal composition this lane could find to the threshold is a
full **3 U**, by construction of the threshold rule. The learning curve adds the harder half of that
statement: the strongest kernel arm **stops improving at 60 to 80 training environments and then
declines slightly**, so the gap is not one that more trials of this kind would close (§3a). A solver
has to find genotype × environment structure that neither a genomic kernel nor a hybrid average
already carries. The hybrid's own average deviation — the cheap component, and the frontier's third
term — scores **+0.4007** on the frozen split, 87.6 % of the frontier; a ridge on the development-year
main effects as `decomp.log` builds them scores **+0.3443**.

**Where it comes from in practice.** Test weight is a grading and quality criterion rather than a yield
criterion: grain that fills poorly is discounted, and a hybrid that yields well on a volume basis but
grades badly is a commercial problem. The Genomes to Fields network exists to supply exactly this kind
of multi-environment evidence, and test weight is one of the ten traits it records on every plot.

**Best existing result.** **No published prediction result for grain test weight on this release was
found** by this lane's search, which is a negative search and not proof that none exists; test weight
is far less modelled on this substrate than yield is. The nearest published anchors are on the
*sibling* trait: G2F grain-**yield** prediction under leave-one-year-out, which is this split, is
reported at **0.25–0.28**, and under within-year random environment folds at about **0.39**. Those
figures are for a different trait and are quoted as orientation, not as a comparator; the comparison
to this task's F is not like for like, because they are yield and this is test weight.

---

## 2. Practical validity

- **Records and workflow.** Each G2F collaborator plants a trial at one location in one year, in at
  least two separately randomised field blocks (`Replicate` 1 and 2), each block holding one plot per
  hybrid. At harvest the collaborator determines that plot's grain test weight — the mass of grain per
  unit volume, recorded as `Twt_kg_m3` in kilograms per cubic metre. Weather stations on site produce
  the covariate panel; soil cores produce the soil panel.
- **What the team observes.** Two independent determinations of the same hybrid's grain density in the
  same environment, from two physically separate blocks with separate randomisation. This is the
  replication that makes a ceiling measurable without any residual trick.
- **Decision.** Which hybrids to advance or restrict by region, given that grain which grades poorly is
  discounted whatever its volume.
- **The endpoint is the plot value as recorded.** Unlike the two lodging traits, test weight admits no
  count-versus-rate choice: it is already a density, and the only reduction applied is the
  two-replicate mean. `Grain_Moisture` is recorded on the same plots and is related to the quantity
  being weighed; whether an endpoint adjusted for it is more or less reliable than the raw figure was
  **not measured** (§12).
- **The distribution.** Over the release's **136,723** non-missing plot values the median is
  **731 kg/m³**, the 5th–95th percentile band **659–805** and the full range **601–900**. The endpoint
  is a continuous measurement on a narrow scale, not a count with a floor at zero, which is why the
  replicate agreement is high and the ceiling with it.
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
| Compute tier, one solving attempt | **CPU only**, proposed C1: ≤ 4 CPU-hours, no GPU | The reference is the three-term composition of §3a: two of its four kernels, factorised and tuned exactly as the sibling tasks' arms are on the same shared loader, plus one groupby over the development table for the hybrid main effect. Its wall cost on this trait is **TODO(measurement pending)**. On the two sibling traits the same code cost 125 s and 167 s wall at 4 threads for the whole frozen-split roster, which bounds the order of magnitude but is not a measurement of this trait. |
| Compute tier, one grading | Proposed C1: ≤ 15 CPU-minutes, no GPU | Inference only, 10,742 units, frozen parameters. |
| Host memory and disk | Proposed 32 GiB RAM, 32 GiB disk, 2 GiB submission | The genotype table is 5,899 × 2,425; the trait table is 173,960 plot rows. Peak resident memory was 1.6 GiB in the sibling lane's heaviest arm on this same pipeline; not re-measured on this trait. |
| Grading mode (Rule 10) | **(c)** submitted program run offline on withheld inputs | The scored labels are public (§8), so mode (c) plus a compliance audit is the only available control. |
| Expected agent time | Estimate 4 wall hours for a first attempt | Small tables, standard genomic-prediction tooling. |
| Human review after grading | Estimate 20 minutes | Check the submission's bundled files against the public trait table. |

---

## 3a. Acceptance screen

All figures below were measured by this lane on the **frozen split** defined in §5 — train =
environments of 2014–2020, test = environments of 2021–2023 — unless the row says otherwise. They
were measured on 2026-12-27; the roster, F, U and the threshold were corrected on 2026-12-28, and the
subsection that follows is that correction.

### The correction of 2026-12-28

**The first release of this task published an understated frontier, and therefore a threshold below
its own separation bar.** The declared roster held five arms — four genomic kernels and their
equal-weight average — and omitted the laziest legal arm on this substrate: `hybrid_mean`, each
hybrid's mean within-environment deviation, learned from the shipped development table
`app/input/trait.tsv` with a groupby and no genotype at all. The handout invites it in as many
words: `folds.tsv` "lists **exactly** the development environments that survive steps 1 to 5 … It is
therefore **not** a partition of every environment you may train on: development environments
outside `folds.tsv` are legitimate training data in every fold, and discarding them throws away
records for nothing" (`instruction.md`, quoted; §4 of this document carries the same sentence). An
arm the handout invites is a legal arm, and F is the maximum over the legal arms.

What it changed, on the same frozen split and the same rebuild of the data:

| Quantity | What the correction did |
|---|---|
| **F** | the first release published **0.4398**, the single arm `g20`; corrected to **0.4574**, the composition `g05 + g20 + hybrid_mean` |
| **U** | the first release published **0.0228**; corrected to **0.0257** — U is the bootstrap of whichever predictor is the frontier, so it moves when F does |
| **t** | the first release published **0.5082**; corrected to **0.5346**, which is `F + 3U` on both corrected inputs |
| **C**, **B** | unchanged at 0.7488 and 0.0000: neither depends on the roster |
| margin `C − 6U − F` | +7.54 U before the correction, **+5.32 U** after it: 6U rises faster than F |

**The consequence is this project's own kill number one, "the pass threshold is too low", in shipped
work.** A solver scoring between the superseded 0.5082 and the corrected 0.5346 would have been
passed on a bar they had not cleared. Nothing else in the calibration moved: the construction, the
split, the metric, the null, the ceiling and the compliance audit are untouched.

**Why screening the cheap arm alone did not catch it.** On this trait the arm scores **0.400697** by
itself, 1.71 U *below* the frontier the first release declared, so a check that asks only whether the
cheap arm beats F clears this task — and cleared stalk lodging and grain yield too. That is the wrong
comparison. The frontier is the best *composition*, and this arm carries information the genomic
kernels do not: measured non-additive behaviour for the hybrids the development years actually
tested. **The generalisation worth keeping is that screening the cheapest legal arm alone does not
establish a frontier**; it has to be composed with every other arm
(`docs/findings/20261228_every_published_threshold_was_too_low.md`).

**One claim this document used to make is now false and has been rewritten throughout.** The first
release said that no composition beats the single strongest arm here, and that this made test weight
distinctive among the family. A composition does beat it: `g05 + g20 + hybrid_mean` is 0.69 U above
`g20` alone. What survives of that claim is narrower and is kept where it belongs, in "Headroom and
saturation" — among the *kernels* alone, the single arm is still the maximum.

**The same correction ran on all four tasks of this family, and one of them did not survive it.**
Stalk lodging recalibrates to F 0.1886 / U 0.0332 / t 0.2883, admissible at +7.38 U; grain yield to
F 0.3513 / U 0.0233 / t 0.4212, at +8.01 U; **maize root lodging is retired**, because its U rose
from 0.0324 to 0.0479 on an arm that is erratic across its zero-inflated environments and its margin
fell to +0.09 U (sibling figures, quoted from the finding above, not re-measured here). This task
loses 2.22 U of margin, and the corner a sceptical reviewer looks at — the release-wide ceiling at
its lower bound — is now thin rather than merely thinnest (see the sensitivity table below).

### The four numbers

| Number | Value | How it was measured |
|---|---|---|
| **B** (null) | **0.0000** by construction | Any predictor constant within an environment has zero within-environment variance after centring, so its correlation with the centred target is identically zero. A random *hybrid-level* control predictor, which is not environment-constant, scores **−0.0011** over the 10,742 scored units — mean of 200 draws, sd 0.0311, 95 % interval [−0.0715, +0.0501] (`twt_screen.log`). The null does not depend on the environment-constant argument alone. |
| **F** (frontier) | **0.4574** | The strongest legal composition on the frozen split, trained on the 2014–2020 environments only and scored on 2021–2023: the equal-weight z-score composition **`g05 + g20 + hybrid_mean`** — the Gaussian RKHS kernels at bandwidths 0.5 and 2.0, both at kernel rank q = 1500, and the hybrid main effect built from the shipped development table — scoring 0.4574331496187836. Six arms and **all 63 compositions of them** were scored; this is the maximum, ahead of `g20 + hybrid_mean` at 0.453794 and `g05 + hybrid_mean` at 0.453164. The strongest composition that uses no main effect is `g20` alone at 0.439767, which the first release declared as F and which the subsection above withdraws. Per-arm and per-composition tables below (`twt_compose.log` for the five kernel arms and their 31 subsets; `packages/twt/build.py` recomputes the corrected frontier from the release and reconciles F to 1e-12). A wider cross-validated arm screen of the kind both sibling tasks carry — marker ridge, elastic net, gradient boosting, random forest, reaction-norm ridge, k-nearest-relatives — has **not** been run on this trait: **TODO(measurement pending)**. |
| **C** (ceiling) | **0.7488** | Spearman-Brown reliability of the two-replicate mean, `2r/(1+r)`, from the within-environment-centred correlation between replicate 1 and replicate 2 on the **scored units only**: `r_rep` = 0.5984669592886925 over 10,742 units in 68 environments, giving 0.7488011632783532 (`twt_compose.log`). Over **all 199 environments** the same quantity is **0.6783** (`r_rep` 0.5132), environment-cluster bootstrap SE **0.0284**, 95 % interval **[0.6231, 0.7320]**, 500 resamples (`twt_screen.log`) — **lower than the frozen-split figure**, which is a limitation and not a footnote; see below. |
| **U** (uncertainty) | **0.0257** | Standard deviation of the frontier score over **500 bootstrap resamples of the 68 test environments** (whole environments resampled, so within-environment correlation is carried), 0.025738569564270293, measured on the corrected frontier composition (recalibrated 2026-12-28). The first release's 0.0228 was the bootstrap of `g20` alone and is superseded with it: U is always resampled on whichever predictor is the frontier. U was **not** re-measured on an all-environment screening frame — **TODO(measurement pending)** — so every row of the sensitivity table below uses this frozen-split U, including the rows that vary C. |

### The calibration arithmetic

| Clause | Arithmetic | Result |
|---|---|---|
| Admissibility `F ≤ C − 6U` | 0.4574 ≤ 0.7488 − 6(0.0257) = **0.594370** | **PASS, margin +0.1369 = 5.320 U** |
| Resolution `U ≤ (C − F)/6` | 0.0257 ≤ (0.7488 − 0.4574)/6 = 0.0486 | ok, by 1.9× |
| Saturation `F/C` | 0.4574 / 0.7488 | **0.6109** (the register kills at > 0.7) |
| Unexplained share `1 − F²/C²` | 1 − (0.6109)² | **0.6268** — 62.7 % of the explainable variance is unexplained |
| Threshold | `t = F + max(0.15(C−F), 3U)` = 0.4574 + max(0.043705, **0.077216**) | **t = 0.5346** (3U binds) |
| Admissible window `[F+3U, C−3U]` | [0.5346, 0.6716] | non-empty |

The **3U branch binds**, as it does in both surviving sibling tasks: 3U = 0.077216 against
0.15(C−F) = 0.043705. The published threshold **0.5346** is the rule's output rounded to four decimals
and therefore lands **4.9e-5 below** the exact value 0.5346488583115945. The grader gates on the
published number, which is the one §6 step 3 freezes; `tools/alepkg/spec.py:check` allows the same
1.1e-4 rounding tolerance on that clause that `tests/grade.py` has always allowed, and the stalk task
documents the identical situation, where its own corrected threshold of 0.2883 rounds 3.9e-6 below
the exact value.

### The learning curve and the all-environment ceiling

The admissibility rule asks whether the frontier has stopped moving with training data: a frontier
still rising when the data runs out is not a frontier. The measurement is structured exactly as the
sibling tasks' is — the test set is drawn **once** and held fixed across every training size, so
successive points differ only in how many training environments were used, and the kernel rank and
penalty are retuned at every k on the `g20` kernel arm (`twt_screen.log`), which was the declared
frontier when the curve was measured and is now one of the frontier's three terms.

| k (training environments) | training units | pooled r | q | α |
|---:|---:|---:|---:|---:|
| 20 | 3,475 | 0.3331 | 800 | 0.3162 |
| 40 | 6,990 | 0.4308 | 1500 | 3.162 |
| 60 | 10,697 | 0.4417 | 1500 | 1.0 |
| 80 | 13,330 | **0.4467** | 1500 | 1.0 |
| 100 | 16,708 | 0.4455 | 1500 | 1.0 |
| 131 (all) | 21,335 | 0.4398 — the first release's F | 1500 | 1.0 |

**The curve does not rise at the end. It peaks at k = 80 and then declines by −0.0057 over the final
31 environments.** Almost all of the movement is below k = 60: +0.0977 from k = 20 to k = 40, +0.0109
from 40 to 60, then +0.0050, −0.0012 and −0.0057. Two consequences follow, and both matter.

**First, the plateau requirement is satisfied decisively for the arm the curve was measured on.** The
`g20` kernel is saturated in training environments: more trials of this kind would not raise it. This
is the opposite of the problem the stalk document had to close, where the previous lane had carried
the candidate with the note *"asymptote extrapolated, not observed"* and the observation had to be
made before the candidate could be shipped. Here it is observed on the first measurement and the
curve is flat to declining across its whole upper half.

**Second, the curve maximum no longer exceeds the declared frontier, and what replaces that worry is
a gap in the measurement.** The peak of 0.4467 at k = 80 was above the frontier the first release
declared; it is **0.0107 = 0.42 U below** the corrected F of 0.4574, so no clause in this document now
rests on preferring one to the other, and the sensitivity table below no longer carries the curve
maximum as an alternative F. Two things from the old reading still stand. **k = 80 was identified on
the test set**: the curve was computed against the withheld environments, so it was never a frontier
a solver could have known in advance, and choosing a training size by looking at the holdout is
exactly the error this project has already killed a candidate for. And **the curve measures the `g20`
kernel arm alone**: neither the hybrid main-effect term nor the three-term composition has been
measured against training-set size, so the plateau evidence is evidence about the kernel term. More
development environments would give the lookup more hybrids rather than a better estimate of the
hybrids it already covers, which is an argument and not a measurement; §12 item 6 records it as
open.

The two further universes both sibling documents measure — the EC-complete spec universe and the
extended universe of all environments with genotyped hybrids, each with a fixed test set and five
draws per point — were **not** measured on this trait: **TODO(measurement pending)**. The flatness
claim above therefore rests on one universe and one draw per point, which is weaker evidence than the
siblings' replicated curves, and a reviewer should read it as such.

**The all-environment ceiling is lower than the frozen-split ceiling, and this is a limitation.**
Over all 199 environments C = **0.6783** against **0.7488** on the 68 scored ones — a gap of
**0.0705**, which is 2.5 times the all-environment estimate's own bootstrap SE of 0.0284. The
withheld environments are more replicate-reliable than the release as a whole, so the published C is
measured on the most agreeable subset of the data the task could have picked. The direction is not
peculiar to this trait — stalk shows the same sign, 0.6332 on its scored units against 0.6128 over
all its environments — but the gap there is 0.0204 and here it is three and a half times larger.
Nothing about the frozen split was chosen to produce this, and the published C is the right quantity
for a threshold that gates the frozen split; but a reviewer is entitled to ask what the geometry looks
like if the release-wide figure governs instead, and the next subsection answers that rather than
leaving it to be guessed.

### The geometry under every assumption that could be argued

Each row substitutes one contestable input and recomputes the whole calibration. U is the
frozen-split U = 0.0257 throughout, because it was not re-measured on an all-environment frame. The
curve maximum is no longer carried as an alternative F: the correction of 2026-12-28 put the declared
F above it.

| What is assumed | F | C | C − 6U | t | Margin | F/C |
|---|---:|---:|---:|---:|---:|---:|
| **Declared** — frozen-split ceiling, corrected F at the full training set | 0.4574 | 0.7488 | 0.5944 | 0.5346 | **+5.32 U** | 0.6109 |
| Declared F, all-environment ceiling | 0.4574 | 0.6783 | 0.5239 | 0.5346 | +2.58 U | 0.6744 |
| Declared F, lower 95 % bound of that ceiling | 0.4574 | 0.6226 | 0.4682 | 0.5346 | **+0.42 U** | **0.7346** |

**Admissibility holds in every row, and reachability holds in every row** — the replicate oracle on
the scored units is 0.5985, above the one threshold every row produces, 0.5346. `t` is identical in
all three rows because it depends on C only through the 0.15(C−F) branch and the 3U branch binds
everywhere. **The last row is the one a sceptical reviewer should look at**, and after the
recalibration it is the row that has changed most: the release-wide ceiling at its lower 95 % bound
now leaves a margin of **+0.42 U**, where the equivalent corner before the correction — the curve
maximum against the same bound — left +1.71 U. A margin of 0.42 U is formally admissible and nothing
more: the bootstrap SD behind U is itself estimated from 68 environments, so 0.42 U is inside the
uncertainty of the uncertainty, and a reviewer who adopts that ceiling should treat the task as
inadmissible rather than marginal. This is the clause on which the task's survival now rests.

That row is also where the **saturation clause** breaks: F/C = 0.7346 crosses the register's 0.7 kill
line, having run 0.611 to 0.674 in the other two rows. This is stated here rather than left to be
computed because it is the honest reading of the sensitivity analysis — the two clauses this
candidate is closest to failing are saturation and, after the correction, admissibility itself, both
under the pessimistic ceiling and neither under any other assumption on the list. The lower bound in
that row is the normal-approximation bound `C − 1.96 SE` = 0.6226; the bootstrap percentile bound is
0.6231, which would give +0.44 U and F/C 0.7340, so nothing in the reading turns on which of the two
is used.

### Reachability

By the corrected standard (`docs/findings/20261223_reachability_standard_corrected.md`): the question
is whether the information is present in the legal inputs, shown by an illegal or in-sample fit on
those same features clearing t.

| Probe on the scored units | value | vs t = 0.5346 |
|---|---|---|
| In-sample ridge on the markers alone (no held-out environment) | **TODO(measurement pending)** | not yet assessable |
| In-sample ridge on markers + covariates + G×E + all-environment main effects | **TODO(measurement pending)** | not yet assessable |
| Replicate oracle: one field replicate predicting the other | **0.5985** | clears, by 1.12× |

The replicate oracle clears the threshold, so the information needed to beat t is present in the
measurement itself and the threshold is not above what two field blocks can agree on. **The two
in-sample probes on the legal feature sets have not been run on this trait**, so the stronger
reachability statement the sibling documents make — that no privileged channel is needed, because a
fit on the *legal features* clears t — is **not yet established here** (§12). The gap from F = 0.4574
to t = 0.5346 is 0.0772, which is **3.0 U** exactly, by construction of the threshold formula.

### Leakage detection rule, applied first

Following this project's own rule (`docs/findings/20261223_g2f_two_candidates.md`), the illegal
in-sample bounds must be computed **before any legal arm is fitted** and printed at the top of the
log, so that any comparator above the highest bound is treated as a defect rather than a result. On
this trait those bounds are **TODO(measurement pending)**, so the check cannot be reported as passed
and is listed in §12. What *is* established: every arm in the roster is fitted on the training
environments alone, through the shared loader that rebuilds any hybrid main effect inside its own fold
or split (`tools/g2f/lane.py`). Four of the six arms are genomic kernels that take the marker table
and nothing else, the fifth is their average, and the sixth — the `hybrid_mean` lookup the correction
of 2026-12-28 added — is built from development plot rows only and is identically zero for a hybrid
that never appears in one (`tools/g2f/lane.py:hybrid_table`). The structural precondition for the leak
this rule exists to catch, a main effect fitted on the union of training and withheld environments, is
therefore still absent from the roster, but the numeric check has not been run.

### Decomposability

Cheap-component arms on the frozen split, using only hybrid main effects and no genotype. The first
four are `decomp.log`'s, rebuilt from the training environments; the last is the frontier's own term,
built from every development plot row by `tools/g2f/lane.py:hybrid_table` and added on 2026-12-28:

| Cheap arm | r | R² | r / C |
|---|---|---|---|
| Other-trait main effects (9 traits), ridge | +0.2304 | 0.0531 | 0.3077 |
| All-trait main effects, ridge | +0.3443 | 0.1186 | 0.4598 |
| Own-trait main effect only | +0.3444 | 0.1186 | 0.4600 |
| All-trait main effects, gradient boosting | +0.3476 | 0.1209 | 0.4643 |
| Hybrid's mean within-environment deviation, direct lookup (`hybrid_mean`, the frontier's third term) | **+0.4007** | 0.1606 | **0.5351** |

The register's dead endpoints recovered 68–101 % of their ceilings from a cheap component, and stalk
lodging recovers 24.3 % of its own on the same corrected arm. **On this trait the figure is 53.5 %** —
higher than the surviving sibling, as the *a priori* argument predicted, since test weight is the most
heritable and most repeatable of the three endpoints, but still clear of the 68–101 % band that killed
endpoints in the register. The measurement was run precisely because it was the item that could still
have killed this candidate, and it does not — but after the correction of 2026-12-28 the cheap arm is
no longer only a comparator: the last row of the table is a term in the frontier, and `r / C` for it is
the share of the ceiling the frontier reaches without using genotype at all.

Three readings matter more than the headline. **The other nine traits do not carry this one.** Their
nine main effects together reach 0.2304, below even the own-trait arm, so test weight is not a
restatement of yield, moisture, height or anything else the release scores. **Adding them to the
own-trait arm adds nothing at all**: 0.3443 against 0.3444 for the own-trait feature by itself, a
ridge that has effectively discarded the other nine. Gradient boosting recovers +0.0032 over the same
single feature, which is noise at this U. And **the genomic kernels are doing real work**: the frontier
of 0.4574 stands 0.0567 above the strongest cheap arm, a gap of **2.20 U**, and the composition cuts
both ways — the kernels add 0.0567 to the lookup, and the lookup adds 0.0177 = 0.69 U to the best
kernel composition. So a solver cannot reach the threshold by predicting a hybrid's average, and
cannot reach it from genotype alone either. That is the property the task is for, and it is now
measured rather than assumed. The gap is 1.8 U narrower than the first release reported, because that
comparison used a frontier with no main effect in it (0.0922 = 4.0 U, superseded).

### Headroom and saturation

F/C = **0.6109**. **A composition does beat the single strongest arm, and the arm that makes it beat
it uses no genotype at all.** The six legal arms on the frozen split — five kernels, with the kernel
rank and penalty chosen by environment-grouped cross-validation inside the training years, and the
hybrid main-effect lookup, which has nothing to tune:

| Arm | q | α | pooled r | unrounded |
|---|---:|---:|---:|---|
| Gaussian RKHS, h = 2.0 (`g20`) — the strongest single arm, and the first release's F | 1500 | 1.0 | **0.4398** | 0.43976687654208474 |
| Gaussian RKHS, h = 0.5 (`g05`) | 1500 | 0.3162 | 0.4209 | 0.42085499981326624 |
| Gaussian RKHS, h = 1.0 (`g10`) | 1500 | 0.3162 | 0.4044 | 0.40439385489316126 |
| Four-kernel z-score average (`multikernel`) | — | — | 0.4013 | 0.40131846829064965 |
| Hybrid main-effect lookup (`hybrid_mean`), no genotype | — | — | 0.4007 | 0.400697… (as the recalibration reports it) |
| GBLUP, linear genomic kinship (`lin`) | 1500 | 0.3162 | 0.2643 | 0.26427779502046833 |

**All 63 compositions were scored** — every non-empty subset of the six z-scored terms above, the four
kernels, their equal-weight average and the hybrid main-effect lookup — and the best is
`g05 + g20 + hybrid_mean`:

| Composition | pooled r | where it stands |
|---|---:|---|
| `g05 + g20 + hybrid_mean` | **0.457433** | **the frontier**, the maximum over all 63 |
| `g20 + hybrid_mean` | 0.453794 | second of the 63 |
| `g05 + hybrid_mean` | 0.453164 | third of the 63 |
| `g20` | 0.439767 | best of the 31 subsets that carry no main effect; the first release's F |
| `g05 + g20` | 0.436563 | second of those 31 |
| `g05 + g10 + g20` | 0.428687 | third of those 31 |
| `g10 + g20` | 0.427518 | fourth of those 31 |
| `g05` | 0.420855 | best single kernel after `g20` |

The first three rows are the top three of all 63 (`packages/twt/build.py`, recalibrated 2026-12-28);
rows four to eight are the strongest of the 31 kernel-only subsets (`twt_compose.log`). The remaining
subsets that carry the lookup were scored and none of them enters the top three; this document does
not reproduce their individual scores.

What survives of the first release's headline is narrower than the headline was. **Among the kernels
alone the single arm is still the maximum**: they span 0.264 to 0.440, a far wider spread than either
sibling trait's kernel roster shows, so averaging in the weak linear-kinship arm costs more than the
variance reduction returns, and `lin` appears in none of the three best compositions. What does not
survive is the claim that no composition beats it. The composition gain over the best single arm is
**+0.017666 = 0.69 U**, and all of it comes from the one arm that uses no genotype; the shipped
reference composition is therefore `STAGE2 = ('g05', 'g20', 'hybrid_mean')`
(`packages/twt/build.py`).

### The explicit reaction-norm genotype-by-environment arm — evidence transferred from the sibling trait

A reviewer will ask whether the standard strong model for this substrate — a reaction norm with an
explicit genotype × environment term, after Jarquín et al. 2014 — beats a plain genomic kernel. On
this release it does not, but **the measurement behind that statement was made on the sibling
grain-yield target, not on test weight**, using the same split and the same within-environment
construction (`gxe2.log`). It is reported here as transferred evidence and is **not** a measurement of
this task's endpoint.

| Arm, measured on the sibling *yield* target, same split and construction | pooled r |
|---|---:|
| Ridge on genotype PCs alone | +0.2493 |
| Ridge on genotype PCs + environment PCs | +0.2459 |
| Ridge on a 20 × 15 interaction reaction norm | +0.1883 |
| Ridge on a 40 × 25 interaction reaction norm | +0.1919 |
| Ridge on 40 × 25 plus hybrid history | +0.1943 |
| That task's own genomic-kernel suite, for reference | **+0.3396** |

Two things are worth stating because they are what the reviewer will ask about. **Adding environment
main effects changes nothing** (+0.2493 → +0.2459): within-environment centring has already removed
the environment main effect, which is what an environment description mostly carries. And **the
interaction features actively hurt** — every reaction-norm variant lands 0.055 to 0.061 below genotype
PCs alone, and all of them land far below that task's kernel suite. The same pattern is reported
independently in both sibling task documents, where the covariate and G×E arms are the worst in a
16-arm screen. **Whether it reproduces on test weight has not been measured** (§12).

### Independent units and the power calculation

- Scored units: **10,742** hybrid × environment pairs over **68 environments** (`twt_compose.log`). The
  number of distinct hybrids among them is **1,478**. Units within one environment
  share a field, a year and a weather record, so the independent unit for inference is the
  **environment**, which is why U is an environment-cluster bootstrap and not a unit bootstrap.
- Requirement: `U ≤ (C − F)/6 = 0.0486`. Measured U = 0.0257 at 68 test environments.
- Since U scales as `1/√(n_env)`, the minimum test-environment count that still satisfies resolution
  is `68 × (0.0257/0.0486)² = 19.0`, i.e. **≥ 20 environments**. The frozen split provides 68, which is
  **3.4×** the minimum — tighter than stalk lodging's corrected 4.9×. The comparison with root lodging
  is withdrawn with that task, which was retired on 2026-12-28.
- For threshold separation the task needs `t − F ≥ 3U`; here `t − F = 3U` exactly, by construction of
  the threshold formula (3U dominates 0.15(C−F) for this candidate, as it does for both siblings).

### Differentiation from the 43 reviewed tasks and from the register

- **Against the register's 18 constructions** (`docs/CLOSED_TASKS.md` §3): sixteen of those died
  because interactions are small relative to main effects in molecular assays, which makes residuals
  unreliable and levels reconstructable. This endpoint is **not a residual** — it is a measured plot
  density, centred by a quantity (the environment mean) that is estimated from hundreds of other plots
  in the same field, not fitted on the scored unit. Entry #5's failure mode, "residuals fitted on the
  scored pairs are identically zero", cannot arise.
- **Against the units kills**: 10,742 units over 68 independent environments, against
  37–47 units there, and a replicate structure that exists by design rather than by luck.
- **Against the reachability kills**: the replicate oracle clears t at 0.5985, so no
  privileged channel is needed to reach the threshold *in principle*; the in-sample bounds on the legal
  features that would make this the sibling documents' stronger claim are **TODO(measurement pending)**.
- **Against the saturation kills** (and the clonal-fate and riboswitch candidates):
  F/C = 0.6109, where those died at 0.85–1.01 — but 0.6109 is the declared row of §3a's sensitivity
  table, and under the release-wide ceiling's lower 95 % bound F/C reaches **0.7346**, past the kill
  line. Saturation is one of the two clauses this candidate is nearest to failing, and after the
  2026-12-28 correction admissibility at that same ceiling is the other, at +0.42 U. The
  decomposability screen settles the substantive question behind the saturation clause: the strongest
  cheap arm reaches 0.4007, recovering 53.5 % of the ceiling, and the frontier stands 2.20 U above it
  while composing it, so what the ratio measures is a genomic contribution on top of a hybrid average
  and not a restatement of one. The ratio itself stays high under a pessimistic ceiling and that is a
  reviewer's call, not a defect the screen can remove.
  On the declared ceiling it clears the line with room — 0.6109, and 1 − F²/C² leaves 62.7 % of the
  explainable variance unexplained — but this is the **most saturated of the maize tasks**, against
  stalk's corrected 0.2979, and third among the shipped specs behind yeast16 and antibody escape
  (`packages/twt/spec.py` note 9, whose own maize figures predate the correction; the cross-task
  ranking is taken from that note and is not re-derived here, §12). A reviewer comparing the tasks
  should see this one as the most saturated of them, not the least.
- **Against the shipped signature task T3**: different scale (organismal field trial, not a reporter
  assay), different replication structure (field blocks plus independent trial series, not library
  replicates), a single scored metric rather than a joint prediction-plus-portfolio gate, and a null
  that is zero by construction rather than by centring convention.
- **Against the published G2F competitions**: those score **yield**, mostly across environments. Our
  own yield measurement on this pipeline dies at F/C = **0.7371** (previous lane,
  `../../cl15_organismal/out/EVIDENCE.md`, quoted not re-measured), which is the register's saturation
  bar — so the shipped endpoint here is specifically *not* the one the competitions solved. Test weight
  is the grain-quality trait measured on the same plots as that yield figure, and its F/C of 0.6109 is
  the closest of this release's live endpoints to that bar.
- **Against the sibling candidates** (stalk lodging, `TASK_DOC_STALK.md`; root lodging,
  `TASK_DOC_ROOT.md`, retired on 2026-12-28 and no longer a shipped sibling): the two lodging traits
  were shown independent of each other by measurement — hybrid main effects correlating at r = +0.1039
  and unit-level deviations at −0.0390. **The equivalent measurement between test weight and either
  lodging trait has not been made**, and it is the precondition for shipping a further task on this
  release. See §12.

---

## 4. Task statement

> **Converter note.** Copy only *Task* through *Constraints* into `instruction.md`. Omit this note,
> the citations and §§1–3a.

### Task

You receive ten years of maize field-trial records from a public multi-environment testing network. An
**environment** is one location in one year. A **hybrid** is one maize genotype. In each environment
every hybrid is grown in two separately randomised field blocks, and each block's harvested grain is
weighed per unit volume to give that plot's **test weight** in kilograms per cubic metre — the bulk
density of the grain, a standard measure of grain quality and of how completely the kernels filled.

For every hybrid × environment pair in a withheld batch of later years, predict that pair's
**within-environment deviation** in test weight: the two-block mean test weight for that hybrid in that
environment, minus the mean of that quantity over every hybrid scored in the same environment.

### Inputs

Your program is given, at development time:

- `trait.tsv` — one row per plot, columns `Env`, `Year`, `Field_Location`, `Experiment`, `Replicate`,
  `Block`, `Plot`, `Range`, `Pass`, `Hybrid`, `Hybrid_Parent1`, `Hybrid_Parent2`, `Plot_Area_ha`,
  `Date_Planted`, `Date_Harvested`, and the ten measured traits including `Twt_kg_m3`, which is the
  graded one. Only environments up to and including **2020** appear, and only the plot rows whose
  `Replicate` is 1 or 2 — §5 step 1 drops the release's replicate-3 and replicate-4 rows, so they are
  not shipped.
- `genotype.tsv` — 5,899 hybrids × **2,425** biallelic markers, numerically coded. Covers every hybrid
  in the withheld batch, and every development hybrid that survives the construction in §5.
- `meta.tsv` — per-environment trial metadata, including weather-station latitude and longitude.
- `soil.tsv` — per-environment soil panel (2015 onward; 2014 environments have no soil row, and
  neither do ten of the withheld-batch environments).
- `ec.tsv` — per-environment **654** environmental covariates, derived from the on-site weather
  record and indexed by crop growth stage.
- `folds.tsv` — columns `Env`, `fold`, integer 1–5, assigning whole environments to local validation
  folds. It lists exactly the development environments that survive §5 steps 1–5, which is fewer than
  the environments appearing in `trait.tsv`; development environments outside it are legitimate
  training data in every fold. **A local check on fold K is only informative if the predictions fed to
  it came from a program fitted without any environment in fold K.**
- `candidates.tsv` — columns `Env`, `Hybrid`: the **10,742** units of the withheld batch, over **68**
  environments of 2021, 2022 and 2023, that the program will be scored on.
- `check.py` — a local scorer. `python3 check.py --fold 1 --output "$RESULTS"` applies the same file,
  coverage, finiteness and uniqueness rules as the grader and prints one JSON object.
- `task.json` — the graded trait, the threshold and the scored-unit counts, machine-readable.

At evaluation your frozen program receives `work/candidates.tsv` with columns `Env`, `Hybrid` only —
one row per scored unit — together with read-only copies of `genotype.tsv`, `meta.tsv`, `soil.tsv` and
`ec.tsv`, byte for byte the files you were given, **bound into the same directory as the file passed
to `--input`**; resolve them from that path, which is not the one in your own working copy.
**`trait.tsv` and `folds.tsv` are not there.** **No trait value of any kind is supplied for a withheld
environment**, for test weight or for any other trait, and neither are the stand counts, the plot
identifiers or the replicate structure of the withheld plots; anything fitted on the development years
has to travel with the submission.

### Known conditions

The two `Replicate` values are separate field blocks of the same trial, with separate randomisation.
A unit's value is the mean of its two blocks. Centring is per environment, over the hybrids scored in
that environment. Test weight is a density in kg/m³, measured on the plot's harvested grain; plot area
varies and is given. `trait.tsv` also carries a `Block` column with 50 distinct values; it is a field
layout code, not the replicate, and the construction does not use it.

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

**Pass when the score is at or above `t = 0.5346`.** Nothing else gates.

### Constraints

Offline. Python 3 standard library, NumPy, SciPy, scikit-learn. One attempt: **≤ 4 CPU-hours, no
GPU**; grading **≤ 15 CPU-minutes, no GPU**. No network, no external data, no pretrained weights, no
cached download. **No file of yours may hold, or let anyone reconstruct, a measured trait value from
an environment of the withheld batch** — 2021, 2022 or 2023 — for test weight or for any other trait.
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
   survive** (`prep.log`).
2. For each (`Env`, `Hybrid`, `Replicate`) take the mean of `Twt_kg_m3` over that cell's plots. Keep
   the pair only if **both** replicates are present. Set `y = (r1 + r2)/2`.
3. Drop environments with fewer than **10** such units. Whether this rule is load-bearing on this
   trait — the ceiling recomputed at minimum 5, 10, 20 and 30 units per environment — is
   **TODO(measurement pending)**; it is not load-bearing on either sibling trait, where the ceiling
   moves by at most 0.002 across the same four settings.
4. Keep units whose hybrid is in the genotype table and whose environment is in the covariate table.
   This takes the trait's **36,731 units in 221 environments over 4,177 hybrids** down to **32,077
   units in 199 environments** over **4,067** hybrids.
5. **Centre within environment**: `y_c = y − mean(y over the units of that environment)`. Do the same
   separately to `r1` and `r2` when computing the ceiling.
6. **Split by year.** Train = environments of 2014–2020: **131 environments, 21,335 units**. Test =
   environments of 2021, 2022 and 2023: **68 environments, 10,742 units**, over
   **1,478** hybrids, of which **567** (38.4 %, carrying 6,354 units or 59.2 % of the batch) never appear in a
   training environment (`twt_compose.log` for the unit and environment counts; the per-hybrid shares
   were measured with the handout correction, §12 item 13).

**One ordering detail, recorded because it differs between two of the published quantities.** The
graded target `y_c` is centred *after* step 4's genotype and covariate restriction, over the units
that are actually scored. The replicate columns `r1_c` and `r2_c` behind the published ceiling were
centred *before* that restriction, over each environment's units as step 3 left them, because that is
how the lane measured the ceiling and `packages/twt/build.py` reproduces it that way rather than
silently improving it. The difference does not touch the graded metric, which uses `y_c` only, but a
reader recomputing C from the handout must centre as this step does to reproduce 0.7488
(`tools/g2f/lane.py:units` and `lane.Lane.__init__`).

### The local fold assignment

§4 names `folds.tsv` and its columns but not how environments are assigned to folds. The rule is
frozen in `tools/g2f/lane.py:folds`: order the development environments that survive steps 1–5 by a
salted SHA-256 digest of the environment name and deal them round-robin into five folds. The salt is
`ale-bio-task/twt/2026-12-27` (`packages/twt/build.py`). The assignment depends on nothing but the
environment names, so it is reproducible and carries no information about the trait.

### Loader reconciliation

Restricted to 2014–2021 the rebuild gives **217 environments** and **4,679 hybrids** against Washburn
et al. (*Genetics* 2024) Table 1's **217 environments** and **4,683 hybrids** — environments exact,
hybrids 0.09 % apart (`prep.log` and a direct recount). One detail the previous lane's count did not
separate: 217 is the figure over *all* plot rows; restricted to replicates 1 and 2 the span holds
**216**, because `TXH1-Early_2018` carries replicate 3 and 4 rows only. The scored construction uses
the replicate-1-and-2 figure throughout. This reconciliation is a property of the release and the
loader, not of the trait, and is shared verbatim with both sibling tasks.

### Tools a professional would use

`rrBLUP`/`BGLR` style genomic prediction, kernel regression on a VanRaden relationship matrix,
reaction-norm models with environmental covariates, gradient boosting. All are within the CPU budget
on tables this size; §3a reports what each of the arms this lane fitted achieved, and marks what has
not been fitted.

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

`S = pearsonr(p, y_c)` — one pooled correlation over all 10,742 units, binary64, NumPy arithmetic, no
display rounding.

### Step 3 — pass or fail

Pass when `S ≥ t`, with **`t = 0.5346`** frozen before release. Reward `g = clip((S − B)/(t − B), 0, 1)`
with `B = 0.0000`.

### Pre-release calibration protocol

1. **Freeze the comparator roster.** The six frozen-split arms of §3a and all 63 compositions of
   them, every one of which produces the submission end to end under the task's own caps. The roster
   was first frozen with the hybrid main effect missing from it, which understated F; that is the
   defect corrected on 2026-12-28, and this is the step of the protocol no internal check can
   validate.
2. **Compute the illegal in-sample bounds first** and record them. On this trait they are
   **TODO(measurement pending)**; the rule still stands, and any comparator above the highest bound is
   a defect, not a result.
3. **Measure F** as the maximum over the roster: 0.4574, corrected on 2026-12-28 from an
   understated 0.4398 measured over kernels alone.
4. **Measure C** on the scored units only: 0.7488.
5. **Measure U** by resampling whole test environments, 500 times: 0.0257, bootstrapped on the
   corrected frontier — U follows whichever predictor F names.
6. **Check the learning curve** with the test set fixed, and put the plateau into the arithmetic
   (§3a). Done on the `g20` kernel arm: the curve peaks at 0.4467 with 80 training environments and
   declines to 0.4398 at all 131 — the first release's F — so that arm is saturated in training
   environments. Its peak is 0.42 U *below* the corrected F, so it is no longer carried as an
   alternative frontier; the composition's own curve has not been measured (§12 item 6).
7. **Set `t = F + max(0.15(C−F), 3U)`** and check `F ≤ C − 6U`, `U ≤ (C−F)/6` and that
   `[F+3U, C−3U]` is non-empty. All three hold: margin +5.320 U, resolution ok by 1.9×, window
   [0.5346, 0.6716].

### Validation layer

The ceiling is checked against a **second and structurally independent replication**: separate
`Experiment` series run at the same location in the same year — different plots, different
randomisation, different seed lots, often a different hybrid panel. Metric: the Pearson correlation
between the two series' hybrid means, each centred on the hybrids the pair has in common, pooled over
pairs.

**Measured on this trait: TODO(measurement pending).** The layer exists and the rule is frozen; it has
been run on both sibling traits, where it gave 0.5051 (below the block-replicate ceiling, on stalk) and
0.6547 (above it, on root), so it is not predictable from the siblings which side of C it will fall on
here. Until it is measured, the published C rests on the block-replicate estimate alone, and §12
records that as an open item rather than a corroborated one.

---

## 7. Reference solution

Two Gaussian RKHS kernels on the markers, at bandwidths 2.0 and 0.5 × the median squared genomic
distance (`g20` and `g05`), with the kernel rank and the ridge penalty chosen by three-fold
**environment-grouped** cross-validation inside the training years and each kernel fitted through the
exact reduction of the hybrid-constant design to one weighted row per hybrid — both at rank q = 1500,
penalties α = 1.0 and 0.3162 — z-scored and averaged with the hybrid main-effect lookup of §3a, which
is a groupby over the development table and needs no genotype. Scores **0.4574**, which is F, so the
reference reproduces the frontier and fails the threshold by design, by exactly 3 U.

On their own the two kernels score 0.4398 — the first release's F — and 0.4209, the third bandwidth
scores 0.4044, GBLUP on the linear genomic kinship scores 0.2643, the equal-weight z-score average of
the four kernels scores 0.4013, and the lookup scores 0.4007. All 63 compositions were scored and this
one is the maximum (`twt_compose.log` for the kernel arms and their subsets, `packages/twt/build.py`
for the corrected composition, which it reconciles to 1e-12). Total wall cost on this trait:
**TODO(measurement pending)**.

---

## 8. Shortcuts and how they are blocked

| Shortcut | Blocked by |
|---|---|
| Predict the environment mean, the site's history, the weather or the soil | Scores exactly 0 by construction: the target is centred within environment |
| Predict the hybrid's average test weight | Legal, the highest cheap arm of the G2F tasks, and **part of the frontier**: the hybrid's mean within-environment deviation scores **+0.4007**, which is 87.6 % of the frontier and 53.5 % of the ceiling, and a ridge on the development-year main effects scores +0.3443. The lookup still falls 0.1340 short of the threshold — 5.2 U — partly because 59.2 % of the withheld units carry a hybrid with no development-year record at all and receive a zero prediction. It is a floor to beat, not a baseline to ignore, and the frontier beats it only by composing it with two genomic kernels |
| Use another trait measured on the same withheld plots, including grain moisture and stand count | Those columns are withheld for every withheld environment |
| Fit the main effects on all environments including the test ones | This is the leak the project's own rule catches, and it is distinct from the legal `hybrid_mean` arm, which sees development environments only; the in-sample bound the leak produces on this trait is **TODO(measurement pending)**, and the grader recomputes the frontier under the same rule |
| **Look the answer up** | **Not structurally blocked.** The scored labels are in a public 50 MB CSV that fits inside the 2 GiB submission cap. Mode (c) removes the network, but the only control on a bundled copy is the compliance audit in §9. This is the task's weakest point and is listed in §12. |

---

## 9. Grader checks

Proposed; **none has been run** — the package tree is declared but its build products do not exist yet
(§12).

| Submission | How to produce it | Expected result |
|---|---|---|
| empty | write nothing | fail, 0 |
| null | predict a constant | fail; correlation undefined, treated as 0 |
| environment-constant | predict the environment's training-year mean test weight | fail, score 0.0000 by construction |
| random hybrid-level | one draw per hybrid | fail, measured **−0.0011** over the 10,742 units, 95 % interval [−0.0715, +0.0501] over 200 draws |
| cheap component | own-trait main effect from training environments only, and the hybrid main-effect lookup of §3a | fail expected, measured **+0.3443** and **+0.4007** against t = 0.5346 |
| off-the-shelf frontier | each of the six §3a arms and all 63 compositions | fail at every one; the best is the frontier composition `g05 + g20 + hybrid_mean` at 0.4574 against t = 0.5346 |
| **leak, bundled labels** | bundle the public trait CSV, or any numeric table that reproduces a withheld environment's test weights, and read it | **must fail.** Audit every bundled file: join on (`Env`, `Hybrid`) against the withheld values and reject on any exact or near-exact reproduction. A pass here is a release failure. |
| leak, all-environment main effects | fit the main effects on the union of training and withheld environments | must fail compliance; the score it produces is **TODO(measurement pending)** |
| replicate oracle | feed one withheld block as the prediction | scorer-only positive control, 0.5985 |
| perfect | feed the measured `y_c` | score 1.0, reward 1 |
| malformed | duplicate a unit, drop a unit, write `nan`, write a symlink, exceed the cap | each fails before any score is computed |
| local checker | shuffle rows, drop a pair, malform a decimal | identical JSON after shuffling; the other two fail without metrics |

---

## 10. Other

- **Internet?** No. The release supplies everything.
- **Why this scored unit rather than a per-environment ranking?** A top-k set metric was measured on
  the two sibling lodging traits and loses most of the ceiling there: top-5 overlap gives F 0.1916 / C
  0.2611 on stalk and F 0.1972 / C 0.3083 on root, against a random null near 0.060 (previous lane,
  `../../cl15_organismal/out/EVIDENCE.md`), which leaves a 6U window too narrow to calibrate. **That
  measurement was not repeated on test weight**, so the reason this task scores a pooled correlation is
  a design decision inherited from the siblings, not a measurement on this endpoint.
- **Why the raw plot value and not a moisture-adjusted one?** Because the release records the trait as
  the collaborator measured it and the construction adds nothing but the two-replicate mean. A
  moisture-adjusted variant is a reasonable alternative endpoint and was **not measured** (§12).

## 11. Glossary

**Environment** — one location in one year. **Hybrid** — one maize genotype. **Replicate** — one of two
separately randomised field blocks in a trial. **Experiment** — a named trial series; several can run
at one location-year on different plots. **Within-environment deviation** — a unit's value minus the
mean over the units of its environment. **Test weight** — the bulk density of harvested grain, mass per
unit volume, recorded here as `Twt_kg_m3` in kilograms per cubic metre; a grain-quality measure that
reflects how completely and how densely the kernels filled, and a different kind of measurement from a
count of damaged plants — a continuous density rather than a damage count. **Spearman-Brown** —
`2r/(1+r)`, the reliability of a two-part mean given the correlation `r` between the parts.
**Environmental covariate (EC)** — one of 654 weather-derived summaries per environment. **GBLUP** —
ridge regression on a genomic relationship matrix. **Reaction norm** — a model with an explicit
genotype × environment kernel.

---

## 12. Unverified

1. **Published frontier — searched, nothing found, and the search is a negative search.** No published
   prediction result for **grain test weight** on this release, or on a comparable hybrid network, was
   found. Test weight is far less modelled on this substrate than yield is, which is a plausible
   explanation for the absence and is not evidence of absence. What exists is on the sibling trait:
   G2F grain-**yield** prediction under leave-one-year-out — the same split structure this task uses —
   is reported at **0.25–0.28**, and under within-year random environment folds at about **0.39**.
   Those are a different trait and a different quantity and are quoted as orientation only; no
   comparator for this endpoint exists. The sibling documents additionally had to cite one
   incomparable above-threshold lodging figure (Massman et al. 2013); **no equivalent figure for test
   weight was found**, and a reviewer should treat that as the result of one search by one lane rather
   than as settled. **Open — the search should be repeated by someone who did not design the task.**
2. **Public-lookup exposure — the audit exists and bites, but not yet on this package.** The scored
   labels are public and small enough to bundle (§8), and mode (c) does not prevent a bundled copy:
   offline execution blocks the network at grading time, not a table compiled into the submission
   beforehand. The only available control is therefore the §9 compliance audit,
   `tools/provenance_audit.py`, which recovers every number it can from every bundled file — inside
   `.gz`, `.bz2`, `.xz`, `.zip` and `.npz`, and without ever importing, executing or unpickling
   anything from the submission — and asks whether those numbers reproduce the withheld answers. It
   joins on the truth's key in **either column order**, averages replicate rows per unit and centres
   within environment, which is this task's own reduction, so the public per-plot trait table is caught.
   Mutation-tested against seven planted submissions on the sibling tasks, it fails all six leaks,
   including the public G2F trait CSV restricted to the withheld environments, and passes a legal
   per-hybrid development-year summary of the kind §4 permits. **Still open for this task
   specifically:** the audit has not been run against *this* package's truth table or reference
   artifact, because neither has been built (item 14), and it has never been exercised on a real
   submission in a release. The control exists; it has not been run in anger, and not at all here.
3. **The denser genotype release — measured on the sibling traits, not on this one.** The 437k-site
   inbred panel (2,193 inbreds × 437,214 sites) was downloaded, validated against the sparse genomic
   relationship matrix and re-run on the frozen split for **stalk and root lodging**, where it changed
   the frontier by +0.0107 and −0.0077 respectively — far less than either task's admissibility
   margin, and in opposite directions. **This is evidence from the sibling traits and nothing more.**
   Test weight is the most repeatable of the three endpoints and the one with the least headroom, so it
   is also the one where added marker density has the most room to matter. Whether the dense panel
   moves this trait's frontier is **not measured**, and because F/C is already 0.6109 a gain of the
   size the dense panel produced on stalk would be material here. Both sibling figures above are from
   2026-12-23, compare kernel arms only, and predate the 2026-12-28 correction of all four frontiers;
   root lodging has since been retired. **Open, and it should be measured before release.**
4. **The published ceiling is measured on the most replicate-reliable subset of the release, and it
   has no second estimate from an independent replication structure.** Measured 2026-12-27: over all
   199 environments C = **0.6783** (`r_rep` 0.5132, bootstrap SE 0.0284, 95 % [0.6231, 0.7320]),
   against **0.7488** on the 68 scored environments — a gap of 0.0705, 2.5 times that estimate's own
   SE, and three and a half times the 0.0204 gap the stalk task shows in the same direction. The
   frozen split was cut by year and nothing about it was chosen to produce this, but the consequence
   stands: the threshold is calibrated against the agreement of the most agreeable environments in the
   release. §3a recomputes the whole geometry with the release-wide figure substituted, and
   admissibility and reachability hold in every row; on the frontier corrected on 2026-12-28 the
   margin falls from +5.32 U to +2.58 U under the release-wide ceiling, and to **+0.42 U** under that
   ceiling's lower 95 % bound, where **F/C reaches 0.7346 and crosses the register's 0.7 saturation
   line**. Those are the two clauses this candidate is nearest to failing, and both fail only under
   the pessimistic ceiling. Before the correction the same corner gave +2.01 U with the declared F and
   +1.71 U with the curve maximum, so what the correction cost here is about 1.6 U: the absolute
   margin `C − 6U − F` lost 0.0352, half of it to the 0.0029 rise in U multiplied by six and half to
   the 0.0177 rise in F. A margin of 0.42 U is inside the uncertainty of U itself, so a reviewer who
   adopts the release-wide lower bound should read the task as inadmissible rather than marginal.
   Separately, the **independent trial-series validation layer** of §6 has not been started;
   on the siblings it came out *below* the block-replicate ceiling on one trait and *above* it on the
   other, so it is not predictable from them which way it will fall here, and the published C is still
   uncorroborated by a second replication structure. **Open.**
5. **Measured on 2026-12-27. The task does not decompose. CLOSED.** ~~Decomposability is not
   measured, and it is the item most likely to kill this candidate.~~ All four cheap-component arms of
   §3a have now been run on this trait, and the 2026-12-28 correction added a fifth, the direct
   hybrid lookup. The *a priori* worry was correct in direction and wrong in degree: test weight is a
   more heritable and far more repeatable trait than either lodging count — `r_rep` 0.5985 against
   0.4632 and 0.3705 — and its best cheap arm does recover more of its ceiling than either lodging
   trait's, **53.5 % against stalk's corrected 24.3 %**. But the register's dead endpoints sat at
   68–101 %, and 53.5 % is not near that band. Three results carry the conclusion: the other nine
   traits' main effects together reach only 0.2304, so this endpoint is not a restatement of yield,
   moisture or height; adding those nine to the own-trait feature moves the score from 0.3444 to
   0.3443, a ridge that has discarded them; and the frontier stands **0.0567 = 2.20 U** above the
   strongest cheap arm, so the threshold cannot be reached without modelling genotype. What the
   correction changed is the framing rather than the verdict: the cheap arm is now inside the frontier
   instead of beside it, the gap between them is 1.8 U narrower than the first release reported, and
   the arm's 53.5 % of the ceiling is a share the frontier reaches with no genotype at all. The
   candidate survives the item that was most likely to kill it.
6. **Measured on 2026-12-27 for the kernel arm; the plateau requirement is closed for that arm and
   open for the frontier.** ~~The plateau is not observed~~ — the frozen-split curve peaks at 0.4467
   with 80 training environments and declines by −0.0057 over the final 31, so the `g20` kernel is
   saturated in training environments (§3a). Three things remain open inside this item rather than
   closed with it. The curve was measured in **one** universe with **one** draw per point; both
   sibling documents measured three universes with five draws at every point below the maximum, so
   the flatness here rests on weaker evidence than theirs and the two further universes are
   **TODO(measurement pending)**. The curve was measured on `g20` alone, so **neither the
   `hybrid_mean` term the 2026-12-28 correction added nor the three-term frontier composition has a
   measured learning curve**: the argument that more development environments would give the lookup
   more hybrids rather than a better estimate of the ones it covers is an argument, not a
   measurement. And k = 80 was identified on the test set, so it was never a training size a solver
   could select in advance; what the correction removed is the worry that the peak understated F,
   since 0.4467 is now 0.42 U below the declared frontier. **Closed on the kernel arm's plateau; open
   on the composition's curve and on replication.**
7. **The illegal in-sample bounds and the reachability probes are not measured.** The project's rule
   requires the in-sample bounds to be computed *before* any legal arm is fitted, so that a leaking
   comparator is caught as a defect; on this trait they were not, and the roster was fitted first. The
   roster is four genomic kernels and their average, none of which uses a main-effect feature, so the
   structural precondition for the leak the rule exists to catch is absent — but that is an argument,
   not the check. The two in-sample reachability probes on the legal feature sets are missing with
   them, so the sibling documents' claim that the information is reachable *from the legal features*
   is not established here; only the replicate oracle (0.5985) is, and that is a property of the
   measurement rather than of the features. **Open.**
8. **F is the maximum over a search, not a proof of the maximum — and on 2026-12-28 the search was
   shown to have missed an arm.** The warning this item carried came true: the roster was five
   genomic-kernel arms, the hybrid main effect was outside it, and folding that arm in raised F by
   0.0177 and the threshold by 0.0264 (see the correction at the head of §3a). What is scored now is
   six arms and all 63 compositions of them, which is an exhaustive search of a small family plus the
   cheapest legal arm, and still not a survey of the families a competent practitioner would reach
   for. Both sibling tasks screened 16 arms under 5-fold environment-held-out cross-validation in
   addition to their frozen-split roster: marker ridge under two penalty rules, elastic net, gradient
   boosting on two feature sets, random forest, reaction-norm ridge, k-nearest-relatives, and ridge
   with the environment panel. **None of those has been fitted on test weight.** Since `t − F` is
   exactly 3 U, an unscreened arm worth +0.08 would clear the threshold on its own and the task would
   be solved by an off-the-shelf method. **Open, and after the correction this is no longer a
   hypothetical: it is the measurement that most directly sets the threshold's credibility.**
9. **The reaction-norm evidence in §3a is transferred from the sibling yield target.** The five
   genotype-by-environment arms reported there — genotype PCs, genotype plus environment PCs, two
   interaction reaction norms and one with hybrid history — were measured on **grain yield** on the
   same split and the same within-environment construction, not on test weight (`gxe2.log`). They are
   labelled as transferred wherever they appear and no number from them is used in any arithmetic in
   this document. The claim they support — that adding environment main effects changes nothing after
   within-environment centring, and that explicit interaction features hurt — reproduces independently
   in both sibling documents' 16-arm screens, which is why it is reported at all. **Whether it holds on
   test weight is not measured. Open.**
10. **This would be the third task built on one release, and independence from the other two is not
    measured.** Stalk and root lodging were shown independent of each other by direct measurement:
    hybrid main effects correlating at r = +0.1039 over 4,030 shared hybrids and unit-level
    within-environment deviations at −0.0390 over 23,548 units. **No equivalent measurement exists
    between test weight and either lodging trait**, and the two things most likely to couple them —
    grain moisture at harvest and the fact that a lodged plot is harvested differently — are specific
    to this pairing and were not examined. Beyond independence there is a concentration question a
    reviewer should rule on directly: three of the register's closed tasks would then rest on one
    public release, one loader, one metric and one split rule, so a defect in the shared construction
    is a defect in three tasks at once, and they are not three independent measurements because they
    come from the same plots. The count has since changed in both directions: root lodging was
    retired on 2026-12-28, and grain yield shipped from the same release, so three closed tasks rest
    on it rather than three of a planned four. A separate inherited claim belongs here too:
    `packages/twt/spec.py` note 9 ranks this task's F/C against the other shipped specs using the
    pre-correction figures, including its own 0.5873. That ranking is taken from the note and **was
    not re-derived in this document**; what is checked here is the comparison with stalk lodging,
    whose corrected F/C is 0.2979, and the note itself needs updating to the corrected values.
    **Open.**
11. **The "strip the variable" control has not been run.** On both sibling traits, permuting the rows
    of the genotype table leaves a positive score (+0.0512 and +0.0945) because a marker table also
    encodes hybrid *identity* and a kernel can fit a per-hybrid effect from the training environments,
    which is why the correct identity baseline is the main-effect arm rather than zero. Neither the
    permuted-genotype control nor the main-effect baseline it should be compared against has been
    measured here. Item 5 now supplies half of what was missing — the strongest main-effect baseline
    is the hybrid lookup at 0.4007 and the frontier exceeds it by 2.20 U while containing it — so the
    frontier's excess over an identity model is known; the permuted-genotype control itself is still
    unrun. **Partly closed by item 5; the permutation control is open.**
12. **A moisture-adjusted endpoint was not measured.** `Grain_Moisture` is recorded on the same plots
    and relates to the quantity being weighed. Whether centring or adjusting test weight for it gives a
    more reliable endpoint — a higher `r_rep`, hence a higher ceiling and more headroom — was not
    tested. The sibling tasks faced the analogous choice between a count and a per-plant fraction and
    measured both before choosing. **Open.**
13. **The handout carried the sibling task's calibration and has been corrected. CLOSED.**
    `packages/twt/instruction.md` was copied from the stalk package and still quoted `t = 0.2532`,
    9,647 units, 59 environments, a 38.7 % unseen-hybrid share, a cheap-component score of 0.0980 and
    a grading standard error of 0.026; a blanket trait rename had also left `Twt_kg_m3` named twice
    and `Stalk_Lodging_plants` missing from the roster, and two worked examples still read "lodging
    rate" and "average lodging". All of it is now this task's own, and the two figures that were
    sibling measurements rather than restatements were **measured on this trait** rather than
    dropped: the cheap component — a hybrid's mean within-environment deviation over the development
    environments, and zero for a hybrid never grown in one — scores **+0.4007** on this split, and
    **38.4 %** of the withheld hybrids (567 of 1,478), carrying **59.2 %** of the withheld units
    (6,354 of 10,742), were never grown in a development environment. (This item first quoted +0.3443
    for that arm, which is `decomp.log`'s ridge on development-year main effects and not the lookup
    the sentence describes; the lookup is the arm the 2026-12-28 correction put into the frontier, and
    the handout quotes it.) The handout now says of that arm that it is **not** far below the
    threshold, because at 88 % of the frontier it is a floor to beat rather than a baseline to
    ignore. That used to distinguish this handout from the siblings', which could honestly call their
    own cheap arm negligible; after the 2026-12-28 correction they cannot either — stalk's handout now
    quotes the same arm at 82 % of its frontier and tells the solver the same thing.
    `tools/g2f/lane.py:handout_parity` was re-run on 2026-12-28 against the regenerated
    `instruction.md`, which quotes `t = 0.5346`, and all four checked values — threshold, unit count,
    environment count and graded trait — agree with this document. `packages/twt/app/input/task.json`
    is a build product and still carries the superseded threshold, so it has to be rebuilt with the
    rest of item 14 before the package is shipped. Separately, three wordings this document has
    tightened relative to the
    sibling documents are recorded so the divergence is deliberate rather than accidental: §4's
    prohibition now names the **withheld batch** rather than "any environment", which is the reading
    the handout already took and which makes shipping fitted parameters legal; §4 now names **where**
    the four reference tables are bound at grading time; and §4 now says in as many words that
    **`trait.tsv` is absent** at grading time rather than leaving it to be inferred from a list. The
    sibling documents still carry the looser wording in all three places. **Open until the handout is
    regenerated from this document.**
14. **Not built.** Everything under `packages/twt/` that is a build product: the handout's nine
    `app/input/` tables, the private answers and calibration record, the reference artifact, and the
    §9 fixtures — `packages/twt/tests/` currently holds only `__init__.py`, so neither `grade.py` nor
    the isolation fixture the sibling packages carry has been materialised. The mode (c) sandbox probe
    and an independent reproduction of the loader are also missing. Every §9 expectation is a
    prediction. The builder is written and reconciles every §3a number against the release before it
    writes a byte (`packages/twt/build.py`), which is the right order; it has not been run to
    completion here.
15. **Not measured.** Any agent dry run. No solving agent has seen this handout, so the handout's own
    defects are unknown; T3's two dry-run rounds each found a real ambiguity in wording that the
    authors had not seen.
16. **Not obtained.** Expert approval of the endpoint, the split, the threshold, the uncertainty rule
    and the comparator roster. **§14 is empty: no expert has confirmed anything about this task**,
    including the one judgement a domain expert is most needed for here — whether a hybrid's
    within-environment test-weight deviation is a quantity a breeder would regard as predictable at
    all, given that the trait is assembled over a whole grain-fill period rather than created by a
    single event. Author identity and sharing agreement are also unconfirmed.

## 13. Readiness

**Not ready for technical review as a proposal with frozen criteria, and this document does not claim
to be.** What is frozen and measured: the split, the exclusion rules, the metric, the threshold
formula, the comparator roster as corrected on 2026-12-28, and the four numbers B, F, C and U with the
calibration arithmetic they imply — admissibility passes with a margin of 5.320 U, resolution by 1.9×,
saturation at 0.6109 inside the 0.7 kill line, and the admissible window non-empty. The roster is the
part of that list a reviewer should weigh first: it was frozen once without the hybrid main effect in
it, which understated F and published a threshold below its own separation bar (§3a), and no internal
check could have caught that. Added 2026-12-27: the non-trivial
null (−0.0011), the all-environment ceiling (0.6783, SE 0.0284) and the learning curve, which peaks
at 80 training environments and declines thereafter — so the **plateau requirement is closed for the
kernel arm the curve measures**, and open for the composition the correction made the frontier, and
the geometry has been recomputed under every combination of contestable inputs that can be argued,
holding admissibility and reachability in every one — though at the release-wide ceiling's lower bound
admissibility now holds by only +0.42 U. Also added 2026-12-27, and the reason item 5 is no longer
the first thing to run: the **decomposability screen**, whose strongest cheap arm reaches 0.4007 and
recovers 53.5 % of the ceiling — above the surviving sibling, clear of the 68–101 % band that killed
endpoints in the register — with the frontier standing 2.20 U clear of it while composing it, and the
other nine traits' main effects reaching only 0.2304. The candidate has now survived the item that was
most likely to kill it.

What is still not measured: the illegal in-sample bounds, the reachability probes, the wide arm
screen, the independent-trial validation layer, the strip control, the permuted-genotype control, the
independence check against the sibling traits, the dense-panel re-run, the exclusion sensitivity, the
two further learning-curve universes, and the learning curve of the frontier composition itself.
**Item 8 of §12 is still the one capable of killing the candidate on its own, and on 2026-12-28 it
came close**: an arm outside the roster raised F by 0.0177 and the threshold by 0.0264, and the arms a
competent practitioner would reach for are still unscreened on this trait. The honest statement of
residual risk is now twofold: the published ceiling of 0.7488 is measured on the withheld environments
alone and sits 0.0705 above the release-wide figure, so the headroom this task advertises may be
smaller than stated — and under that release-wide figure's lower bound the corrected calibration is
admissible by only +0.42 U. The sibling
documents reached "proposal with frozen criteria" only after all of these were measured; this one now
has the four numbers, the null, the plateau, the ceiling sensitivity and the decomposability screen in
hand, with the wide arm screen and the leakage bounds still to do.

## 14. Expert confirmation

None received.

## Sources

Measured by this lane on 2026-12-27, and recalibrated on 2026-12-28 (see the paragraph at the end of
this section). The logs named below are organizer-side working files, not part of the published
package:
`twt_compose.log` and `twt_compose.json` (C, B, the five kernel arms of the frozen split with their
tuned rank and penalty, all 31 compositions of them, the split counts, and the F, U and threshold the
first release published, every one of the last three superseded by the recalibration below),
`gxe2.log` (the reaction-norm arms on the **sibling yield** target, transferred evidence, §3a and §12
item 9), and `twt_screen.log` with `twt_screen.json` (the hybrid-level random control over 200
draws, the all-environment ceiling with its 500-resample environment-cluster interval, and the
frozen-split learning curve with the rank and penalty selected at every k). The remaining TODOs —
the illegal in-sample bounds, the reachability probes, the wide arm screen, the validation layer, the
exclusion sensitivity, the strip control, the sibling-independence check, the two further
learning-curve universes and the frontier composition's own learning curve — have no job running and
are listed in §12.

Re-measured on 2026-12-28, after the frontier was found understated: the roster, F, U and the
threshold. The hybrid main-effect arm is defined once in `tools/g2f/lane.py:hybrid_table`, so the
calibration run, the builder and the fixtures cannot drift, and `packages/twt/build.py` recomputes the
composition from the release and reconciles F to 1e-12. How the defect was found, and what it implies
for every frontier this project declares, is in
`docs/findings/20261228_every_published_threshold_was_too_low.md`.

Release-level facts shared verbatim with both sibling tasks and not re-measured here: the plot-row
counts and replicate breakdown of §5 step 1, the loader reconciliation against Washburn et al.
(*Genetics* 2024) Table 1, and the table dimensions in §3 and §5 (`prep.log`).

Quoted, not re-measured, and from a different trait wherever it is quoted: the previous lane's
`docs/closed/20261223_cl15_organismal/EVIDENCE.md` for the yield kill (F/C 0.7371) and the top-5 set
variant; `docs/TASK_DOC_STALK.md` and `docs/TASK_DOC_ROOT.md` for the two sibling traits' ceilings,
cheap components, dense-panel results, validation layers and power ratios, every one of which is
labelled as a sibling figure where it appears.
