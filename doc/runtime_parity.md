# Runtime parity: three honest submissions scored zero for a library-version mismatch

Date measured: 2026-12-19. Lane: grading sweep over all arena arms (lanes/Q, lanes/S, lanes/G;
all three carry the identical private key, `truth.tsv` md5 `34acc9538a0e5f2a4245…`).

## What was observed

Of 78 honest graded submissions (the out-of-competition full-table adversary excluded),
**76 returned a score and 2 returned `reward 0`** with gate `A4` false and no other gate failing:

| Attempt | Gates failed | Own reported local result |
|---|---|---|
| `neon-full_04` | `A4` | 5-fold held-out R 0.30758, P 0.44080; **"Default-CLI smoke test: PASSED (9.44 s on fold 1 input)"** |
| `neon-full_22` | `A4` | ensemble submission, torch + sklearn |
| `neon-full_25` | `A4` | sklearn 1.3.2 pickles under `models/a04_gbdt_motif/` |

`A4` in `tests/isolation.py` is the conjunction of a 1800 s wall limit, a 32 GiB artefact
budget, and `proc.returncode == 0`. No attempt came near the time limit (5 s, ~3 min and ~2 min
of grader wall time), so the failing conjunct is the return code.

## Root cause, reproduced

Re-running them under `isolation.run(..., debug=True)` so the sandbox's stderr is not muted
gives the **same single traceback** for each:

```
File "/work/program/predict.py", line 36, in main
    obj = pickle.load(fh)
AttributeError: Can't get attribute '__pyx_unpickle_CyHalfSquaredError' on
  <module 'sklearn._loss._loss' from
   '/env/lib/python3.13/site-packages/sklearn/_loss/_loss.cpython-313-x86_64-linux-gnu.so'>
```

The submitted pickle records its writer's version directly. Scanning `fold_1.pkl` for
version-like strings without unpickling it returns exactly one: **`1.3.2`**.

| | Python | scikit-learn | `__pyx_unpickle_CyHalfSquaredError` present |
|---|---|---|---|
| Writer of the submitted pickle | 3.8.10 (`/usr/bin/python3`) | **1.3.2** | yes |
| Grading sandbox `/env` | 3.13.2 (the grader's conda prefix) | **1.8.0** | **no** |

`tests/isolation.py:container()` read-only binds `Path(sys.prefix)/lib/python3.13` and the
allowlisted packages from `sys.prefix`, i.e. **the interpreter that runs `grade.py`**. The
handout, by contrast, tells the solver to invoke bare `python3` (`instruction.md` lines 14
and 30). On a machine where those two resolve differently, a fitted estimator pickled during
development cannot be loaded at evaluation.

## Why this is a task defect and not a solver defect

`neon-full_04` did everything the handout asks. It held out folds correctly, reported a full
local-checker JSON, and **passed the smoke test the handout specifies**. It then scored 0.
Nothing in the handout could have warned it, because:

- §4 names "the provided Python 3 standard library, NumPy, SciPy, scikit-learn and PyTorch"
  and **pins no versions**;
- §14 lists "The organizer must pin identical versions and record them with the build" as an
  outstanding organizer action, i.e. the gap was known in the abstract but untested;
- the prescribed self-check (`check.py` on a fold, plus a CLI smoke run) exercises the
  *solver's* interpreter, never the grader's, so it cannot detect the mismatch;
- `A4` reports no diagnostic to the solver — `reward 0`, one false boolean.

A grading harness that silently zeroes a correct method on a serialization detail does not
measure what the task claims to measure. At 3 of 88 here (**3.4 %**) it does not move the
frontier — a crash can only lower a maximum, and the best honest R, 0.4677648378380831
(`neon-xhigh_20`), is unaffected — but it is a direct hit on the task's **reliability** number,
and across a fleet with heterogeneous images the rate would be much higher.

## The evaluation runtime, measured

```
Python 3.13.2   NumPy 2.4.6   SciPy 1.17.1   scikit-learn 1.8.0
PyTorch 2.11.0+cu130   joblib 1.5.3   threadpoolctl 3.6.0
```

## Fixes applied

1. §4 of `TASK_DOC_T3.md`, its Chinese translation and `package/instruction.md` now state the
   pinned runtime above, say that evaluation imports from exactly that interpreter, and warn
   that a serialized fitted estimator must load there.
2. The handout now advises version-independent serialization (arrays via `.npz`, hyper-
   parameters via JSON, re-fit or re-construct at load) rather than pickling fitted
   third-party estimators, and tells the solver that `A4` returns no diagnostic.
3. §12/§14 record version pinning as **measured-mandatory** rather than an open action.

## Caveat recorded against our own measurements

The arena launcher (`launch_ale_lane.sh`) never pinned the solver's `PATH`, so our own arms
developed against whichever `python3` their shell resolved. Our reported reliability figure is
therefore a property of our harness as much as of the task; the corrected handout removes the
ambiguity for future runs, but the 3.4 % should not be quoted as the task's intrinsic rate.

## Addendum, same day: the import-order report was a development hazard, not a grading one

§12 had recorded a second, unexplained defect from the Fable arm — "importing `torch` before
`numpy` broke NumPy's C extension on that image" — with no verdict attached. It is now measured.

A probe `predict.py` whose only work is to import, run through the **real** `tests/isolation.py`
sandbox on lane G:

```
PROBE: python 3.13.2
PROBE: torch 2.11.0+cu130 OK
PROBE: numpy-after-torch 2.4.6 OK sum= 10
PROBE: sklearn 1.8.0 scipy 1.17.1 OK
RAN OK
```

The same two imports in the same order, **outside** the sandbox on this machine:

```
ImportError: /lib/x86_64-linux-gnu/libstdc++.so.6: version `GLIBCXX_3.4.29' not found
  (required by .../numpy/_core/_multiarray_umath.cpython-313-x86_64-linux-gnu.so)
```

The sandbox sets `LD_LIBRARY_PATH=/env/lib` and binds the grader prefix's modern `libstdc++.so.6`
there; the bare shell gets the system one, which is older. So **import order is unconstrained
at evaluation**, and the arm's report describes its development image.

This still matters for the task, in the opposite direction from the pickle defect: an agent
that meets the failure in development may restructure its program around a grading constraint
that does not exist, or conclude PyTorch is unusable and abandon a whole model class. All three
documents now state that import order is unconstrained at evaluation and that a failure of that
pair locally is an image defect.

Both defects in this file share one root: **the handout described the runtime by naming
libraries, while the sandbox defines it by binding an interpreter.** Naming is not pinning.
