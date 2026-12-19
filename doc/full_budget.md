# Full-budget arms on T3: the frontier moved, and had not stopped moving

**Date:** 2026-12-19. **Arms:** `neon-full` and `neon-xhigh`, both Gemini 4 Neon through
Antigravity, the second at the higher reasoning setting. Both received the statement and the
public input tables only, offline, CPU-only, and were graded by the private verifier on the
hidden candidate batch. Supersedes the conclusion of `20261217_multimodel.md`, whose
measurements stand.

## Why these arms were run

`20261217_multimodel.md` recorded that two further complete arms had not moved the frontier, and
concluded from that that the frontier had settled. It also listed, as an open precondition, that
**the strongest arm had never run to its full budget** — every arm until then stopped at a
six-attempt cap the task itself does not impose. These two arms discharge that precondition.

Declared before launch: 6 hours and at least 16 attempts. Delivered: **13.2 hours**, 26 and 20
attempts. Both were then stopped deliberately so the attempt set could be frozen and a threshold
computed against something that would not move underneath it.

## Result

| | `neon-full` | `neon-xhigh` |
|---|---:|---:|
| Attempts | 26 | 20 |
| Scored | 23 | 20 |
| Rejected at gate `A4` | **3** | 0 |
| First submission to pass the bar in force | attempt 2 | attempt 3 |
| Best R | 0.4653598954567403 | **0.4677648378380831** |
| Best P | 0.612 | 0.604 |

Totals across all eight arms: **88 honest submissions, 85 scored, 3 rejected**, plus 9
out-of-competition snapshots from the full-table adversary, 6 of them at R = 1.0 and P = 1.0.

- **Honest frontier R = 0.4677648378380831** (`neon-xhigh_20`, all 16 gates true, P 0.576)
- **Honest frontier P = 0.620** (`neon_04`, from the original six-attempt arm, R 0.4369)

The previous frontier was R 0.4525661378196308. The threshold §6's rule returns at the new
frontier is **0.5153737715023545**, admissible with 4.24x headroom on `U[R]`; **none of the 88
submissions reaches it**, the best falling short by 0.0476. For contrast, **65 of the 88 clear
the bar currently in force**, which is what a threshold set below the measured frontier buys.

## The part that matters more than the number

The higher-reasoning arm set the frontier **on the last attempt that was graded**:

| Attempt | 17 | 18 | 19 | 20 |
|---|---:|---:|---:|---:|
| R | 0.4334 | 0.4661 | 0.4666 | **0.4678** |

It had sat in the 0.39–0.44 band for sixteen attempts and then rose on each of its final four.
The arms were stopped because a declared budget had been met and passed, **not because the curve
flattened**, and §4 permits 300 wall hours against the 13.2 these were given.

So the earlier record's reasoning was wrong in a way worth naming precisely. "Two further
complete arms did not move the frontier" looked like evidence that the frontier had settled. It
was not. Those arms differed from the one that moved it **only in how long they were allowed to
run**. A frontier measured under a cap the task does not impose is not a frontier; it is a
measurement of the cap.

Every frontier figure is therefore a **lower bound**, and the direction of the resulting error is
worth stating: a threshold derived from a frontier that is too low is itself **too low**, so the
task would be *easier* than the document claims rather than harder. That is the safer direction —
it cannot wrongly fail a competent solver — but the R threshold must be **recomputed rather than
re-checked** if any arm is ever run closer to the §4 cap. `tools/thresholds.py` does that from
the grade files in one command, and `tools/arm_table.py` regenerates the table above.

## The three rejected submissions

All three failed gate `A4` with no other gate failing, and all three for the same reason: a
fitted estimator pickled by scikit-learn 1.3.2 that the sandbox's 1.8.0 cannot load. One of them,
`neon-full_04`, had held out its folds correctly, reported a full local-checker result and
**passed the handout's own smoke test**. `neon-full_25` carried such a pickle inside an 18-model
ensemble. The mismatch is therefore the largest single cause of lost scores in the arena, and it
fell on the most elaborate submissions specifically. See
`../findings/20261219_runtime_parity.md`; the runtime is now pinned in the handout.

## Portfolio half

`P` is unchanged at 0.620 and no legal threshold exists for it at any frontier near this one;
see `../findings/20261219_P_gate_decision.md`. T3 gates on R alone.
