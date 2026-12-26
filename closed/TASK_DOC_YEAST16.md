# Within-cross growth prediction from genotype across a sixteen-cross yeast segregant panel

**Slug:** `biology_within_cross_ypd_growth_yeast_16_parent_panel`
**Track:** biology · **Tier:** closed · **Grading mode:** (c), offline execution of a submitted
program on withheld inputs
**Status:** proposed. Section 14 is unsigned.

An agent is given the genotypes of yeast segregants from sixteen separate biparental crosses,
together with measured growth for most of them, and must predict growth for the segregants held
back. The measurement it is predicting was made three independent times on every segregant in the
panel, so the question "how well could anyone possibly do this?" has an answer that was measured
rather than assumed.

---

## 1. Problem

Sixteen diverse strains of *Saccharomyces cerevisiae* were crossed in pairs, and roughly 870
haploid progeny were recovered from each cross — 13,950 segregants in total. Every segregant was
genotyped densely and its colony growth in YPD medium was scored in **three separate experiment
batches**. Within any one cross the two parents differ at tens of thousands of markers, meiosis has
shuffled those differences into a fresh combination in each segregant, and the question is whether
the resulting genotype predicts how fast that segregant grows.

This is the oldest question in quantitative genetics asked on the cleanest substrate available for
it. There is no population structure to confound it, because within a cross every segregant has
exactly the same two ancestors. There is no environment to confound it, because all segregants of a
cross were grown together. What remains is the mapping from genotype to phenotype, isolated about as
well as biology permits.

**Research question.** Given dense genotypes and growth measurements for most segregants of a cross,
can an agent predict growth for the rest — across sixteen crosses with different parents, different
marker sets and different genetic architectures — and does it do so better than the standard methods
a quantitative geneticist would reach for first?

The task is scored **within cross**. Predicting that segregants of a fast-growing cross grow faster
than segregants of a slow-growing cross is not the question and earns nothing: the per-cross mean is
removed from the target before scoring. What is left is the part of growth that meiosis assigned to
each individual.

---

## 2. Practical validity

Genomic prediction within a biparental family is the daily work of plant and animal breeding, and
the yeast panel is where its methods are tested when the answer needs to be known rather than
estimated. Three things make this specific panel worth building a task on.

**The ceiling is measured, not asserted.** Most prediction benchmarks compare a model against other
models. Here the same quantity was measured three times on all 13,950 segregants, so the agreement
between those measurements bounds what any predictor of the underlying biology can achieve. A score
can be read as a fraction of the achievable, not merely as a rank against competitors.

**The architecture is known to be mixed.** A single marker already predicts much of the signal in
this panel, and a whole-genome kernel predicts more. A method that handles only one of those regimes
does badly on the other, and the sixteen crosses differ in which regime dominates — so the task
rewards a solver that diagnoses the architecture rather than applying one fixed recipe.

**It is honest about what it cannot settle.** Growth in rich medium is not a disease phenotype and
nobody will treat a patient with the result. The claim is narrower and defensible: this measures
whether an agent can do competent statistical genetics on real data, under a ceiling that says how
much room was available.

---

## 3. Classification and limits

| | |
|---|---|
| Tier | closed |
| Compute | **CPU only.** The reference solution runs in minutes on 4 cores. No GPU arm was needed and none is permitted to be necessary. |
| Budget | 900 s wall, 4 cores, 32 GiB, 2 GiB submission |
| Grading | mode (c): a submitted program is executed offline against withheld inputs |
| Units | 13,950 segregants in 16 crosses; 2,795 withheld |
| Metric | pooled Spearman after within-cross standardisation (§6) |

The 8 GPU-hour closed-tier ceiling is not approached: the task does not use a GPU at all.

---

## 3a. Acceptance screen

Every number in this section was measured on the **frozen release split** defined in §5, not under
cross-validation. The distinction matters and is laboured here because on a previous candidate in
this project the gap between a cross-validated estimate and a frozen-split measurement was the
entire verdict.

### The four numbers

| | value | how it was obtained |
|---|---:|---|
| **B** (null) | **0.0000** | Zero *by construction*. The target is centred within cross, so any predictor that is constant within a cross has zero variance there and correlates exactly 0.0000 with the centred target. Measured cheap arms that are not cross-constant are in the table below and are all under 0.06. |
| **F** (frontier) | **0.6213** | Strongest legal arm on the frozen split: a forward QTL scan with the model refitted after every addition, plus GBLUP fitted to that scan's residual. Both the locus count and the ridge penalty were chosen on an inner split of the **training** segregants only. |
| **C** (ceiling) | **0.9020** | Mean pairwise Spearman between the three experiment batches, **computed on the withheld segregants only**. The three pairs are 0.8901, 0.8958, 0.9203. The reliability of the three-batch mean, which is what the target actually is, is **0.9651** by Spearman–Brown; the conservative single-batch figure is the one adopted. |
| **U** (uncertainty) | **0.0259** | Standard deviation of F over 1000 bootstrap resamples **of the sixteen crosses as whole clusters**. Re-drawing the split itself five times gave an SD of 0.0179 across draws; the larger of the two is taken. |

### Admissibility

| clause | arithmetic | verdict |
|---|---|---|
| `F ≤ C − 6U` | 0.6213 ≤ 0.9020 − 0.1553 = **0.7465** | **PASS by +0.1252 = 4.83 U** |
| `t = F + max(0.15(C−F), 3U)` | 0.6213 + max(0.0421, **0.0777**) | **t = 0.6991** (the 3U branch binds) |
| `t ≤ C − 3U` | 0.6991 ≤ 0.8243 | **PASS** |
| `B < t ≤ C` | 0.0000 < 0.6991 ≤ 0.9020 | **PASS** |

Against the three-batch-mean ceiling of 0.9651 the first clause passes by 7.26 U. The conservative
ceiling is quoted throughout, so adopting the other one only widens the margin; the threshold `t` is
unchanged either way because the `3U` branch binds at both.

### Every arm scored, in the order the screen requires

**Independent units first.** 13,950 segregants are not 13,950 independent observations for the
purpose of U, because they are nested in sixteen crosses and a cross is the thing that could have
come out differently. U is therefore a cross-cluster bootstrap. By participation ratio the panel
carries about **106.7 effectively independent loci**, which is the relevant count for how much a
genome-wide model can learn, and is reported rather than used in any arithmetic.

**The null before the frontier, and the illegal bound before any legal arm.**

| arm | pooled ρ | reading |
|---|---:|---|
| within-cross constant (null) | **0.0000** | zero by construction |
| illegal in-sample fit on the test units | **+0.9996** | what memorisation looks like |
| parental allele fraction alone | **+0.0585** | cheap, and nowhere near |
| recombination breakpoint count alone | **+0.0550** | cheap, and nowhere near |
| leave-one-out plate mean | **−0.0869** | layout carries nothing |
| leave-one-out well position | **+0.0444** | layout carries nothing |
| best single marker | 0.4171 | large-effect loci dominate |
| best five markers | 0.4191 | a plateau, not a trend |
| best twenty markers | 0.4171 | the plateau confirmed |
| GBLUP, genomic relationship kernel | 0.6113 | |
| forward QTL scan alone | 0.6091 | |
| **forward QTL + GBLUP on its residual** | **0.6213** | **the frontier** |

**The layout is noise, and that was tested rather than assumed.** Colony growth on plates invites a
position confound. Removing plate means *raises* the agreement between experiment batches from
0.9524 to 0.9627, and removing well positions raises it further to 0.9696. A confound shared between
two measurements inflates their agreement; removing it would lower the ceiling. It rose. The layout
is noise in this panel, and the ceiling is not an artefact of it.

**The frontier was corrected upward twice, and the second correction came from the literature.**
The first number measured was a genomic-relationship ridge at 0.6033 under cross-validation. A
single marker reaching 0.4171 with no improvement at five or twenty says large-effect loci dominate
and that ridge is the wrong prior, so a forward scan with GBLUP on its residual was measured
instead, and it was higher. A published-literature check then named a third arm — *global
epistasis*, in which fitness is a monotone function of an additive score. A monotone transform of a
prediction cannot change a rank correlation, but fitting on a transformed target reweights the
markers and can change predicted ranks, so it is a distinct arm. It was scored: **−0.0021, no gain.**
Three reformulations (a Gaussian kernel, additive-plus-epistasis with a weight grid, and a monotone
target transform) all fail to beat the combination, which is what the frontier being honest looks
like.

**Transfer between crosses is weak, which is why the task is reachable.** Training on the other
fifteen crosses and predicting a sixteenth zero-shot scores 0.0584 to 0.2724, against 0.3591 to
0.5589 for a model trained within the cross. Fitting all sixteen crosses jointly on identical folds
scores 0.5535 against 0.5581 for per-cross training — **pooling does not help**. Each cross is
close to its own problem, and a solver cannot shortcut one cross with another.

**The learning curve still rises, and that is permitted here.**

| training segregants per cross | pooled ρ |
|---:|---:|
| ~70 | 0.3032 |
| ~140 | 0.3766 |
| ~280 | 0.4734 |
| ~420 | 0.5167 |
| ~560 | 0.5479 |
| ~700 (all) | 0.5678 |

The last fifth of the data buys 0.0199 and the curve has not flattened. The rule this project applies
is that a rising curve is fatal when more of the same data can be obtained and tolerable when it
cannot. **13,950 segregants is the entire published panel.** There is no more of it to buy, so the
frontier cannot be raised by the obvious route of adding data, and the measured value is the value.

---

## 4. Task statement

A program receives, for each of sixteen crosses:

- `genotype_<cross>.tsv` — biallelic marker calls for every segregant of that cross, one row per
  segregant, one column per marker, plus the segregant id.
- `train_<cross>.tsv` — the within-cross-centred target for the **training** segregants of that
  cross.
- `candidates.tsv` — the ids of the withheld segregants, with their cross, and no target.

It must write one prediction per withheld segregant. Predictions are real-valued; only their rank
within each cross matters.

**Constraints.** Python 3 standard library, NumPy, SciPy, scikit-learn. CPU only. 900 seconds, 4
cores, 32 GiB for a complete grading run. No network at grading time.

**What may not be bundled.** No measured growth value for any withheld segregant, and no file from
which such a value can be reconstructed. Fitted parameters, kernel duals and per-cross summaries
computed from the training segregants may be shipped with the submission.

---

## 5. Inputs and tools

**Source.** Bloom & Kruglyak 2019, the sixteen-parent *S. cerevisiae* cross panel. Release archive
sha256 `78ded0dbef051878f322b26c9fa6bc8f1768a5fdaf7ef83362260d8dde7c0a5d` (841,495,961 bytes);
analysis code `joshsbloom/yeast-16-parents`, MIT.

**Construction, in order.**

1. Keep the three phenotype columns `YPD;;1`, `YPD;;2`, `YPD;;3` — the same medium scored in three
   separate experiment batches.
2. Keep segregants with all three present. 13,950 segregants survive, in 16 crosses.
3. The target is the mean of the three batches, **centred within cross**.
4. **The frozen split.** A segregant is withheld iff
   `int(sha256(b"ale-bio yeast16 ypd within-cross v1|" + id).hexdigest()[:16], 16) / 2**64 < 0.20`.
   It depends on nothing but the segregant id, so anyone can reproduce it from the ids alone and
   nothing about the phenotype or the genotype enters the assignment. This yields **11,155 training
   and 2,795 withheld** segregants, between 114 and 198 withheld per cross.
5. Marker columns are subsampled by a fixed stride for the released handout, leaving 6,472–15,900
   markers per cross from the 38,829–95,397 genotyped. The stride is in the package and the frontier
   was measured on the released stride, not on the dense set.
6. Features for withheld segregants are standardised using **training** statistics only.

---

## 6. Rubric and grading

**The metric.** Within each cross, standardise the predictions and the targets of that cross's
withheld segregants to zero mean and unit variance; concatenate across crosses; take one Spearman
correlation over the pooled vectors.

```
rho = spearmanr(concat_c[ zscore(pred_c) ], concat_c[ zscore(target_c) ])
```

The same pooling function is used for every arm in §3a without exception. A metric applied one way
to the frontier and another way to a baseline is the most common way a calibration goes wrong, so
there is exactly one implementation of it and the grader, the reference solution and every screen
arm call it.

**Passing.** `rho ≥ 0.6991`. The threshold was fixed before release and is not recomputed from any
submission.

Three decimals of margin are not meaningful: `U = 0.0259`, so a submission at 0.70 and one at 0.72
are not distinguishable and the grader reports the raw value alongside the verdict.

---

## 7. Reference solution

A forward QTL scan — repeatedly take the marker most correlated with the current residual and refit
the whole model — followed by GBLUP on the scan's residual, with the locus count and the ridge
penalty chosen on an inner split of the training segregants. Scores **0.6213** on the frozen split.
Runs in minutes on 4 cores.

---

## 8. Shortcuts and how they are blocked

| shortcut | why it fails |
|---|---|
| predict the cross mean | zero by construction: the target is centred within cross |
| predict from plate or well position | measured at −0.0869 and +0.0444 |
| predict from parental allele fraction | 0.0585 |
| predict from breakpoint count | 0.0550 |
| train on the other fifteen crosses | zero-shot transfer is 0.0584–0.2724, far under threshold |
| bundle withheld growth values | forbidden by §4 and the program runs offline under mode (c) |

---

## 9. Grader checks

The grader validates the submission's shape, id coverage and cross assignment before scoring, and
refuses a submission that predicts a segregant not in `candidates.tsv` or omits one that is. Numbered
error codes are in the package. The integrity chain is the project standard: a per-file sha256
manifest, itself hashed into `private/trusted.sha256`.

---

## 10. Other

Runtime is dominated by the sixteen per-cross kernel solves, each on roughly 700×700 matrices. The
grading run is comfortably inside 900 seconds on 4 cores.

---

## 11. Glossary

**Segregant** — a haploid progeny of a cross, carrying a fresh meiotic recombination of its two
parents' genomes. **GBLUP** — ridge regression on a genomic relationship kernel. **QTL** —
quantitative trait locus, a marker whose genotype associates with the trait. **Spearman–Brown** —
the correction giving the reliability of a mean of *k* measurements from the reliability of one.
**Participation ratio** — a spectral count of effectively independent dimensions.

---

## 12. Unverified

**The sequence-to-phenotype mapping for this panel is public, and this task does not pretend
otherwise.** The genotypes and all forty phenotype columns are published. A segregant id is a join
key into that table. Two consequences, stated plainly.

**First, the other thirty-seven traits reconstruct this one.** The 37 other published phenotypes
predict within-cross YPD growth at **ρ = 0.9846**, above the ceiling. That is a join against a public
table, and it is the same exposure the antibody-escape task in this project discloses in the same
words: secrecy of the mapping was never available as a defence, and offline execution under mode (c)
is the defence, which is already the design. It is disclosed here, not defended against by secrecy.

**Second, it closes the obvious escape route, and that constrains the task.** The traits that are
*not* reconstructible this way are the condition-specific ones — copper sulfate at 0.3086, lithium
chloride at 0.4294, YNB pH 3 at 0.2966 — and they would make a harder task. But **YPD is the only
condition measured in triplicate**, so it is the only trait with a measured ceiling at all, and the
replicate-level file that would give the others one is a dead Google Drive identifier (404 on both
download hosts). The task is YPD-only by necessity rather than by choice, and a reviewer should know
that the restriction is a data-availability fact and not a design preference.

**What a reviewer should push on.** Whether a withheld-segregant split is the right difficulty. A
withheld-*cross* split would be harder and would need no secrecy at all, but the measured zero-shot
transfer of 0.0584–0.2724 sits far below any reachable threshold, so that version of the task is
unreachable rather than hard. The within-cross split is the reachable one, and it is the one here.

**Licence.** The analysis code is MIT. The data release's own licence terms should be confirmed
before publication; they are not restated here from memory.

---

## 13. Readiness

Four numbers measured on the frozen split; admissibility passing by 4.83 U against the conservative
ceiling; every cheap arm scored and under 0.06; the layout confound tested and excluded; the frontier
corrected upward twice and a literature-named third reformulation scored at no gain; transfer and
joint-model arms measured; the learning curve measured and its rise accounted for. Evidence:
`docs/closed/20261225_cl27_yeast16/`.

Open: the package's own re-measurement assertion must pass before release, and §14 is unsigned.

---

## 14. Expert confirmation

**Unsigned.** No domain expert has reviewed this document. The grader refuses a non-dry-run release
without an `expert_signoff`, and that confirmation is the owner's to give.

---

## Sources

- Bloom J.S., Boocock J., Treusch S., *et al.* Rare variants contribute disproportionately to
  quantitative trait variation in yeast. *eLife* 2019;8:e49212.
  https://elifesciences.org/articles/49212
- Analysis code: https://github.com/joshsbloom/yeast-16-parents (MIT)
- Sequencing: NCBI BioProject PRJNA549760
