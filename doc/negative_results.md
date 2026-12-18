# Negative results: the nine framings that did not survive measurement

**These are measured outcomes, not opinions.** Each framing below was taken to the point where a number
decided it. Recorded here, and deliberately *not* in the task document, because a task document should
carry only the design that survived. Anyone proposing one of these again should read the number first.

Measurement code and inputs: `runs/measure/` (lane E, candidates T1–T3), `lanes/L/` (PARM screen),
`lanes/M/` (four-substrate screen). Every figure is reproducible from the `REPRODUCE.md` beside it.

## Summary

| # | Framing | Substrate | Died at | The number that killed it |
|---|---|---|---|---|
| 1 | Zero-shot cell-type transfer of MPRA activity | Castillo-Hair atlas | Leakage | Target sits in a public table; EPCOTv2 already predicts held-out-cell lentiMPRA |
| 2 | Lineage-unique allelic residual (T2) | Kellman 13 primary types | Reliability | Residual r **0.0079** (level r 0.3841) |
| 3 | Enhancer x promoter interaction residual (T1) | Tan GSE334082 | Independent units | Only the **21E x 26P** library is replicated; larger libraries have **1** measurement |
| 3b | Same framing, other substrate | Bergman GSE184426 | Reliability | Residual r **0.8467 -> 0.2674** once barcodes and DNA denominators are disjoint |
| 4 | Adaptive measurement budget (any substrate) | — | No decision to make | **50 random queries reach 82%** of full-information performance |
| 5 | Promoter-context epistasis, motif insertion | PARM GSE301246 | Identifiability, then gate 5 | Oracle minus best public = 0.1649 R2, 95% CI **[-0.2092, 0.4089]** |
| 6 | Saturation-mutagenesis edit effect (S1) | Siraj OL50 | Prior art | Reliable (r 0.735) but **BEND 2.0 Fig. 3** already evaluates it |
| 7 | Three-line selectivity (S2) | Agarwal 60k joint | Prior art | Reliable (r 0.933) but **source paper Fig. 5e** benchmarks it; 52,964 of 53,833 match released fold records |
| 8 | CRISPRi response transfer (S3) | Replogle K562 -> RPE1 | Reliability | Destination r **0.102**; only **115** genes have two constructs in both backgrounds |
| 9 | Compound selectivity (S4) | PRISM Corsello | Reliability | Contrast r **0.266**, every replicate pair below the 0.30 cutoff |

One framing survived: **T3**, median residual replicate reliability r **0.8965** measured on the **1,922 test** families (the library holds 6,404 families in all), which is the shipped task.

### The Bergman collapse, because it is the cleanest demonstration of one of the four checks

Lane F measured the enhancer x promoter residual on Bergman's larger library and found **r = 0.8467** — by far the
healthiest-looking reliability in the whole screen. It is an artifact. That figure compares two estimates that share
barcodes and share a DNA denominator. Splitting into disjoint barcode halves takes it to **0.2674**, keeping 31.6%
of the original correlation, stable across five shuffles (0.2667-0.2685). Restricting shared-DNA estimates to the
same eligible pairs and barcodes alone accounts for 0.7664 of the fall; switching to disjoint halves costs the
remaining 0.4990. Depth per half, barcode-specific effects and DNA noise move together here, so the decomposition
is indicative rather than exact.

The lesson generalizes and is why every reliability figure in the T3 document is computed on disjoint barcodes,
different replicates and different DNA columns: **a reliability estimate that shares a denominator between its two
halves measures the denominator, not the biology.** A 0.85 that becomes 0.27 is not a borderline case.

### The adaptive budget, dropped rather than killed

Several candidates were framed around an agent spending a measurement budget — choosing which pairs or variants to
assay before predicting the rest. That framing was dropped on a measurement, not an argument: **50 random queries
already reach 82% of full-information performance**, so there is no real allocation decision for an agent to make
and a random policy is near-optimal. The budget made the task look interactive without making it harder. T3 keeps
a two-dimensional allocation only because the off-target gate gives the second dimension a consequence.

## What the pattern says

Four distinct failure modes, and they are not interchangeable.

**Reliability of the contrast, not the level.** Framings 2, 8 and 9 died here, and all three look healthy if you
quote the level instead. Kellman's allelic *level* correlates at 0.3841 and its *residual* at 0.0079. The paper
reports the former. This is the single most common way a plausible-looking endpoint is actually unmeasurable,
and it is invisible until you compute the contrast from per-replicate values rather than from published means.

**Independent units, counted at the level of the claim.** Framing 3 is the clean case. Tan's library looks like
13,416 pairs; the replicated part is 546 pairs over 21 enhancers and 26 promoters, and a claim about
enhancer-promoter compatibility is a claim about enhancers and promoters, not about pairs. The two larger
libraries carry a **single** DNA/RNA measurement each, so no reliability and no cross-replicate oracle can be
computed on them at all. Framing 5 has the same shape: 66 promoter backgrounds and **four** motif families, and
no factorial expansion over 15 positions x 4 lines changes either count.

**Prior art, found by searching rather than by assuming.** Framings 6 and 7 are the two *most* reliable
substrates in the whole screen, and both are already benchmarked -- 7 by the paper that produced the data.
Reliability and novelty are uncorrelated, and a well-behaved public dataset is well-behaved partly *because*
people have already worked on it.

## Framing 5, in more detail, because it nearly passed

The PARM motif-insertion panel had the best leakage immunity of anything screened: designed inserts, published
2026, absent from hg38. It cleared independent residual reliability comfortably -- 0.5773 to 0.6507 across four
lines, against a 0.30 bar, measured on disjoint barcodes, different RNA replicates and different DNA columns.

It died on the gap. The strongest public baseline (released PARM plus a motif x position ridge) reached 0.0540
mean R2 against a cross-replicate oracle of 0.2190. The point difference, 0.1649, is respectable. Its paired 95%
interval, resampling promoters and motifs together, is **[-0.2092, 0.4089]**, and resampling promoters alone
while conditioning on the four motifs gives [-0.0041, 0.3141]. Four motif clusters cannot support a confident
headroom claim whatever the point estimate says.

It is revivable in principle -- fix the link function externally, or widen to more motif families -- and the
screen stopped at gate 5 without examining gates 6 and 7. It is not revivable as written.

## What was not concluded

The screens stopped where their stop rules said to. For framings 8 and 9 no null or model audit ran after the
reliability stop, so nothing here says public tools solve them; it says we cannot measure a contrast on them.
For framing 5, gates 6 and 7 are unexamined. For framing 3, a **rank** endpoint keeps a stable signal where the
R2 endpoint reverses sign across replicate directions (Spearman gap 0.62 against an R2 gap of -0.12), so a
rank-scored version is not excluded by these measurements -- but it would still rest on 21 enhancers.
