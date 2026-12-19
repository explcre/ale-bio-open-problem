# The calibration check accepted a threshold the task's own geometry forbids

Date measured: 2026-12-19. Code: `package/tests/grade.py`, `calibration_valid`.

## What the check required, and what it let through

Before today `calibration_valid` enforced, per metric:

```python
ensure(b < t <= c["C"][m] and t - b > u, "failed calibration inequality " + m)
ensure(type(c["Vmin"]) is int and c["T"]["P"] == c["Vmin"] / 250, "vote threshold")
```

`t <= C` is the only thing standing between a proposed threshold and the ceiling. It is far too
weak. A threshold may sit one part in ten thousand below the cross-replicate oracle and still
satisfy it, at which point passing the task means tying the oracle.

That is not hypothetical. The P threshold §6's own margin rule returns at the measured frontier
is 188 votes of 250 = 0.752, against `C[P] = 0.7527014611846631`:

| | value |
|---|---|
| proposed `T[P]` | 0.752 |
| ceiling `C[P]` | 0.7527014611846631 |
| clears `t <= C` by | 0.0007014611846631 |
| reachability cap `C - 3U` (U = 0.044) | 0.6207014611846631 |
| **exceeds the cap by** | **0.13129853881533693** |

Run against the shipped provisional key, the old check **accepted it**. The threshold the
document's own geometry rules out by a factor of two would have passed the last automated gate
before a graded run.

## Why the gap existed

The reachability and separation requirements were established in prose
(`20261219_threshold_geometry.md`) and applied by hand. The code encoded a weaker, older
inequality. A standard that lives only in prose is applied only when someone remembers it, and
the P infeasibility took a 32-seed study to surface rather than one assertion.

## Fix applied

`calibration_valid` now also enforces, per metric:

- **reachability** — `t <= C[m] - 3 * U[m]`, unconditionally;
- **separation** — `t >= frontier[m] + 3 * U[m]`, when the calibration records a `frontier`
  block, so that a calibration built before any agent run still validates.

Together these are the geometry test, and they make the infeasibility machine-detectable:
a calibration whose `U` exceeds `(C - frontier) / 6` can no longer be published, because no `t`
satisfies both clauses at once.

`package/tests/test_calibration.py` is new and breaks each clause in turn. All ten mutations
behave as specified, including the two that matter most:

```
[ok  ] the shipped key, unchanged                           -> ACCEPT
[ok  ] P threshold the rule returned at the frontier (188)  -> REJECT (unreachable: P)
[ok  ] R threshold exactly at the reachability cap          -> ACCEPT
[ok  ] R threshold one ulp above the cap                    -> REJECT (unreachable: R)
[ok  ] no frontier key at all, back-compatible              -> ACCEPT
```

The change is backward compatible: the shipped provisional calibration
(`T = {R: 0.31428297628867957, P: 0.516}`, `Vmin = 129`) still validates, so no existing dry-run
result is disturbed.

## A related trap, recorded rather than fixed

The same reading turned up something to warn readers about. The shipped key carries
`T = {R: 0.31428297628867957, P: 0.516}` with `Vmin = 129`, which is the **original** comparator-
derived pair, not the pair §6 now proposes. `grade.py:124` computes `pass` and `reward` against
whatever is in the key, so **the `pass` and `reward` fields of every dry-run grade answer a
question about the stale bar**, not about the proposal. `neon-full_16` reports `pass: 1,
reward: 1.0` at `R = 0.4653598954567403`, well below the proposed 0.5153737715023545, for exactly
this reason.

No published number of ours is affected: every frontier figure in the documents is taken from
`raw.R` and `raw.P`, never from `pass` or `reward`. But anyone re-running the dry-run grades
would reasonably misread those two fields, so they are now called out here.

The safeguard around this is real and was verified: `grade.py:44` refuses a non-dry-run grade
while `expert_signoff` is null, and the key self-reports `status: "provisional conversion only"`.
The stale pair therefore cannot reach a scoring run — it can only mislead a reader of a dry run.
