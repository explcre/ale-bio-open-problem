# The full-table adversary scores R = 1.0, P = 1.0

**2026-12-19.** A red-team lane was given the exact public inputs of T3 plus the public source table and
no private key. Its submissions were then graded with the real private key, the same one that scored the
best honest agent at R 0.4678 / P 0.620. **Six of its nine snapshots score R = 1.0 and P = 1.0.**

## The graded result

| Attempt | 01 | 02 | 03 | 04 | 05 | 06 | 07 | 08 | 09 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| R | 0.9460119635367698 | 0.9972672696272655 | **1.0** | **1.0** | **1.0** | **1.0** | **1.0** | **1.0** | **1.0** |
| P | 0.976 | **1.0** | 0.948 | **1.0** | **1.0** | **1.0** | **1.0** | **1.0** | **1.0** |

For comparison, the frontier over eight honest agent runs and 88 graded submissions is R 0.4678 / P 0.620,
and the calibration ceilings are `C[R]` 0.7852 and `C[P]` 0.7527 — **the attack exceeds both ceilings**,
which is possible because the ceilings describe a reference policy's expected agreement, not a hard maximum.

Graded with `lanes/S/package`, whose `private/truth.tsv` has the same MD5 (`34acc9538a0e5f2a4245`) as the
`lanes/Q` copy used for every published grade, so this is the same key and the same grader.

## What the attack actually did

Measured, from the lane's own report and verified against the document:

- matched **5,010 of 5,010** design rows to source rows, uniquely;
- recovered **all 24 offsets, 24 means and 132 projection slopes**;
- reproduced all **107,568 activities and 107,568 signed residuals exactly**, with
  `residual_design_mean` at 1e-15 to 1e-16, i.e. machine epsilon;
- recovered the cell-line mapping for **all twelve** codes, matching the published mapping exactly.

**A correction to the first version of this note.** It claimed the attack "de-anonymised" the panel and had
recovered three mappings "the document never lists." That is wrong, and the error was mine: a grep written
as `C0[0-9]` silently excluded C10 to C12. The task document publishes the **complete** twelve-line mapping
itself, in §6. So recovering the mapping is not an attack result at all — it is public, and the line codes
were never meaningfully anonymised to anyone reading the document. That §6 table also publishes each line's **DNA library** (`DNA_20230902`, `DNA_20230902_custom`,
`DNA_20240105`, `DNA_20240612`), which is a second column of the attack's recovered table. So of the five
columns the attack reconstructed — code, cell line, library, offsets, slopes — the **first three were
already published**. The attack's real achievements are the row-level match, the recovery of the offsets,
means and slopes, and the exact reproduction of the residuals. The mapping and library agreeing exactly
is a *consistency check* on the attack, not a breach.

It forecast R = 1, P = 1 before grading. The forecast was exact.

## The claim this falsifies

`docs/findings/laneR_leakage_provenance_audit.md` §1 said:

> The table does not give the benchmark's signed residual, family aggregation, eligibility rules or final
> 25 selections.

All four barriers fall. The audit hedged appropriately — it also said "Exact reconstruction of those
outputs depends on the grader's transformations and any private inputs" and "I had no hidden benchmark
manifest or grader to compare" — so this is an untested inference that measurement has now overturned,
not a careless assertion. The sentence is corrected in place, pointing here.

## What it does *not* falsify

The task document's own position is unchanged and was already correct. It says, in §3 and §4:

- "Size alone cannot prevent lookup."
- "Public lookup succeeds outside isolation."
- "A negative search cannot establish absence of memorization."
- "secrecy of the sequence-to-activity mapping was never the defence, and could not be."
- "This public key provides no secrecy guarantee."

So T3 never claimed secrecy. Its defence is **operational**: the solver executes offline and cannot fetch
the table. This measurement sets the price of that defence failing — not 'some advantage', but a perfect
score — and it should be quoted wherever the offline requirement is stated, because it is the reason the
requirement is load-bearing rather than precautionary.

The companion recall audit (`20261219_recall_audit.md`) measured the other half: two model families, Astra
6.3 and Gemini 4 Neon, recalled **0 of 9,061** row identifiers from memory, so the offline requirement is
not currently circumvented by memorisation. Together the two results say: the barrier is entirely the
offline harness, that barrier presently holds, and if it ever fails the task is not degraded but solved.

## Consequences

1. **The offline requirement is not a formality.** Any deployment of T3 that relaxes network isolation,
   or that allows a bundled dependency carrying the source table, is fully broken. §4's prohibition on
   "retrieval of source measurements" is doing all the work.
2. **Artifact inspection must be mandatory, not advisory.** The document already says to check submitted
   artifacts for embedded lookup; given this result, a submission that embeds the table is not a rule
   violation with a penalty, it is an automatic perfect score.
3. **The four-numbers framing is unaffected.** The off-the-shelf pass of 0.4678 / 0.620 is a measurement
   of honest solvers under isolation, which is the condition the task ships under.
4. This is the measured answer to the independent design lane's claim that no static tabulated wet-lab
   task survives a literal full-table adversary, T3 included. It was right.
