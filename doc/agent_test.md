# Multi-model agent test on T3, graded on the hidden candidate batch

> **Superseded in part, 2026-12-19.** Every measurement below stands as recorded and is deliberately left unrewritten. What no longer holds is this record's *conclusion* that the frontier had settled at R 0.4526 / P 0.620. On 2026-12-19 the same Neon model was given a real budget instead of a six-attempt cap and produced two further arms, 46 more submissions, and a new frontier of **R 0.4678** (`neon-xhigh`, attempt 20, P 0.576) — set on the **last attempt graded**, with the arm still rising. The totals here, six arms and 42 graded submissions, are now **eight arms and 88**, of which 85 scored and 3 were rejected at gate `A4` by a scikit-learn pickle the sandbox could not load. Read the figures below as the state on 2026-12-18; for the current ones see `../findings/20261219_P_gate_decision.md` and `tools/arm_table.py`.

**Dates:** first round 2026-12-15/17 (four arms, 30 snapshots); second round 2026-12-18
(two further arms, 12 snapshots). Graded with the private verifier
(`tests/grade.py --dry-run`), one grading call per snapshot, **42 snapshots in total**
(19 + 6 + 4 + 1 + 6 + 6).

## What was run

Six agent runs received only `instruction.md` and `app/input/` (design, measurements,
validation, local checker). No network, CPU only, no organizer files, no answer key.
Each was told to snapshot every candidate submission that its local checker accepted,
so that an attempt-by-attempt curve could be graded afterwards.

| Arm | Model id | Platform | Statement | Wall time | Snapshots | Cost |
|---|---|---|---|---|---|---|
| Sol 6.2 | `gpt-6.2-sol` | codex CLI | v1 | ~2 h (budgeted) | 19 | credits |
| Neon | `gemini-4-neon-high` | Antigravity `agy` | v1 | 8,351 s | 6 | plan quota, 0 credits |
| Opus 5.5 | `claude-opus-5-5-high` | Antigravity `agy` | v1 | 995 s, then ERROR | 1 | plan quota, 0 credits |
| Opus 5.5 | Opus 5.5 | Claude Code | v1 | 57 min | 4 | session tokens |
| Fable 5.2 | Fable 5.2 | Claude Code | v2 | ~54 min* | 6 | session tokens |
| Opus 5.5 | Opus 5.5 | Claude Code | v2 | ~67 min* | 6 | session tokens |

\* For the two 2026-12-18 arms the figure is the span from start to the last accepted
snapshot; both were stopped at a hard limit of six snapshots while still improving.

**The `Statement` column is not a controlled factor.** v1 is the handout as first written;
v2 is the same handout after the centering convention was added to it on 2026-12-17
(see point 5 below). The 2026-12-18 arms differ from the earlier four in their inputs as
well as in their models, so **no comparison across that line is licensed** — in particular,
the lower scores of the two v2 arms are not evidence about either the models or the
wording. The six arms are pooled for one purpose only: locating the measured solver
frontier, which is a maximum over arms and does not depend on attributing it to one.

The Antigravity Opus arm did not complete. Antigravity returned
`A response attempt was blocked by content safety filters / Output retries exhausted after 4 attempts`
after 995 s. That is a platform failure, not a model result. Rerun on 17 December through
Claude Code, with the same brief, the same arena and the same protocol, **the same model
completed normally and passed at its second attempt of four** — so the crash measures the
serving path, not the model. Its error was `code_kind: grpc` from Antigravity's executor,
with four blocked output retries; a model refusal would have arrived as ordinary text.

**Inputs were identical across all six arenas**, verified by hashing the concatenated
`design.tsv`, `measurements.tsv`, `validation.tsv` and `check.py` each arm received
(content hash, not path hash): the first 20 hex digits of the **MD5** of the four files concatenated in the order `design.tsv`, `measurements.tsv`, `validation.tsv`, `check.py` are `fae812370eb60982bc9a` for all six. Reproduce with `cat design.tsv measurements.tsv validation.tsv check.py | md5sum`.

## Result

Forty-two graded submissions across six arms.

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
| Fable 5.2 (Claude Code, v2) | 1 | 23.6 | 0.3864 | 0.500 | no | 0.9317 |
| Fable 5.2 (Claude Code, v2) | 2 | 36.8 | 0.3864 | 0.504 | no | 0.9493 |
| Fable 5.2 (Claude Code, v2) | 3 | 46.3 | 0.4077 | 0.520 | yes | 1.0000 |
| Fable 5.2 (Claude Code, v2) | 4 | 49.0 | 0.4089 | 0.516 | yes | 1.0000 |
| Fable 5.2 (Claude Code, v2) | 5 | 50.6 | 0.4084 | 0.528 | yes | 1.0000 |
| Fable 5.2 (Claude Code, v2) | 6 | 53.5 | 0.4084 | 0.536 | yes | 1.0000 |
| Opus 5.5 (Claude Code, v2) | 1 | 14.8 | 0.3095 | 0.452 | no | 0.6673 |
| Opus 5.5 (Claude Code, v2) | 2 | 38.3 | 0.3448 | 0.480 | no | 0.8386 |
| Opus 5.5 (Claude Code, v2) | 3 | 51.7 | 0.3822 | 0.508 | no | 0.9665 |
| Opus 5.5 (Claude Code, v2) | 4 | 62.3 | 0.3822 | 0.516 | yes | 1.0000 |
| Opus 5.5 (Claude Code, v2) | 5 | 63.5 | 0.3737 | 0.524 | yes | 1.0000 |
| Opus 5.5 (Claude Code, v2) | 6 | 67.0 | 0.3822 | 0.524 | yes | 1.0000 |

![Best score reached so far against elapsed time, for six agent runs](../figures/f5_stairs.png)

Each bold line is a staircase: the best that agent had reached by that minute. The faint
markers are individual attempts, which fall as well as rise.

## The finding that matters

**The task as currently thresholded is passed by five of the six arms**, and 30 of the
42 graded submissions pass.

- Sol 6.2 first passes at **attempt 5 of 19**; Neon at **attempt 2 of 6**; Opus 5.5 on
  Claude Code at **attempt 2 of 4** (v1) and **attempt 4 of 6** (v2); Fable 5.2 at
  **attempt 3 of 6**. The sixth arm crashed before a second attempt.
- Three arms — Sol, Neon and Fable — already clear the R threshold on their **first**
  submission.

**Portfolio yield is the binding half, across the whole set.** Of the twelve submissions
that do not pass, **nine had already cleared R and failed on P alone**; the other three
(the three weakest first attempts: 0.3135, 0.3095, 0.2963) failed on both. **Not one
submission in 42 failed on R alone.** Wherever exactly one half blocked a submission, it
was P.

That asymmetry is a finding about the task rather than about the agents, and it is not
flattering. The R bar sits essentially where the weakest first attempt lands, so a solver
that stops improving its residual model after its first hour still passes. The residual
half, as thresholded today, discriminates almost nothing.

Measured frontier, against the four numbers in §3 of the task document:

| Quantity | R (residual accuracy) | P (portfolio yield) |
|---|---|---|
| Admissible baseline | 0.2312 | 0.3947 |
| Current pass threshold | 0.31428297628867957 | 0.516 (`Vmin` 129 of 250; 0.51467 is the unrounded `Traw`) |
| **Best agent observed** | **0.4526** (Neon 06) | **0.620** (Neon 04) |
| Cross-replicate oracle ceiling | 0.7852 | 0.7527 |
| Share of headroom reached | **40.0 %** | **62.9 %** |

The two frontier figures come from **different submissions** — Neon's sixth attempt holds
R at P 0.612, its fourth holds P at R 0.4369 — so no single submission achieved both. The
"share of headroom" row is arithmetic on those two maxima and should not be read as the
share one program reached.

Neon beat every other arm on both axes with a fraction of the attempts and was still
climbing when it stopped; Sol plateaued on R from about attempt 11 (0.4428 to 0.4436 over
its last nine attempts); both 2026-12-18 arms were still improving when their six-snapshot
limit ran out — Fable's best P came on its **last** submission. So **0.4526 / 0.620 is a
lower bound on the agent frontier, not a ceiling**, and twelve further submissions from two
new models did not raise it.

## What this means for the problem

For a signature OPEN problem the pass target must sit above the measured agent
frontier, not above a privileged-feature proxy. Setting the target at the frontier plus
15 % of the headroom that remains above it gives:

| | Current | Proposed |
|---|---:|---:|
| R threshold | 0.31428 | **0.5025** |
| P threshold | 0.516 (`Vmin` 129) | **0.64** (`Vmin` 160; 0.6399 is off the vote grid) |

**Under the proposed pair none of the 42 graded submissions passes, and not one reaches
either threshold on its own** (the maxima are 0.4526 against 0.5025 and 0.620 against
0.64). That is both the strongest argument for the revision and the clearest statement of
what it costs.

**One of the three preconditions is now met.** When this revision was first tabled on
2026-12-17 it rested on three complete arms and one crash, and named three things that had
to happen first. The first has happened: **the two further complete arms have been run**,
and neither moved the frontier. The proposed pair is unchanged and now rests on five
complete arms.

Two preconditions remain open, and neither is a formality:

1. **The strongest arm has still not run to its full budget.** Neon stopped at six
   attempts; both new arms were stopped at six while still improving. Every frontier
   number here is a lower bound, so the proposed thresholds could prove too low for the
   same reason the current ones did.
2. **The P branch is unsettled.** The proposed P clears the frontier by 0.020 while
   `U[P]` = 0.040, so it sits *inside* the seed uncertainty of its own comparator — which
   is the defect the revision exists to remove. §6's own
   `Traw = B + max(0.15 × span, 3 × U)` rule applied to P gives 0.620 + 0.12 = **0.74**,
   still under the 0.7527 ceiling and therefore legal. Either that branch is taken, or §6
   must say why it is waived. The R side has no such problem: 0.5025 clears the frontier
   by 0.0499, about four times `U[R]`.

So: adopt the R half on evidence that has strengthened, and the P half on evidence that
has not.

## What the test also confirms

1. **The grader discriminates.** Rewards span 0.5547 to 1.0 with sensible partial
   credit, and the partial band is populated by six different submissions across four
   arms. Early attempts land between the baseline and the threshold, which is where a
   first cut should land.
2. **Both halves bind, but very unequally.** Correcting an earlier claim in this file:
   the portfolio half did *not* decide every pass boundary. Three first attempts failed on
   R as well, so R binds at the bottom of the range. But across all 42 submissions, P alone
   blocked nine and R alone blocked none — see "the finding that matters" above.
3. **The task is independently discoverable.** Neon reconstructed the exact residual
   projection from the supplied tables to 2e-14 and identified C02, C04 and C08 as the
   dominant off-target failure lines, without access to organizer material. Several agents
   finding the same structure is evidence the statement carries enough to rebuild the
   endpoint. It is **not** evidence that the statement is unambiguous — see points 5 to 7.
4. **Compute stays trivial.** Every arm ran CPU-only. Grading one submission costs
   between 20 and 45 s. Both 2026-12-18 arms independently reported that the CUDA GPU
   promised by §4 was absent from their sandbox, because `isolation.py` sets
   `CUDA_VISIBLE_DEVICES=""`; §4 and the harness disagree and one of them must move.
5. **Round 1 found a real defect in the handout: the centering convention.** The Claude
   Code arm reported that the known-conditions paragraph said activity was *centered*
   without saying on what, so a program could reasonably center the candidate partition on
   its own per-line means rather than on the frozen design means. The two conventions
   differ by a per-line constant and nothing in the solver's inputs distinguishes them, so
   a correct program could lose R² on a coin flip. Fixed 2026-12-17 in both the task
   document and `package/instruction.md`; that fix is what makes the v1/v2 distinction.

   **The 30 round-1 submissions were graded against the pre-fix (v1) wording**; the 12
   round-2 submissions were graded against v2. The arena copies under
   `arena/*/instruction.md` are deliberately left as each agent read them, because they
   are the record of what was actually in front of it. The fix removes a trap rather than
   changing the endpoint, the thresholds or the scoring, so all 42 scores stand.
6. **Round 2 found a worse one: the held-out refit rule was never stated.** The Fable arm
   reported that the handout never said a local check on fold K must come from a program
   fitted **without** fold K, while the adjacent sentence "you may use all design records
   for your final fit" actively invites the opposite. It measured the gap by running the
   all-data program on its own held-out fold as a control: **R 0.911 / P 0.760 against
   0.361 / 0.512 honestly held out — roughly 2.5× inflation on R.** No graded score is
   affected, because evaluation runs the frozen program on candidate families it has never
   seen. What was affected is the **self-check channel** that §10 relies on for the
   agent-improvement property: an agent reading the handout naively would believe it had
   nearly solved the task and stop improving. Both documents now state the refit rule.

   A reassuring consequence: that arm's honest local numbers (R 0.336–0.361) came in
   *below* its private-verifier scores (0.386–0.409), so an honestly held-out self-check is
   conservative rather than optimistic.
7. **Round 2 also found that the portfolio gate named no quantity.** The Opus arm reported
   that "the target must reach at least 1 log₂ unit" never says which measured column the
   unit is counted in. The checker counts it in **activity** — `check.py` reads
   `activity_r1`/`activity_r2` at line 41 (`values[:, :, :2]`) — but the residual is the
   quantity the other half of the task is scored on, and is the natural reading in context.
   That reading selects an almost disjoint family set, so an agent could satisfy its own
   gate check perfectly and still be graded against a different one. **Unlike the refit
   defect, this one does reach graded scores**, since it changes which families a
   submission commits to. Both documents now say in the gate sentence itself that the gate
   is applied to activity and **not** to the residual.

   Two defects, found by two arms, in one round, in sentences that had already been read
   many times — that is the argument for running the dry-run round at all.
8. **Four items were left unactioned**, because they change the task rather than its
   description, and are owner decisions: the §4 GPU contradiction (point 4);
   `instruction.md` truncating the two §4 sentences that say what `C01`–`C12` are;
   the checker's failure codes (`A5`, `B1`, `B2`, `B3`, `C1`, `C2`, `C3`) shipping with no
   legend; and `st_nlink == 1` being enforced on results files though documented only for
   the submission directory, alongside "no family may be committed twice" being enforced
   globally while reading as if it were per target.
