# Lane S | Calibration uncertainty

## 1. Run-level uncertainty

**Reference R = 0.23256387110351728 with 95% interval [0.20199372792342207, 0.251315816470881]. P = 0.4 with fixed-commitment interval [0.32246502454417947, 0.47862450002673773] and reselection interval [0.312, 0.412].** The reference is margin/0. Margin has the highest three-seed mean P and ties target-only on R. The paired margin mean minus oracle intervals are [-0.5900386895347126, -0.5228155046713558] for R and [-0.4333055121836341, -0.282582156786019] for fixed P. Both exclude zero.

**Verification.** I copied the package with `cp -a`. Before any analysis, the dry-run grader reproduced the entire `private/calibration/margin/0/score.json` exactly, including reward 0.02698354331400117 and pass 0. The verifier checked the manifest. Then `measure.py read_runs` reproduced all six archived full scores using `package/tests/grade.py raw` and `result`, and verified the frozen predictions and portfolios against the model files. The admissible roster is `package/solution/train.py POLICIES` and `package/calibrate.py derive`. Both policies were available at seeds 0, 1 and 2. No comparator was omitted.

**Sampling.** Each of 100,000 draws samples 1,922 of the 1,922 test sequence families with replacement in `tests.grade.Key.order` order using NumPy `default_rng(2026)`. One multiplicity vector carries all 12 lines, both replicates, both policies, all seeds and the oracle. The models and residual projections stay fixed. For R, each line's R² uses its own resampled replicate 2 mean and weighted residual sum of squares. R is the median over the 12 lines. Each policy mean averages the three scores inside each draw. Seed variation and repeat execution of a fixed pipeline are separate from this test-family uncertainty.

**Two P measurements.** Full-pool P counts both replicate votes on all 125 commitments and divides by 250. For fixed commitments, each target's bootstrap yield divides the multiplicity-weighted votes of its 25 original members by twice their total sampled multiplicity. P averages the five target yields equally. This preserves the shared family draw across overlapping portfolios. For reselection, a sampled family can fill only one slot, even if drawn repeatedly. The frozen policy runs on the distinct families present, fills 25 slots per target, and earns two votes per slot at most. This measures sensitivity to a smaller available pool. Its mean can shift from the full-pool score. Its percentiles describe that distribution. No draw required dropping or retrying. The grader’s built-in `bootstrap_p` independently samples slots within each target, so its intervals are not used here.

**Oracle.** As in `package/build.py audit` and `package/calibrate.py derive`, R predicts replicate 2 with replicate 1. For each target let a and b count supporting families in replicates 1 and 2, and c count the intersection. Oracle P averages c/a and c/b across both directions and all five targets. All three counts are recomputed with the same multiplicities. This privileged agreement statistic has no 25-family portfolio. Both P gaps use the same oracle. The comparator is fixed by the recorded three-seed means before resampling.

Intervals use linear 2.5th and 97.5th percentiles (`report.py ci`). They are marginal for each quantity. A mean row averages seed scores without fitting an ensemble. The oracle row reports its agreement interval in the fixed P column.

*Run scores and 95% percentile intervals · 100,000 paired bootstrap draws, unit = sequence family with all 12 lines and both replicates. Source `measure.py bootstrap, r_draws, fixed_yields, reselect, oracle_p → report.py score_table`.*

| Policy/seed | R | R interval | P | Fixed P interval | Reselected mean | Reselected interval |
| --- | --- | --- | --- | --- | --- | --- |
| margin/0 | 0.23256387110351728 | [0.20199372792342207, 0.251315816470881] | 0.4 | [0.32246502454417947, 0.47862450002673773] | 0.36314196 | [0.312, 0.412] |
| margin/1 | 0.2295493970481406 | [0.20008144865294936, 0.2500983592155614] | 0.384 | [0.30979076939382416, 0.45964436120265617] | 0.34564088 | [0.292, 0.396] |
| margin/2 | 0.23144902696138547 | [0.20167337247040557, 0.2515900590932772] | 0.4 | [0.3237141022920204, 0.47783391109113355] | 0.345087 | [0.296, 0.392] |
| **margin mean** | 0.23118743170434777 | [0.2014545927767228, 0.2508205937122506] | 0.3946666666666667 | [0.32339891109089736, 0.46713618349046326] | 0.3512899466666667 | [0.304, 0.3973333333333333] |
| target-only/0 | 0.23256387110351728 | [0.20199372792342207, 0.251315816470881] | 0.172 | [0.11975497807818782, 0.22751899173005957] | 0.20511148 | [0.168, 0.244] |
| target-only/1 | 0.2295493970481406 | [0.20008144865294936, 0.2500983592155614] | 0.188 | [0.13429216959511078, 0.24526632306272847] | 0.20205144 | [0.164, 0.24] |
| target-only/2 | 0.23144902696138547 | [0.20167337247040557, 0.2515900590932772] | 0.176 | [0.1250756673881674, 0.22971430887952626] | 0.19404304 | [0.156, 0.232] |
| **target-only mean** | 0.23118743170434777 | [0.2014545927767228, 0.2508205937122506] | 0.17866666666666667 | [0.129549701600898, 0.2307764706260424] | 0.20040198666666667 | [0.164, 0.236] |
| Oracle | 0.7851577289332263 | [0.7551631180054541, 0.8091235573745538] | 0.7527014611846631 | [0.7088033535141272, 0.7936211360985945] | — | — |

*Paired differences from the oracle and 95% percentile intervals · 100,000 paired bootstrap draws, unit = sequence family with all 12 lines and both replicates. Source `measure.py bootstrap → report.py gaps`.*

| Minus oracle | ΔR | ΔR interval | ΔP | Fixed ΔP interval | Reselected ΔP interval |
| --- | --- | --- | --- | --- | --- |
| margin/0 | -0.552593857829709 | [-0.5896884562756803, -0.5221479949045684] | -0.35270146118466306 | [-0.4337683105906709, -0.27127800251511386] | [-0.44910225864738945, -0.3305874415318166] |
| margin/1 | -0.5556083318850857 | [-0.5912137226809266, -0.5236719968357059] | -0.36870146118466307 | [-0.4473786952649797, -0.28925215046075947] | [-0.468087877771462, -0.346240514305141] |
| margin/2 | -0.5537087019718409 | [-0.5894522085748154, -0.522410144094144] | -0.35270146118466306 | [-0.43225792700518456, -0.2721617404909943] | [-0.4664065850658639, -0.3496983191629428] |
| **margin mean** | -0.5539702972288786 | [-0.5900386895347126, -0.5228155046713558] | -0.35803479451799636 | [-0.4333055121836341, -0.282582156786019] | [-0.45901760890306953, -0.3446768029069074] |

The margin seed mean trails the oracle on both metrics. Both policies have identical R on every draw, so the paired margin minus target-only R difference is exactly 0 with interval [0, 0]. Their seed-mean P difference is 0.216 with fixed interval [0.12987300692965772, 0.3028901918931876] and reselection interval [0.09466666666666666, 0.20666666666666667]. All differences use subtraction within the same draw before taking percentiles.

**Monte Carlo check.** The expected count in each 2.5% tail is 2,500. The binomial standard error on the probability scale is 0.0004937104414532875. The two halves below check the endpoints directly. The largest absolute endpoint change between halves for these six intervals is 0.0009079493479516865. Both halves give the same signs for the oracle gaps. Finite simulation and the discrete vote grid still affect the last digits. All decimals use round-trip binary64 precision, with exact fractions for counts where indicated.

*Reference intervals and margin mean gaps, two halves of the same run (50,000 draws per half) · 100,000 paired bootstrap draws, unit = sequence family with all 12 lines and both replicates. Source `report.py gaps`.*

| Quantity | First half | Second half |
| --- | --- | --- |
| R | [0.20199474509037776, 0.2513195168707032] | [0.20198728672235539, 0.25130067584150245] |
| Fixed P | [0.322416235544513, 0.47840559964772866] | [0.32260246914841456, 0.4787669468296155] |
| Reselected P | [0.312, 0.412] | [0.312, 0.412] |
| Mean ΔR | [-0.5898178540713223, -0.5227738011619991] | [-0.5902843705981492, -0.52286017377927] |
| Mean fixed ΔP | [-0.4331916025706772, -0.28298412665258865] | [-0.4334566434983391, -0.28207617730463697] |
| Mean reselected ΔP | [-0.4592245332560158, -0.3446661172491339] | [-0.45869250397306377, -0.344685746844785] |

## 2. Replicate sensitivity

**Reference ΔR = -0.00458565601754185 and official ΔP = 0. Neither policy changes rank.** Both policies share predictions at each seed. The R seed order remains 0, 2, 1. Margin has higher single-replicate yield at every seed and target under either replicate. Within margin, the single-vote lead switches from seed 0 on replicate 2 to seed 2 on replicate 1. The official P scores tie those two seeds at 0.4.

`package/tests/grade.py raw` uses replicate 2 for R and both votes for P. I rescored the same predictions against replicate 1, holding every commitment fixed. The two single-vote columns expose the change that disappears when both votes count. Target-only/2 falls from 0.216 to 0.136 on that diagnostic. For the oracle, reversing R also reverses the predictor. The oracle single-vote columns use the other replicate’s supported set as the denominator.

*Rescoring the frozen outputs, changes are replicate 1 minus replicate 2 · 0 bootstrap draws, unit = sequence family with all 12 lines and both replicates. Source `package/app/input/check.py r_squared, measure → measure.py bootstrap → report.py sensitivity`.*

| Policy/seed | R₂ | R₁ | ΔR | Official P either way | ΔP | Yield₂ | Yield₁ | Δyield |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| margin/0 | 0.23256387110351728 | 0.22797821508597543 | -0.00458565601754185 | 0.4 | 0 | 0.408 | 0.392 | -0.016 |
| margin/1 | 0.2295493970481406 | 0.22627964097684994 | -0.0032697560712906526 | 0.384 | 0 | 0.392 | 0.376 | -0.016 |
| margin/2 | 0.23144902696138547 | 0.2272366312023592 | -0.004212395759026266 | 0.4 | 0 | 0.4 | 0.4 | 0 |
| **margin mean** | 0.23118743170434777 | 0.22716482908839486 | -0.004022602615952914 | 0.3946666666666667 | 0 | 0.4 | 0.3893333333333333 | -0.010666666666666666 |
| target-only/0 | 0.23256387110351728 | 0.22797821508597543 | -0.00458565601754185 | 0.172 | 0 | 0.208 | 0.136 | -0.072 |
| target-only/1 | 0.2295493970481406 | 0.22627964097684994 | -0.0032697560712906526 | 0.188 | 0 | 0.224 | 0.152 | -0.072 |
| target-only/2 | 0.23144902696138547 | 0.2272366312023592 | -0.004212395759026266 | 0.176 | 0 | 0.216 | 0.136 | -0.08 |
| **target-only mean** | 0.23118743170434777 | 0.22716482908839486 | -0.004022602615952914 | 0.17866666666666667 | 0 | 0.216 | 0.14133333333333334 | -0.07466666666666667 |
| Oracle | 0.7851577289332263 | 0.7979131541555948 | 0.0127554252223685 | 0.7527014611846631 | 0 | 0.8015902199834073 | 0.7038127023859189 | -0.0977775175974884 |

*Paired 95% intervals for replicate 1 minus replicate 2 with commitments fixed · 100,000 paired bootstrap draws, unit = sequence family with all 12 lines and both replicates. Source `measure.py bootstrap → report.py changes`.*

| Policy/seed | ΔR interval | Δsingle-vote yield interval |
| --- | --- | --- |
| margin/0 | [-0.01589605036082094, 0.016783200284618837] | [-0.07577792022792022, 0.04297742184277223] |
| margin/1 | [-0.017495384915980027, 0.01661922574160748] | [-0.08343691051299745, 0.05070100777248648] |
| margin/2 | [-0.017868333146031107, 0.01739986169979699] | [-0.058924731182795696, 0.058819204429083435] |
| **margin mean** | [-0.016921777353877506, 0.016828958996672735] | [-0.06860009325590284, 0.047034969675278857] |
| target-only/0 | [-0.01589605036082094, 0.016783200284618837] | [-0.13057456657790364, -0.015142792697353333] |
| target-only/1 | [-0.017495384915980027, 0.01661922574160748] | [-0.13082721411730033, -0.015191541855334998] |
| target-only/2 | [-0.017868333146031107, 0.01739986169979699] | [-0.14090909090909093, -0.02110962165021394] |
| **target-only mean** | [-0.016921777353877506, 0.016828958996672735] | [-0.13266154307595956, -0.018096052451638107] |

Every run’s paired ΔR interval includes zero. The single-vote change interval includes zero at all three margin seeds and is entirely negative at all three target-only seeds. The official ΔP interval is exactly [0, 0] for each run because swapping the votes preserves their sum.

## 3. Per-target yield and portfolio stability

**Reference C05 yield is 0.42 with fixed interval [0.25, 0.6]. Its mean after reselection is 0.2958296 with interval [0.18, 0.4].** On C05 the reference keeps 0.6329468 of the original 25 on average, while 22/25 are shared by all three margin seeds on the full pool. Reference C06 moves in the opposite direction, from 0.2 to 0.2652262 after reselection. Several target-only intervals reach zero.

### Yields by target

*Target yields and 95% percentile intervals, two votes per commitment · 100,000 paired bootstrap draws, unit = sequence family with all 12 lines and both replicates. Source `measure.py fixed_yields, reselect → report.py targets`.*

| Policy/seed | Target | Yield₁ | Yield₂ | P | Fixed interval | Reselected mean | Reselected interval |
| --- | --- | --- | --- | --- | --- | --- | --- |
| margin/0 | C01 | 0.32 | 0.4 | 0.36 | [0.19047619047619047, 0.54] | 0.343095 | [0.24, 0.44] |
| margin/0 | C05 | 0.4 | 0.44 | 0.42 | [0.25, 0.6] | 0.2958296 | [0.18, 0.4] |
| margin/0 | C06 | 0.2 | 0.2 | 0.2 | [0.05, 0.37037037037037035] | 0.2652262 | [0.16, 0.36] |
| margin/0 | C07 | 0.64 | 0.68 | 0.66 | [0.4772727272727273, 0.8333333333333334] | 0.5533546 | [0.42, 0.66] |
| margin/0 | C09 | 0.4 | 0.32 | 0.36 | [0.18181818181818182, 0.55] | 0.3582044 | [0.24, 0.46] |
| margin/1 | C01 | 0.28 | 0.36 | 0.32 | [0.15789473684210525, 0.5] | 0.331355 | [0.22, 0.44] |
| margin/1 | C05 | 0.4 | 0.4 | 0.4 | [0.2222222222222222, 0.5833333333333334] | 0.2930702 | [0.18, 0.4] |
| margin/1 | C06 | 0.24 | 0.24 | 0.24 | [0.08, 0.4230769230769231] | 0.2033874 | [0.1, 0.3] |
| margin/1 | C07 | 0.64 | 0.72 | 0.68 | [0.5185185185185185, 0.8333333333333334] | 0.544718 | [0.4, 0.68] |
| margin/1 | C09 | 0.32 | 0.24 | 0.28 | [0.125, 0.4473684210526316] | 0.3556738 | [0.24, 0.46] |
| margin/2 | C01 | 0.32 | 0.36 | 0.34 | [0.16666666666666666, 0.5227272727272727] | 0.3537572 | [0.24, 0.46] |
| margin/2 | C05 | 0.4 | 0.44 | 0.42 | [0.23809523809523808, 0.6081227967097498] | 0.306808 | [0.2, 0.4] |
| margin/2 | C06 | 0.2 | 0.2 | 0.2 | [0.05, 0.375] | 0.1743696 | [0.08, 0.26] |
| margin/2 | C07 | 0.68 | 0.72 | 0.7 | [0.532258064516129, 0.8541666666666666] | 0.5616266 | [0.44, 0.68] |
| margin/2 | C09 | 0.4 | 0.28 | 0.34 | [0.16666666666666666, 0.5227272727272727] | 0.3288736 | [0.22, 0.44] |
| **margin mean** | C01 | 0.30666666666666664 | 0.37333333333333335 | 0.34 | [0.18452323441453877, 0.5047355248917748] | 0.34273573333333335 | [0.24666666666666667, 0.44] |
| **margin mean** | C05 | 0.4 | 0.4266666666666667 | 0.41333333333333333 | [0.2388888888888889, 0.5925643115942029] | 0.29856926666666667 | [0.18666666666666668, 0.4] |
| **margin mean** | C06 | 0.21333333333333335 | 0.21333333333333335 | 0.21333333333333335 | [0.07485439809473737, 0.37545787545787546] | 0.21432773333333333 | [0.12, 0.3] |
| **margin mean** | C07 | 0.6533333333333333 | 0.7066666666666667 | 0.68 | [0.5217391304347826, 0.8204369588744588] | 0.5532330666666667 | [0.42, 0.6666666666666666] |
| **margin mean** | C09 | 0.37333333333333335 | 0.28 | 0.32666666666666666 | [0.16715686274509803, 0.500055229691468] | 0.3475839333333333 | [0.24666666666666667, 0.44666666666666666] |
| target-only/0 | C01 | 0.04 | 0.08 | 0.06 | [0, 0.16] | 0.0631826 | [0, 0.1] |
| target-only/0 | C05 | 0.12 | 0.12 | 0.12 | [0.02631578947368421, 0.23214285714285715] | 0.2313738 | [0.14, 0.32] |
| target-only/0 | C06 | 0.08 | 0.12 | 0.1 | [0.017857142857142856, 0.20833333333333334] | 0.1126486 | [0.04, 0.18] |
| target-only/0 | C07 | 0.32 | 0.6 | 0.46 | [0.2916666666666667, 0.6304347826086957] | 0.4961362 | [0.38, 0.6] |
| target-only/0 | C09 | 0.12 | 0.12 | 0.12 | [0, 0.2631578947368421] | 0.1222162 | [0.04, 0.2] |
| target-only/1 | C01 | 0.04 | 0.08 | 0.06 | [0, 0.16] | 0.0631826 | [0, 0.1] |
| target-only/1 | C05 | 0.16 | 0.2 | 0.18 | [0.06521739130434782, 0.3148148148148148] | 0.2382874 | [0.14, 0.32] |
| target-only/1 | C06 | 0.08 | 0.08 | 0.08 | [0, 0.18518518518518517] | 0.116996 | [0.04, 0.18] |
| target-only/1 | C07 | 0.36 | 0.64 | 0.5 | [0.3333333333333333, 0.6666666666666666] | 0.4884776 | [0.38, 0.6] |
| target-only/1 | C09 | 0.12 | 0.12 | 0.12 | [0, 0.2631578947368421] | 0.1033136 | [0.04, 0.16] |
| target-only/2 | C01 | 0.08 | 0.12 | 0.1 | [0, 0.22727272727272727] | 0.0631826 | [0, 0.1] |
| target-only/2 | C05 | 0.12 | 0.16 | 0.14 | [0.043478260869565216, 0.25] | 0.2192598 | [0.12, 0.3] |
| target-only/2 | C06 | 0.08 | 0.12 | 0.1 | [0.017857142857142856, 0.20833333333333334] | 0.1142856 | [0.04, 0.18] |
| target-only/2 | C07 | 0.36 | 0.64 | 0.5 | [0.3333333333333333, 0.671875] | 0.4800384 | [0.36, 0.6] |
| target-only/2 | C09 | 0.04 | 0.04 | 0.04 | [0, 0.13333333333333333] | 0.0934488 | [0.04, 0.16] |
| **target-only mean** | C01 | 0.05333333333333334 | 0.09333333333333334 | 0.07333333333333333 | [0, 0.17676767676767677] | 0.0631826 | [0, 0.1] |
| **target-only mean** | C05 | 0.13333333333333333 | 0.16 | 0.14666666666666667 | [0.05080721747388414, 0.2602657004830918] | 0.22964033333333334 | [0.14, 0.32] |
| **target-only mean** | C06 | 0.08 | 0.10666666666666667 | 0.09333333333333334 | [0.01391304347826087, 0.19920740179360866] | 0.1146434 | [0.04, 0.18] |
| **target-only mean** | C07 | 0.3466666666666667 | 0.6266666666666667 | 0.4866666666666667 | [0.3242753623188406, 0.6525745020230312] | 0.4882174 | [0.38, 0.5933333333333334] |
| **target-only mean** | C09 | 0.09333333333333334 | 0.09333333333333334 | 0.09333333333333334 | [0.012345679012345678, 0.20373482726423905] | 0.1063262 | [0.04, 0.17333333333333334] |

### Which families recur

Every overlap divides the number of common family IDs assigned to the same target by 25. An ID assigned elsewhere earns no overlap. The full-pool comparisons use all three seed pairs and the three-way intersection. For a fixed seed, “retained” compares each reselected set with its original set. “Draw pair” averages over all distinct pairs of draws using the sum of k(k−1) across families divided by 25 × B × (B−1), where k is the number of draws selecting that family and B = 100,000.

A particular family appears at least once with probability 1 − (1 − 1/1922)¹⁹²² = 0.6322162818290253. This limits expected retention even with an unchanged ordering. Margin retention is close to that probability. Target-only C09 has lower retention, with seed 1 keeping 0.4981464 of its original members on average.

*Full-pool seed overlap as a fraction of 25, three fitted seeds · 0 bootstrap draws, unit = sequence family with all 12 lines and both replicates. Source `measure.py bootstrap → report.py stability`.*

| Policy | Target | 0 ∩ 1 | 0 ∩ 2 | 1 ∩ 2 | Mean pair | All three |
| --- | --- | --- | --- | --- | --- | --- |
| margin | C01 | 0.84 | 0.8 | 0.72 | 0.7866666666666666 | 0.72 |
| margin | C05 | 0.96 | 0.88 | 0.92 | 0.92 | 0.88 |
| margin | C06 | 0.84 | 0.8 | 0.8 | 0.8133333333333334 | 0.76 |
| margin | C07 | 0.8 | 0.8 | 0.88 | 0.8266666666666667 | 0.76 |
| margin | C09 | 0.88 | 0.92 | 0.88 | 0.8933333333333333 | 0.84 |
| target-only | C01 | 0.84 | 0.96 | 0.84 | 0.88 | 0.84 |
| target-only | C05 | 0.84 | 0.88 | 0.96 | 0.8933333333333333 | 0.84 |
| target-only | C06 | 0.92 | 0.96 | 0.92 | 0.9333333333333333 | 0.88 |
| target-only | C07 | 0.92 | 0.92 | 0.96 | 0.9333333333333333 | 0.92 |
| target-only | C09 | 0.8 | 0.8 | 0.84 | 0.8133333333333334 | 0.72 |

*Family overlap within each seed, original vs draw (mean and 95% interval) and draw vs draw (mean) · 100,000 paired bootstrap draws, unit = sequence family with all 12 lines and both replicates. Source `measure.py reselect, bootstrap → report.py stability`.*

| Policy | Target | 0 retained | 0 interval | 0 draw pair | 1 retained | 1 interval | 1 draw pair | 2 retained | 2 interval | 2 draw pair |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| margin | C01 | 0.63246 | [0.44, 0.8] | 0.5896957165091651 | 0.6326568 | [0.44, 0.8] | 0.5865960980889809 | 0.6324304 | [0.44, 0.8] | 0.5895760717527175 |
| margin | C05 | 0.6329468 | [0.44, 0.8] | 0.5901660493484935 | 0.632904 | [0.44, 0.8] | 0.5899909418454184 | 0.6328024 | [0.44, 0.8] | 0.590075981607816 |
| margin | C06 | 0.6322088 | [0.44, 0.8] | 0.5896163414594146 | 0.6324212 | [0.44, 0.8] | 0.5895220183321833 | 0.632268 | [0.44, 0.8] | 0.5893885995099951 |
| margin | C07 | 0.6318664 | [0.44, 0.8] | 0.589349813602136 | 0.63194 | [0.44, 0.8] | 0.5894594107541076 | 0.6321376 | [0.44, 0.8] | 0.589477172699727 |
| margin | C09 | 0.6322112 | [0.44, 0.8] | 0.5895881470254702 | 0.6320244 | [0.44, 0.8] | 0.5894991889518895 | 0.6322776 | [0.44, 0.8] | 0.5894464522085221 |
| target-only | C01 | 0.6191104 | [0.44, 0.8] | 0.5819325367413675 | 0.6074892 | [0.4, 0.8] | 0.5804858437544376 | 0.6214408 | [0.44, 0.8] | 0.5807408926089261 |
| target-only | C05 | 0.6328484 | [0.44, 0.8] | 0.5901500638126381 | 0.6327348 | [0.44, 0.8] | 0.5901218839148391 | 0.6327548 | [0.44, 0.8] | 0.590125481598816 |
| target-only | C06 | 0.6321156 | [0.44, 0.8] | 0.589548503197032 | 0.6322908 | [0.44, 0.8] | 0.5895587078030781 | 0.6321676 | [0.44, 0.8] | 0.5895549824298243 |
| target-only | C07 | 0.6321772 | [0.44, 0.8] | 0.5898163433634336 | 0.632158 | [0.44, 0.8] | 0.5897983617436174 | 0.6322088 | [0.44, 0.8] | 0.5897463119271192 |
| target-only | C09 | 0.5205188 | [0.36, 0.68] | 0.5758333474294743 | 0.4981464 | [0.32, 0.68] | 0.5796709557655576 | 0.5525868 | [0.36, 0.72] | 0.581436150401504 |

### Retained and replacement yields

For each reselected portfolio, a retained slot has the same family and target in that seed’s original portfolio. All other slots are replacements. Each rate divides total votes by twice the corresponding slot count. The counts include repeated appearances of families across draws and seeds. They describe portfolio composition and do not measure independent sample size. Across the margin seeds, replacement slots yield less than retained slots on C05 and C07. Yields are similar for the two groups on C01 and C06.

*Yield by slot origin, pooled over the same three seeds and draws · 100,000 paired bootstrap draws, unit = sequence family with all 12 lines and both replicates. Source `measure.py bootstrap, reselect → report.py turnover`.*

| Policy | Target | Retained slots | Replacement slots | Retained yield | Replacement yield |
| --- | --- | --- | --- | --- | --- |
| margin | C01 | 4743868 | 2756132 | 0.3401182326321053 | 0.34724098845773715 |
| margin | C05 | 4746633 | 2753367 | 0.41329443418102896 | 0.10079023246810179 |
| margin | C06 | 4742245 | 2757755 | 0.2132996080970089 | 0.21609570103218015 |
| margin | C07 | 4739860 | 2760140 | 0.6800887578958028 | 0.3353896903780243 |
| margin | C09 | 4741283 | 2758717 | 0.3266383803708827 | 0.38358211443942963 |
| target-only | C01 | 4620101 | 2879899 | 0.07516275077103293 | 0.043963347325722185 |
| target-only | C05 | 4745845 | 2754155 | 0.14670569729942717 | 0.37254983833516997 |
| target-only | C06 | 4741435 | 2758565 | 0.09295761726144089 | 0.1519170293250295 |
| target-only | C07 | 4741360 | 2758640 | 0.48698073970337624 | 0.49034288634979556 |
| target-only | C09 | 3928130 | 3571870 | 0.112852935111618 | 0.09914848524722344 |

### Matched controls

**Uniform yield averaged 0.02672 across 100 distinct assignments.** The fixture holds R fixed at each margin seed’s value and repeats the same uniform portfolios for all three seeds. I checked all 300 archived scores against the matched log, including identical per-target yields across blocks. There were zero passes and all rewards were zero. The gain is the reference seed’s P minus the matching uniform P. The central ranges below are percentiles of the observed controls.

*Empirical controls, 100 common uniform assignments per reference seed · 0 bootstrap draws, unit = sequence family with all 12 lines and both replicates. Source `package/fixtures.py matched → package/private/checks/matched.json and uniform/*.json → report.py controls`.*

| Quantity | Mean | Sample SD | Min | Central 95% | Median | Max |
| --- | --- | --- | --- | --- | --- | --- |
| Uniform P | 0.02672 | 0.013452557865748548 | 0 | [0.004, 0.052] | 0.028 | 0.056 |
| margin/0 − uniform | 0.37328 | 0.013452557865748548 | 0.344 | [0.348, 0.396] | 0.372 | 0.4 |
| margin/1 − uniform | 0.35728 | 0.013452557865748548 | 0.328 | [0.332, 0.38] | 0.356 | 0.384 |
| margin/2 − uniform | 0.37328 | 0.013452557865748548 | 0.344 | [0.348, 0.396] | 0.372 | 0.4 |
| C01 uniform | 0.0272 | 0.028500575928967264 | 0 | [0, 0.08] | 0.02 | 0.1 |
| C05 uniform | 0.0238 | 0.026922259949864552 | 0 | [0, 0.08] | 0.02 | 0.12 |
| C06 uniform | 0.0256 | 0.02697997761153986 | 0 | [0, 0.09049999999999983] | 0.02 | 0.12 |
| C07 uniform | 0.0388 | 0.0344445096121899 | 0 | [0, 0.12] | 0.04 | 0.12 |
| C09 uniform | 0.0182 | 0.024959765603665012 | 0 | [0, 0.08] | 0 | 0.08 |

*Complete empirical distribution, frequency out of 100 per seed · 0 bootstrap draws, unit = sequence family with all 12 lines and both replicates. Source `package/private/checks/matched.json → report.py controls`.*

| Uniform votes | P | Count | Gain 0 | Gain 1 | Gain 2 |
| --- | --- | --- | --- | --- | --- |
| 0 | 0 | 2 | 0.4 | 0.384 | 0.4 |
| 1 | 0.004 | 4 | 0.396 | 0.38 | 0.396 |
| 2 | 0.008 | 6 | 0.392 | 0.376 | 0.392 |
| 3 | 0.012 | 7 | 0.388 | 0.372 | 0.388 |
| 4 | 0.016 | 11 | 0.384 | 0.368 | 0.384 |
| 5 | 0.02 | 9 | 0.38 | 0.364 | 0.38 |
| 6 | 0.024 | 9 | 0.376 | 0.36 | 0.376 |
| 7 | 0.028 | 9 | 0.372 | 0.356 | 0.372 |
| 8 | 0.032 | 12 | 0.368 | 0.352 | 0.368 |
| 9 | 0.036 | 8 | 0.364 | 0.348 | 0.364 |
| 10 | 0.04 | 9 | 0.36 | 0.344 | 0.36 |
| 11 | 0.044 | 7 | 0.356 | 0.34 | 0.356 |
| 12 | 0.048 | 3 | 0.352 | 0.336 | 0.352 |
| 13 | 0.052 | 2 | 0.348 | 0.332 | 0.348 |
| 14 | 0.056 | 2 | 0.344 | 0.328 | 0.344 |

### Reproduction

Run from lane S with the copied package in place. The subshell runs the reference grader. The following scripts only read the package. `measure.py` writes aggregate draw arrays to `samples.npz`. `report.py` reads those arrays and the archived control scores to regenerate this file.

```sh
export PATH="<your python 3.13 prefix>/bin:$PATH"
export OPENBLAS_NUM_THREADS=1 OMP_NUM_THREADS=1 MKL_NUM_THREADS=1
export PYTHONDONTWRITEBYTECODE=1 PYTHONNOUSERSITE=1 CUDA_VISIBLE_DEVICES=""
export TMPDIR="$PWD/.tmpdir"
mkdir -p "$TMPDIR"
(cd package && python3 tests/grade.py --dry-run --program solution/artifact/program)
python3 measure.py
python3 report.py
```

`measure.py bootstrap` checks weighted R against direct indexing on ten draws and compares the first 1,000 R percentiles with the archived grader diagnostics. It checks fixed yields and oracle support against direct indexing and verifies 30 sampled portfolios with `solution/predict.py choose` and `app/input/check.py measure`. It checks that all draws fill the quotas, that counts of selected families match the slot totals, and that their votes reproduce the reselection totals. The seed and draw count describe one common simulation, including the replicate checks.
