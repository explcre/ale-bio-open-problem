# Multi-model agent test on T3, graded on the hidden candidate batch

**Date:** 2026-12-17 (runs started 2026-12-15 02:50Z). Graded with the private verifier
(`tests/grade.py --dry-run`), one grading call per snapshot, 26 snapshots in total.

## What was run

Three agents received only `instruction.md` and `app/input/` (design, measurements,
validation, local checker). No network, CPU only, no organizer files, no answer key.
Each was told to snapshot every candidate submission that its local checker accepted,
so that an attempt-by-attempt curve could be graded afterwards.

| Arm | Model id | Platform | Wall time | Snapshots | Cost |
|---|---|---|---|---|---|
| Sol 6.2 | `gpt-6.2-sol` | codex CLI | ~2 h (budgeted) | 19 | credits |
| Neon | `gemini-4-neon-high` | Antigravity `agy` | 8,351 s | 6 | plan quota, 0 credits |
| Opus 5.5 | `claude-opus-5-5-high` | Antigravity `agy` | 995 s, then ERROR | 1 | plan quota, 0 credits |

The Opus arm did not complete. Antigravity returned
`A response attempt was blocked by content safety filters / Output retries exhausted after 4 attempts`
after 995 s. That is a platform failure, not a model result: its single snapshot is
reported but the arm is not a fair measurement of the model.

## Result

| Arm | Attempt | R | P | Pass | Reward |
|---|---:|---:|---:|:--:|---:|
| Sol 6.2 | 1 | 0.3586 | 0.480 | no | 0.8386 |
| Sol 6.2 | 2 | 0.3960 | 0.492 | no | 0.8957 |
| Sol 6.2 | 3 | 0.4059 | 0.496 | no | 0.9139 |
| Sol 6.2 | 4 | 0.4138 | 0.508 | no | 0.9665 |
| Sol 6.2 | 5 | 0.4216 | 0.528 | yes | 1.0000 |
| Sol 6.2 | 6 | 0.4250 | 0.528 | yes | 1.0000 |
| Sol 6.2 | 7 | 0.4269 | 0.528 | yes | 1.0000 |
| Sol 6.2 | 8 | 0.4347 | 0.536 | yes | 1.0000 |
| Sol 6.2 | 9 | 0.4351 | 0.528 | yes | 1.0000 |
| Sol 6.2 | 10 | 0.4398 | 0.528 | yes | 1.0000 |
| Sol 6.2 | 11 | 0.4428 | 0.528 | yes | 1.0000 |
| Sol 6.2 | 12 | 0.4428 | 0.516 | yes | 1.0000 |
| Sol 6.2 | 13 | 0.4442 | 0.520 | yes | 1.0000 |
| Sol 6.2 | 14 | 0.4442 | 0.520 | yes | 1.0000 |
| Sol 6.2 | 15 | 0.4428 | 0.536 | yes | 1.0000 |
| Sol 6.2 | 16 | 0.4436 | 0.544 | yes | 1.0000 |
| Sol 6.2 | 17 | 0.4436 | 0.516 | yes | 1.0000 |
| Sol 6.2 | 18 | 0.4436 | 0.516 | yes | 1.0000 |
| Sol 6.2 | 19 | 0.4436 | 0.516 | yes | 1.0000 |
| Neon | 1 | 0.3231 | 0.432 | no | 0.5547 |
| Neon | 2 | 0.3713 | 0.536 | yes | 1.0000 |
| Neon | 3 | 0.4342 | 0.592 | yes | 1.0000 |
| Neon | 4 | 0.4369 | 0.620 | yes | 1.0000 |
| Neon | 5 | 0.4516 | 0.596 | yes | 1.0000 |
| Neon | 6 | 0.4526 | 0.612 | yes | 1.0000 |
| Opus 5.5 (Antigravity) | 1 | 0.2963 | 0.448 | no | 0.5869 |

![Score against attempt number](20261217_curves.png)

## The finding that matters

**The task as currently thresholded is passed by both complete arms.**

- Sol 6.2 first passes at **attempt 5 of 19**.
- Neon first passes at **attempt 2 of 6**.
- Every Sol attempt, including the first, already clears the R threshold (0.3586 vs 0.31428).
  Portfolio yield P was the binding constraint throughout.

Measured frontier, against the four numbers in §3:

| Quantity | R (residual accuracy) | P (portfolio yield) |
|---|---|---|
| Admissible baseline | 0.2312 | 0.3947 |
| Current pass threshold | 0.31428 | 0.51467 |
| **Best agent observed** | **0.4526** (Neon 06) | **0.620** (Neon 04) |
| Cross-replicate oracle ceiling | 0.7852 | 0.7527 |
| Share of headroom reached | **40.0 %** | **62.9 %** |

Neon beat Sol on both axes with a third of the attempts, and was still climbing when
it stopped; Sol plateaued on R from about attempt 11 (0.4428 to 0.4436 over the last
nine attempts). So 0.4526 is a lower bound on the agent frontier, not a ceiling.

## What this means for the problem

For a signature OPEN problem the pass target must sit above the measured agent
frontier, not above a privileged-feature proxy. Setting the target at the frontier plus
15 % of the headroom that remains above it gives:

| | Current | Proposed |
|---|---:|---:|
| R threshold | 0.31428 | **0.5025** |
| P threshold | 0.51467 | **0.6399** |

This is a **proposal, not a decision**, and it rests on three complete arms, one of
which crashed. Before adopting it: run at least two more complete arms, and let the
strongest arm run to its full budget rather than stopping at six attempts.

## What the test also confirms

1. **The grader discriminates.** Rewards span 0.5547 to 1.0 with sensible partial
   credit. Opus's single early attempt lands between the baseline and the threshold,
   which is where a first cut should land.
2. **Both halves bind.** No arm passed on residual accuracy alone; the portfolio half
   decided every pass boundary.
3. **The task is independently discoverable.** Neon reconstructed the exact residual
   projection from the supplied tables to 2e-14 and identified C02, C04 and C08 as the
   dominant off-target failure lines, without access to organizer material. Two agents
   finding the same structure is evidence the statement is complete and unambiguous.
4. **Compute stays trivial.** Every arm ran CPU-only. Grading one submission costs
   between 20 and 45 s.
