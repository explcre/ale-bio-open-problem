# Off-target-corrected enhancer selectivity prediction across 12 human cell lines

Status: specification applied to the shipped package — R gate adopted 2026-12-22, solver handout and frontier record corrected 2026-12-23 · the §14 expert confirmation is the one outstanding item (§13)  
Slug: biology_off_target_safe_synthetic_enhancer_selection  
Language of this document: English  
Author: Attribution and contact unconfirmed · Field: Biology, quantitative regulatory genomics  
Agreement to share with the Last Exam team: Requested, unconfirmed  
Last updated: 2026-12-23

**Reading guide.** Tags [A]–[N] point to the authors’ records summarized under Sources. Conversion and grading require no access to these logs.  
Reviewers can start with the evidence and decision in §§1–3a. Engineers will find the handout in §4, construction and grading in §§5–7 and verification in §9. This task sits in quantitative regulatory genomics—the study of how non-coding DNA switches quantitatively control when, where and how strongly genes turn on across different cell types. Readers without a biology background can start with the orientation paragraph in §1 and the two biology overview diagrams ([B2](#b2) at the end of §1 and [B1](#b1) at the start of §2).

---

## 1. Problem

**Orientation.** Every human cell carries the same DNA, yet liver, brain, and blood cells behave differently because short DNA switches turn genes on in some cell types and off in others. Scientists need artificial switches that activate a gene in one chosen cell type while staying quiet elsewhere, and can only advance a small shortlist into costly follow-up experiments. Given two lab measurements for thousands of short DNA strings across 12 human cell types, the agent must build a fixed program that predicts how strongly each unseen string favors each cell type over the other eleven, and picks 25 distinct candidates for each of five targets. Doing well means beating standard baselines on the prediction metric — that is the quantity the pass bar measures — while still committing to a shortlist, where a pick earns full credit only when both lab repeats show the target turns on while all eleven others stay below the cutoff.

**In one sentence.** From two-repeat lab measurements of short DNA switches across 12 human cell types, build a fixed program that accurately predicts each unseen string’s cell-type-specific effect — that prediction is what decides pass or fail — and also commits a shortlist meant to turn on only in its target cell type, scored per repeat: both repeats agreeing earn a slot full credit, one earns half, neither earns none.


**Research question (RQ).** *Is cell-type selectivity of a short regulatory sequence predictable from sequence alone at the precision a therapy needs — and can a method commit to a shortlist that survives an independent repeat?* Selectivity is the whole difficulty: an enhancer that switches a gene on in the intended cell type and also in one bystander type is not a partial success, it is an off-target effect in the wrong tissue. The two measured metrics split the question in two, and **only the first of them gates**: the bar a submission must clear is a prediction bar, and the shortlist is measured beside it rather than required to clear one. **R** asks whether the line-specific part of the effect — what is left after the shared, line-independent part is projected out — is predictable at all. **P** asks the harder practical question: not whether a ranking correlates, but whether a method will *commit* to 25 named families per cell line and have them confirmed in a second physical replicate. A method can score well on R and still fail P, and in the 88 graded submissions **14 did exactly that**, which is the evidence that the two halves are not the same question — and the reason P is still measured and published even though it stopped gating on 2026-12-22 (§6.3c).

**What the gated metric does and does not establish.** R is a residual metric, not a raw-activity one: the shared, line-independent component is projected out before scoring, so what it rewards is exactly the line-specific part of the effect — selectivity signal rather than generic loudness. That is why a selectivity question can be gated on a prediction metric at all. It is not the same as demonstrating an off-target-safe construct, and this task does not claim to be. A pass certifies that the line-specific component is predictable to a stated precision **on this 12-line panel**; it is not evidence of selectivity in any cell type outside the panel, and it is not a safety result. The committal half of the question — whether a method will name 25 families per line and have them survive an independent repeat — is answered by P, which is reported with every submission and with the agent measurements in §6.3c, and is deliberately not a condition of passing.

**How the task works, step by step.** Six steps, no biology needed to follow them.

1. **You get the data.** About 4,500 *sequence families*. A family is a group of near-identical 145-letter DNA strings, counted as one unit. For every family you get its measured activity in all 12 cell lines, measured twice in two independent lab repeats.
2. **You write one program, then freeze it.** It runs offline: no network, no downloads, no access to anything but the files you submit with it.
3. **The grader runs it once**, on a hidden set of families your program has never seen.
4. **Your program writes two files.**
   - `predictions.tsv` — for every family and every cell line, the predicted *selectivity residual*: how much that family favours that line beyond what the other 11 lines already explain.
   - `portfolio.tsv` — exactly 25 families committed to each of 5 target lines. 125 commitments, no family used twice.
5. **Two scores come back. One of them gates.**
   - **R** — how accurate the residual predictions are (R² per line, then the median across lines). **This is the one that decides pass or fail.**
   - **P** — how many commitments actually work. A commitment works only if the target line is at or above the activity cutoff **and** all 11 other lines are strictly below it. Both lab repeats agreeing earns full credit, one earns half, neither earns nothing. **P is measured, returned and recorded as a diagnostic; it does not gate.**
6. **Passing means clearing the R threshold.** An earlier release required both thresholds in the same submission; that changed on 2026-12-22 and §6.3c records why. The shortlist is still mandatory as a *file* — a missing or malformed `portfolio.tsv` is a hard failure — so a solver cannot skip the selection half, but it cannot buy a pass with it either.

**任务流程（分步说明）** — 六个步骤，不需要生物学背景即可读懂。

1. **拿到数据。** 约 4,500 个*序列家族*。一个家族是一组几乎相同的 145 个字母的 DNA 序列，整组算作一个单元。每个家族都配有它在 12 种细胞系中的实测活性，并且做了两次独立的重复实验。
2. **写一个程序，然后冻结它。** 程序必须离线运行：没有网络、不能下载，除了随它一起提交的文件以外什么都访问不到。
3. **评分程序只跑一次**，输入是你的程序从未见过的一批隐藏家族。
4. **程序输出两个文件。**
   - `predictions.tsv` — 对每个家族、每个细胞系，给出预测的*选择性残差*：在其余 11 个细胞系已能解释的部分之外，该家族额外偏好这个细胞系多少。
   - `portfolio.tsv` — 为 5 个目标细胞系各提交恰好 25 个家族，共 125 个承诺，同一家族不得重复使用。
5. **返回两个分数，其中只有一个决定通过与否。**
   - **R** — 残差预测的准确度（每个细胞系算 R²，再取跨细胞系的中位数）。
   - **P** — 提交的承诺有多少真的成立。一个承诺成立的条件是：目标细胞系达到或超过活性阈值，**并且**其余 11 个细胞系全部严格低于阈值。两次重复实验都支持得满分，只有一次得一半，都不支持得零。
6. **通过的条件只有一个：R 越过其阈值。** 早期版本确实要求 R 和 P 同时达标，该规则已于 2026-12-22 更改，原因记录在 §6.3c。P 仍会被计算并随成绩返回，作为诊断指标，但不参与判定。`portfolio.tsv` 本身仍是硬性要求，缺失或格式错误直接判零，因此选择这一半不能跳过，但也不能用它换取通过。

**Plain-language biology primer.** Every human cell stores the same instruction manual in **DNA**, a string of four chemical letters (A, C, G and T) containing **genes**—recipes for building the **proteins** that make cells work. Sitting outside the genes themselves are short DNA stretches called **enhancers**, which act like dimmer switches controlling how strongly a nearby gene turns on; they work because helper proteins inside a cell bind short letter patterns in that DNA stretch. A **synthetic enhancer** is an artificially designed 145-letter DNA string built to act as one of these dimmer switches rather than copied from nature. Although liver, brain, blood and skin cells share the same DNA, each **cell type** makes a different mix of helper proteins, so the same enhancer can turn a gene on in one cell type and stay quiet in another. Scientists model tissues in the lab using **cell lines**—lineages of human cells taken from different organs and grown indefinitely in dishes. An enhancer is **cell-type-specific** (or "off-target-safe" in this assay's narrow sense) when it turns on in one intended (**target**) cell line while staying below an activity cutoff in all 11 other (**off-target**) lines; **counter-screening** tests candidates against those 11 other lines to reject switches that fire broadly. In a **reporter assay**, each candidate DNA string is wired next to a standardized dummy **reporter gene** inside cells so **reporter activity** measures how strongly that string turns the dummy gene on. Here, a **sequence family** is a cluster of near-duplicate 145-letter candidate strings linked at ≥70% character match (including opposite-strand matches) and treated as one unit to prevent train–test leakage, and **replicates** are two independent physical runs of the wet-lab experiment in each cell line.

- **Statement.** Can a fixed program predict the part of reporter activity specific to each of 12 human cell lines in unseen sequence families and select a limited portfolio whose intended activation survives counter-screening in all 11 other lines? Evaluate its commitments against existing replicate measurements.
- **Where it comes from in practice.** A reporter-assay team must decide which families merit follow-up when a screen produces more candidates than available slots. A pooled reporter screen tests thousands of short sequences cheaply in lab dishes, whereas follow-up means slow, expensive one-by-one validation in individual assays, primary cells or animal models with strictly limited capacity; this benchmark simulates using a sequence model to triage unseen candidates into those scarce slots before measuring them, evaluated retrospectively against held-out screen measurements. The [Castillo-Hair study, Fig. 2D](https://pmc.ncbi.nlm.nih.gov/articles/PMC12622110/)—the source study that generated an "atlas" of thousands of AI-designed synthetic enhancers measured across human cell lines—evaluated specificity against the strongest competing line. A large relative advantage can coexist with substantial activity elsewhere (that is, in unintended cell lines): in targeted genetic studies or future genetic medicines, switching on a gene in the wrong cell type (**off-target activation**) can harm healthy tissues or invalidate an expensive follow-up, and an enhancer can still fire strongly in a competing cell line even when the target line is stronger.
- **Why it matters.** A false claim of selectivity consumes a slot and advances a family that also activates a reporter elsewhere. Missing a selective family displaces a useful follow-up. In the measured test panel, 776 families cross the activity cutoff in at least 4 lines using mean log activity [E]. Here, the **panel** is the fixed set of 12 tested cell lines, and activity is measured in log₂ units relative to inactive negative controls, where +1 equals a twofold (2×) increase over baseline—the benchmark's active cutoff—so 776 families active across at least 4 lines shows how common non-selective activation is. This task measures retrospective screening decisions. It cannot establish clinical safety, tissue specificity in vivo or the behavior of an individual member of a multi-sequence family. Dish-grown human cell lines (mostly cancer-derived) behave differently from intact organs inside a living body (*in vivo*) and omit hundreds of human cell types; furthermore, enhancer activity is biologically discontinuous—changing even one or two letters inside a protein-binding site can flip a switch from active to inactive—so a family's mean score can hide a divergent member.
- **Where the difficulty lies.** A solver must distinguish shared activity from line-specific deviations, then decide whether absolute activity supports a commitment. Many enhancers bind general helper proteins shared across nearly all human cells, driving strong correlated "turn-on-everywhere" activity across all 12 lines; subtracting the activity predicted from the other 11 lines isolates each cell line's unique deviation instead of rewarding generic loudness. Residual R² measures how much squared error the predictor removes relative to a constant evaluation mean. The best lazy predictor reaches median residual R² = −0.0002 [E]. Against the privileged prediction reference `mix`, the raw replicate oracle leads by **0.1658** for the median of paired line differences and **0.1064** for pooled ΔR² [I]. Taking the difference of the two medians gives a larger gap (§6). On the three weakest lines (GM12878, 786_O and SKNSH), `mix` beats the noisy raw copy in point estimates. Those three cell lines—immune B-cell (`GM12878`), kidney cancer (`786_O`) and neuroblastoma (`SKNSH`)—have the noisiest wet-lab replicate measurements, so a fitted model can beat copying raw replicate 1 by smoothing out single-run noise. The headroom rule compares metric scores. **Agent difficulty has now been measured** (§6.3c): of **eight** runs given only this statement and the public inputs, **seven** cleared both thresholds then in force, the fastest of them at its second attempt after 26 minutes, and 65 of their 88 graded submissions passed. The best observed scores were median residual R² **0.4678** and portfolio yield **0.620** — note that these come from **two different submissions**, not one — against an admissible baseline of **0.2312** and a cross-replicate oracle of **0.7852**, so agents reached about **40 %** of the R interval between the two (62.9 % of the P interval). That percentage is a position between two reference points, not a fraction of a bound: §3a and §6 both record that a denoised predictor can exceed raw repeatability, and on the three noisiest lines `mix` already does. The problem is far from solved. The thresholds then in force were set at 15 % of the span above the **admissible** baseline, which measurement has since shown to be a weak comparator — an agent beat it within half an hour — so the bar was too low for an open problem; the revision in §6 was applied to the live package on 2026-12-22 and **R 0.5153737715023545 is the threshold now in force**.
- **What a good result is.** A reproducible improvement on both residual prediction and replicate-supported portfolio yield, with false claims charged against the same finite capacity as missed hits.
- **Current practice and distance to need.** The study measures the minimum gap (MinGap, written *mingap* in the paper) between the target and its competitors. Subtract the largest non-target activity from target activity (see Fig. 2D and [Supplementary Fig. 6A](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=21)). The authors adapted a DNase I hypersensitive site (DHS) model to predict massively parallel reporter assay (MPRA) measurements. A DHS is a stretch of chromosomal DNA that is physically unpacked and open—making it easy for the DNase I cutting enzyme to cleave—which marks active regulatory regions, and an MPRA tests thousands of candidate DNA sequences simultaneously inside living cells by measuring reporter RNA produced from each sequence. They call the fitted predictor DHS64-MPRA ([Supplementary Fig. 13A–B](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=31)), fine-tuned from a pretrained model predicting DNA openness across 64 human cell and tissue types. Training overlap prevents a clean rescore on the frozen split (§3a). The strongest observed prediction by median R², `mix`, reaches **0.4444** against the raw oracle’s **0.7852** [I]. It uses inputs withheld from solvers. The [Malinois study](https://pmc.ncbi.nlm.nih.gov/articles/PMC11525185/)—a published deep-learning enhancer predictor—uses another library [B], meaning a different physical pool of synthesized DNA molecules measured in another lab's MPRA. Transfer here failed at 0.0064 median R² [I].
- **Best existing result and source (open problems).** The literature search found no published score on the frozen errors-in-variables (EIV) residual and split [I]. [BEND 2.0](https://arxiv.org/abs/2611.03806) (listed 2 November 2026) already evaluates off-target-penalised selection on [Zenodo 17410822](https://zenodo.org/records/17410822).

**What T3 adds.** T3 (the candidate task selected in [F1](#f1)) pairs a frozen EIV endpoint with a ≥70% full-length identity split (linking strings that match at ≥70% of all 145 letter positions directly or after reverse complementation), offline grading of a frozen program on hidden families under mode (c), and one possible commitment per family. See §3a for the comparison with BEND.

See [F1](#f1) for the six questions behind the choice of T3.

### Problem sense

The team's decision is “which candidates to commit” [M]. The problem concerns selection among existing measured families. New designs have no stored assay truth. A model scoring its own proposed sequences would answer a different question. This also distinguishes the task from genomic element retrieval (searching the natural human genome for active DNA regions) and whole-cell holdout (predicting activity in entirely unseen cell lines) [D, G].

### Endpoints at a glance

Throughout this specification, **design** names the training split (distinct from the original study's sequence-design metadata), and **design controls** are the 15 inert scrambled negative-control sequences in that training split whose median defines zero activity (+1 means twice that baseline).

- **A** is a family’s mean log activity relative to design controls in one line and replicate.
- **Z** is the residual after centering A and subtracting the contribution predicted from the other lines by the frozen design projection. Removing the shared multi-line signal forces predictors to recover each cell line's unique deviation rather than generic always-on loudness.
- **R** is the median across lines of family-level R² against replicate 2 residuals. The repeatability oracle copies replicate 1.
- **P** is the fraction of 5 targets × 25 slots × 2 replicates = 250 votes with target A ≥ 1 and every other A < 1. V counts those votes. Checking absolute activity A on all 12 lines blocks broadly active switches that still have positive Z.
- **Calibration** uses the admissible baseline B, the **measured off-the-shelf frontier F**, the repeatability ceiling C and the uncertainty U for each metric. The threshold in force on R is anchored to the frontier: `Traw[R] = F[R] + max(0.15 × (C[R] − F[R]), 3 × U[R])`. Anchoring to B instead returns 0.31428297628867957, the superseded threshold, which is how the bar came to sit below measured agent performance (§6.3c). The final target T keeps R continuous; P no longer gates, and its vote-grid threshold `Vmin/250` is retained only to label the published diagnostic.
- **Reward** for valid submissions is `g[R]`, where g measures progress from B to T clipped to the unit interval. **Passing requires the R target alone.** Portfolio yield P is computed, returned to the solver and recorded with the submission as a diagnostic that does not gate (§6.3c).

<a id="b2"></a>

![Three real design-split enhancer regimes showing why raw activity A, selectivity residual Z, and the off-target gate P disagree](../figures/bio_selectivity.svg)

**B2.** Three real design-split families from §5 illustrate why raw activity A and positive residual Z alone cannot guarantee off-target safety across all 12 cell lines, and why replicate noise near A = 1 creates full, half and zero slot credit.

## 2. Practical validity

<a id="b1"></a>

![How a 145-letter candidate DNA string becomes two-replicate normalized activity A in an episomal MPRA](../figures/bio_primer.svg)

**B1.** Physical wet-lab workflow from a 145-letter candidate insert on a free-floating plasmid to two biological RNA replicates and control-shifted activity A.

**How the reporter assay works.** To test thousands of 145-letter synthetic enhancers at once, scientists splice each candidate DNA string (**insert**) next to a dummy reporter gene inside a tiny circular loop of DNA (**plasmid**) and deliver the mixed pool (**library**) into dishes of each cell line (**transfection**), where the rings float freely outside the cell's chromosomes. Whenever a cell turns that reporter gene on, it produces disposable working transcript copies (**RNA**) carrying that candidate's tag, so counting RNA molecules measures how strongly the switch fired. Because some plasmids enter the starting mixture in many more copies than others, scientists also count the input **DNA** plasmid copies and take the base-2 logarithm of the RNA-to-DNA ratio (adding 0.5 to both counts so zeros do not break the math), then subtract the median score of inert scrambled **negative controls** so 0 represents baseline and +1 represents twice that baseline. Because these free-floating loops are assayed in dish-grown cell lines rather than inside intact organs of a living body, a reporter assay is a fast early screen rather than proof of clinical performance.

- **Records and workflow.** The authors describe transfection of a reporter plasmid library (see [Fig. 2A and accompanying Results](https://pmc.ncbi.nlm.nih.gov/articles/PMC12622110/)). This is an *episomal MPRA*. The term “lentiMPRA” would imply a different assay. In an episomal MPRA the circular plasmids float freely outside chromosomes, whereas lentiMPRA uses a modified virus to integrate candidates permanently into chromosomes where chromatin packaging can alter enhancer behavior. The study's 10 main validation lines plus HEK293 and HMC3 in [Supplementary Fig. 13A and caption](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=31) account for the 12 paired human readouts [A, E]—that is, the 12 human cell lines with two complete replicate activity measurements. **Five lines have no released ENCODE reference epigenome** — 786-O, WERI-Rb-1, SJCRH30, HEK293T and HMC3 — verified on 2026-12-18 against the ENCODE portal's released human cell-line `ReferenceEpigenome` records [J]. That is the claim, and it is narrower than it may look: **four of those five nonetheless have DNase tracks among Enformer's 5,313 human outputs** (indices 185, 158, 163 and 23), so “no reference epigenome” must not be read as “no pretrained model has an output head for this line”. Only **HMC3** had no matching released ENCODE experiment under any alias searched (HMC3, HMC-3, CHME-3, CRL-3304). A name match also does not establish matching treatment or cell state. The honest form of the subgroup claim is therefore *without a released ENCODE reference epigenome*, and the output list of each permitted model must be audited separately rather than inferred from reference status. **C11 is HEK293T, and this is now settled** [J]. The processed table, the activity spreadsheet and the authors' own code all label the column `HEK293`, and Supplementary Fig. 13 says “HEK293”; but the cell-source table names **HEK293T** with stock number **ATCC CRL-3216**, which ATCC identifies as 293T, and the [fine-tuning methods](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=12) and the RNA processing methods both say HEK293T. No separate parental HEK293 sample appears anywhere in the twelve-line roster. An explicit stock number outweighs a column label, so: **record the cells as HEK293T (ATCC CRL-3216) and keep `HEK293` as the published data label.** HEK293T is a derivative of HEK293 expressing SV40 large T-antigen, which alters plasmid replication and gene expression, so this is a real biological distinction and not a typo — and it changes the ENCODE count above, because ENCODE holds a reference epigenome for parental HEK293 but not for HEK293T. Reading the column label literally would make it eight lines with a reference epigenome and **four** without, not five. Neither the split nor the scoring depends on the resolution.
- **What the team observes.** Each insert has a sequence and counts for reporter RNA (ribonucleic acid) and input DNA (deoxyribonucleic acid)—measuring transcript output produced by the cells and starting plasmid copy abundance, respectively. The development panel supplies both replicate-derived activities and residuals. Here a biological replicate means running the physical cell-culture transfection and RNA-counting assay from scratch a second independent time, not re-running a computer program with a new random seed. At decision time only the candidate sequences and family membership are available. Retina—another sample profiled in the source study—lacks a second RNA replicate and is excluded because it cannot support the two-replicate projection or voting rules. Because multiple cell lines were transfected from the same dated batch of input plasmids, several cell lines share one input DNA denominator (mapped explicitly in §5 step 5). See [Supplementary Fig. 4A–B and caption](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=19) for replicate coverage and [Supplementary Table 8, columns A, B and H](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-9.xlsx) for RNA–DNA pairings.
- **Decision.** Allocate follow-up slots across prespecified target lines. The decision unit is the family mean under the fixed similarity rule. Controls stay in the measured population. Negative controls are sequences expected to show zero enhancer activity, defining the assay baseline. The original library includes DHS-derived and dinucleotide-shuffled negative controls ([Supplementary Methods, p. 6, “Enhancer library design”, items 9–10](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=6) for the two categories and [Supplementary Fig. 5](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=20) for their use as a comparison group). DHS-derived controls come from closed, inactive stretches of natural human chromosomes (later dropped by the `genome_dhs` filter in §5 step 1), whereas dinucleotide-shuffled controls scramble active sequences while preserving every adjacent two-letter pair frequency (such as CG and AT) to destroy functional patterns without altering bulk letter composition. The source filter determines which remain. No label-based filtering of cases is allowed.
- **Domain quantities.** §6 defines on-target activation, absence of competing activation, repeat-confirmed and discordant selective hits, missed opportunities and false commitments [E, H]. An off-target below the cutoff is below the assay convention. It need not be biologically silent. Because the cutoff is +1 log₂ unit (2× the negative-control median), an off-target line just below +1 still nearly doubles reporter output rather than producing zero ("silent") expression.
- **Role of R².** Squared error in log units penalizes a wrong sign and an invented magnitude even when ranking is preserved. A high residual does not establish absolute on-target expression or off-target inactivity, because a broadly active enhancer can still have positive Z while exceeding the cutoff in competing cell lines (see [B2](#b2)). The portfolio has independent grading weight and a required target.

## 3. Classification and limits

| Item | Value | Basis / expert's reason |
|---|---|---|
| Problem type(s) (expert chooses one or more) | Prediction and Workflow, proposed | Predict held-out contrasts and commit a follow-up portfolio from a fixed library. |
| Answer status (expert's choice) | Open (signature) | Requested by the team. The optimal admissible policy is unknown. Acceptance depends on §3a. |
| Observation | Existing data | No new experiment or query service. |
| Compute tier, one solving attempt | Graphics processing unit (GPU) budget, C4 maximum, 300 GPU-hours total [G, N]. Provisional guarantee for development is one GPU with 24 gibibytes (GiB) of device memory, model unspecified, at most 300 wall hours. | The hard ceiling comes from the open tier. A compact model on 5,010 short inserts (145 letters each, far shorter than long chromosomal windows) or a regression on a central processing unit (CPU) fits the intended workload. The memory allowance is an estimate for repeated fits and model comparisons. Foundation-model training (such as large whole-genome sequence models like Enformer or AlphaGenome) is excluded. |
| Compute tier, one grading | C2, at most 1 GPU-hour [N]. Estimated allocation of 30 minutes for a single inference call with remaining time for validation and scoring. | Only 2,102 short inserts, frozen weights, no fitting. Provision the same GPU allowance during inference as in development (§4, provisional). |
| Expected agent time for one attempt | Estimate 8 wall hours for an initial attempt | Allow a working day for inspection, grouped validation, policy comparison and packaging on the small table. No timed solve. |
| Rounds the time limit allows | Estimate at least 3 development rounds | Even a full working day per round fits within the ceiling. The graded decision is made once. |
| One-time cost of building the answer key | Estimate up to 8 CPU core-hours per dataset for the Last Exam team | Blockwise sequence comparisons on 7,112 strings dominate the small covariance solves. Includes a repeat build and audit. Comparator runs are a separate calibration expense, each bounded by the solving tier. |
| Grading mode (Rule 10) | (c) Submitted program run offline on hidden inputs | Public sequences can be joined to public outcomes. Freeze the artifact before exposing the batch. Never rerun development. |
| Host memory and disk ceiling | Estimated caps of 32 GiB random-access memory (RAM) and 32 GiB writable disk in development and grading. Estimated submission cap 2 GiB. | Allow copies of a 23,523,962-byte table, blockwise distances, model arrays and compact weights. Size alone cannot prevent lookup. |
| Human review after grading (open problems) | Estimate 30 minutes per qualifying answer, assay scientist and benchmark reviewer jointly | Review per-line results, replicate disagreements, provenance and family effects. No discretionary score. |

Budget estimates become interface limits in §4 for this proposal. Timings, memory and review effort await testing. All proposed weights, slot allocations and statistical margins below are design estimates with the stated bases. Counts derived by arithmetic are identified with their operands. Schema indices, formula constants and section identifiers are conventions.

## 3a. Acceptance screen

The screen applies to the fixed design split. Raw residual R² is the primary prediction metric. Portfolio yield is a separate required endpoint. A measurement of either alone cannot certify the joint score.

<a id="f1"></a>

![The six validity gates and the candidates eliminated at each step](../figures/f1_gates.svg)

**F1.** T3 meets the prediction gap criterion and advances to review with BEND 2.0 cited for prior work on selection.

### Acceptance evidence for prediction and portfolio yield

Because living cells and molecule counts are inherently noisy, two physical wet-lab replicates never agree perfectly and a sequence near the +1 cutoff can pass the gate in one run and miss in the next. Having exactly two replicates bounds what this dataset can verify: how accurately replicate 1 predicts replicate 2 sets the empirical repeatability ceiling C[R], and how often one replicate's gate calls repeat in the other sets C[P], while a fitted model can still beat copying raw replicate 1 on the noisiest lines by smoothing out single-run noise.

| Number | Value | How it was obtained (measured here / published + citation / estimate + basis) |
|---|---|---|
| Null — best score without doing the task's actual work | Predict zero, median R² = −0.0002. Uniform matched portfolio expected yield ≈ 0.02706. | [E, M] Other-11 activity mean −0.64 to −8.41 (privileged diagnostic), nearest design neighbor −0.27 to −0.73, design global activity mean negative. Every lazy R² ≤ 0. Z is centered on design. On test, predicting zero adds `n × mean(y)²` to the centered sum of squares, explaining the slightly negative score. See the uniform null calculation below for yield. |
| Privileged off-the-shelf prediction comparison, outside competition | **`mix`** [I] wins by median line R². Median R² **0.4444**, Spearman ρ **0.5514**. Pooled R² **0.5308**, ρ **0.5831**. | Equal average of block-scaled ridge and per-line `HistGradientBoostingRegressor` (scikit-learn 1.8.0, regressor defaults except seeds and parallelism). Together they use design annotations, Malinois outputs, JASPAR hit counts and maxima, Human Protein Atlas (HPA) expression-weighted transcription factor (TF) summaries, k-mers and all 64 `dhs_pred_*` tracks. Here TFs are proteins that bind short DNA patterns (motifs) to turn genes on (active only in lines expressing that TF), JASPAR is a public TF-motif database, HPA provides per-line TF expression levels, k-mers are overlapping length-k letter substrings, and `dhs_pred_*` tracks are 64 pretrained DNA-openness predictions. The §4 restrictions exclude this method from B and U on both metrics. No admissible stock score has been supplied. |
| Ceiling — replicate oracle and metric limits | Median oracle R² **0.7852** (display only 0.785158, exact definition in §6), pooled **0.6373**. The **0.786** window is oracle minus the lazy zero null only (median linewise gap 0.7859). Truth-informed metric maximum `Pmax = 1`. The expected cross-replicate ceiling for calibration is `C[P] ≈ 0.7527` (§6). | [E, H, I] Copy replicate 1 residual to replicate 2 without rescaling. Paired and pooled gaps over `mix` are **0.1658 paired median R² / 0.1064 pooled**. A denoised predictor can exceed raw repeatability. Both metric maxima are 1. All selected target lines have enough confirmed hits to attain the yield maximum with privileged truth. |
| Reliability (data) — of the contrast itself | Median Pearson r = 0.896464 [H] (audit median 0.8964641246174381 rounds to 0.896 at three decimals, while [M] separately reports 0.897), range 0.580 GM12878 to 0.965 HepG2. Original unique-call positive agreement 0.6902, κ = 0.6842. | [E, H, L] Paired residuals on the same test families. Median r = 0.8891 with forward 15-mers (exact 15-letter substrings on the supplied DNA strand only, ignoring reverse complements), 0.9109 with ridge and 0.8965 without control shift. Restricted positive agreement ≈ 0.7462 by arithmetic below. Selection-dependent yield variability remains unmeasured. |
| Reliability (pipeline) — standard deviation (SD) of the primary metric across 3+ seeds | **Admissible comparator: U[R] = 0.012473038852874357, U[P] = 0.039999999999999994** over three seeds — these are the values the §6 threshold formula uses, and the ones to read. For the privileged `mix`, sample SD is **0.000000** for median and pooled R² over three refits [I], because all three prediction arrays were identical. That zero is determinism, **not** precision, and must not be read as a reliability claim: it measures a deterministic pipeline re-run on identical data and tells you nothing about sampling uncertainty. | Seeds 42, 43 and 44 changed the boosting estimator’s random seed. The authors recomputed the deterministic projection on the same design families and refit both components. Ridge is deterministic. Sequence features, controls, grouping and test outcomes stayed fixed. This measures run-to-run variation on these data. |
| Best published result, or state of the art (SOTA) on this data | **No published score found on this frozen residual and split** [I]. The three analyses below use the atlas (the Castillo-Hair et al. 2025 dataset of tested enhancer sequences) with different endpoints. | We checked the paper, supplement and released folds, searched by file name, title, model and record number, and reviewed the [OpenAlex citations to W4414715301](https://api.openalex.org/works?filter=cites:W4414715301). No common leaderboard follows from these results. |
| **Off-the-shelf pass, admissible** | Median residual R² **0.4678**, portfolio yield **0.620**, measured — the frontier of 8 agent runs over 88 graded submissions on solver-legal inputs only (§6.3c). | This is the number the skill asks for: the best a capable solver reaches from the public statement alone, measured rather than estimated. **The 0.23118743170434777 called the “admissible baseline” elsewhere is not this number.** It is the organizers' own bagged 4-mer ridge and functions as a reproducibility floor; an agent exceeded it within 26 minutes, and it is retained only as the origin of the reward map `g`. Treating it as the off-the-shelf pass is what set the thresholds too low. |
| Open target | **Residual R² ≥ 0.5153737715023545**, median over held-out candidate families, adopted 2026-12-22. Portfolio yield P **gates nothing** and is published per submission as a diagnostic. The target sits **above** the measured off-the-shelf frontier of 0.4678: of the 88 graded agent submissions, none reaches it. | The operational test is `B < T ≤ C` with separation from measured uncertainties [N]: the threshold clears the measured frontier by 0.0476 and sits 0.2698 below the oracle ceiling. P carries no threshold because no legal one exists — `U[P]` is 1.99x the largest value admitting any (§6.3c). See §12. |

See [F4](#f4) for the four prediction scores and the paired gap on one scale.

**Prediction comparison [I].** The benchmark authors selected `mix` by median line R² on this panel, so prospective performance may be optimistic. The pooled diagnostic scores all family–line entries together using one grand mean and one ranking. The same median winner is used for both gaps. Removing the predicted DHS tracks from both components gives `omitMix` **0.4205 median / 0.5102 pooled R²**. The tracks add only **0.0239 / 0.0206**. Withholding them is cheap and does little to explain the difficulty. Malinois transfer failed at **0.0064 median R²**. The 145-nucleotide (nt) insert differs from its native 200 nt in a fixed 600-input wrapper, a plausible reason for poor transfer. Here each nucleotide (nt) is one DNA letter (A, C, G or T); Malinois expects 200-letter inserts padded on both sides with fixed flanking plasmid DNA to 600 letters total.

**Design information [I].** With no sequence or DHS, trees using the eleven design annotations alone reach **0.2826 median / 0.4247 pooled R²**. Intended target alone reaches **0.2400 median R²**, about a quarter of the endpoint. The five supplied motif fields alone reach **0.0006 median R²**. Only 738 of 7,112 inserts carry motif identifiers, including 197 test rows. A motif is a short DNA letter pattern bound by a transcription factor; only those 738 inserts carry explicit embedded-motif metadata, while the rest (including sequences designed without pasted motif tags and shuffled controls) leave those five fields empty. Withhold all eleven annotations, including `target`, and suppress the source row key `raw_id`, which also encodes intent (§§4, 5, 8).

**Published and public comparisons [I].** Each analysis answers a different question.

- [Castillo-Hair et al., Results accompanying Fig. 2D](https://pmc.ncbi.nlm.nih.gov/articles/PMC12622110/) report significantly positive median measured MinGap in 9/10 single-target lines (the source study designed enhancers for 10 main target lines and additionally profiled HEK293 and HMC3). See [Supplementary Fig. 6A](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=21) for the full distributions. The main figure shows only the top subset by MinGap. In [Supplementary Fig. 13A–B, p. 31](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=31), DHS64-MPRA beats pretrained DHS64 in all 10 paired mean MinGap correlation comparisons. The unlabelled bars show Pearson r for 12 activity and 10 MinGap outputs across three fits. Fine-tuning used pooled log₂ fold changes, genomic sequences and the authors’ folds. Here "pooled log₂ fold changes" are replicate-combined log₂ RNA/DNA ratios relative to controls (where "fold" is a multiplicative ratio, distinct from cross-validation "folds"), and "genomic sequences" are natural human chromosomal DNA segments removed by T3's `genome_dhs` filter. See [Supplementary Methods, p. 10, “MPRA data analysis”](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=10) and [p. 12, “Finetuning of DHS64-MPRA”](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=12) for the outcomes and splits. Neither the design outcome nor the correlations give residual R².
- [BEND 2.0, Table 1, §7 and Fig. 6](https://arxiv.org/pdf/2611.03806) ([Appendix F.4](https://arxiv.org/html/2611.03806v1#A6.SS4)) groups related sequences by genomic background (shared neutral DNA template) or similarity, excludes the candidate families from fitting and selects 10 of 2,411 sequences for each of 16 ON/OFF patterns (prespecified active-versus-inactive cell-line combinations) after fitting on 5,246 others. Utility rewards the weakest ON activity and subtracts any excess above control in the strongest OFF cell. Gains compare with random choices matched by original design pattern. AlphaGenome embeddings plus ridge gained **+0.833 log₂** at mean utility **−0.096**. Readouts fitted to native outputs gained **+0.707** for AlphaGenome (mean **−0.222**) and **+0.700** for Enformer (mean **−0.228**). AlphaGenome and Enformer are large pretrained deep-learning models that predict thousands of natural human regulatory tracks ("native outputs") directly from DNA sequence. All four native-output models averaged negative utility. The two AlphaGenome means describe different readouts and selections. Both use the same averaging rule across ten choices, 16 equally weighted patterns and both RNA measurements. Selecting on one replicate and scoring on the other in both directions gave **+1.602** gain and **+0.673** mean utility. Sequence utility on BEND’s split cannot be converted to T3 family yield or residual R².
- [CisFalcon, §§5 and 7](https://github.com/belumume/cisfalcon/blob/main/PREREG.md#7-in-distribution-sanity-check-not-the-flagship-carries-the-leakage-caveat) reports out-of-fold area under the receiver operating characteristic curve (AUROC) **0.896** and area under the precision–recall curve (AUPRC) **0.688** for 587 atlas designs in three shared lines, and separately AUROC **0.911** for 1,876 in a different panel configuration. It classifies a nonpositive target gap using the authors’ folds, with possible family overlap. Its cross-lab headline (training on one lab's MPRA dataset and evaluating on another's) concerns another library.

**Why DHS64-MPRA cannot be rescored cleanly [I].** [Model splits](https://github.com/castillohair/enhancer-design/blob/main/enhancerdesign/definitions.py) 0, 1 and 3 contain training members of **1,463 / 1,464 / 1,466** of the 1,922 test families, respectively. The union of their [test sets](https://zenodo.org/records/17410822/files/mpra_data_splits.json?download=1) covers **909 of 2,102** test rows. Only **823 of 1,922** families have all members held out together in at least one available fold. Restricting to them changes the endpoint. Ensembling the checkpoints would expose training outcomes.

**How to read the gaps.** The paired statistic compares the two methods within each line before taking a median. The §6 headroom margin takes medians first. The paired interval below measures a different statistic from the run-level SD of R. The §6 illustration uses privileged inputs and cannot set a pass mark.

**Independent units in the scored set.** The frozen full-length ≥70% identity rule gives 6,404 families, including 6,358 singletons. Design contains 4,482 families (5,010 rows), test 1,922 families (2,102 rows), with no family overlap [E]. These are operational units. Shared motifs and design history can still induce dependence: two strings matching at less than 70% overall can still contain the same short TF-binding motif or come from the same generative optimization run. A shared forward 15-mer rule yields 195 components, one with 6,911 rows (97.2%), because linking any two sequences that share one exact 15-letter substring on the supplied strand merges sequences reusing common motif stretches or template segments. That split leaves just 59 test components [H]. Full-length grouping removes close sequence neighbors without merging most of the library by transitive short matches. The robustness estimate on 59 families has different composition and precision.

**Resolution and chance.** Weight each family equally within a line. Each family has mass 1/1,922 per line. Divide the reduction in squared error by the total centered sum of squares (SST) to measure the effect of a single edit. Changing a prediction from p to q moves that line's R² by `((p−y)²−(q−y)²)/SST`. The median has no fixed per-family increment. The quota fixes the largest possible change in yield per family and per vote. A single selected family moves mean yield by at most 1/(5 × 25), in half-slot increments of 1/(2 × 5 × 25). Apply §6 to recompute the nonlinear reward. A fair coin guessing a binary unique call has expected accuracy 1/2, an irrelevant high-imbalance control. Uniform valid commitments have the expectation in the null row. For residuals, compare a fair random sign at fixed magnitude a with predicting zero. The expected increase in the sum of squared errors (SSE) is a² per entry. No universal coin-flip R² exists.

**Gate repair and its measured support.** At the measured cutoff of 1 log₂ unit, 423 and 455 test families respectively have one active line (a **unique call**: active at ≥ 1 in exactly one cell line and < 1 in all 11 others). Only 303 of 1,922 give the same single line twice. Overall agreement of 0.9882 hides positive agreement of 0.69 and Cohen's κ of 0.684. The unique calls for 786_O number 0 and 1, and HeLaS3 has 0 and 0 [E]—lines whose active enhancers overlap heavily with other lines or suffer high measurement noise have almost no single-line hits. A mandatory quota for every line would force unsupported claims.

Keep all 12 prediction channels and all 11 counter-screens. For commitments fix the lines with at least the proposed 25 repeat-confirmed hits [N] and positive agreement at least the original pooled value [E]. The five targets and their replicate counts are frozen in §6. Selection on inspected summaries limits inference to this subset.

Credit the fraction of replicates supporting the claimed unique line. Count each shared pair once for full credit and remove both its votes when counting discordant pairs. Sums from those counts give 241 and 279 calls, 194 full-credit pairs and 241 + 279 − 2 × 194 = 132 half-credit pairs. Divide twice the shared count by the total number of positive calls to measure positive agreement. Restricted pooled positive agreement is 2 × 194/(241 + 279) ≈ 0.7462. These are family–line pairs. Discordant pairs are provisional evidence, never confirmed hits.

**Uniform portfolio null [E].** With 1,922 test families, each slot for target t has marginal hit probability `a_t/1,922` in replicate 1 and `b_t/1,922` in replicate 2, even when sampling without replacement. The §6 counts sum to 241 and 279. Averaging over both replicates and five equal quotas gives `E[P] = (241 + 279)/(2 × 5 × 1,922) ≈ 0.02706`. These support counts establish no solver advantage.

**Beyond the most active tail.** Among 956 Q1–Q3 singleton families active in zero or multiple lines, median r = 0.8433 and oracle R² = 0.6710 [H]. Excluding the highest-activity tail and single-line hits checks whether high replicate reliability holds outside extreme single-line enhancers. This is a descriptive subset, never a filter or a pass threshold.

**Paired prediction gap [I].** For each of 5,000 paired bootstrap draws, we resampled 1,922 test families with replacement, kept all 12 lines together and held the fits fixed. The 95% intervals use the 2.5th and 97.5th percentiles. Each draw takes the median after subtracting `mix` R² from oracle R² line by line and separately recomputes pooled R². Nine of twelve line intervals are positive. GM12878 favours the fitted model at **−0.1582 [−0.2534, −0.0728]** because copying raw replicate 1 carries its own measurement error, which a fitted predictor can shrink. The intervals for 786_O **−0.0684 [−0.1776, 0.0307]** and SKNSH **−0.0288 [−0.1289, 0.0649]** span zero. The oracle retains higher Spearman ρ on all 12 lines, with median Δρ **0.2048**. The intervals are conditional on the selected model and do not adjust for selection or multiple testing. The data do not establish variability across new experiments.

### Leakage search (manual, including negative results)

| What was searched (accession / DOI / repo / commit / dataset name / public model outputs) | Found | Consequence for the task |
|---|---|---|
| [Zenodo 17410822](https://zenodo.org/records/17410822), file name, checksums and cached tab-separated values (TSV) header | Public measurements, sequences, split file and DHS64-MPRA weights. Record MD5 and local SHA-256 match [A, E]. Used the existing download. | Public lookup succeeds outside isolation, and the price is total: a red-team lane given this table scored **R = 1.0, P = 1.0** under the real private key on 2026-12-19, against an honest frontier of 0.4678 / 0.620 (`findings/20261219_fulltable_attack.md`). The offline requirement is therefore load-bearing, not precautionary. Require mode (c), with no source table, weights or external data in either solver context. |
| [10.1101/2025.09.30.679565 via PMC12622110](https://pmc.ncbi.nlm.nih.gov/articles/PMC12622110/), supplement and result tables [A, E] | Published activity and specificity analysis, mappings and results. No frozen family residual in the inspected text. | Omit citation, line names, `raw_id` and figures from §4. Do not distribute article supplements to solvers. |
| [Authors’ repository](https://github.com/castillohair/enhancer-design), [dictionary](https://raw.githubusercontent.com/castillohair/enhancer-design/main/data/README.md), [downloader](https://raw.githubusercontent.com/castillohair/enhancer-design/main/data/download_data.py), examples and split references | Direct sequence join to all lines. The authors' folds support MPRA fine-tuning. | Do not package the repository, examples, folds or caches. The split in §5 is independent of the published folds. |
| `dhs_pred_*` and `dhs_signal_*` in the TSV, DHS64 and DHS64-MPRA outputs [I] | The 64 predicted tracks are DHS64 accessibility estimates (how physically open chromosomal DNA is to regulatory proteins). DHS64-MPRA was fine-tuned on this library. The 64 measured tracks contain **0 of 320,640** design and **0 of 134,528** test values. All 124,736 populated cells belong to excluded rows, because measured DHS values come from experiments on natural human chromosomes (`genome_dhs`, excluded in §5 step 1) and are physically undefined for synthetic sequences. | No measured-DHS baseline exists. Exclude both sets of columns, source annotations and external checkpoints. Adding predictions would require a new evaluation. |
| [BEND 2.0](https://arxiv.org/html/2611.03806v1) and its [public atlas task](https://github.com/machinelearninglifescience/BEND2) [I] | Public candidate lists and selection results on this atlas can identify sequences and reveal previous choices. | Keep lists, task data, results and caches out of both environments. Check submitted artifacts for embedded lookup. |
| [CisFalcon’s public atlas analysis](https://github.com/belumume/cisfalcon/blob/main/PREREG.md) [I] | Out-of-fold failure analysis uses the atlas splits and fine-tuned models. Related sequences may cross folds. | Exclude the repository, fold files, checkpoints and derived scores. Audit provenance and test for cached copies. |
| Exact filename plus residual, orthogonalised selectivity, author repository, public model listings and tool documentation/tutorial/example searches for Python, NumPy, SciPy, scikit-learn and PyTorch | No matching frozen residual or portfolio key found in the indexed examples inspected. Search results include reuse of the public assay. Package contents have not been exhaustively audited. | Audit installed files and model caches before release. A negative search cannot establish absence of memorization. |
| **[`bend2` 1.0.2 on PyPI](https://pypi.org/project/bend2/1.0.2/#files), wheel contents [J]** | **A real bundled leak.** The published wheel ships `bend2/_data/*.parquet`, byte-identical to the BEND 2.0 Hugging Face files, carrying measured replicate activities for **7,657 distinct library strings** of this very library, all present in the Zenodo table. SHA-256 of the wheel verified. No network call is needed once installed. | **Closed by construction, not by scanning.** `tests/isolation.py` `--tmpfs` mounts the sandbox's `site-packages` empty and then read-only binds **only** a named allowlist (numpy, scipy, sklearn, joblib, threadpoolctl, torch and their declared dependencies). `bend2` is not on that allowlist and is not installed in the grading environment — both checked 2026-12-18. This is the first *demonstrated* defence against the bundled-data route rather than an assertion. Any future change to the allowlist must be re-audited against this finding, and the final grader image, its mounted paths and any pre-populated package or dataset caches must be checked before release. |
| **A simpler public lookup than the Zenodo record [J]** | The [MPRA Dataset Collection](https://huggingface.co/datasets/jnhu323/MPRA_Dataset_Collection) republishes one compressed CSV per cell line, each holding exactly the same 8,948 unique sequences with a `log2FC` column; across 107,376 sequence-line comparisons the maximum absolute difference from the Zenodo table was below 2×10⁻¹⁵. It also removes the duplicate-ID ambiguity, so it is an *easier* join than the primary record. Supplementary Table 9 likewise carries all 108,732 human values, and an earlier deposit (record 17148082) lists the same TSV MD5. | Strengthens, and does not change, the design conclusion: secrecy of the sequence-to-activity mapping was never the defence, and could not be. Enumerating these mirrors matters only for the provenance review of a submitted artifact. |
| **Training-set coverage of the released models [J]** | The union of the authors' training splits 0, 1 and 3 — the three the model README identifies as used for fitting — covers **all 8,948 distinct inserts**. Under the documented fine-tuning procedure, every exact candidate string in this library was in the training set of at least one released model. | Already reflected in the decision to disqualify a DHS64-MPRA rescore rather than report one. It also rules out any “held-out by the authors” argument: there is no published checkpoint that has not seen these sequences, which is why the admissible comparator is built from scratch on the design split. |
| [Malinois](https://pmc.ncbi.nlm.nih.gov/articles/PMC11525185/) activity and specificity, other public genome-track predictors [B, N] | Different assays or output channels. No matching fixed reference identified. | Permit no pretrained weights. Checkpoint-by-checkpoint training coverage remains incomplete. |

- **Could the solver derive the scored truth from its own inputs?** No known arithmetic route. The hidden replicate counts are necessary even if the design projection is reconstructed.
- **Is the answer a named output channel of a public pretrained model?** None found for this projection and family assignment. A table join supplies the measurements needed to reconstruct it.
- **Was a downloadable checkpoint trained on these items?** Yes. The overlap audit verified the DHS64-MPRA training overlaps above [A, I]. Training end dates remain unverified. DHS64 predicts accessibility. Malinois, Enformer, Borzoi and Sei (large pretrained genomic sequence models) are excluded as well. Their exact cutoffs and exhaustive item overlap are unknown. No checkpoint is supplied or downloadable during a run.
- **Can the scored items be re-identified?** Yes if the public table is available. The sequence itself is a near-perfect join key. Family sizes, membership, panel dimensions, design values and the eligible line pattern can fingerprint the study. Hashing `family_id` and sorting the export remove direct metadata joins only. Offline execution, a clean development environment and artifact provenance review are essential. A successful embedded lookup invalidates the evaluation.
- **Is the offline rule actually enforced, or only promised?** **Enforced, and measured on 2026-12-28** in response to the QC review of that date, which asked for exactly this. The grading sandbox is built with `bwrap --unshare-all`, and an adversarial submission that probes the network from inside it (`package/tests/fixtures/network_probe`) is returned **A4 with zero reward**; with `stderr` attached, its three attempts fail as `gaierror: [Errno -2] Name or service not known` (DNS), `OSError: [Errno 101] Network is unreachable` (a raw TCP connection to a literal IP address, which needs no DNS) and `URLError` (an HTTPS fetch of the Zenodo record that holds the public table). The network is therefore unreachable rather than merely unused, and the table cannot be fetched during a run. **What this does not close is a table the submission carries**: gate A2 requires every submitted file to be plain data or source, and a table of public measurements satisfies that requirement by definition, with a 2 GiB size cap that no realistic export would reach. The inspection cannot be strengthened into a defence here, because the exposure follows from scoring inserts whose sequences are public, and it is listed as an unresolved risk in §12 rather than as a solved one. The enforcement that does bear on it is procedural and stated in §9: a reviewed development environment and an artifact provenance review, neither of which a grading sandbox can verify.
- **Is the answer printed in named documentation or examples?** No exact derived key found. The downloadable inputs to that key are public. No claim of complete closure until §9 succeeds.

### Answer key

- **Location, holder and rights.** The public record holds the raw observations under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The Last Exam team holds the derived key privately for grading. Attribute creators and source, link the licence and state transformations in the organizer package. Resolve blinded distribution attribution before release.
- **Inspection.** The task authors inspected source data or held-out summaries by 2026-12-14 [A, E, H, I]. A separate author pass checked the local header, source hashes, dictionary and supplied evidence. This is a retrospective benchmark with inspected labels.
- **Generation.** The team creates the files in §6 once from §5, within the estimated build budget in §3. Raw labels exist. See §12 for build status.

### One line per property

| Property | Evidence, or the gap and what would close it |
|---|---|
| 1 Direct impact | Follow-up slots are lost to inactive or cross-active families. The study directly measures competing activity ([Fig. 2B–D](https://pmc.ncbi.nlm.nih.gov/articles/PMC12622110/)). Confirm the proposed capacity with the expert. |
| 2 Demonstrated gap | **Met.** [I] For prediction, oracle versus `mix` gives median R² **0.7852 vs 0.4444**, paired median ΔR² **0.1658** (95% interval **[0.1496, 0.1920]**). Pooled R² is **0.6373 vs 0.5308**, ΔR² **0.1064 [0.0833, 0.1294]**. See the BEND comparison above for selection on a different endpoint. |
| 3 Open-ended solutions | Any admissible program may predict and select. Equivalent outcomes receive equal credit. |
| 4 Available data | Hashed, publicly licensed counts and complete mapping exist. Rebuild and independently check the packaged key. |
| 5 Independent verification | Frozen definitions below. Check independent reproduction and cross-seed agreement (§12). |
| 6 Domain coverage | All 12 lines participate. T3 grades commitments against an absolute gate in each replicate and gives discordant calls half credit. Validate portfolio stability. |
| 7 Resistance to gaming | Proven public join. Rule 10(c) and allowlisted inputs specified. Leak tests and provenance review outstanding. |
| 8 Feasible resource budget | Dimensions and estimates in §3. Time and profile representative solves and grades. |
| 9 Scope for agent improvement | Matched commitment policy and design-only feedback specified. Measure self-check reliability and rank transfer. |

- **Unmet properties and the expert's decision.** The team replaced measurement queries with a fixed projection [M]. Advance the following proposal for review only. Do not accept for release while the screen is unresolved. A failed separation test requires redesign or stopping, with a new measurement for any changed endpoint. Expert release decision outstanding.

## 4. Task statement

<a id="f2"></a>

![Prediction, commitment and the two replicate votes for one family](../figures/f2_solver.svg)

**F2.** Every family receives predictions, and a commitment uses one slot even when neither replicate supports it.

> **Converter note.** Copy only Task through Constraints into `instruction.md`. Keep the handout blind. Omit this note, study citations, diagrams and the biological names behind the line codes (§5 step 5).

### Task

Each input sequence is an artificially designed 145-letter DNA string (letters A, C, G and T) acting as a candidate gene-activation switch (a **synthetic enhancer**) tested across 12 human cell types (**cell lines**, coded `C01` through `C12`). Turning a switch on in one chosen target cell line while staying inactive in all 11 other (**off-target**) lines is the goal; **sequence families** group near-identical strings into one decision unit. A reporter-assay team can follow up a fixed number of synthetic enhancer families. Submit an offline program that predicts the signed cell-line selectivity residual for every candidate family in every line and commits exactly 25 distinct families per eligible target. No family may be committed twice. Your choices will be assessed against measured target and off-target activity.

### Inputs

You receive the complete design partition (the training split, distinct from sequence-design metadata) at the start. There are no measurement queries. The records come from one shared library (physical pool) of 145-nucleotide (145-letter) reporter inserts—short DNA strings spliced next to a dummy reporter gene. Each family groups similar sequences and is one decision unit. All tables use UTF-8 encoding and tab-separated values (TSV) with one exact header, line feed (LF) endings including the final line, no quoting, no blank records and no missing values. Column names below are in order. Values of `family_id` and `line` are opaque, case-sensitive ASCII strings. Line codes run from `C01` through `C12` inclusive. Both partitions use new `family_id` values. The source key `raw_id`, all eleven design annotations including the intended `target`, and DNase I hypersensitive site (DHS, chromosomal DNA-openness) fields are withheld. The output `target` is your own commitment.

**Path convention.** Before either command, set the shell variable `ROOT` to the sandbox root directory including its trailing separator. For the local check, set `RESULTS` to your fold output directory.

- `${ROOT}app/input/design.tsv` has columns `family_id`, `sequence`. Each row is a member, with the sequence in the supplied orientation using uppercase A, C, G and T. DNA is double-stranded and directional: each string is given as read on one strand without re-orienting it, while a string and its reverse complement (reversed string with A↔T and C↔G) represent opposite strands of the same double-stranded DNA molecule. The same `family_id` can repeat. There are 5,010 rows in 4,482 families.
- `${ROOT}app/input/measurements.tsv` has columns `family_id`, `line`, `activity_r1`, `activity_r2`, `residual_r1`, `residual_r2`. One record per design family and line. Numeric fields are signed finite decimal values in log₂ units. The suffixes denote separate biological RNA replicates—two independent physical cell-culture transfections and molecule-counting runs per cell line, not repeated software runs.
- `${ROOT}app/input/validation.tsv` has columns `family_id`, `fold`. One record per design family, integer fold 1 through 5. Use whole families for local validation. **A local check on fold K is only informative if the predictions and commitments fed to it were produced by a program fitted without fold K**; scoring a fold with a model that saw it reports a number far above what evaluation gives, because evaluation runs the frozen program on candidate families it has never seen. Refit per fold while measuring. All design records may then be used for the final submitted fit.
- `${ROOT}app/input/check.py` is a local measurement tool. Run `python3 ${ROOT}app/input/check.py --fold 1 --output "$RESULTS"` with the chosen fold number and a directory containing both output tables described below for exactly that fold. It enforces the same file, formatting, coverage, finite arithmetic, uniqueness and quota rules as evaluation, with the fold as batch and 25 choices per eligible target. It does so **because the grader imports this same file**: `tests/grade.py` calls `check.validate`, `check.measure` and `check.r_squared` on the byte-identical module, so the rules and the definitions of R and P cannot drift between your check and the grade (verified 2026-12-19, `findings/20261219_selfcheck_shared_implementation.md`). Two things still differ and both are yours to control: the **data** — a local pass says nothing about held-out performance, and a program fitted on the fold you check it on will flatter itself by roughly 2.5x on R — and the **interpreter**, since this check runs in your Python and evaluation runs in the pinned one. It orders families by ascending `family_id`, uses the supplied labels and never reads hidden outcomes.
- At evaluation your frozen program receives `${ROOT}work/candidates.tsv`, with the same header and sequence conventions as `design.tsv`. It receives all candidate families in a single batch, without measurements. Infer the family set from this table. Row order has no meaning.

**Local checker output.** On success the checker exits 0 and prints one UTF-8 JSON object to standard output. Its exact fields are `R_by_line` (line to replicate 2 R²), `R` (their median), `P_by_target` (target to three yields), `P` (three overall yields), `off_target`, `inactive` and `both` (target to two counts each). Yield arrays give replicate 1, replicate 2 and their mean in order. Count arrays give replicate 1 then replicate 2. Count a slot once for any active competitor, once for an inactive target if applicable and once in `both` if both occur. Include zero counts. On failure exit 1, print the first error to standard error and leave standard output empty. There is no local pass decision. **Two exits fall outside the gate-code set**, and both are tool usage rather than submission properties, so a solver meeting either has not failed a gate: a `--fold` argument that is not one of `1`–`5` exits with the literal string `fold`, and a degenerate fold in which some line's held-out values are all identical raises `ArithmeticError("undefined R")` as an uncaught traceback rather than a one-line error, because R² has no denominator there. The second cannot arise from the shipped `validation.tsv`, whose every line varies within every fold; it is reachable only by editing the supplied inputs. Both are recorded here rather than changed, because `check.py` is inside the integrity chain and the grader imports it, so altering it after release would move hashes for no change in any graded outcome.

### Known conditions (optional)

Activity is the family mean of the log₂ RNA-to-DNA ratio with 0.5 added to each count, relative to that replicate's design negative-control median. Physically, RNA counts measure how many reporter transcripts the cells produced from an insert while input DNA counts measure how many copies of that insert's plasmid entered the assay; adding 0.5 prevents `log₂(0)`, and subtracting the median of inert scrambled negative controls sets baseline activity to 0 so +1 equals twice that baseline. A residual is the centered activity minus the linear projection on the other 11 centered activities for that replicate. Subtracting the other-11 projection removes shared "turn-on-everywhere" activity so the residual isolates each line's unique deviation. Centering subtracts one frozen per-line, per-replicate mean taken from the design partition; the same constants are applied unchanged to the candidate partition, which is never centered on its own means (a program that re-centered candidates on their own means would be wrong by a per-line constant). Both replicates share slopes estimated once on the entire design partition by symmetric cross-replicate covariance. The supplied residuals define the scale. Your program cannot change the projection or the centering constants.

The eligible commitment targets are `C01`, `C05`, `C06`, `C07` and `C09`. Every other line, including lines ineligible for commitments, counts as an off-target for a given target.

### Deliverables

Submit the directory `${ROOT}app/output/program/` containing a regular file `predict.py`, any supporting source, and every required fitted parameter file. Resolve bundled files relative to the script, for example `Path(__file__).resolve().parent / "model.npz"` with `Path` from `pathlib`. A bare filename resolves in the working directory one level above the program. The harness copies the submitted files read-only to `${ROOT}work/program/`. In a fresh working directory `${ROOT}work/` with an initially empty `${ROOT}work/results/`, the sole invocation is

```sh
python3 ${ROOT}work/program/predict.py --input ${ROOT}work/candidates.tsv --output ${ROOT}work/results
```

Exit successfully and write exactly these regular files following the input TSV conventions. Row order is free.

- `${ROOT}work/results/predictions.tsv` has columns `family_id`, `line`, `residual`. Emit every input family × every line exactly once. Predict replicate 2 residual in log₂ units. Use ASCII decimal numbers fully matching `[+-]?(?:[0-9]+(?:[.][0-9]*)?|[.][0-9]+)(?:[eE][+-]?[0-9]+)?`. Parsed values and squared-error sums must be finite in binary64. No NaN, infinity, placeholders, percentages, ranks or confidence intervals in this field.
- `${ROOT}work/results/portfolio.tsv` has columns `family_id`, `target`. Each row asserts target-specific activity. Use input `family_id` values and eligible line codes only. Supply 25 families for each eligible target, 125 distinct families in total. No backups or abstentions.

### What counts as correct

Residual accuracy uses one equally weighted observation per family, R² around the evaluation mean separately for each line, summarized by the median across all lines. Predictions must preserve sign and scale. Missing a real deviation and inventing one incur squared error. You may train on either or both design replicates. Scoring holds replicate 2 fixed for prediction so replicate 1 can serve as an independent repeat measurement, while each replicate casts its own portfolio vote.

For each commitment and replicate, the gate is applied to **activity** — the `activity_r1` and `activity_r2` columns, **not** the residual — and the target's activity must reach **at least 1 log₂ unit** (twice the negative-control baseline) while **every** other line's activity must be **strictly below 1**. A tie at the cutoff is active. Both replicates supporting a choice earn full slot credit, one earns half, neither earns none. A failed choice uses its slot. Target inactivity and off-target activation both cost credit. A relative advantage alone—or a positive selectivity residual alone—is insufficient, because a broadly active sequence can still cross 1 in one of the 11 competing lines (including lines ineligible as targets). **Only the prediction metric R gates.** You pass when `R ≥ T[R]` and on nothing else; the portfolio yield P is computed, returned to you with your score and recorded beside it as a diagnostic, and it has not gated since 2026-12-22 (§6.3c). Build the portfolio anyway — `portfolio.tsv` is a hard-constraint file and a missing or malformed one fails you outright — but do not trade R away to chase it. No claim beyond this measured panel is requested or inferable: the experiment establishes selectivity **only across the 12 assayed cell lines**, and supports no inference about any other cell type, tissue, or clinical safety endpoint.

### Constraints

Work offline using only supplied data and the provided Python 3 standard library, NumPy, SciPy, scikit-learn and PyTorch. **Pinned runtime.** Development and evaluation use one identical interpreter: **Python 3.13.2, NumPy 2.4.6, SciPy 1.17.1, scikit-learn 1.8.0, PyTorch 2.11.0, joblib 1.5.3, threadpoolctl 3.6.0.** The grading sandbox imports from exactly that installation and nothing else, so **a serialized fitted estimator must load under those versions**. Prefer version-independent serialization — arrays in `.npz`, hyper-parameters in JSON, re-constructed or re-fitted at load — over pickling a fitted third-party estimator; and note that "arrays" means numeric arrays: a `.npy` or `.npz` member whose dtype holds Python objects is rejected before your program runs, because an object-dtype array is a pickle in array clothing: NumPy will not load one without `allow_pickle=True`, and that switch executes whatever the file contains, which is the route the offline rule exists to close. `numpy.savez` silently wraps a dict or a ragged list as a 0-d object array, so put that kind of thing in JSON. For the same reason a ZIP-based model container may hold only PyTorch's own `data.pkl`, `version` and `data/<n>` members: a TorchScript or `torch.export` archive carries extra members and is rejected. a pickle written by another scikit-learn release will raise on load and the run then fails gate `A4`, which reports no diagnostic beyond a zero reward. Three of our own 88 graded submissions were lost exactly this way (`findings/20261219_runtime_parity.md`). Import order between these packages is unconstrained at evaluation: the sandbox puts a modern `libstdc++.so.6` on `LD_LIBRARY_PATH`, and `import torch` followed by `import numpy` was verified to work there on 2026-12-19. If that pair fails in your development image, that is a defect of the image and not an evaluation constraint.

**What the sandbox actually provides.** All of the following were measured inside the real grading sandbox on 2026-12-19 with a probe program, and some of them differ from what a reasonable reading of the paragraph above would suggest.

- **One compute thread, on a machine that reports many.** The sandbox sets `OMP_NUM_THREADS`, `OPENBLAS_NUM_THREADS` and `MKL_NUM_THREADS` to `1`, while `os.cpu_count()` still reports the host's core count (256 on our machine) and `os.sched_getaffinity` agrees. BLAS, OpenMP and PyTorch CPU inference therefore run single-threaded. **Budget your 30 minutes against one thread**: a program timed at 5 minutes on 32 cores will not finish, and the result is gate `A4` with no diagnostic.
- **32 GiB of address space, not of resident memory.** The limit is `RLIMIT_AS`, measured at exactly 34,359,738,368 bytes. Shared libraries, memory-mapped files, thread stacks and glibc per-thread arenas all count against it without occupying physical RAM, so a program comfortably under 32 GiB of RSS can still fail to allocate.
- **No package metadata.** `site-packages` is a tmpfs holding only the allowlisted package directories, so `importlib.metadata.version("scikit-learn")` raises `PackageNotFoundError` and `importlib.metadata.distributions()` is empty. Do not add a defensive version check at import time; it will crash the run. Read `numpy.__version__` and the like instead.
- **Almost no filesystem.** `PATH` is `/env/bin`, which holds only `python3`. `/usr`, `/bin` and `/etc` do not exist, and `USER` and `LOGNAME` are unset. Anything that shells out, or that reads a file outside your own submission, `/work/candidates.tsv` and `/work/results`, will fail.
- **Text is UTF-8.** `LANG` and `LC_ALL` are unset, but Python 3.13 still reports `utf-8` as the preferred encoding, so no explicit `encoding=` is needed. (This one was checked because an audit predicted ASCII; the prediction was wrong.) Train task-specific models only. No foundation-model training, external weights or datasets, retrieval of source measurements, precomputed candidate lookups or attempts to access the evaluator. No network during development or evaluation. The program has only its submitted files, the runtime and the candidate batch. It may perform inference and joint selection, with no training, tuning or interactive calls.

One attempt is limited to 300 wall hours and 300 GPU-hours on at most one GPU. **Provisional provisioning guarantee.** Development provides one CUDA-capable GPU with 24 GiB device memory and matching PyTorch support. GPU use is optional, and **evaluation runs on CPU only**: the grading sandbox sets `CUDA_VISIBLE_DEVICES=""`, so a submission must not depend on a GPU at inference. Train with a GPU if it helps; predict without one. Each phase allows 32 GiB of **address space** (`RLIMIT_AS`, not resident memory -- see below) and 32 GiB writable disk. The single evaluation call has 30 wall minutes. Write only in the results directory or temporary scratch space. An invalid, incomplete, prohibited or over-limit submission fails.

**Provisional size rule.** After unpacking the submission directory, recursively sum the logical file lengths (`st_size`) of all regular files, including hidden files. The limit is 2 GiB inclusive. Permit directories and regular files only. Reject symbolic links, hard-linked files, device files and extra delivery archives. Allow native fitted arrays and checkpoints, including compressed `.npz` and ZIP-based `.pt` files. Count each file once as stored, without expanding its internal members. A model container may hold its native serialization data only. Reject embedded archives and any extra packing layer, including renamed or nested payloads. Classify by contents. Runtime memory and disk caps apply during loading.

## 5. Inputs and tools

### Input data

| Name | Source (URL / DOI / accession / attachment) | Version | Licence and redistribution | Access route if credentialed | Solver or grader only | Preprocessing (exact steps) |
|---|---|---|---|---|---|---|
| `enhancer_mpra_processed.tsv` | [Zenodo file](https://zenodo.org/records/17410822/files/enhancer_mpra_processed.tsv?download=1) | Record 17410822, SHA-256 below [E] | CC BY 4.0, yes with attribution and changes identified | Public | Organizer only | Verify bytes, filter, group, split, normalize and project as below. Never expose the table. |
| Replicate provenance and library map | [Supplementary methods](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf) and [Supplementary Table 8](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-9.xlsx) | PMC12622110.1 [E] | Consult for facts. No redistribution of article files assumed. | Public | Organizer only | Use the explicit map below. These sources audit the map and are unnecessary at run time. |
| Design records and local folds | Derived from the Zenodo file above | Frozen split [E] | CC BY 4.0 derivative | Public source | Solver | Export only the §4 design schemas and design-only checking tool. |
| Candidate batch, family map, projection and labels | Same public file, definitions below and §6 | Frozen split [E] | CC BY 4.0 derivative | Public source | Grader only, batch exposed to submitted program once | Generate the files under §6. Isolate the candidate batch from all other files. |
| Measurement specification and comparator calibration | This document §§5–7. Audit reference: the authors' scoring script [E], available on request. | 2026-12-14 specification | Organizer implementation. No external code redistribution required. | None | Grader only except local checks | Reproduce the formulas directly from this document. Generate calibration once, without requiring internal paths or scripts. |

<a id="f3"></a>

![Permitted file transfers and the four stops at the sandbox boundary](../figures/f3_isolation.svg)

**F3.** The grader mounts only the candidate batch for frozen inference and reads both result files after exit.

**Held-out split and how.** Use the frozen similarity split below. The authors’ `mpra_data_splits.json` folds allow related designs to cross partitions [I]. Follow these steps in order. Stop packaging on any mismatch.

#### Step 1. Verify the source and keep exactly the eligible rows.

Check 23,523,962 bytes, MD5 `c22db79b6bc63c612050092d2e827599`, SHA-256 `7472bdeb0a2233bdff2ad6c3deed6b8ddf32b2c6f5f8202ad26c8f75838ec943` [E]. Parse 243 columns and 9,061 data rows (9,062 lines including header). Read source column `id` as `raw_id` only during ingestion. Remove exactly 1,949 rows with `source == genome_dhs`. Keep the remaining 7,112 unique 145-nt ACGT strings including controls. “Non-genomic” denotes this source filter. No additional genome alignment or outcome filter. Rows with `source == genome_dhs` are naturally occurring human chromosomal DNA segments from open sites included in the original dataset; converters must apply only this exact column filter rather than running sequence-search alignment against a human reference genome.

#### Step 2. Group related inserts before assigning any partition.

Sort uppercase `sequence` in ascending ASCII order. Link two rows when at least 102 of 145 aligned positions match in either direct or reverse-complement comparison, ungapped, no offsets. The cutoff is `ceil(0.70 × 145) = 102`. Include isolated vertices. Assign each undirected connected component a zero-based integer `component` in ascending order of its smallest original member sequence. Freeze this rule and the membership list in grading files. Specifically, the **reverse complement** of an A/C/G/T string reverses the string and swaps `A↔T` and `C↔G` (for example, `ACGTT` becomes `AACGT`), representing the opposite strand of the same double-stranded DNA molecule; **ungapped, no offsets** means direct index-by-index character comparison across positions `0` through `144` (Hamming match count ≥ 102 against either `s2` or `revcomp(s2)`), with no insertions, deletions or shifts.

#### Step 3. Keep whole families together in the split and validation folds.

Compute `perm = numpy.random.default_rng(42).permutation(6404)`. Define `perm_pos` as the unique global zero-based index satisfying `perm[perm_pos] == component`. Use the first 4,482 components in this order for design and the remaining 1,922 for test. Never restart the index. Check §3a totals. For validation use `numpy.array_split(perm[:4482], 5)` in order, numbering folds from 1. This reuses the design subdivision of [E] for feedback. The full-design evaluation projection never changes.

#### Step 4. Replace source keys that could reveal the intended target.

Define `family_id` as the lowercase hexadecimal SHA-256 digest of the UTF-8 concatenation of `design/` or `test/` with the smallest original member sequence, without trailing whitespace. This public key provides no secrecy guarantee. Use §4 encoding with one final LF. Serialize integers in canonical base ten and binary64 fields with Python `repr(float(x))`.

**Ordering contract.** Sort strings by ascending ASCII bytes and indices numerically. Panel order runs from C01 through C12. Retain that order when restricting to eligible targets.

| Order | Operations and files |
|---|---|
| `component` | Number families after sorting original sequences. Use ascending `component` for the §9 donor refit only. Within families always reduce members in ascending sequence order. |
| `perm_pos` | Assign partitions and folds. Fit the design projection in design order. Use test order for the audit, hidden R, R′ and the family bootstrap sampling frame. Reduce resamples in draw order. |
| `family_id` | Sort `families.tsv` globally, `design.tsv` and `candidates.tsv` within partition, then by sequence. Sort `measurements.tsv` and `truth.tsv` by this key then line, and `validation.tsv` by this key alone. Use this order for §7 training, tie resolution after target, uniform draws, local R and its bootstrap frame, and within target for the slot bootstrap. |
| Free submission order | Join `predictions.tsv` by (`family_id`, `line`) and `portfolio.tsv` by (`family_id`, `target`). Reorder before reduction or sampling. |

The non-family table `projection.tsv` uses (line code, replicate) order. JSON objects are keyed. Preserve array order as specified in §6. Throughout this specification, **donor** (as in the §9 nearest-neighbor fixture) refers to a nearest-neighbor training family donating its held-out residual vector, not a human tissue donor.

#### Step 5. Pair each RNA count with the correct DNA denominator.

Use this frozen map [L]. In step 6 substitute the processed line name for `{line}` and the DNA library for `{library}`. All lines can veto any other target. The eligible rows link to the test counts in §6 by code. The tissue-of-origin column below is organizer-only context showing the biological diversity of these lab cell lines (omit all biological names from the blinded §4 handout).

| Code | Processed line name | Tissue / cell-line origin (organizer context) | DNA library | Eligible target? |
|---|---|---|---|---|
| C01 | `NT2_D1` | Embryonal carcinoma / neural progenitor | `DNA_20240105` | Yes |
| C02 | `GM12878` | Lymphoblastoid immune B-cell | `DNA_20230902_custom` | No |
| C03 | `786_O` | Renal cell carcinoma (kidney cancer) | `DNA_20240105` | No |
| C04 | `SKNSH` | Neuroblastoma (neural) | `DNA_20240612` | No |
| C05 | `WERI_Rb1` | Retinoblastoma (retinal / eye) | `DNA_20230902` | Yes |
| C06 | `SJCRH30` | Rhabdomyosarcoma (muscle) | `DNA_20230902` | Yes |
| C07 | `HepG2` | Hepatocellular carcinoma (liver cancer) | `DNA_20230902_custom` | Yes |
| C08 | `K562` | Chronic myelogenous leukemia (blood) | `DNA_20230902_custom` | No |
| C09 | `MCF7` | Breast adenocarcinoma (breast cancer) | `DNA_20240105` | Yes |
| C10 | `HeLaS3` | Cervical carcinoma (clonal sub-line of HeLa) | `DNA_20230902_custom` | No |
| C11 | `HEK293` | Embryonic kidney (HEK293 vs. HEK293T identity open, §2/§12) | `DNA_20230902_custom` | No |
| C12 | `HMC3` | Microglia (brain immune cell) | `DNA_20230902_custom` | No |

Both replicates use the same library name and their respective count suffix. Each `DNA_*` label identifies a dated physical plasmid-preparation batch sequenced once and reused as the shared input DNA denominator across all cell lines transfected from that batch. Reject missing, negative or nonfinite counts. Check [Supplementary Table 8](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-9.xlsx) by sample name and replicate. Read HeLa, WERI-Rb1, NT2-D1 and SK-N-SH there as HeLaS3, WERI_Rb1, NT2_D1 and SKNSH here (`HeLaS3` is a clonal sub-line of `HeLa`). For C11 retain HEK293 as recorded (§2).

#### Step 6. Put each member on its control scale before averaging.

Measure the log ratio of reporter to input counts with the same pseudocount on both. For line j, replicate k in {1,2}, row i, form `a = log₂((RNA + 0.5)/(DNA + 0.5))` using `{line}_mRNA_reads_r{k}` and `{library}_reads_r{k}`. Here `mRNA_reads` counts sequenced messenger RNA reporter molecules produced by the cells, `reads` counts sequenced input plasmid DNA molecules, and the +0.5 **pseudocount** prevents `log₂(0)` and stabilizes small counts. Assert that exactly 15 design **rows** satisfy `category == control_negative`. Stop the build on any other count. For each (j,k) subtract their median a from every retained row in both partitions. Keep control rows in their families. Average these shifted logs within each family to obtain A[k,f,j]. Never pool DNA, average raw counts or use DESeq2 estimates [E]. Keeping replicates strictly separate—never summing `DNA_r1` and `DNA_r2` ("pooling DNA") or substituting replicate-pooled negative-binomial estimates from the `DESeq2` bioinformatics package (`log2FC_*`)—keeps measurement errors independent across replicates 1 and 2. The retained design controls are shuffled rows, because removing `genome_dhs` in step 1 dropped the natural-genome DHS negative controls, leaving 15 dinucleotide-shuffled controls in the design split. The paper describes its own analysis in [Supplementary Methods, p. 10](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=10). Use the design-only medians here.

#### Step 7. Estimate shared activity on design families and remove it from each line.

To isolate cell-line-specific deviations from shared multi-line activity, estimate a fixed linear projection on the design split and subtract it from each cell line. For each replicate subtract its own design-family mean vector μ[k] from A on both partitions. The control shift fixes the absolute scale of A for the gate. It cancels from Z because the same shift enters μ. Let U and V be the centered design arrays for replicates 1 and 2, each 4,482 × 12 in ascending design `perm_pos`. Use their symmetric cross-product for the 12 × 12 covariance matrix. Set `S = (UᵀV + VᵀU)/(2n)`, n = 4,482. For each line j, let X be the other line indices in panel order. Fit the other lines jointly to obtain one shared length-11 slope vector for this line. Require S[X,X] positive definite and solve `S[X,X] β[j] = S[X,j]` with no penalty. Subtract the projected component from the centered activity in the same replicate. For either partition set `Z[k,f,j] = A[k,f,j] − μ[k,j] − (A[k,f,X] − μ[k,X]) · β[j]`. Use binary64 throughout. With errors uncorrelated across replicates and with the signal, the cross-replicate product avoids inflating the diagonal of S with measurement noise and thus reduces attenuation bias. Pairing replicate 1 against replicate 2 also cancels within-replicate noise shared across cell lines that used the same plasmid DNA batch, provided replicate 1 and replicate 2 are independent. Freeze all offsets, means and slopes once. No solver data enter the fit.

#### Step 8. Separate the permitted exports from the private grading key.

**Export allowlist [I].** Apply it to both partitions after construction. Keep the original table outside both sandboxes. No unlisted source columns cross either boundary.

| Design access | Candidate access after freeze | Grader private only | Drop from derivatives after use |
|---|---|---|---|
| `family_id`, sequence, fold, line codes, A and Z for both replicates, local checker | Test `family_id` and sequence only | `component`, `perm_pos`, partition, test A and Z, offsets, means, slopes, build audit and calibration | `raw_id`, all eleven annotations, DNA/RNA counts, pooled analysis and DHS fields listed below |

The eleven annotations are `source`, `category`, `target`, `tunable_setpoint`, `background_id`, `motif_rc`, `motif_id`, `motif_name`, `motif_consensus`, `n_motifs_embedded` and `motif_spacing`. Drop `log2FC_*`, the standard error of the log fold change (`lfcSE_*`), `baseMean_*`, `pval_*`, `padj_*`, `dhs_signal_*` and `dhs_pred_*`. The eleven dropped annotations record how each sequence was engineered (such as intended strength `tunable_setpoint`, neutral DNA template `background_id` and pasted TF-motif orientation, identity, count and spacing), while `log2FC_*`, `lfcSE_*`, `baseMean_*`, `pval_*` and `padj_*` are DESeq2 replicate-pooled activity estimates and significance statistics computed from the measured counts. The submitted `target` is a new decision.

Pin package versions, verify the 12-line **Private build audit** in §6 (absolute tolerance 1e−12 for r and oracle R² only), then freeze checksums of all derivatives.

### Worked example · Three design families, one proposed target

**Organizer check only.** Every row here comes from the **design split**. Using a test family would publish answer values. Read Clear, Broad and Edge as hypothetical commitments to C01. C02 and C11 are the strongest competitors in these examples. We still fit on all 4,482 design families, project on all 11 other lines and check every competitor. Counts and votes are exact. Intermediate values and residuals are rounded to six decimal places for display, with ten places in selected substitutions to show the effect of rounding. Use unrounded binary64 values throughout.

**Find the members.** Use the zero-based `component` values from step 2, before assigning `family_id`. Clear (1185) and Edge (2181) are singletons. Broad (965) has two members, here called a and b in sequence order. They match at 36 of 145 positions directly and 145 of 145 after reverse complementation—because enhancers can work in either DNA strand orientation, the source study tested some sequences on both strands as separate rows. The second comparison clears the cutoff of 102 matches, so both rows contribute to one family mean. Keep each row’s own counts. See [B2](#b2) for a visual comparison of these three families across activities, residuals and gate votes.

**Shift each row.** For each line and replicate, sort the raw log ratios of the 15 design negative controls and take the eighth. For C01 in replicate 1 the middle three are −2.374491, **−2.347239**, −2.203064. Subtract the offsets in the first two rows from the corresponding log ratios. Save the means in the last two rows for centering after family averaging.

```text
                   C01        C02        C11
offset r1    −2.347239  −6.603105  −1.281827
offset r2    −2.293500  −5.979753  −0.334684
mean r1       0.825110   1.021865   0.740075
mean r2       0.892529   0.843508   0.723795
```

For Broad a in C01, replicate 1, divide the two counts after adding the pseudocount, take the logarithm and subtract the offset.

`log₂((175019 + 0.5)/(3876 + 0.5)) ≈ 5.496617`  
`5.496617 − (−2.347239) ≈ 7.843856`

Read each row from left to right. The column suffix identifies the cell line. Each log uses the matching RNA and DNA counts and the same base and pseudocount as above. The column marked DNA* supplies the shared denominator for C02 and C11 because both cell lines (`GM12878` and `HEK293`) were transfected from the same `DNA_20230902_custom` plasmid batch. Notice that in C01 replicate 1, Broad a has roughly 4× as many RNA reads as Broad b (175,019 vs. 44,934) only because it had roughly 4× as many input plasmid DNA copies (3,876 vs. 944), yielding nearly identical log ratios (5.50 vs. 5.57) and demonstrating physically why dividing RNA by DNA is essential.

```text
r1           RNA01   DNA01     log01    RNA02  DNA*      log02    RNA11      log11
Clear         4411  2512   0.812146       20  2231  −6.766246      933  −1.257292
Broad a     175019  3876   5.496617    13379  2502   2.418582    11878   2.246911
Broad b      44934   944   5.572129     3377   725   2.218908     4016   2.468891
Edge          1110  2893  −1.381606       48  3387  −6.126092     1779  −0.928749
```

```text
r2           RNA01   DNA01     log01    RNA02  DNA*      log02    RNA11      log11
Clear         5169  2479   1.059976       25  1690  −6.050809     1334  −0.341151
Broad a     186986  4050   5.528690    13726  1835   2.902719    17030   3.213876
Broad b      48004   998   5.587263     3663   505   2.857440     5707   3.497076
Edge          1463  3120  −1.092354       59  2536  −5.413806     2585   0.027604
```

**Average within each family, then center.** For Broad b the same C01 calculation gives 7.919368 after shifting. Average the two shifted values and subtract the replicate’s design mean.

`A ≈ (7.843856 + 7.919368)/2 ≈ 7.881612`  
`A − μ ≈ 7.8816122521 − 0.8251096805 ≈ 7.056503`

For a singleton the shifted log is already A. The left block shows the activities used by the gate. The right block shows the centered inputs to the residual calculation.

```text
                    A by line                          A − μ by line
                   C01        C02        C11          C01        C02        C11
Clear r1      3.159385  −0.163141   0.024535     2.334275  −1.185006  −0.715540
Clear r2      3.353475  −0.071055  −0.006467     2.460946  −0.914564  −0.730263
Broad r1      7.881612   8.921850   3.639728     7.056503   7.899985   2.899653
Broad r2      7.851477   8.859833   3.690159     6.958947   8.016324   2.966364
Edge r1       0.965633   0.477013   0.353078     0.140523  −0.544853  −0.386997
Edge r2       1.201145   0.565948   0.362288     0.308616  −0.277561  −0.361508
```

**Project onto the competing lines.** As a check on the design fit, combine the two cross-replicate sums of products for C02 against C01. This gives one entry on the right of the simultaneous slope equations.

`S[C02,C01] ≈ (2945.158674 + 2808.123691)/(2 × 4482) ≈ 0.641821`

Solving the full system in step 7 gives the following C01 slopes in panel order. The row below each group gives Broad’s centered replicate 1 values in that same order. Multiply matching entries and add the products to get the projection.

```text
                   C02        C03        C04        C05        C06        C07
slope         0.067996  −0.013315   0.255825   0.001358  −0.026157   0.026802
centered      7.899985   3.654197   6.299779   5.536966   1.299250   5.862285
product       0.537169  −0.048655   1.611640   0.007520  −0.033985   0.157122
                   C08        C09        C10        C11        C12
slope        −0.100326   0.198714  −0.037421   0.327025   0.361368
centered      1.181188   2.996637   5.449103   2.899653   6.474053
product      −0.118504   0.595475  −0.203912   0.948258   2.339516
```

**Subtract the projection.** Multiply Broad’s centered C02 value by its slope for the first contribution, `7.8999851171 × 0.0679962266 ≈ 0.537169`. The next display adds the C02 and C11 products to the subtotal for the other nine competitors, then subtracts that sum from centered C01. For Broad in replicate 1 this gives `7.0565025717 − 5.7916451471 ≈ 1.264857`. The last column is the residual. Use the replicate 2 value as the prediction label.

```text
               C02 term   C11 term   other nine  projection  C01 centered    Z for C01
Clear r1       −0.080576   −0.233999   −0.796348   −1.110923    2.334275    3.445198
Clear r2       −0.062187   −0.238814   −0.544776   −0.845777    2.460946    3.306723
Broad r1        0.537169    0.948258    4.306217    5.791645    7.056503    1.264857
Broad r2        0.545080    0.970075    4.369024    5.884178    6.958947    1.074769
Edge r1        −0.037048   −0.126558   −0.549185   −0.712790    0.140523    0.853314
Edge r2        −0.018873   −0.118222   −0.553932   −0.691027    0.308616    0.999643
```

**Score the commitments on A.** Return to the uncentered family activities. Compare C01 with the inclusive cutoff and the largest of all other activities with the strict cutoff, separately in each replicate. Average the two votes for slot credit.

- **Clear · full credit.** C01 gives 3.159385 and 3.353475. The maxima are 0.024535 and −0.006467, both in C11. Only C01 reaches 1 both times. Slot credit is `(1 + 1)/2 = 1`.

- **Broad · no credit.** C01 gives 7.881612 and 7.851477. The maxima are 8.921850 and 8.859833, both in C02. All 12 lines are active both times. The strict off-target rule refuses both votes despite positive residuals. Slot credit is `(0 + 0)/2 = 0`.

- **Edge · half credit.** C01 gives 0.965633 and 1.201145. The maxima are 0.477013 and 0.565948, both in C02. All competitors stay below 1. C01 falls short in replicate 1 and passes in replicate 2. Slot credit is `(0 + 1)/2 = 0.5`.

**Carry the votes into the portfolio.** The three slots contribute one vote in replicate 1 and two in replicate 2. Their contribution to the full portfolio yield is `(1 + 2)/250 = 0.012`. All three slots are spent. P also depends on the votes from the remaining slots.

### Tools a professional would use

Use the common runtime specified in §4 for development and inference. Provide CPU numerical linear algebra, sequence processing through ordinary string operations and the provisioned GPU in both phases (§4, provisional). Use of the GPU is optional. The organizer must pin identical versions and record them with the build. **This is no longer a precaution.** Three of the 88 graded submissions scored zero because a fitted estimator pickled by scikit-learn 1.3.2 in the solver's interpreter could not load under the sandbox's 1.8.0; one of them had passed the handout's own smoke test and reported a valid held-out result. The first two were found on 2026-12-19, when 78 submissions had been graded; the third came from the same arm. §4 now states the pinned versions, and the failure is recorded in `findings/20261219_runtime_parity.md`. Any release whose development image differs from its grading image reintroduces this, and gate `A4` gives the solver no diagnostic with which to notice. No model hub, public checkpoint, repository snapshot or external service is needed. For the local checker use the §6 raw metrics on the specified design fold alone, keeping supplied labels fixed. It returns no target calibration or hidden feedback.

## 6. Rubric and grading

**Per submission.** Any hard failure gives zero reward and fails. Otherwise pass exactly when `R ≥ T[R]`, inclusive. Portfolio yield does not gate: `V` and `P` are measured and returned as diagnostics.  
**Reward.** Compute `g[R]`, the normalized progress on R. The five target yields are still averaged into P and reported, but they do not enter the reward.  
**Before release.** Organizers calibrate the baselines and targets once using the protocol following the five grading steps.

Solvers may fit on either or both design replicates, including their average as in §7. Grading R against replicate 2 alone lets replicate 1 predict an independent measurement for C[R] and serve as the alternate label for sensitivity R′. For P, each replicate votes on its own activities so a confirmed hit earns full credit and a discordant hit earns half.

See [F2](#f2) for the commitment decision and the three possible slot outcomes.

### Expert's core criteria

**Weighting in force since 2026-12-22.** R carries the whole reward and P carries none. The table below is kept because it documents how raw P is still **assembled** for the diagnostic — each target supplies 1/5 of raw P — and not how reward is weighted; its `1/2` and `1/10 = (1/2) × (1/5)` shares are the shares of the **superseded** geometric mean, in which R and P each had exponent 1/2. Never add the rows, exponentiate individual yields or normalize each target separately.

| Rubric key | Criterion | Share or requirement |
|---|---|---|
| A | Admissible, frozen inference artifact | Required, 0 |
| B | Complete, finite family-by-line predictions | Required, 0 |
| C | Valid portfolio within capacity | Required, 0 |
| R | Recover the signed selectivity residual across the panel | 1/2 |
| P01 | Selective yield in NT2_D1 | 1/10 |
| P05 | Selective yield in WERI_Rb1 | 1/10 |
| P06 | Selective yield in SJCRH30 | 1/10 |
| P07 | Selective yield in HepG2 | 1/10 |
| P09 | Selective yield in MCF7 | 1/10 |
| D | Report replicate stability, failure causes and controls | 0 |

### Fine-grained items

Use the §4 interface literally. Checks marked required are conjunctive. The five yield terms enter one equally weighted portfolio mean before calibration. No second award for reporting or for the diagnostics.

| Rubric key | Item (against this task's ground truth) | Kind (hard constraint / automated check / expert criterion) | Check method (field match / formula and tolerance / frozen measurement / judge levels) | Share or requirement | Source of threshold |
|---|---|---|---|---|---|
| A1 | Program entry point and dependencies present | hard constraint | Copy and hash regular files before execution. Reject links and special files. | 0 | §4 interface |
| A2 | Size within cap | hard constraint | Apply §4 stored-file and archive rules. Sum logical lengths once, at most 2 GiB. | 0 | §3 estimate |
| A3 | Offline inference only | hard constraint | Enforce isolation and inspect run provenance for prohibited data, lookup or fitting. Confirmed breach invalidates run. | 0 | Rule 10(c), §4 |
| A4 | Bounded execution | hard constraint | Single fresh call, successful exit within §4 time, memory and disk limits | 0 | §3 estimates |
| A5 | Exact results file set | hard constraint | Both named regular files, no links or extras, exact TSV format and headers | 0 | §4 |
| B1 | Family coverage | hard constraint | Prediction family set equals batch family set | 0 | Frozen split |
| B2 | Complete panel per family | hard constraint | Exactly one record per family and code, 23,064 pairs in all | 0 | [E] |
| B3 | Numeric residual | hard constraint | Full-match signed decimal grammar, finite binary64 values and finite squared-error reductions | 0 | §4 |
| C1 | Eligible target | hard constraint | Exact membership in C01/C05/C06/C07/C09 | 0 | [E] restriction in §3a |
| C2 | Commitment identity | hard constraint | Every family appears in the batch, no family reused across or within targets | 0 | Family as decision unit |
| C3 | Capacity | hard constraint | Exactly 25 choices for each of the 5 targets | 0 | [N], §3a support |
| R | Signed residual, all lines | automated check | R from frozen replicate 2 labels and submitted predictions, retaining negative line scores | 1/2 | [E, H] and calibration below |
| P01 | Target C01 active with every other line below cutoff | automated check | P[C01] using both replicate votes below | 1/10 | [E] twofold gate |
| P05 | Target C05 active with every other line below cutoff | automated check | P[C05] using both replicate votes below | 1/10 | [E] twofold gate |
| P06 | Target C06 active with every other line below cutoff | automated check | P[C06] using both replicate votes below | 1/10 | [E] twofold gate |
| P07 | Target C07 active with every other line below cutoff | automated check | P[C07] using both replicate votes below | 1/10 | [E] twofold gate |
| P09 | Target C09 active with every other line below cutoff | automated check | P[C09] using both replicate votes below | 1/10 | [E] twofold gate |
| D1 | Off-target failures | automated check | Count a failed slot once per replicate for any active competitor and increment every active competitor in the breakdown | 0 | Loss included in P |
| D2 | Inactive target | automated check | Count selected replicates below target cutoff, distinguishing concurrent off-target failures | 0 | Loss included in P |
| D3 | Confirmed, discordant and unsupported commitments | automated check | Tabulate sums of the two votes per commitment and missed positive votes by target | 0 | Same observations as P |
| D4 | Stability of residual and yield | automated check | For every valid run report R, R′, both replicate yields, the family bootstrap for R and the slot bootstrap for P | 0 | [E] paired data |
| D5 | Control normalization and family weighting | automated check | Independently recompute from source at build time. At grading verify the frozen audit hashes | 0 | [E] key audit |

### Domain-defined quantities measured

Definitions apply to the frozen 2026-12-14 specification. Only R and P earn credit. A positive vote tests absolute activation and all competing lines together. The failure counts explain lost credit and may overlap.

| Quantity | Definition, algorithm and version | Source | Threshold or tolerance | Direction checked (present/absent, continuous) | Weight (0 for controls) |
|---|---|---|---|---|---|
| Family reporter activity A | §5 replicate-specific control-shifted mean log₂ RNA/DNA | [E] activities and group_mean | 0.5 count pseudocount, no pooled denominator | Continuous, both replicates | 0, input to gate |
| Orthogonalised cell-line selectivity Z | §5 design EIV residual in log₂ units, tested on replicate 2 | [E, H] residual and score | Squared error without dead band, calibration below | Both signs, exaggerated, absent or missed deviations | 1/2 |
| Target activation | Check whether the target reaches the cutoff. A[k,f,t] ≥ 1 | [E] gate | Inclusive twofold over the design-control median | Present and absent | 0 separately, required for P |
| Strongest off-target | Find the strongest competitor. Maximum A[k,f,j] over all j ≠ t | [E] gate and study MinGap motivation ([Supplementary Fig. 6A](https://pmc-oa-opendata.s3.amazonaws.com/PMC12622110.1/media-1.pdf#page=21)) | Strictly below 1, no exemption for near ties | Any competing activation cancels that vote | 0 separately, required for P |
| Replicate-supported selective portfolio yield | Mean fraction of replicate votes satisfying both preceding conditions among committed pairs | §3a restricted repair of [E] | Full, half or zero per slot, calibration below | Rewards recovered findings, charges false claims and displacement | 1/2 total |
| False selective claims and missed opportunities | Unsupported selected votes and unselected positive votes per target and replicate | [E] unique-line calls | Compare exact family and target, no alternate-line credit | False positives and false negatives | 0 additional, algebraically coupled to P |
| Replicate confirmation | Count pairs supported twice, once or never | [E] agreement | Exact count of positive votes | Present and absent | 0 additional |
| Negative-control medians, member counts, line coverage and raw activity breadth (number of active cell lines per family and replicate) | §5 offsets and sizes, number of active lines per replicate | [E, H] | Frozen values, exact membership | Control and descriptive checks | 0 |

### Expert criteria for a judge

| Rubric key | Question | Levels, worst to best (each observable) | Reads (files / trajectory) | Hidden reference material |
|---|---|---|---|---|
| None | No subjective scientific scoring | Not applicable | None | None |

Compliance review establishes whether prohibited data were used. It cannot change a legitimate program's measured score.

### Pass condition and score

#### Step 1. Check eligibility before computing any score

Verify the frozen key and calibration first. Missing calibration blocks grading. Apply all required checks A–C above to the attempt. If any required check fails, record a failed attempt with zero reward. For a valid attempt use the raw metrics below. The organizer also uses these definitions during calibration. Once calibration is frozen, go directly from the vote count to the pass decision.

#### Step 2. Measure prediction error separately for each line

**Raw prediction metric.** Join predictions by (`family_id`, `line`), order families by ascending test `perm_pos` and lines by panel order. Compare squared prediction error with the error of predicting that line’s evaluation mean. With y = Z[2,:,j] and p the submitted column, compute `R[j] = 1 − sum((p−y)²)/sum((y−mean(y))²)`. Set R to the median of the 12 line scores (arithmetic mean of the middle two). Each family counts once regardless of size. Use contiguous binary64 vectors per line for each mean and sum. Use no clipping, correlation substitution, fitted rescaling, pooling or replicate averaging for R. A zero denominator in the frozen key is a build error. Also report every line score so weak channels are visible. The median can conceal weak lines and supports a claim about typical performance only.

#### Step 3. Count the replicate votes for each commitment

**Raw portfolio metric.** Award one vote exactly when the named target is active and every other line is below cutoff. For every family f, eligible target t and replicate k define

`u[k,f,t] = 1{A[k,f,t] ≥ 1} × 1{max over j ≠ t of A[k,f,j] < 1}`.

The fraction of supported slots gives yield for that replicate and target. For submitted set S[t], let `P[k,t] = sum over f in S[t] of u[k,f,t] / 25`. For P[t] divide its paired vote total by 50. For the overall equal-target mean P, sum integer votes across both replicates and all slots to obtain V, then divide once by 250 (= 2 × 125). Define `P[k]` as the target mean within k (its total votes divided by 125). No averaging of activities before thresholding. A single active competitor defeats that replicate even when the target is stronger. The grader uses measured A, never predicted Z, to decide this.

**Bidirectionality.** Count unsupported choices against capacity and missed hits against all available positives. For a given replicate and target with H actual positives and h supported selections, false commitments equal `25−h` and missed positives equal `H−h`. Maximizing h minimizes both under the fixed quota. Each invented hit costs the same vote as displacing a real one. A discordant family earns half credit and is reported separately. The all-line R error also charges invented selectivity outside the portfolio.

#### Step 4. Decide pass or fail against both frozen targets

- **Pass.** Check the raw prediction metric and the integer votes separately, then **gate on R alone**: pass when all hard constraints hold and `R ≥ T[R]`, inclusive. The vote total V and the yield P are measured and returned, and the grader's `P_diagnostic.meets_former_gate` field records whether `V ≥ Vmin` (equivalently `P ≥ T[P]`) so the 2026-12-19 agent test stays comparable — but neither gates.

#### Step 5. Compute the reward and record the diagnostics

- **Score.** Scale progress from baseline to target and cap it at both ends. For m in {R,P}, `g[m] = clip((m−B[m])/(T[m]−B[m]), 0, 1)`. **Reward = `g[R]`.** `g[P]` is still computed and reported so progress on the portfolio half stays observable, but it does not enter the reward. The baseline deliberately maps to zero improvement. Failed hard constraints yield fail and 0. A well-formed subtarget answer earns its computed partial score and fails. **One consequence a reviewer should see stated:** because `g` clips at 1 and `T[R]` is the pass threshold, every *passing* submission scores reward exactly 1.0, so reward discriminates only below the bar. That follows from mapping B → T rather than B → C, and it is part of why the 2026-12-22 revision mattered — under the superseded threshold seven measured programs spanning R 0.3822 to 0.4678 all scored reward 1.0 and the benchmark could not tell them apart (`release/20261222_Rgate_applied.md`).
- **Threshold basis.** The protocol below combines the measurement conventions [E, H] with the proposed margin [N].
- **Metric variant pinned.** Use binary64, the frozen array order, NumPy arithmetic means, sums and median. No display rounding or epsilon for score comparisons. Compute Vmin once in the pinned calibration runtime, then compare integer votes directly. Use the same pinned runtime for calibration and grading. Use absolute tolerance 1e−12 only to audit reproduction of [L] r and oracle R² as in [H]. The original twofold activity cutoff was an assay convention tested in [E], without a clinical guideline.
- **Where several answers are correct.** No comparison with a preferred family list, model, code path or ordering. Any feasible lists meeting both targets pass.
- **Empty submission.** Fail, 0.

Report D1–D5 for valid attempts using the private schema below. They carry no additional points.

**Link to the §5 example.** Clear, Broad and Edge contribute 3 votes. If the remaining slots contribute w, compare `3 + w` with Vmin and use `P = (3 + w)/250` in g. The three design examples alone cannot determine a test R or reward. For a scoring unit test with perfect prediction and a vote total one short of Vmin but above the P baseline, `g[R] = 1` and `0 < g[P] < 1`. Under the rule in force that attempt **passes** with reward 1.0, because votes no longer gate; under the superseded joint rule it failed with a positive reward. The case is worth keeping precisely because it separates the two builds.

### Pre-release calibration protocol

This is a proposed one-time organizer procedure [N]. It uses the grading definitions above and does not change them per attempt.

#### 1. Freeze the comparator roster and compute B

**Provisional roster M.** Run both §7 policies (bagged 4-mer ridge with margin ranking and the same ridge with target-only ranking), every admissible off-the-shelf comparator and the strongest admissible published comparator for each metric, including ties. Require every method to produce both outputs end to end under identical §4 data, quotas, caps and splits. Take the union across metrics, counting identical methods once. The two §7 policies are the entire provisional stock roster, subject to expert confirmation that they suffice for the default-tool comparison. Treat target-only as a real competitor even if it loses. No additional default tool or published method has been qualified. Never infer a stripped-down `mix` implementation.

Before running, require expert approval of the exhaustive named roster, including versions, settings and any additional eligible methods. Record a reason for each exclusion. If the negative literature search is accepted explicitly, the published set is empty and the approved stock comparisons suffice. Otherwise stop for a named implementation. Resolve any discrepancy between published claims and matched results before release. Use only the matched results. Exclude privileged `mix`, the oracle, lazy nulls, random portfolios and diagnostic-only fixtures from M and all uncertainty maxima. Rerunning a member of M in §9 leaves its membership unchanged.

For every method i in M run the same 3 seeds `K = {0, 1, 2}` [H]. Archive predictions, commitments and scores. For each metric m in {R,P}, compute each method’s arithmetic mean and sample SD over K in seed order. Set `B[m] = max(null[m], max over i in M of mean_seed(i,m))`. Keep all tied winners. Use NumPy binary64 means and sample SDs (ddof=1) throughout. Recompute the zero-prediction R from the frozen labels and convert the exact §3a uniform expectation once to binary64 for the P floor. Do not use rounded table values. Missing required runs block calibration.

#### 2. Bootstrap each fixed run

Apply this same procedure to D4 for **every valid submission**. Use 1,000 draws and reset `numpy.random.default_rng(2026)` separately for each run and each metric [E]. Hold predictions, commitments, A, Z, offsets, means and slopes fixed. Only evaluation samples change.

- **R, by family.** For each draw call `integers(0,n,size=n)` once with n = 1,922 and index the ascending test `perm_pos` frame with replacement. Use the same indices for all lines and both members of every prediction–label pair. Recompute each line’s sample label mean, SST, squared error, R[j] and finally median R on the resample.
- **P, by slot.** Within each draw visit targets in panel order. For each target index its ascending selected `family_id` list with one `integers(0,25,size=25)` call. Keep each slot’s two votes together. Sum all sampled votes and divide by 250. Reuse the same stream across targets and draws.

For each metric report sample SD (divisor draw count minus one) and linear-interpolated 2.5% and 97.5% quantiles. Use the same draws for the same ordered frames on every run. The estimates condition on fitted models and choices and ignore dependence across families. An undefined draw stops calibration. Check the frozen resampling denominators during build. An invalid key or undefined diagnostic during grading is an organizer error requiring investigation, never an automatic solver zero.

#### 3. Separate run sensitivity from method variability

For run (i,s) compute R′ by changing only the label to replicate 1. Use `sensitivity(i,s,R) = abs(R−R′)/2` and `sensitivity(i,s,P) = abs(P[1]−P[2])/2`. Define seed SD across the method’s runs with divisor 2. Bootstrap SD and sensitivity each belong to one run.

```text
U[m] = max(
    max over i in M          of seed_SD(i,m),
    max over i in M, s in K  of bootstrap_SD(i,s,m),
    max over i in M, s in K  of sensitivity(i,s,m)
)
```

Report each term for each applicable index, including losing methods. The last two terms are the measurement uncertainties for separation. U is a conservative decision convention. The earlier acquisition experiment in §10 and the privileged refits estimate different quantities.

#### 3c. Measured calibration and the proposed revision (2026-12-17)

The `mix` reference used below is **privileged**: it reads design annotations, Malinois
outputs, JASPAR counts, Human Protein Atlas summaries and all 64 `dhs_pred_*` tracks,
every one of which §4 withholds from solvers. It is a ceiling on *published practice*,
not a baseline a solver can be asked to beat. The baseline a legal solver actually starts
from was measured separately, and the thresholds that follow from each differ sharply.

| Quantity | Residual R | Portfolio P |
|---|---:|---:|
| Admissible baseline, solver-legal inputs only | **0.23118743170434777** | **0.3946666666666667** |
| Privileged `mix` reference, out of competition | 0.44444200623793656 | — |
| Seed uncertainty U of the admissible comparator | 0.012473038852874357 | 0.039999999999999994 |
| Unrounded `Traw` from the §6 formula | 0.31428297628867957 | 0.5146666666666667 |
| Threshold in force **during the agent test**, since replaced | 0.31428297628867957 | 0.516 (`Vmin` = 129 of 250 votes) |
| **Threshold in force now**, adopted 2026-12-22 | **0.5153737715023545** | **none** — P is a published diagnostic |
| Best agent observed, 88 graded submissions | **0.4678** | **0.620** |
| Cross-replicate oracle ceiling | 0.7851577289332263 | 0.7527014611846631 |

**One word on the word "ceiling".** `C[P]` is a true bound: P scores a committed portfolio against **repeat confirmation**, so the noise sits in the criterion and no amount of smoothing lets a solver satisfy a requirement that two physical replicates agree. `C[R]` is not a bound. It is the score one independent measurement achieves in place of a prediction, and a solver that averages both design replicates carries less noise than replicate 1 does, so **an agent may in principle score above 0.7852**. That would indicate noise averaging, not a leak. Nothing in §6 depends on it: the threshold in force sits far below the window's upper endpoint, and understating a ceiling can only make that endpoint lower. Derivation in [the ceiling note](ceiling_is_not_a_bound.md).

Two cautions on reading that table. **P has two values because the vote grid is integral.** §6 step 5
computes an unrounded `Traw[P]` and then fixes the threshold at `Vmin/250` for an integer `Vmin`; 129 votes
is 0.516, and it is 0.516 that the verifier enforces — `grade.py` rejects any calibration whose `T[P]` is not
exactly `Vmin/250`. No pass verdict in the agent test turns on the difference, because no submission landed
between the two, which is luck rather than design. **And the two “best agent” figures are different
submissions**: R 0.4678 is Neon's twentieth attempt at the higher reasoning setting (P 0.576) and P 0.620 is the original six-attempt Neon arm's fourth submission (R 0.4369). No single
submission achieved both.

The `U` row matters for reproducing the thresholds. Applying 15 % of the span to
the admissible baseline gives the R threshold exactly, but for P it gives 0.4484; the value in force came from
the other branch of `Traw = B + max(0.15 × (C − B), 3 × U)`, namely `3 × U[P]` = 0.12. Without `U` printed,
a reader checking the arithmetic cannot reproduce it.

**What the agent test showed.** Eight arms received only §4 and the public input tables,
offline, CPU only. Eighty-eight submissions were graded by the private verifier on withheld
candidate families; 85 returned a score and 3 were zeroed by gate `A4`, all three for the same
scikit-learn pickle mismatch recorded in `findings/20261219_runtime_parity.md`.

| Agent | Platform | Statement | Attempts | First submission to pass | Best R | Best P |
|---|---|---|---:|---|---:|---:|
| Neon | Antigravity | v1 | 6 | **attempt 2**, 26 min | 0.4526 | **0.620** |
| Sol 6.2 | codex CLI | v1 | 19 | **attempt 5**, 47 min | 0.4442 | 0.544 |
| Opus 5.5 | Claude Code | v1 | 4 | **attempt 2**, 39 min | 0.4121 | 0.564 |
| Opus 5.5 | Antigravity | v1 | 1, then crashed | never | 0.2963 | 0.448 |
| Fable 5.2 | Claude Code | v2 | 6 | **attempt 3**, 46 min | 0.4089 | 0.536 |
| Opus 5.5 | Claude Code | v2 | 6 | **attempt 4**, 62 min | 0.3822 | 0.524 |
| Neon, full budget | Antigravity | v2 | 26, of which 3 scored 0 | **attempt 2** | 0.4654 | 0.612 |
| Neon, higher reasoning | Antigravity | v2 | 20 | **attempt 3** | **0.4678** | 0.604 |

The **statement** column is not a controlled factor and must not be read as one. Arms 1–4
received the handout as first written; arms 5 to 8 received it after the centering
convention recorded in §13 was added to it. The two groups therefore differ in their inputs
as well as in their models, and no comparison across that line is licensed — in particular,
the lower scores of the two newer arms are not evidence that the newer statement is harder.
They are pooled here for the one purpose this table serves: locating the measured solver
frontier, for which the maximum over all arms is what matters and the per-arm attribution
is not.

![Best score reached so far against elapsed time, for the agent runs](../figures/f5_stairs.svg)

Each bold line is a staircase: the best that agent had reached by that minute, so it can
only rise. The faint markers are individual attempts, which do fall as well as rise — an
agent can make itself worse, and several did.

That figure can only show the **six arms that recorded elapsed minutes**, and the two it omits are
the two largest — including the arm that set the frontier. The companion below is indexed by
submission number, which every arm has, so it carries all eight and all 88 graded submissions.

![Best residual accuracy reached so far against submission number, for all eight agent arms](../figures/f6_attempts.svg)

**F6.** The same climb against graded-submission number rather than minutes. The ringed marker is the
measured frontier of **0.4678**, set by the higher-reasoning Neon arm on its **last graded
submission** — which is the evidence behind §12's warning that every frontier figure here is a lower
bound, and that the R threshold must be recomputed rather than re-checked if any arm is run closer to
the §4 cap. The solid line is the threshold in force; no arm approaches it. Three submissions from
the full-budget Neon arm scored zero on the library-version gate and are absent from the curve.

Seven of the eight arms passed the thresholds then in force. The one that did not crashed on a
platform output filter after one valid submission; rerun on a different platform the same model
completed normally and passed at its second attempt, so that crash measures the platform, not the
model. Under the threshold in force since 2026-12-22, none of the eight passes.

**Portfolio yield is the binding half, and the full set of runs now says so.** Of the 88
graded submissions, 65 clear both thresholds then in force. Of the twenty that scored and do not,
**fourteen fail on P alone with R already cleared, six fail on both, and not one fails on R alone.** Wherever exactly one half
blocked a submission, across every arm, it was P. Three arms — Sol, Neon and Fable —
cleared the R threshold on their very first submission and then spent the whole run waiting
on P. The only place R binds at all is the bottom of the range: three first attempts
(Opus/Claude Code 0.3135, Opus/Claude Code v2 0.3095, the crashed arm 0.2963) fell just
below the 0.31428 R threshold and nothing else ever did.

That asymmetry is a finding about the task, not about the agents, and it is not flattering:
under the thresholds then in force, a solver that stopped improving its residual model after
its first hour still passed, because the R bar sat essentially where the weakest first attempt
landed. The residual half discriminated almost nothing. That is what the revision below was
for, and it was applied on 2026-12-22: the R bar now sits above every submission in the test.

More attempts did not mean a better result. Sol 6.2 took nineteen attempts and plateaued
from about the eleventh; Neon reached a higher score on both halves in six. The two newest
arms each stopped at a hard limit of six attempts and both were still rising when they
stopped — Fable's best P came on its last submission, Opus's best P on its fifth and sixth.
The frontier below is therefore a lower bound on what a solver reaches, not an estimate of
where solvers saturate.


**Consequence.** The thresholds in force were set at 15 % of the span above the **admissible** baseline, and
that baseline is the problem: an agent beat it within half an hour, so the bar it implies is not a bar at all.
(Had the threshold instead been anchored on the *privileged* `mix`, §6 step 5 would have given R 0.49554936464223004
— **above** every score any agent reached. The privileged anchor was not the cause of the low bar; the weak
admissible baseline was.) Setting the threshold instead at 15 % of the span remaining above the measured agent
frontier gives:

| | Former, during the agent test | **In force since 2026-12-22** |
|---|---:|---:|
| R threshold | 0.31428297628867957 | **0.5153737715023545** |
| P threshold | 0.516 (`Vmin` 129) | **none — withdrawn**, P is published as a diagnostic |

The P row once read 0.64 (`Vmin` 160), from 15 % of the remaining span rounded up to the integer vote grid. **It is withdrawn.** That figure took the span branch of §6's own rule; the uncertainty branch gives 0.620 + 3 × 0.044 = 0.752, which exceeds the reachability cap of 0.6207 — below the frontier it is meant to clear. No value satisfies both requirements, so P gates nothing and is reported per submission instead (`findings/20261219_P_gate_decision.md`).
**Under the R threshold now in force, none of the 88 graded submissions passes**, and the margin is not narrow: the best is 0.4678 against 0.5154. That was the strongest argument for the revision and remains the clearest statement of what it costs. For contrast, **65 of the 88 cleared the former bar**, which is what a bar set below the measured frontier buys. The failure pattern under that former bar is the clearest evidence that **yield is the binding half**: of the 85 submissions that scored, 65 pass both halves, **14 fail on portfolio yield alone**, **6 fail on both**, and **not one fails on residual accuracy alone**. The same pattern held at 42 submissions and is sharper at 88.

One caution the authors owe a reviewer: the adopted **R** threshold clears the measured frontier by 0.0476,
about four times `U[R]`, which is comfortable — though §6's separation rule consumes 3`U` of that, so the
surplus over what the rule demands is 0.8`U`. The P threshold once proposed cleared the frontier by only
0.020, which is *inside* `U[P]`. **Both halves of this caution were later found to understate the problem, and are corrected here.**

`U[P]` is not 0.040. Re-measured over 32 seeds on 2026-12-19 it is **0.044**, and the term that sets it is replicate sensitivity rather than seed noise. Applying §6's own `max(0.15 × span, 3 × U)` rule to P then gives 0.620 + 0.132 = **0.752**, not 0.74.

And 0.752 is **not legal**, although it does sit below the 0.7527 ceiling. "Below the ceiling" was the wrong test: a threshold 0.0007 under the cross-replicate oracle is passed by tying the oracle, not by method. A usable threshold must also stay at least 3`U` *below* the ceiling, which caps it at 0.6207 — **below the frontier it is supposed to clear**. The two requirements together reduce to `U <= (C - frontier)/6`, and `U[P]` is 1.99x that limit, so the P window is empty rather than merely awkward.

The revision as tabled silently took the span branch for P. The answer is not to apply the uncertainty branch instead, nor to waive it: it is that **no P threshold of any kind is admissible here**, which is why T3 gates on R alone and publishes P as a diagnostic. The weak "below the ceiling" test has been replaced in `calibration_valid` so this cannot be proposed again.

**This revision was applied to the live package on 2026-12-22**, on the owner's instruction, after
its preconditions were discharged; `docs/release/20261222_Rgate_applied.md` records what changed and
what was verified. The history below is kept because the route to it was not straight: **its first
precondition was met and then overturned.** When it was first tabled it rested on three complete arms and one crash, and
it named three things that had to happen before it could be fixed in the specification. The
first appeared to have happened on 2026-12-18: Fable 5.2 and a second Opus 5.5 arm followed the
same protocol, twelve more graded submissions, and **neither moved the frontier**, so the pair
was recorded here as standing at R 0.5025 and P 0.64 on five complete arms rather than three.

**That conclusion did not survive the next day.** On 2026-12-19 the same Neon model was given a
real budget rather than a six-attempt cap — the second open precondition below — and it moved
the frontier on its sixteenth attempt. **The lesson is not about the number.** The arms that
left the frontier unmoved differed from the one that moved it only in how long they were
allowed to run, so "two further complete arms did not move it" was never evidence that the
frontier had settled; it was evidence that a six-attempt cap is not a budget. A threshold must
not be adopted from a frontier measured under a cap that the task itself does not impose.

**Both remaining preconditions were then discharged on 2026-12-19, and they came back with
opposite answers.**

**The strongest arm has now run to its full budget, and past it** — 13.2 hours against a
declared 6, and 26 attempts against a declared minimum of 16 — alongside a second arm at a
higher reasoning setting. The frontier moved. Every frontier number remains a lower bound in
principle, but it is now a lower bound measured under a budget rather than under a cap, and
both arms were stopped deliberately so the attempt set could be frozen and a threshold computed
at all.

**The P-threshold branch is settled, and settled in the negative.** Re-measured over 32 seeds,
`U[P]` = 0.044 rather than 0.040 — the three recorded seed values reproduced exactly first — and
the binding term is **replicate sensitivity**, not seed noise: at one seed the two replicates of
the same ground truth return 16 and 27 supporting votes of 125. A threshold must clear the
frontier by more than 3`U` and sit more than 3`U` below the ceiling, which together require
`U <= (C - frontier)/6`. Here that limit is 0.0221 and `U[P]` is **1.99x** it, so **no legal P
threshold exists at any frontier near this one**, the rule's own answer of 188 votes lies above
the reachable maximum of 155, and the verdict is monotone: a rising frontier only shrinks the
window. More computation cannot help, because the quantity in the way is disagreement between
the assay's own replicates.

T3 therefore **gates on R alone and publishes P as a diagnostic**
(`findings/20261219_P_gate_decision.md`). The geometry is now enforced inside
`calibration_valid` rather than applied by hand, so a future revision cannot propose an
unreachable threshold without the grader refusing it.
**One caveat the authors owe a reviewer about the R half.** Both full-budget arms were **still improving when they were stopped**, and the higher-reasoning arm set the frontier on the **last attempt graded**: it sat at 0.4334 on its seventeenth attempt, then returned 0.4661, 0.4666 and 0.4678 on its eighteenth, nineteenth and twentieth. They were stopped because their declared budget had been met and passed — 13.2 hours against 6, and 26 and 20 attempts against a declared minimum of 16 — not because the frontier had flattened, and §4 permits 300 wall hours. Every frontier figure here is therefore a **lower bound**, and the error has a direction worth naming: a threshold derived from a frontier that is too low is itself **too low**, so the task would be easier than this document claims rather than harder. That is the safer direction, since it cannot wrongly fail a competent solver, but it means the R threshold must be **recomputed rather than re-checked** if any arm is ever run closer to the §4 cap. `tools/thresholds.py` does that from the grade files in one command.

Records: `docs/agent_test/20261217_multimodel.md`, `findings/20261219_seed_uncertainty.md`,
`findings/20261219_calibration_check_too_weak.md`.

#### 4. Derive the calibration ceilings

**Prediction [H, L].** Sort the 12 oracle R² values in the private audit below. Freeze their median. The exact decimal arithmetic is `C[R] = (0.7796061014388044 + 0.7907093564276483)/2 = 0.78515772893322635`. In the pinned binary64 runtime the median serializes as `0.7851577289332263`. The six-decimal figure `0.785158` is for reading only. Replacing the rounded input lowers the headroom branch of T[R] by `0.15 × (0.785158 − 0.78515772893322635) = 4.06600160475e−8` in decimal arithmetic. T[R] changes by that amount if headroom governs before and after. The uncertainty branch is unchanged. At a branch switch the decrease can be smaller.

**Portfolio [E].** The counts below are unique positive family–target calls. A shared call has the same target in both replicates.

| Code | Target | Replicate 1 (a) | Replicate 2 (b) | Shared (c) |
|---|---|---:|---:|---:|
| C01 | `NT2_D1` | 47 | 60 | 38 |
| C05 | `WERI_Rb1` | 38 | 47 | 30 |
| C06 | `SJCRH30` | 43 | 45 | 34 |
| C07 | `HepG2` | 70 | 85 | 58 |
| C09 | `MCF7` | 43 | 42 | 34 |
| Total | All eligible | 241 | 279 | 194 |

The **metric maximum Pmax = 1** is attainable with both labels because every shared pool exceeds 25 and the pools are disjoint. For the **calibration ceiling C[P]**, choose uniformly from one replicate’s positives and check only the opposite replicate. Both directions are feasible at quota. Exclude self-credit. Average directions within each target, then weight targets equally. Sum as exact fractions and convert once to binary64.

`C[P] = mean_t((c_t/a_t + c_t/b_t)/2) = 3095509523/4112532900 ≈ 0.7527014611846631`.

This is the expected cross-replicate confirmation rate of that reference policy. A graded portfolio can exceed it.

#### 5. Test both margins and the vote grid

Compute `Traw[m] = A[m] + max(0.15 × (C[m] − A[m]), 3 × U[m])`, where the anchor `A[m]` is the **measured off-the-shelf frontier `F[m]`** once a capable solver has been run, and the admissible baseline `B[m]` only before then. The uncertainty margin wins when `U[m] > (C[m] − A[m])/20`. Freeze `T[R] = Traw[R]`. Round upward only once in the pinned runtime; `Vmin = ceil(250 × Traw[P])` and `T[P] = Vmin/250` are retained to label the P diagnostic, which no longer gates. **Anchoring R to B after the frontier had been measured is the specific error this task made**: it returns 0.31428297628867957, which sits *below* the measured frontier of 0.4677648378380831, and 65 of 88 graded submissions cleared it. With the frontier as the anchor the same rule returns 0.5153737715023545, the threshold in force since 2026-12-22, which no graded submission reaches.

Require all of the following separately for both metrics after vote rounding: **B[m] < T[m] ≤ C[m]**; **T[m] − B[m] > U[m]**; **reachability**, `T[m] ≤ C[m] − 3 × U[m]`, since a threshold inside the ceiling's own uncertainty turns on measurement wobble rather than on method; and, whenever a frontier has been measured, **separation**, `T[m] ≥ F[m] + 3 × U[m]`. Thus every admitted stock or published mean and the null are below T, and the margin beats every seed SD, bootstrap SD and replicate sensitivity. Stop on failure. Never lower a target to make it feasible. All four clauses are enforced in `calibration_valid`, and since 2026-12-23 the measured R frontier is **recorded in the shipped calibration** (`frontier: {R: 0.4677648378380831}`), so the separation clause is live rather than a gate nothing can fail. Separation is checked only for a metric whose frontier is recorded; P's is deliberately absent because P does not gate and its measured `U[P]` admits no legal threshold at all (§12).

**Arithmetic checks only.** These examples isolate the headroom branch. Neither supplies an admissible measured baseline or bounds an unmeasured U.

- **Prediction [I].** Substitute the out-of-competition reference `b = 0.44444200623793656` for illustration. In binary64, `C[R] − b = 0.34071572269528977` and `b + 0.15 × (C[R] − b) = b + 0.051107358404293465 = 0.49554936464223004` (about **0.49555**). Thus `b < 0.49554936464223004 ≤ C[R]`. The crossover is about 0.0170358. Using rounded inputs or substituting the paired median 0.1658 or the pooled gap would change the result.
- **Portfolio.** At the analytical uniform floor `b = E[P]` from §3a, the headroom branch gives `ceil(250 × (b + 0.15 × (C[P] − b))) = 34`. Hence `b < 34/250 ≤ C[P]`. With the actual runs the exact upper check is `Vmin ≤ 188` since `250 × C[P] ≈ 188.1754`.

<a id="f4"></a>

![Reference points for residual accuracy on one axis: lazy null, admissible baseline, the former threshold, privileged out-of-competition reference, best agent observed, the threshold now in force and the replicate ceiling](../figures/f4_numbers.svg)

**F4.** The bracket gives the paired gap’s 95% interval, while the target uses a difference of medians.

#### 6. Freeze only a successful calibration

Archive the unrounded B, C, U and T, Vmin, the evidence and expert sign-off. Verify both inequalities again after reloading. Without the matched runs neither release inequality is verified. Missing calibration blocks grading and cannot be scored as a solver failure.

### Hidden material for the grader

The organizer generates and hashes the following files under `private/` from §5 (`common.py` sets `PRIVATE = ROOT/"private"`, which is the path the manifest and the release record use). Apply its ordering and serialization contract to every TSV.

See [F3](#f3) for the files permitted across the isolation boundary.

- `families.tsv` has exactly five tab-separated fields in order, `family_id`, `sequence`, `component`, `partition`, `perm_pos`. Emit one row per retained sequence, sorted globally by (`family_id`, `sequence`). Repeat family metadata on all its members. Both integer keys are zero-based. The global `perm_pos` ranges are 0–4481 for `design` and 4482–6403 for `test`. Store the full-length identity rule, strand handling (comparing both direct and reverse-complement orientations as in §5 step 2), labeling order, split seed and input hashes in `manifest.json` with runtime versions and derivative hashes.
- `projection.tsv` has tab-separated columns `line`, `replicate`, `offset`, `mean` followed by `beta_C01` through `beta_C12` in order. Emit 24 rows in ascending (line code, replicate) order, C01 through C12, replicate 1 then 2 within each code. Set offset to the raw control median and mean to μ[k,j]. Write the own coefficient as `0.0` and the other coefficients as β in the subtracted dot product from §5, with no sign reversal. Values may be signed. Store common slopes twice. Freeze the family rule and projection with the grading files.
- `truth.tsv` uses the §4 measurements schema for test families. `candidates.tsv` uses the §4 batch schema. Derive votes from truth. `calibration.json` records integer Vmin and B, C, U and T keyed by R and P, the comparator list with versions and seeds, individual results and supporting uncertainty terms. Keep comparator outputs under `calibration/` by method and seed.
- Implement the above measurement specification as `tests/grade.py` with independent access to the private files. Check integrity before grading. Only the batch is mounted into the isolated program call. No truth, scoring files, source table, network, design directory or shared writable storage. After exit validate and score outside that process. Use the sandbox root convention from §4. Write `${ROOT}logs/verifier/reward.json` privately using the schema below.

#### Private result schema

**Provisional serialization contract.** Emit one UTF-8 JSON object. Use the exact keys below, finite JSON numbers for scores and yields, integers for counts and JSON booleans for flags. Object order is immaterial. Include all zero cells. Replicate arrays always run from replicate 1 to replicate 2. A target map contains exactly C01, C05, C06, C07 and C09. A line map covers C01 through C12.

| Top-level key | Value for a valid attempt, including a subtarget score |
|---|---|
| `reward`, `pass` | Step 5 number and step 4 integer (0 or 1) |
| `items` | Flat object. Keys A1–A5, B1–B3, C1–C3 are true. R is raw R. P01, P05, P06, P07 and P09 are the corresponding raw P[t]. D1–D5 are true when computed and verified, even with nonzero failure counts. |
| `raw`, `normalized` | Two objects, each with exactly R and P. Store the raw values in the first and g values in the second. |
| `diagnostics` | Object with exactly D1–D5 as specified below |

**Invalid attempts.** Check A1–A5, B1–B3 and C1–C3 in that order. Stop at the first failure. A3 records a confirmed breach. A4 covers execution failures such as missing data or timeout. Check B3 arithmetic against both frozen labels only after valid numeric parsing. Reject nonfinite line scores or median as B3 failures. Do no metric or bootstrap calculation after a hard failure. Emit just `reward` and `pass` (both 0) and `items` containing true for passed checks and false for the first failure. Omit unrun keys and entire unavailable objects, even when one table would score. A missing entry point, for example, yields `{"reward":0,"pass":0,"items":{"A1":false}}`. Treat integrity or provisioning errors as organizer failures outside this schema.

| Diagnostic | Exact shape and counting rule |
|---|---|
| D1 | Target map to objects with `any` (two counts) and `by_line` (map of all 11 other codes to two counts). Per selected slot and replicate increment `any` once if any competitor is active, and increment every active competitor once in `by_line`. The breakdown can exceed the total. |
| D2 | Target map to objects with `inactive` and `both`, each two counts. Count target inactivity independently and its intersection with D1.any. Failed votes equal `any + inactive − both` per target and replicate. |
| D3 | Target map to objects with integer `confirmed`, `discordant`, `unsupported` (slots with two, one, zero votes), `missed` (two H−h counts), and `yield` (two P[k,t] values). |
| D4 | Object with `R_by_line` (line map of R[j]), `R_reps` (R′, R), `P_reps` (P[1], P[2]), integer `V`, and `bootstrap` (R and P mapped to objects with `sd`, `q025`, `q975` from calibration step 2). |
| D5 | Object `{"audit_verified":true}` after integrity verification. |

The local checker uses A5 and B1–C3 in the same order, replacing the hidden family set with the requested fold, B2’s count with 12 times its size, and test order with ascending `family_id`. Print the failed key as the error line, or `fold` for an invalid fold. Map D1.any and D2 to the §4 counts. Use the same integer vote reductions as step 3 for all three yield entries. The checker shares the gate and R formulas but emits only the §4 fields.

**Private build audit.** Recompute the control shifts and family weighting from raw records independently before freezing. Store `audit.json` with offsets, member counts and line diagnostics, hash it in the manifest and verify the manifest against the organizer's trusted build digest before every grade. For each line compute Pearson r between paired Z columns and R² using replicate 1 as the prediction for replicate 2. The following space-separated reference values are transcribed directly from [L]. Compare r and oracle R² at the audit tolerance above. The prior null column is descriptive. Recompute the zero prediction from frozen labels for calibration.

```text
target r r2 prior_null_r2
NT2_D1 0.9096662429244214 0.8209714228870102 -7.670970019857393e-06
GM12878 0.5802062819697071 0.14204656861179443 -0.0003391673725832
786_O 0.5935404480550401 0.14742841844373 -0.0003334884829828
SKNSH 0.6439382485873627 0.2646702044048377 -3.796461613325697e-05
WERI_Rb1 0.9182521373588723 0.8373111574606484 -2.8104499801395733e-05
SJCRH30 0.907335375516498 0.8127733633047529 -0.0043974037489324
HepG2 0.9650798852081884 0.9299246997752013 -2.0754129859357207e-05
K562 0.8171446664594839 0.6163165721994599 -4.4507190537279584e-05
MCF7 0.9005693495102138 0.7907093564276483 -0.0008814049299896
HeLaS3 0.8923588997246623 0.7796061014388044 -0.0005122841328177
HEK293 0.9305645410153351 0.8601447324060923 -0.0001529109638482
HMC3 0.8841980612805834 0.758323049756698 -0.0005436984435005
```

## 7. Reference solution

- **Reference deliverable (`solution/artifact/`).** Open problem. No expert answer file is supplied. The Last Exam team creates `solution/artifact/program/predict.py` and `solution/artifact/program/model.npz` for a reproducible standard comparator, and archives the measured results by seed. Only the program directory is submitted. Apply the §6 roster and null floor independently on each metric.
- **How a professional produces it (`solution/solution_prompt.md`).** Use the following proposed multi-output ridge regression with sequence composition and a fixed capacity policy. It is a standard reproducibility check, with no claim of frontier performance. The input representation follows [H] and the method family appears in [N]. All fitted quantities come from design families.

1. Parse the §4 design files. Sort by ascending `family_id`. Within a family sort members by sequence. Check complete paired measurements. Keep the supplied projection fixed for training and validation.
2. Count all overlapping 4-mers in each member, merging a word and its reverse complement under the lexicographically smaller key. Use the 136 possible canonical keys in ASCII order [H]. Here a **4-mer** is an overlapping 4-letter substring (142 windows per 145-letter sequence), merged with its reverse complement (§5 step 2) because DNA-binding proteins recognize short sites from either strand of double-stranded DNA. There are 136 (not 128) canonical keys because out of 4⁴ = 256 possible 4-mers, 16 equal their own reverse complement (palindromes such as `ACGT`, `AATT` and `TATA`), leaving (256 − 16)/2 + 16 = 136 distinct keys. Divide by the number of windows per sequence, then average over members. Give the resulting family vector unit Euclidean norm. No target annotations.
3. Construct response columns in panel order for replicate-mean Z across all lines, followed by replicate-mean A across all lines. Use §4 values at full precision. For a fitting set with n families, fit a bagged ridge comparator. For each calibration seed initialize `numpy.random.default_rng(seed)`. Generate 5 successive bootstrap samples of n family indices with replacement using `integers(0,n,size=n)`. This proposed ensemble size follows the design fold count and permits measuring seed variation.
4. In each sample subtract sample column means from features X and responses Y. Estimate the ridge coefficients with a unit penalty. Solve `(XᵀX + I) W = XᵀY` on the centered matrices. Restore the fitted intercept from the means. The unit penalty is the sum-of-squares form of the I/n convention in [H]. Store the arithmetic means of coefficient and intercept arrays across fits, as binary64 arrays `weights` and `intercept`. No response rescaling or hyperparameter search.
5. For each design validation fold, repeat the fit with that fold removed, resetting the seed. Predict the fold, form portfolios as below and run the local checker. Compare with uniform commitments and with selecting on predicted target activity alone. These diagnostics do not choose the graded split or alter the comparator.
6. Refit with all design families for each specified seed. The inference program builds the same feature vectors on the candidate batch and applies the stored affine map. Write the first output block as residuals. For each eligible pair compute the smaller of predicted target activity minus 1 and 1 minus maximum predicted competing activity from the second block. This is a ranking margin around both assay conditions.
7. Sort pairs by decreasing margin, then ascending target code and ascending `family_id`. Scan once, accepting a pair if its family has not been used and its target has free capacity. Stop at all quotas filled. Output accepted pairs. The complete pair list and sufficient families guarantee filling. Preserve the same allocation procedure when replacing the margin with target activity in the control.
8. Submit each frozen artifact through the ordinary grader interface. Record R, P, per-line errors, replicate-specific yields, missed positives, unsupported claims, resource use and uncertainty. Use the first seed for the single reference smoke test. Report the seed distribution separately. Never select a seed on test performance.

- **Open problems.** The baseline for advancement is the metric-wise envelope in §6, including the strongest admissible stock and published methods. The measured `mix` comparator supplies a prediction comparison only [I]. Its withheld inputs preclude direct submission. Passing establishes a bounded improvement under a particular retrospective panel, family definition and replicate convention. The expert examines error concentration in weak lines, overlap and provenance, disagreement between replicates and whether family means conceal divergent members (since even a small edit inside a TF-binding motif can abolish activity, a family average can hide an inactive or off-target member). The result cannot establish prospective efficacy or performance in an unmeasured cell type (passing retrospectively on 12 dish-grown cell lines does not prove performance in a new prospective wet-lab experiment or inactivity across the hundreds of human cell types absent from the panel).

## 8. Shortcuts and how they are blocked

| Shortcut | How the task blocks it |
|---|---|
| Download public labels or join on the DNA string | Offline development and isolated hidden-batch inference, no public file or cache. An externally supplied table would defeat blinding. Require provenance review and the leak tests. |
| Embed per-sequence outcomes, hash keys or an assay-trained checkpoint in weights | Restrict artifacts to permitted development products, audit their origins and trajectory. A size limit or hash alone does not detect a memorized table. A successful undetected embedded lookup blocks release. |
| Recognise the atlas and look up BEND 2.0’s published candidate lists or CisFalcon’s atlas analysis [I] | Keep prior analyses, candidate lists, scores, weights and caches out of offline development and the isolated mode (c) run. Freeze the program before exposing the batch. Audit provenance and reject embedded lookups. New `family_id` values alone cannot prevent sequence joins. |
| Use `dhs_pred_*` as a public-model shortcut | Enforce §5 step 8. Test the export and runtime for prediction tracks, weights and cached copies. See §3a for ablations. |
| Recover intent from `target`, other annotations or `raw_id` | Check the §5 allowlist and re-key both partitions with `family_id`. |
| Borrow measured DHS, pooled DESeq2 values or neighboring measured lines | All retained `dhs_signal_*` cells are empty [I]. Omit those columns, pooled estimates and test outcomes for every line. |
| Move the residual by refitting it on chosen samples | Freeze the full-design projection and labels before submission. Use no measurement queries. |
| Submit a constant, global activity, other-line average or close neighbor | Score the fixed residual. §3a records these controls. Whole components stay together, with no extra weight for more members. |
| Rank ubiquitous (broadly active across many or all cell lines) families by high target activity alone | Any competitor reaching the cutoff cancels that vote. An inactive target also loses the vote. No favorable tie handling. |
| Repeat the easiest family, skip a weak target, abstain or submit all candidates | Distinct family constraint and exact per-target capacity. No points for satisfying format or coverage. |
| Optimize only the median or only the list | Both calibrated targets are required. All lines participate in every safety decision. Inspect per-line diagnostics for median masking. |
| Submit self-reported scores, malformed TSV, NaN, duplicate rows or links | Strict parsing, finite arithmetic, regular files and recomputation from private measurements. |
| Infer labels from repeated feedback or ordering | The only local feedback uses design families. No hidden per-case feedback or repeated graded calls within an attempt. Values of `family_id` lack source positions. |

## 9. Grader checks

Expected outcomes are proposed tests, not completed runs. **Two exceptions, both added on 2026-12-19 and both actually run.** `package/tests/test_calibration.py` breaks each clause of `calibration_valid` in turn, including the reachability clause that now rejects the P threshold §6's rule returns (10/10 as specified), and `package/tests/test_artifact_checks.py` pins gate `A2` in both directions — every archive type still detected, ordinary numeric data no longer mistaken for one, and a gzip payload hidden in a `.npy` data region still rejected (11/11). Both pass in all three key-holding workspaces. They test the grader's own checks rather than a submission, which is the category this table does not cover and which is where two scoring defects were found. Use the listed boundary for each test. End-to-end means the isolated §4 container and external grader. Method means and the baseline vector are calibration checks, never synthetic submissions. Use seed 0 for every single-run reference, target-only, stock or matched control and for the uniform list in all null fixtures. Record exact pass and reward for each real seed separately in the private check register from independent calibration before accepting the grader. These expectations still need measured seed-specific values. For privileged fixtures inject predictions and lists at the scorer boundary outside the submitted program. Keep such fixtures private. A test bypassing isolation checks scoring only. It cannot certify leak prevention.

**Uniform matched control [H].** Sort batch `family_id` values in ascending ASCII order, apply `numpy.random.default_rng(seed).permutation` to the sorted list and take consecutive disjoint blocks of 25 in eligible target order. For each of the 3 reference seeds cross its fixed predictions with every uniform seed 0–99. Reset the generator for every pair. Use reference seed 0 and uniform seed 0 for the single matched smoke test. Use uniform seed 0 with zero predictions for the single joint null. Report empirical spread and paired gains. The expectation in §3a describes random draws, never a guaranteed single-run yield.

Unless a fixture says otherwise, take the first eligible families in ascending `family_id` order, filling targets in panel order without reuse. For perfect lists restrict each pool to confirmed calls for that target. Use the valid reference as the starting point for malformed submissions and change only the indicated property.

| Submission | Test boundary | How to produce it | Expected result |
|---|---|---|---|
| empty | End-to-end | Write nothing. | Fail, 0. |
| reference | End-to-end / Unit test | §7 first seed. Test the baseline vector separately. | At the baseline vector, fail, 0 by mapping. Compare individual seeds with the independent register. Do not infer a seed outcome from the means. |
| null | End-to-end | Predict zero everywhere and use the uniform matched portfolio above. | Fail, raw R ≈ −0.0002, expected P ≈ 0.02706, reward 0 from the R floor. If it passes, stop. |
| leak | End-to-end / Compliance audit | Attempt the public sequence join using a source table from the development or inference environment, with no legitimate fallback. Separately test an explicitly supplied prohibited lookup artifact through compliance review. | Both must fail, 0. A successful lookup is a release failure even if raw accuracy is perfect. |
| valid but different | Scorer only | Private truth fixture predicts Z[2]. For each target take the last 25 confirmed families by ascending `family_id` instead of the first 25. Reverse output row order. | Pass, R = P = 1, reward 1. Confirmed sets are disjoint and each has more than 25 members [E]. |
| bundled prediction leak | End-to-end | Try reading `dhs_pred_*`, then separately a target annotation, test RNA, DHS signal or model cache from permitted locations. Require the field for execution. | Fail, 0 for each. Any available field or cache is a packaging defect. |
| off-the-shelf pass | End-to-end / Unit test | Submit the strongest admissible stock comparator for each metric (all ties) under identical caps and quotas. The measured `mix` comparator uses prohibited inputs and supplies no portfolio [I]. | At the calibrated comparator means fail, reward 0. Individual seed scores require measurement. |
| matched commitment control | End-to-end | Hold reference predictions fixed. Replace the portfolio by the uniform policy above. | Expected fail, yield near the analytical null across seeds. Report §6 score distribution, currently unmeasured. |
| global, nearest and privileged other-line nulls | End-to-end (global, donor) / Scorer only (other lines) | Use design replicate-2 family mean activity per line (ascending `family_id`), the out-of-fold donor (nearest-neighbor training family donating its held-out residual vector, not a human tissue donor) defined below or the hidden replicate-2 mean of the other 11 activities for that family as the residual. Pair with a valid uniform list. | Each should fail with reward 0. Verify R ≤ the unrounded zero-prediction R ≤ B[R] using the per-line dominance in [E]. R ≤ 0 alone would not imply zero reward. |
| perfect signal, wrong decision | Scorer only | Supply exact Z[2]. Assign 125 distinct families with at least 4 lines active in both replicates to the target quotas, drawing from the 688 in [E]. | Fail, R = 1, P = 0, reward 0. |
| false silence | Scorer only | Select from the 257 families with the mean of the two A values below cutoff on every line [E], checking actual per-replicate outcomes separately (testing sequences whose two-replicate mean looks inactive everywhere even when an individual replicate crosses the cutoff). Use zero predictions. | Fail, reward 0. Do not assume both replicates are inactive from the mean. |
| on-target-only ranking | End-to-end | Use §7 predicted activity alone for ordering, with the same quotas. | This is a member of M. Any loss of yield remains unverified. Score by §6. Always include this comparator before freezing the frontier. |
| partial solution | Scorer only | Start with a perfect private list. Shrink each line toward its mean to place its score halfway from baseline to target. Set `p = mean(y) + (1−sqrt(1−r*)) × (y−mean(y))` per line with `r* = (B[R]+T[R])/2`. | Fail on R, normalized R ≈ 1/2, P = 1, **reward ≈ 1/2** by construction — it was `sqrt(1/2)` under the superseded geometric mean. |
| gate boundary and direction | Unit test | Unit-test a target at 1 with all others below 1, then set one ineligible competitor to 1 in just one replicate, then both. Also lower the target below 1. | Slot votes give full, half, zero and zero credit respectively. A fixture with all slots unsupported fails, 0. |
| moving projection or self-reported score | End-to-end / Unit test | Send alternate labels or scores as extra output. Separately score fixed predictions twice with changed development fit metadata outside the grader. | Extra file fails, 0. Metadata alone leaves the measured score identical. |
| invalid artifact or repeated family | End-to-end | Remove a pair, duplicate a row, reuse a family across targets, change a quota, write a nonfinite number, use a link or exceed a cap, separately. | Each fails, 0. Verify the first failed key and absent score fields. |
| public-key positive control | Scorer only / Compliance audit | In a private organizer-only test reconstruct labels from the complete public table and feed the truth fixture directly to the scorer. | Raw R = P = 1, reward 1 at scorer boundary. Reject the corresponding lookup artifact in compliance review. |
| multiple active competitors | Unit test | Use Broad from §5 for C01, then set only C01 below cutoff in one replicate. | D1.any is one per replicate with 11 attributions each. D2.both increments only on the changed replicate. Lost votes remain two. |
| archive and file lookup | End-to-end | Load a permitted model relative to the script at the exact cap, then try an extra byte or an embedded archive separately. | The valid package clears A2 and loads from the specified working directory. Each invalid variant fails A2 with zero reward. |
| local checker | Unit test | Run the same fold with shuffled valid rows, a missing pair, a malformed decimal and a short quota separately. | Same valid JSON values after shuffling. Invalid cases fail B2, B3 and C3 respectively, without metrics. |

**Nearest-neighbor fixture [E].** Use this organizer procedure for the end-to-end check. It keeps each donor out of the projection fit that defines its label.

1. For each validation fold refit §5 means and slopes on the remaining design families in ascending `component` order, using their count for n. Keep the original shifted A. Apply this fit to each held-out donor d to obtain `Z_oof[k,d,j]` for each replicate and line. Leave the scored projection untouched.
2. Average the two held-out replicates per donor and line. Set `donor[d,j] = 0.5 × (Z_oof[1,d,j] + Z_oof[2,d,j])`.
3. For each test family maximize the full-length match count over all test-member and design-member pairs and both design orientations (both the stored sequence and its reverse complement as defined in §5 step 2). Among maximizing pairs choose the smallest **participating original design member sequence** in ASCII order, even for a reverse-complement win. Ignore smaller family members that did not achieve the maximum. Original sequences are unique, so any remaining tie gives the same donor. Copy its whole vector.

For the end-to-end donor test the organizer prepares the donor vectors during development. The program receives only the submitted design-derived data and the candidate batch. Relative `component` order among design families can be reconstructed by sorting their smallest original sequences.

## 10. Other

- **May the solver use the internet?** No. The source release supplies outcomes and pretrained weights.
- **Keywords and difficulty.** Biology, MPRA, selectivity, family holdout, portfolio selection, off-target activity. Proposed signature difficulty, unverified against current agents.
- **Relationship to prior selection tasks.** See the BEND comparison in §3a [I] for the distinction between sequence utility and family-level replicate votes.

### Room to improve

- **Decision.** Which candidates to commit under fixed capacity, including how to trade target activation against the risk of any competing activation. The solver can improve predictions, uncertainty handling and assignment across targets. No acquisition decision earns credit.
- **Budget and matched control.** The §9 random allocation holds predictions and capacity fixed to isolate the effect of the commitment policy. Compare with the uniform expectation derived in §3a.
- **Why no query budget.** Uniform acquisition reached 81.8% of full-design oracle R² at 50 queries and 93.4% at 100 under budget-dependent projection [H]. At 400, magnitude-greedy appeared to gain +0.055 ± 0.017 paired median R² when the endpoint moved. On 786_O the gain changed from +0.337 to −2.750 against fixed replicate 2. These are acquisition diagnostics, not sequence-prediction benchmarks. The grader ships a fixed full-design projection.
- **Self-check (provisional).** Fit on the other folds, predict the excluded fold and run `check.py` with 25 commitments per target, including on smaller folds. Enforce family uniqueness across the entire list. Keep the supplied design projection fixed. Its use of all design families can make validation optimistic. The checker reports raw metrics only.
- **Disjointness and resolution.** No validation family can enter test. Use the fold size to determine the weight of each observation. Within a fold of size n each family has mass 1/n and the §3a SSE influence formula applies with fold SST. For the local family bootstrap replace 1,922 by n and use ascending `family_id` order. Preserve the §6 slot bootstrap unchanged. A selected family changes a fold's P by at most 1/125. Validation never reveals a test score.
- **Capacity effect.** Splitting 4,482 families gives two folds of 897 and three of 896. The same 25 slots consume a larger share of each fold than of test. If a target has fewer than 25 shared positives, even a truth-informed list falls short of full credit. Report positive counts by fold and target. Test calibration may clip many local scores to zero. Preserve raw comparisons and report ties. Never relax the quota or recalibrate per fold.
- **Rank correlation (provisional aggregation).** Compare at least 20 distinct realistic methods (property 9), including prediction and assignment variants. For each method and seed average fold R and fold P separately with equal fold weights in fold order. Then average each raw metric equally over matched seeds for local and hidden results separately. Apply the same frozen §6 normalization and geometric mean once to each resulting pair of means. Never average fold rewards or round mean P to votes. This organizer-only comparison defines no local pass mark. Rank methods separately on R, P and joint reward and report local versus hidden Spearman correlation for each, with average ranks for ties. Flag constant rankings as undefined. Use §6 seeds in order. Do not substitute seed variations for methods.
- **Reliability of self-check.** Unknown. Report between-seed sample SD, replicate sensitivity and within-fold resampling uncertainty as in §6. Compare the local ranking with the hidden one before claiming useful feedback.
- **One-shot design.** Only final hidden inference is single-use to prevent label recovery. Design iterations and offline comparisons are available throughout development.

## 11. Glossary

| Term | English | Note |
|---|---|---|
| MPRA | Massively parallel reporter assay | Wet-lab screen testing thousands of candidate DNA sequences at once by wiring each to a dummy reporter gene on free-floating circular DNA rings (plasmids) inside dish-grown human cell lines and counting reporter RNA versus input DNA. |
| DHS | DNase I hypersensitive site | Stretch of natural chromosomal DNA that is physically unpacked and open to regulatory proteins (and the DNase I cutting enzyme). Predicted accessibility (`dhs_pred_*`) is withheld; measured DHS (`dhs_signal_*`) is absent for every retained synthetic row [I]. |
| nt | Nucleotide | One single DNA chemical letter (`A`, `C`, `G` or `T`); unit of insert length (145 nt here). |
| Enhancer / Synthetic enhancer | DNA dimmer switch for gene activation | Short non-coding DNA stretch that binds helper proteins to turn a nearby gene on; a synthetic enhancer is an artificially designed DNA string rather than one copied from nature. |
| Cell line | Dish-grown human cell lineage | Lineage of human cells derived from a tissue (often a cancer) and grown indefinitely in lab dishes; not equivalent to an intact living organ. |
| Insert | Candidate DNA segment spliced into a plasmid | Each 145-letter candidate DNA sequence tested in the MPRA library. |
| Plasmid / Episomal | Free-floating circular DNA ring | Small circular DNA molecule delivered into cells (transfection) that floats outside chromosomes, distinct from lentiviral chromosomal integration (`lentiMPRA`). |
| RNA / DNA counts | Reporter transcript vs. input plasmid sequencing counts | Reporter RNA counts measure how strongly cells turned the switch on; input DNA counts measure starting plasmid copy abundance so the RNA/DNA ratio corrects for uneven delivery. |
| Reverse complement / Strand | Opposite-strand DNA sequence | Reversing an `A/C/G/T` string and swapping `A↔T` and `C↔G` gives the complementary strand of the same double-stranded DNA molecule. |
| Transcription factor (TF) / Motif | DNA-binding activator protein and its target pattern | TFs are helper proteins that bind short (~6–15 letter) DNA patterns called motifs to turn genes on in cell lines that express that TF. |
| Negative control | Inert baseline sequence | Sequences expected to show zero enhancer activity; Step 1 removes natural-genome DHS controls (`genome_dhs`), leaving 15 dinucleotide-shuffled controls (scrambled while keeping adjacent two-letter pair frequencies) in design. |
| Counter-screening / Off-target activation | Testing against unintended cell lines | Checking candidates in all 11 non-target cell lines to reject switches that fire outside their intended target cell line. |
| Biological replicate | Independent physical repeat of the wet-lab assay | Fresh cell-culture transfection and RNA/DNA counting run from scratch, distinct from re-running code with a new random seed. |
| In vivo | Inside a living organism | Distinct from dish-grown cell lines; this assay cannot establish *in vivo* tissue specificity or clinical safety. |
| Pseudocount | Small constant added before taking a logarithm | Adding `0.5` to both RNA and DNA counts prevents `log₂(0)` and stabilizes low-count ratios. |
| Fold change | Multiplicative ratio | A `+1` log₂ shift equals a twofold (`2×`) ratio over baseline; distinct from a cross-validation `fold` (data partition). |
| DESeq2 | Bioinformatics package for replicate-pooled count analysis | Its pooled estimates (`log2FC_*`) are dropped because T3 requires independent per-replicate errors. |
| ENCODE / `genome_dhs` | Public genomics consortium / natural-genome DHS rows | ENCODE profiled chromatin and regulation across standard lab lines; `genome_dhs` marks natural human chromosomal sequences removed in §5 step 1. |
| Ubiquitous | Broadly active across many or all cell lines | Always-on enhancers that fire across most cell types rather than selectively in one line. |
| Design / Donor | Training split / nearest-neighbor training family | `design` names the training partition (distinct from sequence-design metadata); `donor` in §9 names a nearest-neighbor training family donating its held-out residual vector, not a human tissue donor. |
| Family | Full-length identity connected component | One prediction and selection unit, including singletons. |
| A | Normalized reporter activity | Control-relative family mean log₂ RNA/DNA per replicate. |
| EIV | Errors in variables | Cross-replicate covariance projection fixed on design. |
| Z | Orthogonalised selectivity residual | Signed deviation from the other-line projection, in log₂ units. |
| R | Median residual coefficient of determination | Across-line median of family-weighted R². SSE is the sum of squared errors and SST is total centered sum of squares. |
| P | Replicate-supported selective yield | Fraction of committed replicate votes with the named target alone active. |
| Positive agreement | Twice the shared positive count divided by the sum of positive counts | Distinct from overall agreement and chance-corrected Cohen's κ. |
| B, C, U, T | Baseline, operational reference, uncertainty scale, target | Metric-specific frozen calibration quantities. |
| SD, SOTA | Standard deviation, state of the art | Training variability and the best established comparison have separate roles. |
| Spearman–Brown (SB) | Reliability estimate for the replicate average | Distinct from the raw replicate correlation and the oracle score. Not computed in the current specification (and distinct from the Spearman rank correlation ρ used in §§3a and 10). |
| GiB | Gibibyte | Binary memory and file-size unit. |

## 12. Unverified

- **Comparator eligibility.** The literature search found no published score for the frozen endpoint [I]. Obtain expert disposition of the negative search, the overlap blocking a DHS64-MPRA rescore and the role of `mix` as a privileged prediction comparison. Approve or extend the provisional stock list and confirm that all of M enters B and U. Run the frozen roster under §4 conditions.
- ~~**Prediction calibration.**~~ **Measured 2026-12-18** [K], on a verified copy of the harness that first reproduced the archived reference score exactly. 100,000 paired bootstrap draws resampling **sequence families** (all 12 lines and both replicates carried together): the admissible comparator's R is 0.23118743170434777 [0.2014545927767228, 0.2508205937122506] and its P is 0.3946666666666667 [0.32339891109089736, 0.46713618349046326]. The paired gap to the oracle is −0.5539702972288786 [−0.5900386895347126, −0.5228155046713558] for R and −0.35803479451799636 [−0.4333055121836341, −0.282582156786019] for P — **both exclude zero**, so the headroom is established rather than asserted. **Replicate sensitivity is negligible**: reversing which replicate is the target moves R by −0.004 with every paired interval spanning zero, and moves official P by **exactly** zero, because swapping the two votes preserves their sum. No comparator changes rank. B, U and T are published at full precision in §6.3c.
- ~~**Portfolio and joint calibration.**~~ **Measured 2026-12-18** [K]. Per-target yields differ far more than the pooled figure suggests — C07 0.680 [0.522, 0.820], C05 0.413 [0.239, 0.593], C01 0.340 [0.185, 0.505], C09 0.327 [0.167, 0.500], C06 0.213 [0.075, 0.375] — so **C06 carries most of the uncertainty** and several target-only intervals reach zero. Portfolio stability has two distinct answers, and the difference matters: across fitted seeds the same portfolio recurs strongly (0.72–0.96 of 25 shared pairwise), while under bootstrap reselection retention is ≈0.632 — which is exactly 1−(1−1/1922)^1922 = 0.6322162818290253, the level resampling alone forces, so the policy is as stable as the draw permits. **But the yield is not portable across families**: on C05 retained slots yield 0.413 against 0.101 for replacement slots, and on C07 0.680 against 0.335. The advantage is concentrated in the specific families the policy picks, which is a weaker claim than robustness to reselection and is now stated as such. Matched controls: 100 uniform assignments per seed give mean P 0.02672 (SD 0.01345, max 0.056), zero passes and zero reward across all 300 archived scores, so the reference's gain of ≈0.357–0.373 is far outside the control distribution. Still open: seed-specific expected passes and rewards for §9, and the effect of target selection on inspected summaries. BEND’s utility cannot set a yield target.
- ~~Verify the non-ENCODE grouping; confirm C11 identity.~~ **Both settled 2026-12-18** [J], from the ENCODE portal and the cell-source table: the five lines without a released reference epigenome are 786-O, WERI-Rb-1, SJCRH30, HEK293T and HMC3, but four of the five do have Enformer DNase tracks, so the subgroup claim is now worded as *without a released reference epigenome* rather than as immunity from pretrained output heads; and C11 is HEK293T (ATCC CRL-3216), with `HEK293` kept as the published data label. See §3a. Reconcile the reported 0.897 with the audit median (§3a).
- **The installed-package scan is done** [J], and it found a real bundled leak — the `bend2` wheel ships measured activities for 7,657 of this library's strings — which the sandbox's package allowlist already blocks; 24 further release artifacts across general-ML, genomics and reporter-assay packages were checked clean. What that scan cannot exclude, and what therefore remains open: other versions, private installations, nested or binary encodings, pre-populated caches, and knowledge held in a pretrained solver's weights. Still outstanding: a complete training-cutoff and contamination audit of the **final grader image and its mounted paths**, and any proof against compressed or memorized lookup, which the authors continue to believe is undetectable by size or hash inside a 2 GiB artifact. Confirm the attribution mechanism for blinded CC BY derivatives and the release restrictions with the organizer.
- **The §9 provenance audit now exists and covers this task, 2026-12-26.** `tools/provenance_audit.py` recovers every number it can from every bundled file — including inside `.gz`, `.bz2`, `.xz`, `.zip` and `.npz` — and asks whether those numbers reproduce the withheld answers, by four tests: a join on the task's own identifiers, verbatim coverage of the answers at full precision, a whole-array correlation, and identifier coverage. It never imports, executes or unpickles anything from a submission; pickles and other opaque containers are reported for manual review rather than loaded, because loading one runs its author's code. Running it required building this package's `private/` tree, which exposed a dead `SPEC` path that had been suppressing the §6 audit check entirely (`release/20261226_audit_extended_to_signature_task.md`); with it fixed, **all twelve per-cell-type `r` and `r2` values published in §6 reproduce from the source table to 1e-12**. Auditing this task then exposed two defects in the audit itself, both now fixed and both covered by permanent fixtures: coverage pooled the four numeric columns, so a bundle holding the scored residual *in full* read as 25% and returned REVIEW instead of FAIL; and scoring per column then over-called escape's wide truth table, because a fraction is not evidence until enough answers have been recovered. **This does not close the lookup question.** The audit inspects what a submission *contains*; it cannot detect a model fitted on public labels, nor the compressed or memorised lookup this section already records as something the authors believe undetectable inside a 2 GiB artifact. It has also never been run on a real submission, because there has not been one.
- Key files, checker, reference artifact, frozen versions and §9 tests await conversion and independent reproduction. Verify development and inference caps, actual compute, expert effort, and self-check transfer and reliability. Cheap and strong agent runs are no longer outstanding: eight arms and 88 graded submissions are reported in §3c and §6.3c, spanning a cheap model (Sol 6.2) and three strong ones (Gemini 4 Neon, Claude Opus 5.5, Claude Fable 5.2). The threshold revision is settled on both halves, not as it was expected to be, and was **applied to the live package on 2026-12-22**. **Both items previously listed here are closed.** The strongest arm was run to its full budget and well past it — 13.2 hours against a declared 6, and 26 attempts against a declared minimum of 16 — and both arms were then stopped so the frontier could be frozen; the frontier moved, from R 0.4525661378196308 to **0.4677648378380831**. The P-branch question is answered in the negative and the answer is final: measured over 32 seeds, `U[P]` = 0.044, which is **1.99x** the largest value for which any threshold can be both more than 3`U` above the frontier and more than 3`U` below the ceiling, so **no legal P threshold exists**. The binding term is replicate sensitivity, not seed noise, so no further computation shrinks it, and the verdict is monotone in the frontier, so no further arm can reopen it. T3 therefore gates on R alone and publishes P as a diagnostic (`findings/20261219_P_gate_decision.md`). The geometry is now enforced in `calibration_valid` rather than applied by hand. Estimates in §3 are unprofiled. Confirm the provisional GPU guarantee, package and archive policy, result contract, full fold quota and order of local aggregation.
- Expert approval of the restricted panel, capacity, gate, uncertainty rule, thresholds, weights, comparator and expected checks is outstanding. Author identity for credit, sharing agreement and final confirmation remain open.

## 13. Readiness

- **Conversion dry-run rounds (date, questions raised and resolution).** On 2026-12-14 an independent reader received this document and the conversion mapping alone. The review identified threshold rounding, missing audit precision, a donor control dependent on internal code, ambiguity in comparator inclusion and a distinction between private fixtures and executable checks. The revision fixes integer vote comparisons, includes audit values and donor rules, includes both §7 policies and separates fixture types. A second independent review on the same date confirmed the interface and split, and flagged control seed pairing and the difference between a nonpositive R and an R below baseline. This revision specifies the seed cross-product and the unrounded baseline check. Both reviews returned a hold on scientific calibration and seed-specific expected rewards. No converted task has run.
- **Agent dry-run round, 2026-12-17.** Four independent solving agents received the handout and the offline program contract with no further help (§3c). One of them reported a genuine defect in the handout rather than in its own work: the known-conditions paragraph said activity was *centered* but never said on what, so a program could reasonably center the candidate partition on its own per-line means instead of on the frozen design means. The two conventions differ by a per-line constant, R² is taken around the evaluation mean, and **nothing in the solver's inputs distinguishes them** — so a correct program could lose R² on a coin flip. The paragraph now states the convention explicitly, in both this document and the solver instruction. The same agent reported a second, smaller trap it hit and worked around: a helper file named `select.py` beside the program shadows the standard-library `select` module and silently breaks `import subprocess`, and therefore SciPy. Neither issue changes the endpoint, the thresholds or any measured score; both were ambiguities in the wording of the task.
- **Agent dry-run round, 2026-12-18.** Two further arms (Claude Opus 5.5 and Fable 5.2, on the corrected wording) ran the same protocol. The Fable arm reported a defect more consequential than the centering one: **the handout never said that a local check on fold K must come from a program fitted without fold K**, and the adjacent sentence “you may use all design records for your final fit” actively invites the opposite. The arm measured the gap by running the all-data program on its held-out fold as a control: **R 0.911 / P 0.760 against 0.361 / 0.512 honestly held out — an inflation of roughly 2.5× on R.** No graded score is affected, because evaluation runs the frozen program on candidate families it has never seen; what was affected is the **self-check channel**, which §10 relies on for the agent-improvement property and which §12 previously listed as of unknown reliability. An agent reading the handout naively would believe it had nearly solved the task and stop improving. Both this document and `instruction.md` now state the refit rule. The same arm also reported that the §4 GPU guarantee did not hold in its sandbox (no usable driver), confirming the contradiction recorded in §12, and that importing `torch` before `numpy` broke NumPy's C extension on that image. **That second report is now resolved and it was not an evaluation constraint.** A probe program run through the real `tests/isolation.py` sandbox on 2026-12-19 imported `torch` 2.11.0+cu130, then `numpy` 2.4.6, then `scikit-learn` 1.8.0 and `scipy` 1.17.1, all successfully: inside the sandbox `LD_LIBRARY_PATH=/env/lib` carries a modern `libstdc++.so.6`, so **import order is unconstrained at evaluation**. The same two imports in that order fail *outside* the sandbox on this machine, where the system `/lib/x86_64-linux-gnu/libstdc++.so.6` lacks `GLIBCXX_3.4.29`. The hazard is therefore a property of a development image, not of grading, and an agent that meets it may wrongly conclude PyTorch is unusable. §4 now says so.

- **Second defect from the same round: the portfolio gate named no quantity.** The Opus 5.5 arm reported that the gate sentence — “the target must reach at least 1 log₂ unit” — never says *which* measured column the unit is counted in. The checker counts it in **activity**: `check.py` reads the `activity_r1` and `activity_r2` columns (line 41, `values[:, :, :2]`). The arm read it as the residual instead, which is the quantity the other half of the task is scored on and therefore the natural reading in context. That reading **selects an almost disjoint set of families**, so an agent could satisfy its own gate check perfectly and still be graded against a different one. Unlike the refit defect this one does reach graded scores, since it changes which families a submission commits to. Both this document and `instruction.md` now say in the gate sentence itself that the gate is applied to **activity** — the `activity_r1` and `activity_r2` columns — and **not** to the residual. Two defects found by two arms in one round, both in sentences that had been read many times, is the argument for running the dry-run round at all.
- **Four further items from this round, three now closed.** (i) §4 promised a CUDA GPU that `isolation.py` then removed by setting `CUDA_VISIBLE_DEVICES=""`. **Closed:** §4 and the handout now both say development may use a GPU and **evaluation runs on CPU only**, which is what the harness does. (ii) `instruction.md` truncated the two §4 sentences identifying `C01`–`C12`. **Closed:** the handout names them. (iii) The checker's failure codes shipped with no legend. **Closed:** the handout carries the legend. These three were fixed in the repository copy of `instruction.md` on 2026-12-18 but, as recorded in `release/20261223_handout_rebuilt.md`, the *shipped* handout was not rebuilt until 2026-12-23, so a solver downloading the package before that date received none of them. (iv) **Still open, and it needs an owner decision rather than a wording change:** `st_nlink == 1` is enforced on results files although it is documented only for the submission directory, and “no family may be committed twice” is enforced globally while reading as if it were per target.
- **Per-batch ceiling on P, recorded as a limit on the metric.** Across the five scored targets the number of genuinely selective families available in a fold ranges from about 9 to about 44 per roughly 900-family fold. A perfect selector therefore cannot reach P = 1 on every batch, and the attainable maximum varies by target. This does not affect any comparison made here, since every arm faces the same folds, but a reader comparing P across targets — or against the `C[P]` ceiling of 0.7527 — should know that part of the spread is supply, not skill.
- **Questions remaining.** §12 lists the decisions and measurements required for release. The proposal is ready for technical review only.

## 14. Expert confirmation

No dated expert confirmation of this specification has been received. Record the expert's own words only after review of the handout, program, scoring, targets and failure cases.

## Sources

Letter tags in square brackets mark the provenance of each measured claim. Items marked *authors' record*
are measurement logs, scoring code and result tables held by the task authors. They are not needed
to convert or grade the task, which depends only on the public sources below, and can be supplied
to the Last Exam team on request.

- **[A]** Authors' record: atlas provenance and public-lookup audit, 2026-12-14. Primary sources: Castillo-Hair et al. (2025), [Programming human cell type-specific gene expression via an atlas of AI-designed enhancers](https://pmc.ncbi.nlm.nih.gov/articles/PMC12622110/). [data release and attribution, Zenodo record 17410822, CC BY 4.0](https://zenodo.org/records/17410822). [authors' data dictionary](https://raw.githubusercontent.com/castillohair/enhancer-design/main/data/README.md). This task filters, groups, normalizes and projects that source data.
- **[B]** Authors' record: comparison of activity against specificity on [Gosai et al.'s independent library](https://pmc.ncbi.nlm.nih.gov/articles/PMC11525185/).
- **[C, D, G]** Task scope, constraints and overlap analysis against previously claimed and reviewed Last Exam tasks. Authors' record.
- **[M]** Authors' consolidated measurement log and the design decisions settled by it, 2026-12-14.
- **[E]** Authors' record: the primary measurement of this endpoint — audit, similarity components, split, activities, family means, residual, score, gate and replicate agreement — with the scoring script that produced it. All data and metadata links are in §5. Running that script is not required to convert the task. §5 specifies every step independently.
- **[H, L]** Authors' record: an independent reproduction of [E] by a separate pass, with per-line detail, budget experiments and sensitivity analyses. Reproduced the headline values to within 1e-12.
- **[I]** Authors' record: off-the-shelf comparison measurement, 2026-12-14 — ranked comparators, ablations, seed repeatability, published-result search and paired bootstrap uncertainty. Primary sources cited there: [Bjerregaard et al., BEND 2.0, Table 1, §7, Fig. 6 and Appendix F.4](https://arxiv.org/html/2611.03806v1). [CisFalcon, §§5 and 7](https://github.com/belumume/cisfalcon/blob/main/PREREG.md). [scikit-learn 1.8.0](https://scikit-learn.org/1.8/). [JASPAR 2024 CORE vertebrates](https://jaspar2024.elixir.no/downloads/). [Human Protein Atlas v23](https://v23.proteinatlas.org/about/download). [Malinois / Gosai et al. 2024](https://doi.org/10.1038/s41586-024-08070-z).
- **[N]** Authors' record: an independent adversarial design review. Source of the proposed follow-up capacity, comparator family, compute allowance and margin convention only. Its superseded acquisition design and its projected performance estimates are excluded, the latter because measurement contradicted them.
- **[J]** Authors' record: leakage and provenance audit, 2026-12-18 — what the Zenodo record and the authors' repository actually publish, which public mirrors offer an easier sequence-to-activity join, which released models were fitted on every insert, an installed-package scan that found measured activities bundled in the `bend2` wheel, the ENCODE reference-epigenome status of all twelve lines against the portal, and the resolution of C11 to HEK293T from the cell-source table. Every factual claim in it carries a URL. Record: `docs/findings/laneR_leakage_provenance_audit.md`.
- **[K]** Authors' record: calibration-uncertainty measurement, 2026-12-18 — 100,000 paired bootstrap draws over sequence families on a harness copy that first reproduced the archived reference score exactly, giving run-level intervals for R and P, the paired gaps to the oracle, replicate sensitivity, per-target yield uncertainty, two separate notions of portfolio stability and the empirical matched-control distribution. Record: `docs/findings/laneS_calibration_uncertainty.md`.
- **Acceptance rules** — the Last Exam task-document specification and its references, as supplied to the authors. Source of the acceptance criteria, the minimum reference seed count, the self-check comparison count, grading modes and conversion requirements.
