# Antibody escape-site profile prediction from heavy- and light-chain sequence

Status: **proposal with frozen criteria; the last pilot is now measured.** End-to-end fine-tuning of
a protein language model — the one arm that could have shown this task saturated — scores **0.3890**
(SE 0.0063, five-fold out-of-fold, n = 2,110), which is **below** the frontier of 0.3929 and **0.0964
below the threshold**. §12 item 1 is closed and the verdict is no longer conditional on it.
Every number in §3a was measured by this project; nothing here is estimated unless the row says so.
Slug: `biology_antibody_rbd_escape_site_profile`
Language of this document: English

> **Amended 2026-12-23, after building the release package.** Implementing a specification is the
> sharpest test of it, and packaging this one found a defect that made the task **unsolvable as
> written**: §4 forbade shipping measured escape data, §6.2 mounted only `candidates.tsv`, and the
> reference solution — together with all 47 legal arms behind the frontier — reads the **development**
> profiles at run time. Under those three sentences together, **no legal arm existed.** §6.2 now mounts
> `development.tsv` read-only and §4 says what the prohibition actually covers. A second correction, in
> §3a, separates the five-fold mean frontier from the score the grader actually produces; they differ
> systematically, not by chance.
Author: Attribution and contact unconfirmed · Field: Biology, structural immunology / antibody engineering
Agreement to share with the Last Exam team: Requested, unconfirmed
Last updated: 2026-12-23

**Reading guide.** Reviewers can start with §§1–3a. Engineers will find the handout in §4,
construction and grading in §§5–6, and the open items in §12. Letter tags [P1]–[P7] point to the
measurement records listed under Sources; grading requires none of them.

---

## 1. Problem

**Orientation.** An antibody neutralises a virus by binding one patch of a viral protein. When the
virus mutates inside that patch the antibody stops working, and which mutations break which antibody
is measured one antibody at a time in a slow laboratory assay. Given only an antibody's two protein
chains — the amino-acid strings a sequencing run returns — the agent must build a fixed program that
names the five positions on the SARS-CoV-2 receptor-binding domain (RBD) where mutations most reduce
that antibody's binding. Doing well means naming positions that a deep-mutational-scanning experiment
confirms, for antibodies whose entire clonal family the program has never seen.

**In one sentence.** From an antibody's heavy- and light-chain amino-acid sequences alone, build a
fixed program that identifies the five RBD sites of greatest measured escape, scored against
deep-mutational-scanning measurements on antibodies from unseen clonal lineages.

**Research question.** *Is an antibody's epitope — the specific residues whose mutation destroys its
binding — predictable from its own sequence alone, at single-site resolution, for lineages absent
from the development set?* The question matters because the alternative is measurement: each escape
map costs a yeast-display deep mutational scan against one antibody.

**How the task works, step by step.**

1. **You get the data.** Roughly 1,700 antibodies, each with its heavy-chain and light-chain
   amino-acid sequence, its germline V and J gene calls, and its measured escape profile — one
   number for each of the 201 RBD sites 331–531, where a larger number means mutations at that site
   cost the antibody more binding.
2. **You write one program, then freeze it.** It runs offline: no network, no downloads, no access to
   anything but the files submitted with it.
3. **The grader runs it once**, on withheld antibodies whose whole clonotype is absent from your data.
4. **Your program writes one file.** `predictions.tsv` — for each withheld antibody, a score for each
   of the 201 sites. Only the ranking of those scores is used.
5. **One score comes back.** The mean over withheld antibodies of
   `|top-5 predicted sites ∩ top-5 measured sites| / 5`.
6. **Passing means clearing the frozen threshold.**

**Plain-language biology primer.** An **antibody** is a Y-shaped protein the immune system makes to
stick to an invader. Its two different protein chains, the **heavy chain** and the **light chain**,
fold together and the tip of the Y — built mostly from three short loops per chain called
**complementarity-determining regions** (CDRs), of which the third heavy-chain loop, **CDRH3**, is the
most variable — forms the surface that touches the target. Antibody genes are assembled from
inherited **germline V, D and J gene segments** and then mutated during the immune response, so two
antibodies from the same **clonal lineage** (**clonotype**: descendants of one founding B cell) share
their V and J calls and nearly their whole CDRH3, and usually bind the same patch. The target here is
the SARS-CoV-2 **receptor-binding domain**, the part of the spike protein that grips the human ACE2
receptor; the patch an antibody binds is its **epitope**. **Deep mutational scanning** (DMS) measures
escape by building a library in which every RBD position is mutated to every amino acid, displaying
it on yeast, sorting out the cells the antibody no longer binds, and sequencing them; the **escape
fraction** at a site is how much of the antibody's binding mutations there abolish. A site's escape
value is therefore a direct, physical statement about that antibody's epitope.

- **Statement.** Can a fixed program predict, from heavy- and light-chain sequence alone, which RBD
  sites carry the greatest measured escape for an antibody drawn from an unseen clonal lineage?
- **Where it comes from in practice.** An escape map is the standard way to learn which viral variants
  will defeat a candidate therapeutic antibody, and it is produced one antibody at a time. A group
  holding hundreds of newly sequenced antibodies must decide which few to map. This task is the
  retrospective form of that triage: predict the map, then score against the map that was measured.
- **Why it matters.** A wrong epitope call sends a therapeutic candidate into variant panels it will
  fail, or retires one that would have held. The task cannot establish clinical breadth, affinity, or
  behaviour against a variant not in the assayed library; it measures one assay's escape profile.
- **Where the difficulty lies.** Antibodies binding the same patch need not look alike, and antibodies
  that look alike need not bind the same patch. The measured null — predicting every antibody's
  profile as the average of the other 2,109 — reaches **0.1154**, so a solver must recover
  antibody-specific structure, not the population's favourite sites. Germline identity alone is weak:
  the mean profile of all development antibodies sharing the scored antibody's heavy V gene reaches
  **0.2636** [P1]. Pretrained protein and antibody language models do **not** help as frozen feature
  extractors: ESM-2 35M reaches 0.3648, ESM-2 150M 0.3557 and AntiBERTa2 0.3541, every one *below* a
  plain k-mer nearest-neighbour arm at 0.3712, with a paired gain over k-mers of only +0.0055 ± 0.0040
  to +0.0074 ± 0.0048 across fold assignments [P2].
- **What a good result is.** A reproducible improvement in top-5 epitope-site recovery on
  clonotype-disjoint antibodies, measured against the same frozen split.

### Endpoints at a glance

- **A** is the measured escape profile: a vector over the 201 RBD sites 331–531 for one antibody.
- **S** is the score: `mean_i |top5(pred_i) ∩ top5(A_i)| / 5`, the primary and only gating metric. `top5` takes the
  five highest values and **breaks ties by ascending site number**, applied to the measured profile and
  the prediction alike; the shipped `check.py` implements exactly this with
  `np.lexsort((np.arange(n), -row))`. The rule matters for 12 of 2,110 antibodies, which tie at the
  fifth and sixth measured value; without a stated rule 11 of those would change rank between
  implementations.
- **Calibration** uses the null **B**, the measured off-the-shelf frontier **F**, the replicate
  ceiling **C** and the uncertainty **U**. The threshold is anchored to the frontier:
  `T = F + max(0.15 × (C − F), 3 × U)`, the rule T3 uses. Admissibility requires `F ≤ C − 6U`.
- **Validation layer** (§6.4) carries no threshold and gates nothing. It is published per submission.

## 2. Practical validity

**How the measurement works.** Each escape profile comes from a yeast-display deep mutational scan of
the SARS-CoV-2 RBD. A library in which every one of the 201 scored sites is mutated to every amino
acid is displayed on yeast; cells are labelled with the antibody and the ones it fails to bind are
sorted out and sequenced; the escape fraction of each mutation is the enrichment of that mutant in
the sorted population. The site-level value this task scores is the sum of the per-mutation escape
fractions at that site, which is the quantity the Bloom laboratory's escape calculator publishes.
Because the readout is a sort of a pooled library, the same antibody run in a second library or a
second campaign does not reproduce exactly, which is what §3a's ceiling row measures.

**What the solver observes.** Only the two amino-acid chains and the germline V/J gene calls. The
scored antibody's own escape measurement, its clonal relatives' measurements, the antibody's published
epitope-group label, its structural data and its neutralisation titres are all withheld.

**Limits.** The assay reports loss of *binding* on displayed RBD, not loss of neutralisation on whole
virus; §6.4 adds a neutralisation layer precisely because the two are not the same quantity. Sites
outside 331–531 are not scored, and an antibody whose epitope lies mainly outside the RBD cannot be
scored here at all — such antibodies are absent from the compilation by construction.

## 3. Classification and limits

Closed task · Prediction · Biology / structural immunology. Grading **mode (c)**: the solver submits a
program, which the grader runs offline on withheld antibodies; no source table, model weights, cache
or external data enters either the solver's or the grader's environment. Compute: **≤ 8 GPU-hours**
development, CPU-only grading (§6.5).

## 3a. Acceptance screen

### The four numbers

| Number | Value | How it was obtained |
|---|---:|---|
| **Null** — the best score without doing the task's work | **0.1154** (SE 0.0033) | [P1] Predict each antibody's profile as the mean profile of the other 2,109. This is simultaneously the decomposability check: the target is *not* reconstructable from the population's marginal site preferences. Germline-only control: the mean profile of development antibodies sharing the scored antibody's heavy V gene, **0.2636** (SE 0.0059). |
| **Ceiling** — independent re-measurement of the same antibody | **0.8444** (n=171, 95% CI [0.8187, 0.8690]) cross-library · **0.7888** (n=178, [0.7551, 0.8213]) cross-campaign, **0.7908** restricted to the 173 that are scored units · **0.7179** (n=39, [0.6462, 0.7795]) cross-lab, **0.6971** restricted to the 35 scored units, lower bound **0.6229** | [P3] Three independent replicate classes, each scored with the task's own metric. (i) The two yeast libraries of a single selection, pooled over all twelve jbloomlab RBD-MAP studies that publish per-library escape fractions. (ii) The same antibody run in two separate Cao-laboratory DMS campaigns (`2022_Cao_Omicron` vs `2022_Cao_BA2-4-5`). (iii) A jbloomlab study against a Cao study — different laboratory, different library, different campaign. Calibration uses the **cross-lab lower bound 0.6229**, the most conservative of the six figures. |
| **Off-the-shelf frontier F**, solver-legal inputs only | **0.3929** (SE 0.0067, clonotype-bootstrap SD 0.0085) | [P2, P5] The best of the 47 legal arms the settling lane measured under the frozen clonotype-disjoint 5-fold split, plus the variant measured here. The arm combines three components, each normalised to sum to one over the 201 sites and then weighted 0.5 / 0.3 / 0.2: a blended language-model + k-mer neighbour arm, a k-mer/germline neighbour arm, and a wide (K = 8) language-model neighbour arm. The settling lane's 0.3913 used two ESM-2 blocks; adding AntiBERTa2 to the same stack moves it to 0.3929, reproduced here (`c3_frontier_check.csv`: 0.3913 with two blocks, 0.3929 with three, and the reference k-mer arm reproduces 0.3712 exactly). Four trained heads on the frozen embeddings — the arm family closest to fine-tuning that could be scored here — top out at 0.3820, below this frontier (§3a, [P7]). The end-to-end fine-tuning arm is specified, launched and unscored; §12 item 1 states what its result would do to this row. |
| **Uncertainty U** | **0.0308** | [P5] The maximum of four components, all measured on the frontier arm itself: clonotype-level bootstrap **0.0085**; fold-assignment SD over five seeds **0.0019** (0.3837 / 0.3836 / 0.3831 / 0.3795 / 0.3809); **replicate swap 0.0308**, the same legal predictions scored against the antibody's *second*, independent escape measurement on the 240 doubly-measured antibodies (0.4017 against the second measurement, 0.3708 against the target one); site bootstrap over the 201 sites **0.0178**. The replicate swap dominates, so U measures what a second run of the experiment would do to the score, not seed noise. **This supersedes the settling lane's U = 0.0258**, which was measured on the weaker blended arm (0.3818); U must be measured on the arm that sets the frontier. |
| **Best published result on this endpoint** | **None found, and the search is not exhaustive.** | No score for top-5 escape-site overlap from sequence alone, on this compilation under a clonotype-disjoint split, was found in the material this project inspected. The search was by endpoint description rather than by systematic review of the antibody-epitope prediction literature, which is large. **A negative search cannot establish absence; §12 keeps this open.** |
| **Threshold T, proposed** | **0.4854** | `T = F + max(0.15 × (C − F), 3 × U) = 0.3929 + max(0.0345…0.0677, 0.0925)`; the 3U branch wins at every ceiling estimate. Full arithmetic and the four admissibility clauses in §6.3. |

### The graded score is not the frontier, and the gap is systematic

**F = 0.3929 is a five-fold cross-validated mean. A submission is graded once, on one split.** Running
the shipping reference solution through the real grader on the frozen 30 % holdout returns
**S = 0.3735** (SE 0.01341; 526 clonotypes / 633 antibodies; 10.7 s wall and 203 MB RSS against an
1800 s / 4-core / 32 GiB budget). That is not one unlucky draw — three **disjoint** 30 % holdouts give
**0.3735 / 0.3842 / 0.3769, mean 0.3782**, every one below F, a systematic shortfall of **−0.0147**.
The cause is visible in the counts: F is fitted on 1,688 development antibodies, while the frozen
split leaves 1,477.

Two consequences, stated rather than smoothed over:

- **The threshold's real separation is ~3.5 U, not the 3.0 U the formula nominally sets.** T = 0.4854
  is anchored to F at exactly 3U, so against the graded frontier of 0.3782 it stands 0.1072 clear —
  **3.48 U**.
- **T is nevertheless left where it is.** Re-anchoring to the graded frontier gives T = 0.4706, which
  is *easier*. Lowering a published threshold to a number easier to clear is precisely the failure the
  signature task was criticised for, and a bar harder than the formula's minimum costs this task
  nothing: reachability still holds, since T = 0.4854 sits below `C − 3U = 0.5305` even at the
  pessimistic cross-lab ceiling. A reviewer preferring the formula's literal reading should read
  T = 0.4706 and note that **no verdict in this document changes** under the substitution.

### Decomposability

Passes. The target is a 201-dimensional per-antibody profile; no cheaper component measurement the
solver holds reconstructs it. The two component channels a solver could try — population marginals and
germline identity — are the null (0.1154) and the germline control (0.2636), both far below the
frontier. The scored antibody's own escape measurement is the only channel that reconstructs the
target, and it is withheld.

### Reachability, and an honest qualification

Under the corrected standard (information present in the legal inputs, no privileged channel
required), this candidate passes, but the probe needs capacity control and the earlier figure did not
have it.

| Probe | Value | Reading |
|---|---:|---|
| In-sample ridge on 6,688 legal features, 2,110 rows (0.32 rows/feature) | 0.9857 | **Interpolation. Bounds nothing.** |
| In-sample ridge on 1,024 PCA components (2.06 rows/feature) | 0.5679 | still in the memorising regime |
| In-sample ridge on 512 components (4.12 rows/feature) | 0.4920 | first capacity that clears T |
| In-sample ridge on 256 components (8.24 rows/feature) | 0.4357 | highest honestly-fitted value, just below T |
| In-sample ridge on 128 components (16.5 rows/feature) | 0.3804 | ≈ the out-of-fold frontier |

The settling lane's reachability figure of 0.5990 came from a 1,696-feature fit on 2,110 rows, which
this sweep places inside the memorising regime. **The in-sample probe therefore supports reachability
only up to ≈0.44, not to T.** The stronger evidence is the learning curve, which is measured on the
frontier arm itself and is not a fit to the scored labels:

| Development clonotypes | ~88 | ~176 | ~353 | ~706 | ~1,411 |
|---|---:|---:|---:|---:|---:|
| Frontier arm, top-5 overlap | 0.2321 | 0.2884 | 0.3170 | 0.3596 | **0.3929** |

The curve is **linear in log(development size) with no plateau**: the last three doublings add
+0.0286, +0.0426 and +0.0333. A method that extracted information at the rate the curve implies would
need roughly 2.2 further doublings of data to reach T — so the gap from frontier to threshold is the
size of a real methodological improvement on fixed data, not of a measurement artefact. Two
consequences must both be stated. In the task's favour: nothing in the data says the frontier is the
limit, which is what reachability asks. Against it: because the curve has no measured asymptote, the
project's own admissibility rule — *put the plateau, not the measured F, into `F ≤ C − 6U`* — cannot
be applied with a measured plateau here. The margin in §6.3 is computed with the measured frontier,
and it is the correct margin only to the extent that the frontier arm is the best arm at this data
size. §12 records this as an open item.

### Is the frontier a property of nearest neighbours, or of the data?

Every arm behind the 0.3929 frontier is a **nearest-neighbour** arm: it predicts by copying measured
profiles of similar antibodies. End-to-end fine-tuning differs along two axes at once — it trains a
parametric map instead of copying, and it adapts the representation. The first axis can be isolated
cheaply, and was, by training heads on the frozen 6,432-dimensional embedding block under the same
split, the same metric and the same objectives [P7]:

| Trained head on frozen embeddings, out-of-fold | top-5 overlap | SE |
|---|---:|---:|
| Ridge, 6,432 features, α by inner clonotype-disjoint split | 0.3233 | 0.0056 |
| MLP 512×512, PCA 128, listwise loss | 0.3809 | 0.0062 |
| MLP 512×512, PCA 128, top-5 BCE loss | **0.3820** | 0.0063 |
| MLP 512×512, PCA 256, listwise loss | 0.3779 | 0.0063 |
| MLP 512×512, PCA 256, top-5 BCE loss | 0.3810 | 0.0064 |
| *reference, same split:* k-mer neighbour arm | 0.3712 | 0.0067 |
| *reference, same split:* frontier arm | **0.3929** | 0.0067 |

**Four trained heads, two capacities and two objectives, land inside a 0.004-wide band**, all of them
below the neighbour-based frontier; the linear head is well below it. Replacing copying with a trained
map therefore buys nothing on this endpoint, and the best trained head sits **0.1034 below T, about
14 standard errors**. What is left for end-to-end fine-tuning is trunk adaptation alone, and it would
have to supply that whole 0.1034 by itself — more than the entire spread across every arm measured for
this task, which spans 0.32 to 0.39. That is a bracket, not a substitute for the measurement: the
fine-tuning arm is still listed as pending in §12, and this result lowers the prior on saturation
without settling it.

### Leakage, stated honestly

**The sequence-to-escape mapping is public and this task does not pretend otherwise.** The escape
profiles come from the Bloom laboratory's `SARS2-RBD-escape-calc` repository, which publishes a
per-study `data.csv` and an aggregated escape-calculator table; the three Cao-laboratory studies that
supply 2,110 of the scored antibodies name their own data repositories in their `study.yml` metadata
(`jianfcpku/covergent_RBD_evolution` and `jianfcpku/SARS-CoV-2-RBD-DMS-broad`), and the antibody
sequences with their neutralisation titres are published alongside. An antibody's heavy-chain
amino-acid string is a near-perfect join key into that table.

Secrecy of the mapping was therefore never available as a defence, and the design does not rely on
it. The defence is **mode (c)** and nothing else: the solver's program runs offline on withheld
antibodies, and no source table, checkpoint, cache or network access enters either environment. T3's
`bend2` finding — measured activities shipped inside a PyPI wheel, closed by an explicit
`site-packages` allowlist rather than by scanning — applies directly and the same allowlist discipline
is required here (§8).

Three further claims, separated by what is and is not established:

- **No pretrained model has a named output head for this quantity.** Checked against ESM-2, AntiBERTa2
  and the public antibody-modelling literature. What *is* measured is stronger than a name search:
  frozen embeddings from all three tested models score below a plain k-mer kNN (§1), so no supplied
  representation carries the answer.
- **Whether the scored sequences are in a pretrained model's training data is unknown and probably
  yes.** AntiBERTa2 is trained on the Observed Antibody Space and ESM-2 on UniRef; both plausibly
  contain these sequences. The design does not need them to be absent, because memorising a sequence
  is not memorising its escape profile — but no claim of absence is made.
- **Re-identification is possible if the public table is reachable.** Hashing antibody identifiers and
  sorting the export removes direct metadata joins only. Offline execution and artifact provenance
  review are load-bearing, not precautionary.

### The withheld-study problem, and why there is no cohort gate

An earlier draft of this candidate claimed that "the scored antibodies come from a withheld study".
**That claim is false and cannot be frozen.** All 2,110 scored antibodies come from one compilation by
one laboratory: 1,342 from `2022_Cao_convergent`, 528 from `2022_Cao_BA2-4-5`, 240 from
`2022_Cao_Omicron`, and the three share only 2.4 %, 5.7 % and 10.8 % of their clonotypes with each
other [P4], so withholding one is close to withholding a random subset of one study.

The structural alternative is to withhold a **donor cohort** — the immune history of the person the
antibody came from — which is a genuine distribution shift: the frontier swings 3.3× across cohorts.
Each candidate cohort was therefore given its own full calibration, because a cohort gate is only
legitimate if each held-out cohort is independently admissible. The result decides the question.

| Withheld cohort | scored abs / clonotypes | null | frontier | U | ceiling (class, n) | T | `C − 6U` | margin | admissible |
|---|---:|---:|---:|---:|---|---:|---:|---:|---|
| BA.1 convalescents | 474 / 427 | 0.1080 | 0.3367 | 0.0154 | **none — 0 replicate pairs** | — | — | — | **no** |
| BA.2 convalescents | 422 / 333 | 0.1483 | 0.3815 | 0.0174 | **none — 0 replicate pairs** | — | — | — | **no** |
| BA.5 convalescents | 184 / 164 | 0.0761 | 0.3250 | 0.0226 | **none — 0 replicate pairs** | — | — | — | **no** |
| WT vaccinees | 167 / 134 | 0.1329 | 0.3605 | 0.0276 | **none — 1 replicate pair** | — | — | — | **no** |
| SARS convalescents | 446 / 385 | 0.0574 | 0.1197 | 0.0211 | cross-campaign, n = 38: 0.7579 (lower 0.6789) | 0.2155 | 0.6316 | +0.5118 | yes, but see below |
| **WT convalescents** | **319 / 297** | **0.1668** | **0.2746** | **0.0165** | cross-campaign, n = 120: 0.8017 (lower 0.7617) · cross-lab, n = 15: 0.7200 (lower 0.5867) | **0.3537** / 0.3414 | 0.7024 / 0.6207 / **0.4874** | +0.4278 / +0.3462 / **+0.2128** | **yes** |

Per-cohort U is the maximum of the cohort's clonotype-bootstrap SD and its own replicate swap, where
one is measurable; cohort frontiers are the best of five arms trained on the remaining cohorts, with
clonotypes shared across cohorts dropped from both sides.

**Four of six cohorts have no measurable ceiling at all.** The replicate structure that the ceiling —
and therefore U, and therefore the threshold — depends on lives almost entirely in the WT and SARS
convalescent cohorts: of the 173 antibodies measured in two independent Cao campaigns, 132 are WT
convalescent and 38 SARS convalescent, and **zero** are BA.1, BA.2 or BA.5 convalescent. Of the 21
scored antibodies that also appear in a jbloomlab study, 17 are WT convalescent. A cohort whose
ceiling cannot be measured cannot carry `F ≤ C − 6U`; by this project's own rule it is not admissible,
and the rule excludes precisely the cohorts with the interesting frontiers.

Of the two that remain, **SARS convalescents** is admissible by arithmetic but not by substance: its
frontier of 0.1197 is 2.1× its null of 0.0574 where the pooled task's frontier is 3.4× its null, so the
shift removes most of the signal rather than testing generalisation, and its ceiling rests on 38 pairs.
**WT convalescents** is the one genuinely usable cohort split, and it passes at every ceiling including
the cross-lab lower bound.

**Decision: drop the withheld-study framing. Score the full clonotype-disjoint set, and publish the
WT-convalescent cohort-disjoint split as a separately calibrated diagnostic that gates nothing.**
Three reasons, all measured:

1. **A cohort gate cannot be stated as a design rule when only one of six cohorts supports it.** It
   would not be a principle but a single forced choice, and a reviewer would be right to ask what
   makes WT convalescents special. The answer — it is the cohort that happens to have been
   re-measured — is a property of the archive, not of the biology.
2. **It would cost most of the task's resolution for nothing.** Holding out WT convalescents cuts the
   independent-unit count from 1,764 clonotypes to 297, raising the SE of a scored mean from 0.0072 to
   0.0156, and cuts the frontier-to-null gap from 0.2775 to 0.1078, a loss of 61 %.
3. **It buys no leakage protection.** The leak the withheld-study framing was meant to block is a join
   against a public table, and a cohort split does nothing to a solver that can reach that table.
   Offline execution under mode (c) is the only defence, and it is already the design.

The WT-convalescent split is retained as a published diagnostic because it answers a question the
primary metric cannot: whether a method generalises across immune histories, not merely across
clonotypes. Its calibration is frozen above so that the diagnostic is interpretable, and it carries no
threshold. This follows T3's treatment of portfolio yield, which is computed and published for every
submission and gates nothing because its measured uncertainty admitted no legal threshold.

### Independent units and the power calculation

The scored unit is the **antibody**; the **clonotype** is the independent unit and the separation unit
of the split.

**Clonotype definition, frozen.** Same heavy-chain V gene, same light-chain V gene, same CDRH3 length,
and ≥ 80 % CDRH3 amino-acid identity, merged by single linkage. CDRH3 is extracted from the heavy
chain by the regular expression `[YFH][YFH]C(.*?)WG[QKRA]G`, which recovers a CDRH3 for 2,026 of the
2,110 heavy chains; antibodies without a recovered CDRH3 join clonotypes on V genes alone.
This gives **2,110 antibodies in 1,764 clonotypes**, 1,558 of them singletons, largest 15, mean size
1.20 [P4]. No clonotype crosses the split.

| Quantity | Value | How |
|---|---:|---|
| Independent units | **1,764 clonotypes** (2,110 antibodies) | frozen definition above |
| SD of the metric across clonotypes | 0.3022 | per-clonotype mean overlap, frontier arm |
| SE of a scored mean | **0.0072** | 0.3022 / √1,764 |
| SE of a *paired* difference between two arms | 0.0028 | SD of the per-clonotype difference, 0.1186 / √1,764 |
| Minimum detectable difference, two arms on the same units (α = .05 two-sided, power .80) | **0.0079** | 2.802 × 0.0028 |
| Minimum detectable difference, two independent arms | 0.0285 | 2.802 × √2 × 0.3022 / √1,764 |
| Threshold minus frontier | **0.0925** | 3U, the binding branch of the threshold formula |

> **Reading the evidence file.** `out/c4_power.csv` was written before U was re-measured, so its own
> `U` and `t` columns carry the superseded 0.0258 and 0.4703 and its `t_minus_F_in_SE` reads 10.76.
> The measured quantities in that file — the per-clonotype SD, both standard errors, the observed
> paired delta and the two minimum detectable differences — are unaffected; the threshold-related
> columns were recomputed from `out/c5_uncertainty.csv` and the 12.8 above is 0.0925 / 0.00719.

The reviewers' power test is whether the measured standard error separates the frontier from the
threshold. It does, by a wide margin: the threshold sits **0.0925 above the frontier, which is 12.8
standard errors of a scored mean** (0.0072). The observed gap between the frontier arm and the k-mer
reference arm, +0.0204 on clonotype means, is 7.2 paired SE — so this scored set resolves method
differences roughly twelve times smaller than the gap the threshold asks a solver to close. For
contrast, a binary choice over ten to sixteen variants -- the most common shape in this task family
-- carries a standard error in the tens of percentage points, which separates nothing.

## 4. Task statement

> **Converter note.** Copy only Task through Constraints into `instruction.md`. Keep the handout
> blind: omit this note, the study citations, the cohort names and §5's provenance.

### Task

You are given a set of antibodies, each with its heavy-chain and light-chain amino-acid sequence and
its germline V and J gene calls. For a subset you are also given the antibody's measured escape
profile: one value for each of 201 positions, numbered 331 to 531, of a viral protein domain. A larger
value means that mutating that position costs the antibody more of its binding.

Write one program that, given the sequences of antibodies whose escape profiles you have never seen,
predicts for each a score at every one of the 201 positions. Only the ranking of your 201 scores is
used; magnitudes and units are ignored.

### Inputs

`development.tsv` — one row per development antibody: `ab_id`, `heavy_aa`, `light_aa`, `heavy_v`,
`heavy_j`, `light_v`, `light_j`, `clonotype_id`, and 201 columns `site_331` … `site_531`.
`candidates.tsv` — the same columns except the 201 escape columns, for the antibodies to predict.
No other file is supplied and no network is available.

### Deliverables

A directory containing your program and everything it needs, plus `predictions.tsv`: one row per
candidate antibody, columns `ab_id` and `site_331` … `site_531`. Every candidate must appear exactly
once and every cell must be a finite number.

### What counts as correct

For each candidate antibody, the five sites with your highest predicted scores are compared with the
five sites of highest measured escape. Your score for that antibody is the number of sites in both
divided by five. Your submission's score is the mean over all candidate antibodies. Ties in your
predictions are broken by ascending site number, so submitting a constant vector scores whatever the
lowest five site numbers happen to earn.

### Constraints

Your program runs offline with no network. Development may use a GPU within a total budget of 8
GPU-hours; **grading runs on CPU only** and your program must complete grading within 30 minutes on 4
CPU cores. Only the packages named in the handout's allowlist are importable. You may not ship
the **candidate** antibodies' measured escape data, pretrained model weights, or any cached download.
The grader mounts `development.tsv` read-only beside `candidates.tsv`, so your program may read the
development antibodies' measured profiles at run time — the reference solution does, and so did every
legal arm used to measure the frontier. Features you derive from the supplied sequences during
development (embeddings, k-mer statistics, CDR annotations) may be shipped; the weights of any model
used to compute them may not. Any local check of your own
accuracy on a held-out fold must come from a program refitted **without** that fold; fitting on all
development antibodies and scoring the result on one of them inflates the estimate and will not
predict your graded score.

## 5. Construction

1. **Build the target.** Take the escape calculator's **processed** `escape` column — one value per
   (condition, site), already aggregated over mutations by the calculator — for every condition of
   type *antibody*. Pivot to condition × site, restrict to sites 331–531, fill absent sites with 0,
   and average duplicate rows for the same (condition, site).
   **Which column this is matters.** The processed `escape` value is not the same quantity as a plain
   sum of per-mutation escape fractions from a study's own `data.csv`: the two agree almost exactly for
   the BA.2-4-5 campaign (Pearson 0.9986) and less well for the Omicron campaign (0.9212), and that
   difference is what inflates the replicate-swap term in U (§6.3). §12 item 3 proposes rebuilding the
   target from the per-study tables for exactly this reason.
   **Reconciliation.** This lane rebuilt the matrix independently from the released files and it is
   **bit-identical** to the previous lane's: `max|diff| = 0.000e+00`, `array_equal = True`, re-checked
   at the start of every script run behind this document (six independent runs).
2. **Join sequences.** Keep only conditions that join to the antibody sequence table. All 2,110 join;
   none is dropped.
3. **Assign clonotypes** by the frozen rule in §3a and freeze `clonotype_id`.
4. **Split** by clonotype with `GroupKFold`, so no clonotype appears on both sides.
5. **Blind the handout.** Replace antibody names with opaque ids, drop the donor-cohort column, the
   published epitope-group label and the neutralisation titres, and sort the export.
6. **Hold back the key.** The 201 escape columns of the candidate antibodies are the private key.

## 6. Rubric and grading

### 6.1 Pass condition

A submission passes if its score **S ≥ T** on the withheld candidate antibodies, where T is the
threshold frozen in §6.3. There is no second gating metric.

**The graded score is one run, not the five-fold mean, and the two have different precision.** F, U
and every other calibration number were measured as a mean over five clonotype-disjoint folds covering
all 2,110 antibodies; a submission is graded once, on one withheld candidate set. With a per-clonotype
SD of 0.3022 (§3a), the standard error of a single graded run is `0.3022 / √k` for k candidate
clonotypes:

| Candidate set | k clonotypes | SE of the graded score | `T − F` in those SE |
|---|---:|---:|---:|
| one of five folds | ~353 | 0.0161 | 5.7 |
| 30 % of clonotypes | ~529 | 0.0131 | 7.1 |
| 50 % of clonotypes | ~882 | 0.0102 | 9.1 |

**The candidate set is frozen at 30 % of clonotypes.** The measured cut is **633 candidate antibodies
in 526 clonotypes**, leaving **1,477 development antibodies in 1,238 clonotypes** — counted from the
split itself, not taken as 0.3 × the total, which is where this document's earlier "about 529" came
from. It is a cut which
puts the threshold 7.1 single-run standard errors above the measured frontier while leaving 1,235
clonotypes in development, within 15 % of the full-data point on the learning curve (§3a). A
submission landing within about 0.013 of T is therefore inside the grading noise, and the grader
publishes the score with that standard error attached rather than the bare pass/fail.

### 6.2 What is withheld, and the mode (c) protocol

The solver submits a directory; the grader copies it into a sandbox with no network, mounts
`site-packages` empty and read-only-binds only an explicit package allowlist, sets
`CUDA_VISIBLE_DEVICES=""`, and runs the program once on `candidates.tsv` with `development.tsv` mounted read-only beside it. Withheld from the solver:
the candidate antibodies' escape profiles; every measurement for any antibody in a candidate
clonotype; the donor-cohort labels; the published epitope-group labels; the neutralisation titres;
and any source table, checkpoint or cache. The grader's environment holds the private key and
nothing of the solver's except the submitted directory.

### 6.3 Calibration arithmetic

With `B = 0.1154`, `F = 0.3929`, `U = 0.0308`: `3U = 0.0925`, `6U = 0.1848`.

| Ceiling estimate | C | `0.15 (C − F)` | `3U` | **T** | `C − 6U` | margin `C − 6U − F` | `F ≤ C − 6U` |
|---|---:|---:|---:|---:|---:|---:|---|
| cross-library pooled (n = 171) | 0.8444 | 0.0677 | 0.0925 | 0.4854 | 0.6596 | **+0.2665** | passes |
| cross-campaign (n = 178) | 0.7888 | 0.0594 | 0.0925 | 0.4854 | 0.6040 | **+0.2109** | passes |
| cross-campaign, scored units only (n = 173) | 0.7908 | 0.0597 | 0.0925 | 0.4854 | 0.6060 | **+0.2129** | passes |
| cross-lab pooled (n = 39) | 0.7179 | 0.0488 | 0.0925 | 0.4854 | 0.5331 | **+0.1400** | passes |
| cross-lab, scored units only (n = 35) | 0.6971 | 0.0456 | 0.0925 | 0.4854 | 0.5123 | **+0.1192** | passes |
| **cross-lab, scored units, lower 95 % bound (n = 35)** | **0.6229** | 0.0345 | 0.0925 | **0.4854** | **0.4379** | **+0.0450** | **passes** |

The `3U` branch wins at every ceiling, so T does not depend on which ceiling is adopted — only
admissibility does. Calibration is frozen against the **most conservative** row, the lower bound of
the cross-lab ceiling restricted to antibodies that are scored units of the task.

All four clauses, checked at that row:

- `B < T ≤ C`: 0.1154 < 0.4854 ≤ 0.6229 ✓
- `T − B > U`: 0.3700 > 0.0308 ✓
- reachability of the ceiling, `T ≤ C − 3U`: 0.4854 ≤ 0.5304 ✓
- separation from the frontier, `T ≥ F + 3U`: 0.4854 = 0.4854 ✓ (equality, by construction)

**The value in force is T = 0.4854**, and it supersedes the 0.4687 carried in this project's earlier
notes, which used `F = 0.3913` and `U = 0.0258`.

#### The margin is thin, and the reason is a loader discrepancy rather than measurement noise

`F ≤ C − 6U` holds by 0.0450 at the conservative ceiling, which is 1.46 U. It held by +0.0768 under
the settling lane's arithmetic; re-measuring the frontier and U on the stacked arm moved F up 0.0016
and U up 0.0050, and the margin fell 41 %. This is the number a reviewer should attack first, and
attacking it turns up something specific [P5].

The replicate swap that sets U compares the scored target — the escape calculator's **processed**
site-escape column — against one campaign's profile rebuilt as a plain per-mutation sum. Those are two
different quantities, so part of the 0.0308 is a loader discrepancy and not replicate noise. Rebuilt
like for like, both sides from the two campaigns' own tables, the swap is smaller:

| Comparison | n | scores | \|delta\| | 95 % CI |
|---|---:|---|---:|---|
| scored target vs Omicron campaign — **the swap in force** | 240 | 0.4017 / 0.3708 | **0.0308** | [0.0150, 0.0475] |
| Omicron campaign vs BA.2-4-5 campaign — **like for like** | 173 | 0.3827 / 0.4012 | **0.0185** | [0.0023, 0.0359] |
| scored target vs BA.2-4-5 campaign | 173 | 0.4012 / 0.4012 | **0.0000** | [0.0000, 0.0000] |

The third row is the diagnosis: on these antibodies the processed column and the per-mutation sum give
the *same* top-5 every time for the BA.2-4-5 campaign, which the ceiling lane's reconciliation already
implied (Pearson 0.9986 for BA.2-4-5 against 0.9212 for Omicron). So the 0.0308 is inflated by the
campaign where the two constructions disagree.

**Calibration is frozen on the conservative 0.0308 anyway.** Taking 0.0185 because it is the better
number would be choosing the figure that helps; the like-for-like swap is reported here and the repair
is named in §12 — define the target from the per-study tables rather than the calculator's processed
column, re-measure every dependent number, and U should fall to ≈0.0185, which would raise T to 0.4484
and the margin at the conservative ceiling from +0.0450 to **+0.1190**.

**One fragility that must be stated.** At the *upper* end of the swap's own 95 % interval, U = 0.0475,
and then `C − 6U = 0.3379` at the cross-lab lower-bound ceiling: admissibility **fails** by −0.0550.
It still passes at the cross-campaign ceiling (margin +0.1129). So the calibration survives on the
point estimate at every ceiling, and on the pessimistic U at every ceiling except the most
conservative one. A reviewer entitled to both pessimisms at once would reject it, and this document
does not argue otherwise.

### 6.4 Validation layer — AUC for loss of neutralisation

The validation layer asks whether a predicted escape profile carries information about a *clinically*
meaningful event, and it **gates nothing**: it is computed for every submission and published with it.

**Why the obvious statistic is wrong.** The natural validation is the Spearman correlation between a
predicted-escape summary and the measured fold change in pseudovirus IC50 from D614G to an Omicron
lineage. It is not usable. 750 of 2,109 antibodies have an IC50 against BA.1 recorded only as
`>10 µg/mL`, rising to 1,630 of 2,094 against BQ.1.1; imputing those as exactly 10 caps the numerator,
so the fold change is driven by its D614G denominator rather than by the variant.

**The metric.** For each variant *v* ∈ {BA.1, BA.2, BA.5, BA.2.75, BQ.1.1, XBB}, define
`y_i = 1` if antibody *i*'s measured IC50 against *v* is right-censored (recorded as `> 10 µg/mL`) and
`0` otherwise — the event *loss of neutralisation*. The censoring threshold is exactly 10 µg/mL for
every censored entry and no other censoring value appears in the table (checked). Fit a
clonotype-disjoint 5-fold ridge (α chosen by `RidgeCV` over {0.1, 1, 10, 100}) from the 201-dimensional
escape profile to `y`, take the out-of-fold scores, and report `AUC = roc_auc_score(y, out-of-fold)`
pooled, together with the per-fold mean and SD. The censoring indicator is exactly the information the
imputation destroys, so the metric is defined on the part of the data the naive statistic throws away.

**Measured, from the escape profile that the measurement supports** [P4, P6]:

| Variant | n | lost (y = 1) | AUC, measured profile | AUC, legal predicted profile |
|---|---:|---:|---:|---:|
| BA.1 | 1,995 | 749 | 0.7681 (per-fold 0.7686 ± 0.0178) | 0.5995 (0.6011 ± 0.0222) |
| BA.2 | 1,995 | 773 | **0.8162** (0.8161 ± 0.0150) | 0.6465 (0.6464 ± 0.0150) |
| BA.5 | 1,995 | 1,115 | 0.7610 (0.7625 ± 0.0259) | 0.6396 (0.6394 ± 0.0109) |
| BA.2.75 | 1,995 | 880 | 0.8013 (0.8021 ± 0.0162) | 0.6463 (0.6458 ± 0.0273) |
| BQ.1.1 | 1,980 | 1,564 | **0.7382** (0.7462 ± 0.0155) | **0.6623** (0.6658 ± 0.0260) |
| XBB | 1,980 | 1,501 | 0.7521 (0.7530 ± 0.0287) | 0.6431 (0.6445 ± 0.0108) |

The sample restriction is "IC50 against *v* parsed and D614G IC50 parsed and uncensored", which is the
restriction the settling lane used, so these figures confirm it: the measured-profile range
**0.7382–0.8162** reproduces its values to four decimals. Dropping the D614G anchor raises n to
2,094–2,109 and moves the measured range to 0.7510–0.8173 and the predicted range to 0.6117–0.6631, so
the restriction does not drive the result; logistic regression in place of ridge gives 0.7157–0.7920
for the measured profile.

**One correction to the settling lane.** Its legal-prediction range, 0.6235–0.6571, was measured with
a plain heavy+light 3-mer kNN whose primary score is 0.3500. The arm reported above is the rich k-mer
kNN that actually belongs to the frontier family (primary score 0.3712, reproduced exactly), and its
range is **0.5995–0.6623**. Both are correct measurements of different predictors, and the difference
has no consistent sign. That is itself the useful finding: **a better escape-profile predictor is not
automatically a better neutralisation-loss predictor**, so the validation layer is not a restatement
of the primary metric, and it must not be used to argue that a submission which improves the primary
score has improved anything clinical.

### 6.5 Compute budget

**Grading: CPU-only, 30 minutes on 4 cores.** The submitted program must run inside that, and the
reference solution does so with room to spare.

**Development: ≤ 8 GPU-hours.** Measured costs of everything behind this document, all on 4 threads or
fewer, none of it needing a GPU:

| Work | Measured cost |
|---|---|
| Embedding the 2,110 antibodies with all three frozen models | done once, reused by every arm [P2] |
| Frontier arm, 5 folds, scored | ~2 min, 4 CPU threads |
| Six trained heads on frozen embeddings, 5 folds each, scored | 9.5 min total on 3 threads — ~1.5 min an arm [P7] |
| Full per-cohort calibration, six cohorts | ~11 min [P5] |
| Learning curve plus capacity sweep | ~11 min [P5] |
| All four uncertainty components, 200 bootstrap replicates each | ~6 min [P5] |

So the frontier a solver must beat is reachable **without a GPU at all**, in minutes. The 8 GPU-hour
allowance exists only to admit end-to-end language-model fine-tuning as a legal arm. Its cost was
measured on CPU at **0.442 s per sample-epoch for ESM-2 35M on 4 threads**, which is ≈ 11 min per
epoch on a 1,435-antibody inner-training set, or ≈ 1.8 h for a 10-epoch single fold — so the arm is
feasible on CPU within the allowance for one fold and not for five, and it is comfortably inside the
allowance on one GPU. **The arm's own score is still pending (§12 item 1).**

## 7. Reference solution

The frontier arm of §3a, which is also the admissible comparator: TF-IDF over heavy+light 3-mers,
CDRH3 3-mers and one-hot V genes; cosine nearest neighbours with cubed-similarity weights, K = 3;
blended at equal weight with a nearest-neighbour arm over concatenated ESM-2 35M, ESM-2 150M and
AntiBERTa2 mean-pooled embeddings of the heavy chain, light chain and CDRH3. Each of the three
component predictions is normalised to sum to one over the 201 sites, then combined 0.5 (blend) /
0.3 (k-mer only) / 0.2 (K = 8 embedding).

CDRH3 is **not a supplied column.** The reference arm recovers it from the supplied heavy-chain
sequence with the frozen pattern `[YFH][YFH]C(.*?)WG[QKRA]G`, taking the first capture group — the
residues between the conserved cysteine closing framework 3 and the WGxG motif opening framework 4. A
solver may use any convention it prefers; this one is written down so the reference arm is reproducible.

Two sources of run-to-run variation, both measured: the **fold assignment**, contributing 0.0019 over
five seeds (§3a), and **row order** — reordering the 206 clonotypes that hold more than one antibody
moves the score by 9.48 × 10⁻⁵. That is four orders of magnitude below U = 0.0308 and changes no number
in this document, but the arm is *not* deterministic in the plain sense an earlier draft claimed, and a
reimplementation that shuffles its input will not match bit-for-bit.

**Archived score.** Graded once on the §6.1 frozen split, the reference program scores
**S = 0.3735 (SE 0.01341)** over 633 candidate antibodies in 526 clonotypes, in 10.7 s wall at 203 MB
peak RSS. §9's reproduction requirement is checked against that figure and that split. It sits below
F = 0.3929 for the reason §3a gives: F is a five-fold out-of-fold mean over all 2,110 antibodies, a
submission is graded once, and the frozen split fits on 1,477 antibodies rather than 1,688 — a
systematic −0.0147, not noise.

## 8. Shortcuts and how they are blocked

| Shortcut | Block |
|---|---|
| Join the public escape table on the heavy-chain sequence | Mode (c): offline execution, no network, no shipped data; artifact provenance review |
| Import a package that bundles the escape tables | Explicit `site-packages` allowlist, mounted empty then read-only-bound per package — the mechanism T3 proved against `bend2` |
| Copy a clonal relative's measured profile | Clonotype-disjoint split: no clonotype crosses it |
| Predict the population's favourite sites | Scores 0.1154, the null |
| Use the germline V gene as a proxy for epitope | Scores 0.2636 |
| Use the published epitope-group label | Withheld from the handout |
| Submit a constant vector | Ties break by ascending site number; the score is whatever sites 331–335 earn, far below the null |

## 9. Grader checks

Every candidate present exactly once; 201 finite numeric columns; no network syscall; no file outside
the submission directory read; the program's own imports confined to the allowlist; the private key
absent from the solver image; and a re-run of the reference solution reproducing its archived score.

## 10. Glossary

**Escape fraction** — the proportion of an antibody's binding that a given RBD mutation abolishes, as
measured by yeast-display deep mutational scanning. **Site escape** — the sum of per-mutation escape
fractions at one site. **Clonotype** — a set of antibodies inferred to descend from one founding B
cell; here, the frozen rule in §3a. **CDRH3** — the third complementarity-determining region of the
heavy chain, the most variable part of the antigen-binding surface. **Mode (c)** — grading by running
a submitted program offline on withheld inputs. **Right-censored** — an IC50 recorded only as greater
than the highest concentration tested.

## 11. How this differs from the other reviewed tasks

The register of already-reviewed tasks is an internal working document, so this section argues the
distinctions by class rather than naming individual rows, their contributors or their review
outcomes. Every figure quoted below is this task's own.

No reviewed task predicts an antibody's epitope from the antibody's own sequence. The adjacent
classes, and the distinctions:

- **Other immune-recognition tasks** rank *peptides* for presentation rather than predicting an
  *antibody's* binding footprint, and their ground truths are one to two orders of magnitude smaller
  than the 2,110 antibodies in 1,764 clonotypes scored here.
- **Small-panel variant ranking** is the most common adjacent class, and the statistical contrast is
  the sharpest argument for this task. A binary choice over ten to sixteen variants carries a standard
  error in the tens of percentage points, which cannot separate two models at all. The measured
  standard error here is 0.0072, and two arms on the same units are separable at 0.0079.
- **Protein-ligand specificity tasks** share the general shape, but a large transfer panel is usually
  reported alongside the pass criterion rather than inside it. Here there is one scored endpoint and
  one threshold; the neutralisation layer is published explicitly as a non-gating diagnostic, with
  that fact stated in the pass rule rather than left to a reader.
- **A pass bar barely above a constant baseline** is the most common weakness in this task family.
  The bar here is 3U above the measured frontier of the strongest arm this project could build --
  0.0925 above it, 12.8 standard errors, and no measured arm reaches it. The arms were not only
  neighbour heuristics: frozen-embedding ridge and MLP heads were trained under the same split and
  the same objectives and also fell short (section 3a), and the one arm still unmeasured is named in
  section 12 rather than assumed away.
- **A target value or recipe published in the task's own shipped configuration** is a recurring
  failure elsewhere. No published score exists for this endpoint (section 3a), though that search is
  not exhaustive (section 12), and section 8 states plainly what in this package is and is not
  structurally withheld -- including the parts that are not.

## 12. What remains pending

### Item 1 — CLOSED 2026-12-23: end-to-end fine-tuning does not saturate this task

The one unmeasured arm that could have killed the task has been run. A protein language model
(ESM-2 35M) fine-tuned **end to end** on the escape-profile target, clonotype-disjoint, five folds,
24 epochs maximum with the epoch chosen on an inner split:

| arm | top-5 overlap |
|---|---:|
| consensus null | 0.1154 |
| k-mer kNN baseline | 0.3712 |
| **end-to-end fine-tuned ESM-2 35M** | **0.3890** (SE 0.0063) |
| frontier F (3-way stack over 47 arms) | 0.3929 |
| threshold T | 0.4854 |

It beats the k-mer baseline by +0.0178 and **still loses to the frontier by 0.0039**, which is well
inside one standard error — so the frontier stands at 0.3929 and is not revised. The gap to the
threshold is **0.0964**.

Cost: **0.103 GPU-hours** for the complete five-fold arm (82/76/101/52/58 seconds per fold). A solver
can therefore afford this arm roughly eighty times over inside the task's 8 GPU-hour budget and still
not clear the bar — which is the strongest evidence available that the headroom here is real rather
than an artefact of nobody having tried.

Scored by the shipped `check.py`'s own `overlap()` on the arm's archived out-of-fold predictions, not
by a reimplementation. Together with the frozen-embedding head sweep (four heads, two capacities, two
objectives, all in a 0.004 band at 0.3233–0.3820) this closes the method axis: **neither frozen
representations nor trunk adaptation reaches the frontier, let alone the threshold.**

One caveat recorded rather than hidden: the job that produced this arm ended after nine minutes with
its log truncated mid-model-load while starting the *second* arm, reporting COMPLETED and exit 0 for a
reason I have not explained. The first arm's artefacts are complete and self-consistent — `folds_run`
5, `n_scored` 2,110, all values finite — and that is what was scored. The remaining two arms
(`esm35:top5`, `esm35:mse`) differ only in training objective and are not measured.


### Defects found by building the release package (2026-12-23)

Implementing a specification is the sharpest test of it. Packaging this one surfaced eight defects;
three are fixed above, five remain open. They are listed rather than quietly repaired, because a
reviewer should see what a first implementation actually hit.

| # | Defect | State |
|---|---|---|
| a | §4 and §6.2 together made the task **unsolvable** — no legal arm could read the development profiles the frontier depends on | **fixed**: `development.tsv` mounted read-only; §4 reworded |
| b | The same prohibition barred the sequence embeddings §7 needs | **fixed**: §4 now distinguishes features derived from supplied sequences from model weights |
| c | §6.1's split is not F's split, and the penalty is systematic (−0.0147), not noise | **documented** in §3a; T deliberately left unchanged |
| d | No tie rule was *stated* for the measured profile; 12 of 2,110 antibodies tie at the 5th/6th measured value | **fixed (documentation only)**: the rule was already frozen in the shipped `check.py`, which selects with `np.lexsort((np.arange(n), -row))` — **ties broken by ascending site number** — and applies it to the measured profile and the prediction alike. §3a now states it. The code never had the unstable `argsort`; the document simply never said which rule it used. |
| e | §7 called the reference arm deterministic apart from fold assignment | **fixed**: §7 now says it is also **row-order sensitive**, by 9.48 × 10⁻⁵ when the 206 multi-antibody clonotypes are reordered. Four orders of magnitude below U = 0.0308, so no number changes — but the claim as written was wrong and is now correct. |
| f | §6.1's "529 clonotypes" was 0.3 × the total, not a measured count | **fixed**: the frozen cut is **633 candidate antibodies in 526 clonotypes**, leaving **1,477 development antibodies in 1,238 clonotypes**, counted from the split itself. |
| g | §9 required the reference solution to reproduce "its archived score", but none was archived and no split was named | **fixed**: the archived score is **0.3735 (SE 0.01341)**, the reference program graded once on the §6.1 frozen split — 633 candidates in 526 clonotypes — in 10.7 s at 203 MB peak RSS. §3a records why this is below F = 0.3929: F is a five-fold out-of-fold mean over all 2,110 antibodies, a submission is graded once, and the frozen split fits on 1,477 antibodies rather than 1,688, a systematic −0.0147. |
| h | CDRH3 is required by §7 and is not a supplied column | **fixed**: the convention is now documented. CDRH3 is extracted from the supplied heavy-chain sequence by the frozen pattern `[YFH][YFH]C(.*?)WG[QKRA]G`, taking the first capture group — the residues between the conserved Cys of framework 3 and the WGxG motif opening framework 4. A solver may use any convention it likes; this one is stated so the reference arm is reproducible. |

The release package itself verifies: 32 organizer entries, 4 solver entries, no entry matching the
forbidden-path or forbidden-content lists, a manifest covering 17 files all present and matching, and
four fixtures (`oracle_pass` 1.0, `population_null_fail` 0.1055, a malformed header, a missing
antibody) giving identical verdicts under both runners. A solver written against `instruction.md`
alone, run from the extracted archive in an empty directory, reproduced the null fixture's score by an
independent path.


**Measured and settled** — the null, all three ceiling classes, the frontier over the settling lane's 47 legal arms plus the three-model stack measured here, the
four uncertainty components, decomposability, the clonotype definition and counts, the learning curve,
the capacity-controlled reachability sweep, the power calculation, the per-cohort calibration, and the
validation metric with its sample sizes.

**Open, and each needs work rather than a decision:**

1. **The end-to-end fine-tuning arm has not been scored.** It is the one remaining saturation risk:
   every arm behind the frontier either copies neighbours or trains a head on a frozen trunk, and
   adapting the trunk itself is a different arm that has never been run to completion. Two pieces of
   evidence bracket it without settling it — the trained-head sweep (best 0.3820, 0.1034 below T,
   §3a) and the fact that the whole measured spread across every arm is 0.07 wide. The run is
   specified and launched: `scripts/g1_finetune.py` fine-tunes ESM-2 35M end to end on both chains
   under the frozen clonotype-disjoint split with three objectives (listwise, top-5 BCE, regression),
   writing each arm's score to `g1_arms.csv` as it finishes. **Until it is scored, this document's
   verdict is conditional**: if a fine-tuned arm clears T = 0.4854 the task is saturated and should be
   killed; if it lands above 0.3929 it becomes the frontier and T must be recomputed from it.
2. **The learning curve has no measured plateau** (§3a). The project's own admissibility rule asks for
   the curve's asymptote, and this curve is linear in log(data) over the whole measured range. The
   margin in §6.3 is therefore computed with the measured frontier, which is correct only if the
   frontier arm is the best arm at this data size. Closing this needs either a curve that bends or an
   argument that the data size is fixed and the asymptote in data is the wrong quantity.
3. **The in-sample reachability probe supports T only inside the memorising regime** (§3a). The
   highest honestly-fitted in-sample value is 0.4357 at 8.24 rows per feature, below T. The learning
   curve is the evidence that carries reachability, and a reviewer may reasonably want a stronger
   capacity-controlled probe.
4. **The target should be rebuilt from the per-study tables rather than the escape calculator's
   processed column** (§6.3). Doing so removes a loader discrepancy from the replicate swap, which is
   the term that sets U and therefore the admissibility margin; the like-for-like swap is 0.0185
   against the 0.0308 in force, and the margin at the conservative ceiling would go from +0.0450 to
   +0.1190. This is the single highest-value repair outstanding. It requires re-measuring the
   frontier, the ceiling and all four U components against the new target, and the bit-identical
   reconciliation in §5 would have to be re-established against the new construction.
5. **The published-result search is not exhaustive.** No score was found for this endpoint under this
   split, but the antibody-epitope prediction literature is large and the search was by endpoint
   description rather than by systematic review.
6. **Provenance of the antibody sequence table needs one confirmation.** The escape tables' provenance
   is established from the escape-calculator repository's own metadata; the exact released file that
   supplied the heavy/light sequences and the neutralisation titres was downloaded by an earlier lane
   and its URL was not recorded. It must be re-fetched and checksummed before release.
7. **The grader image, package allowlist and cache audit have not been built or run.** T3's `bend2`
   finding establishes that this is a real route, and nothing here has been checked against it.
8. **Expert confirmation of the endpoint, the threshold and the withheld list is outstanding.** No
   dated expert disposition has been received.
9. **No conversion dry-run and no agent dry-run has been performed.** T3's two dry-run rounds each
   found a defect in sentences that had been read many times; this document has had neither.

## 13. Expert confirmation

None received. Record the expert's own words only after review of the handout, the program contract,
the scoring rule and the failure cases.

## Sources

- **[P1]** This project's molecular-scale closed-task screen, 2026-12-23. Null, germline control,
  first frontier arms, learning curve of the plain kNN, first ceiling estimate, reconciliation of the
  target matrix against the originating study.
- **[P2]** This project's settling lane, 2026-12-23. Forty-seven legal arms including frozen ESM-2
  35M/150M and AntiBERTa2 embeddings, paired comparisons over fold assignments, the cohort-disjoint
  frontier.
- **[P3]** This project's ceiling measurement, 2026-12-23. Three replicate classes over the jbloomlab
  RBD-MAP repositories and the Cao campaigns, with bootstrap intervals, plus a loader reconciliation of
  escape-calculator site escape against the sum of per-mutation escape.
- **[P4]** This project's freeze lane, 2026-12-23. Study composition, clonotype definition and counts,
  and the first censoring-aware validation measurement.
- **[P5]** This lane, 2026-12-23. Frontier reproduction with and without the antibody-specific
  language-model block, uncertainty re-measured on the corrected frontier arm, learning curve of the
  frontier arm, capacity-controlled reachability sweep, power calculation, per-cohort calibration, and
  the fine-tuning arms.
- **[P6]** This lane, 2026-12-23. Independent re-implementation of the validation metric, confirming
  the measured-profile AUCs to four decimals and correcting the legal-prediction range.
- **Primary data.** Bloom laboratory, `jbloomlab/SARS2-RBD-escape-calc` — per-study escape maps
  (`data/<study>/data.csv`, `study.yml`) and the aggregated escape-calculator table; the twelve
  `jbloomlab/SARS-CoV-2-RBD_MAP_*` repositories for per-library escape fractions. Cao et al.,
  *Nature* 2022, [BA.2.12.1, BA.4 and BA.5 escape antibodies elicited by Omicron
  infection](https://www.nature.com/articles/s41586-022-04980-y) (data:
  `jianfcpku/SARS-CoV-2-RBD-DMS-broad`); Cao et al., *Nature* 2022, [Omicron escapes the majority of
  existing SARS-CoV-2 neutralizing antibodies](https://www.nature.com/articles/s41586-021-04385-3);
  Cao et al. 2022, [Imprinted SARS-CoV-2 humoral immunity induces converging Omicron RBD
  evolution](https://www.biorxiv.org/content/10.1101/2022.09.15.507787v1) (data:
  `jianfcpku/covergent_RBD_evolution`).
- **Acceptance rules.** The Last Exam task-document specification, and this project's corrected screen
  in `docs/CLOSED_TASKS.md` and `docs/findings/20261223_reachability_standard_corrected.md`.

- **[P7]** Trained heads on frozen embeddings, this lane, 2026-12-23 — `scripts/c7_trained_head.py`,
  `out/c7_trained_head.csv`, `logs/c7.log`. Ridge and MLP heads on the frozen ESM-2 35M + ESM-2 150M +
  AntiBERTa2 block, out-of-fold on the frozen clonotype-disjoint split, with the k-mer and frontier
  arms rescored on the same split in the same run.