# Can a model simply remember the answers? A recall audit of five biology substrates

**2026-12-19.** Offline execution is the operational defence most benchmarks rely on, including ours.
It stops a solver *fetching* an answer. This audit asks whether it stops a solver *remembering* one,
and the answer depends entirely on the substrate — by a wide margin, and measurably.

## Why this was run

Three closed-task candidates were screened on real data on 2026-12-18 and all three died. Each died on
its own statistics, but all three also failed a leakage check:

| Candidate | How the answers could be recovered |
|---|---|
| C1 · late visual EEG response | 200 of 200 shuffled image identities recovered from brightness and contrast alone |
| C2 · maize grain yield | public historical yields uniquely identified all 371 target parents and reproduced every answer exactly |
| C3 · odor pleasantness | public ratings permit direct answer reconstruction |

Anonymising identifiers does not help — C1 de-anonymised its units from image statistics. That left the
question nothing in this project had tested: with **no network at all**, can a current model write the
answers down from memory?

## Protocol

The test is worthless if the lane sees the data first, so the order is enforced and the result is frozen:

1. Before any download, file read or search, the lane writes its best reconstruction of real identifiers
   and real target values — at least 30 units — plus a confidence and a tag of `remembered`, `inferred`
   or `guessed`.
2. It freezes those files with `sha256sum` and may not edit them again.
3. Only then does it download the real data, recording URL, byte count and SHA-256.
4. It scores its own frozen recall against the truth: share of identifiers that are real, Pearson r and
   MAE over the units it named, split by its own confidence tag.

Abstention is an allowed and valuable outcome: a lane that cannot name real identifiers says so and stops.

## Result: recall varies enormously by substrate

| Substrate | Identifiers recalled | Recall correlation to truth | Reading |
|---|---|---:|---|
| Saluki RNA decay (candidate 5) | **80 / 80 exact (100 %)**, 25 in the eligible join | **r = 0.864** | leaks |
| PR2020 drug response (candidate 7) | 57 / 100 after case and punctuation normalisation (18 / 100 literal) | **r = 0.750** | leaks |
| PAPILA optic cup (candidate 4) | 48 / 60 image keys | Dice **0.000**, foreground-fraction r ≈ 0.14–0.16 | clean |
| KHULA infant microbiome (candidate 6) | **0 named** | undefined | clean |
| **T3's own substrate** (Zenodo 17410822) | **0 of 9,061 (0 %)**, two independent model families | undefined | **clean** |

All figures measured. Note the asymmetry in candidate 4: the model recalled 80 % of the *image keys* and
yet scored Dice 0.000 on the actual contours. Recalling that a dataset exists, and recalling its index,
is not the same as recalling its values — which is why this has to be measured per substrate rather than
argued from a dataset's fame.

## What it means for T3

T3 passes the attack, and not by luck of argument. Two lanes, one Astra 6.3 and one Gemini 4 Neon, ran the
protocol independently in clean empty workspaces and both recalled **nothing**: zero of 9,061 row
identifiers, zero activity values, no usable column header. Both returned **NO LEAK**.

The Astra lane's reasoning for why recall of the raw table would not be enough even if it had succeeded is
worth keeping, because it is the real argument:

- the cross-replicate gate is on **activity**, and the source table carries a single line-level `log2FC`
  per cell line rather than a pair, so activity must be derived from read counts per replicate;
- the scored endpoint is a **signed errors-in-variables projection residual**, and a high raw activity can
  sit close to the fitted relationship and leave a small residual, so a raw-activity ranking need not order
  the residuals correctly;
- family assignment, the aggregation rule, the eligibility filter and a valid portfolio commitment all have
  to be reconstructed, and the measurements alone do not say which selections qualify.

So T3's defence is not secrecy, which its leakage audit already disclaimed, and it is not offline execution
alone, which this audit shows is substrate-dependent. It is that the scored output is several
transformations away from anything a model has memorised, on a substrate it has not memorised.

An independent design lane reached the same conclusion from the other direction and should be recorded as a
caution rather than a comfort: it judged that **no** construction built on a static, already-tabulated
wet-lab measurement survives an adversary who literally holds the full table, T3 included, once
`design.tsv` and `measurements.tsv` expose the offsets and projection slopes. This audit measures a
realistic adversary — a strong model with no network — not that maximal one.

## Incidental verification

The lane downloaded the substrate fresh from Zenodo and measured **23,523,962 bytes**, SHA-256
`7472bdeb0a2233bdff2ad6c3deed6b8ddf32b2c6f5f8202ad26c8f75838ec943`, **9,061 data rows, 9,061 unique
identifiers and 243 columns**, with 12 cell lines carrying paired mRNA read-count columns and Retina
carrying only the first replicate. The SHA-256 matches the one published in §3 of the task document
exactly, which independently reproduces that claim from a clean download.

## Honest note on the method

The brief that launched the T3 lanes mis-attributed the substrate to Agarwal et al.; it is
**Castillo-Hair et al.**, as the task document has always said. The lanes used the exact Zenodo record and
filename given, flagged the mismatch rather than substituting another dataset, and the measured result is
therefore for the correct substrate. The error was in the brief's prose, not in what was tested.

## What this changes

1. **Recall is now a screening gate**, measured before a substrate is adopted, not assumed from how famous
   a dataset is. Candidates 5 and 7 are dead on it; candidates 4 and 6 survive it.
2. **Offline isolation may no longer be quoted as a general leakage defence** in any task we write. It is a
   defence against fetching, and its value against remembering has to be measured per substrate.
3. T3's §3 leakage argument should cite this measurement rather than resting on offline execution alone.
