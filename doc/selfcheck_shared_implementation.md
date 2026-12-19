# The local checker is not a parallel implementation: the grader imports it

Date measured: 2026-12-19. Verified against `lanes/G/package` (private key `truth.tsv`
md5 `34acc9538a0e5f2a4245…`, identical in lanes Q, S and G).

## The claim under test

§4 and `instruction.md` both tell the solver that `app/input/check.py` "enforces the same file,
formatting, coverage, finite arithmetic, uniqueness and quota rules as evaluation". As written
this reads as an assertion about two pieces of code behaving alike — the kind of claim that
usually drifts. §12 separately lists "self-check transfer and reliability" as still to verify.

## What the code does

`tests/grade.py:10` is `import check`, and that name resolves to the very file the solver is
given:

```
resolved to: .../lanes/G/package/app/input/check.py
md5 50a89318d201fcfe433b  (package/app/input/check.py, the shipped copy)
md5 50a89318d201fcfe433b  (lanes/G/package/app/input/check.py, the graded copy)
```

The grader then does its validation and its metric arithmetic through that module, not beside it:

| `grade.py` | call into the shipped checker |
|---|---|
| `104` | `check.validate(folder, key.order, key.z)` |
| `105` | `check.measure(key.a, slots)` |
| `88`  | `check.r_squared(y[draw], pred[draw])` |
| `55`  | `check.labels(PRIVATE / "truth.tsv", self.order)` |
| `47`, `61` | `check.read_table(...)` |
| `60`, `63`, `109` | `check.LINES` |
| `89`, `150`, `159` | `check.Invalid` |

So the equivalence the handout asserts holds **by shared implementation**. There is no second
copy of the file-format rules, the quota rules, the uniqueness rules, the finite-arithmetic rules
or the R and P arithmetic that could drift from the first. What the grader adds is only the
private tables (`truth.tsv`, `projection.tsv`), the bootstrap, and the gate bookkeeping.

## Why it matters, and what it does *not* settle

This is the strongest form the claim could take, and the documents currently understate it: a
reader is invited to trust an assertion when they could be told a structural fact. It also
partly closes §12's open item — the **mechanics** of the self-check channel transfer exactly.

It does not close the rest of that item, and the distinction is worth keeping sharp:

- **Transfers exactly (same code):** file contract, formatting, coverage, uniqueness, quota,
  finite arithmetic, and the definitions of R and P.
- **Does not transfer (different data, solver-controlled):** which families are scored, and
  whether the program being checked was fitted without the fold it is checked on. This is
  exactly where the Fable arm measured a 2.5x inflation on R (§12), and no amount of shared
  implementation protects against it, because the inflated run is a *correct* use of the same
  code on the wrong data.
- **Does not transfer (environment):** the interpreter. The checker runs in the solver's Python;
  evaluation runs in the grader's. That gap cost two submissions their entire score
  (`20261219_runtime_parity.md`).

The honest summary of the self-check channel is therefore: **identical rules, identical metric
code, different data and a different interpreter.** Both documented gaps live in the second and
third rows, not the first.

## Change made

§4 and `instruction.md` now state the shared-import fact rather than asserting equivalence, so a
solver knows a local validation failure is a real failure and a local *pass* still guarantees
nothing about held-out performance or about loading in the grading runtime.
