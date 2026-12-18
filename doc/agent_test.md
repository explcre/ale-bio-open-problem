# Multi-model agent test on T3, graded on the hidden candidate batch

**Date:** 2026-12-17 (runs started 2026-12-15 02:50Z). Graded with the private verifier
(`tests/grade.py --dry-run`), one grading call per snapshot, 30 snapshots in total (19 + 6 + 4 + 1).

## What was run

Four agents received only `instruction.md` and `app/input/` (design, measurements,
validation, local checker). No network, CPU only, no organizer files, no answer key.
Each was told to snapshot every candidate submission that its local checker accepted,
so that an attempt-by-attempt curve could be graded afterwards.

| Arm | Model id | Platform | Wall time | Snapshots | Cost |
|---|---|---|---|---|---|
| Sol 6.2 | `gpt-6.2-sol` | codex CLI | ~2 h (budgeted) | 19 | credits |
| Neon | `gemini-4-neon-high` | Antigravity `agy` | 8,351 s | 6 | plan quota, 0 credits |
| Opus 5.5 | `claude-opus-5-5-high` | Antigravity `agy` | 995 s, then ERROR | 1 | plan quota, 0 credits |
| Opus 5.5 | Opus 5.5 | Claude Code | 57 min | 4 | session tokens |

The Antigravity Opus arm did not complete. Antigravity returned
`A response attempt was blocked by content safety filters / Output retries exhausted after 4 attempts`
after 995 s. That is a platform failure, not a model result. Rerun on 17 December through
Claude Code, with the same brief, the same arena and the same protocol, **the same model
completed normally and passed at its second attempt of four** — so the crash measures the
serving path, not the model. Its error was `code_kind: grpc` from Antigravity's executor,
with four blocked output retries; a model refusal would have arrived as ordinary text.

## Result

Thirty graded submissions across four arms. The Claude Code arm was added on 17 December,
after the Antigravity arm of the same model crashed on a platform output filter.

| Agent | Attempt | Minutes | R | P | Pass | Reward |
|---|---:|---:|---:|---:|:--:|---:|
| Neon (Antigravity) | 1 | 12.4 | 0.3231 | 0.432 | no | 0.5547 |
| Neon (Antigravity) | 2 | 25.6 | 0.3713 | 0.536 | yes | 1.0000 |
| Neon (Antigravity) | 3 | 42.4 | 0.4342 | 0.592 | yes | 1.0000 |
| Neon (Antigravity) | 4 | 91.3 | 0.4369 | 0.620 | yes | 1.0000 |
| Neon (Antigravity) | 5 | 122.7 | 0.4516 | 0.596 | yes | 1.0000 |
| Neon (Antigravity) | 6 | 136.9 | 0.4526 | 0.612 | yes | 1.0000 |
| Opus 5.5 (Claude Code) | 1 | 11.5 | 0.3135 | 0.444 | no | 0.6347 |
| Opus 5.5 (Claude Code) | 2 | 39.1 | 0.3914 | 0.532 | yes | 1.0000 |
| Opus 5.5 (Claude Code) | 3 | 42.7 | 0.4077 | 0.528 | yes | 1.0000 |
| Opus 5.5 (Claude Code) | 4 | 54.0 | 0.4121 | 0.564 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 1 | 2.7 | 0.3586 | 0.480 | no | 0.8386 |
| Sol 6.2 (codex CLI) | 2 | 13.6 | 0.3960 | 0.492 | no | 0.8957 |
| Sol 6.2 (codex CLI) | 3 | 26.6 | 0.4059 | 0.496 | no | 0.9139 |
| Sol 6.2 (codex CLI) | 4 | 38.2 | 0.4138 | 0.508 | no | 0.9665 |
| Sol 6.2 (codex CLI) | 5 | 46.6 | 0.4216 | 0.528 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 6 | 55.2 | 0.4250 | 0.528 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 7 | 58.4 | 0.4269 | 0.528 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 8 | 70.3 | 0.4347 | 0.536 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 9 | 73.4 | 0.4351 | 0.528 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 10 | 74.6 | 0.4398 | 0.528 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 11 | 80.5 | 0.4428 | 0.528 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 12 | 85.6 | 0.4428 | 0.516 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 13 | 86.7 | 0.4442 | 0.520 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 14 | 88.9 | 0.4442 | 0.520 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 15 | 92.4 | 0.4428 | 0.536 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 16 | 95.3 | 0.4436 | 0.544 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 17 | 96.6 | 0.4436 | 0.516 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 18 | 102.9 | 0.4436 | 0.516 | yes | 1.0000 |
| Sol 6.2 (codex CLI) | 19 | 110.0 | 0.4436 | 0.516 | yes | 1.0000 |
| Opus 5.5 (Antigravity, crashed) | 1 | 7.0 | 0.2963 | 0.448 | no | 0.5869 |

![Best score reached so far against elapsed time, for four agents](20261217_stairs.png)

Each bold line is a staircase: the best that agent had reached by that minute. The faint
markers are individual attempts, which fall as well as rise.

## The finding that matters

**The task as currently thresholded is passed by three of the four arms.**

- Sol 6.2 first passes at **attempt 5 of 19**.
- Neon first passes at **attempt 2 of 6**.
- Every Sol attempt, including the first, already clears the R threshold (0.3586 vs 0.31428).
  Portfolio yield P was the binding constraint throughout.

Measured frontier, against the four numbers in §3:

| Quantity | R (residual accuracy) | P (portfolio yield) |
|---|---|---|
| Admissible baseline | 0.2312 | 0.3947 |
| Current pass threshold | 0.31428297628867957 | 0.516 (`Vmin` 129 of 250; 0.51467 is the unrounded `Traw`) |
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
| P threshold | 0.516 (`Vmin` 129) | **0.64** (`Vmin` 160; 0.6399 is off the vote grid) |

This is a **proposal, not a decision**, and it rests on three complete arms, one of
which crashed. Before adopting it: run at least one more complete arm, and let the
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
   finding the same structure is evidence the statement carries enough to rebuild the endpoint.
   It is **not** evidence that the statement is unambiguous — see point 5.
4. **Compute stays trivial.** Every arm ran CPU-only. Grading one submission costs
   between 20 and 45 s.
5. **One arm found a real defect in the handout.** The Claude Code arm reported that the
   known-conditions paragraph said activity was *centered* without saying on what, so a
   program could reasonably center the candidate partition on its own per-line means rather
   than on the frozen design means. The two conventions differ by a per-line constant and
   nothing in the solver's inputs distinguishes them, so a correct program could lose R2 on a
   coin flip. The wording was fixed on 2026-12-17 in both the task document and
   `package/instruction.md`.

   **All 30 submissions below were graded against the pre-fix wording.** The arena copies under
   `arena/*/instruction.md` are deliberately left as they were, because they are the record of
   what each agent actually read. The fix removes a trap rather than changing the endpoint, the
   thresholds or the scoring, so the scores stand; but a rerun after the fix should, if anything,
   score slightly higher, and the measured agent frontier is therefore a mild **under**estimate.
