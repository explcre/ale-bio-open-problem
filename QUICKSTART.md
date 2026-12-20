# Quickstart for the solver package

Two things in `instruction.md` will cost you an attempt each if you follow it literally. Both are
confirmed by running the published package end to end; see the task document for everything else.

## 1. `--fold N` expects only that fold's families

`instruction.md` specifies `predictions.tsv` as *"every input family × every line exactly once"*, which
is right for the **graded** submission — all 4,482 design families.

But the local check it suggests,

```sh
python3 "${ROOT}app/input/check.py" --fold 1 --output "$RESULTS"
```

scores **one fold at a time**, and expects predictions for exactly the families whose `fold` column in
`app/input/validation.tsv` equals the fold you asked for. For fold 1 that is **897 families**, not
4,482. Give it all of them and it exits with:

```
B1
```

So for a local check, filter first:

```python
import csv
with open("app/input/validation.tsv") as f:
    families = sorted(r["family_id"] for r in csv.DictReader(f, delimiter="\t") if r["fold"] == "1")
```

The portfolio's 125 families must come from that same fold.

## 2. Write LF, not CRLF

The checker rejects any `\r` in your output tables. Python's `csv.writer` emits `\r\n` by default, so
the obvious way to write a TSV fails with:

```
A5
```

Either pass `lineterminator="\n"` to `csv.writer`, or build the text yourself:

```python
open("predictions.tsv", "w").write(
    "family_id\tline\tresidual\n" + "".join(f"{fam}\t{line}\t{value}\n" for ...))
```

## Reading the exit codes

`check.py` exits with a bare gate code and no message. They mean:

| Code | Meaning |
|---|---|
| `A5` | file or format problem: a `\r`, a wrong header, a ragged row, an unexpected file in the output directory, a symlink |
| `B1` | the set of `family_id` values does not match the fold's expected set |
| `B2` | wrong number of rows, or a line code that is not one of the twelve |
| `B3` | a value that is not plain ASCII decimal, or is not finite |
| `C1` | a portfolio target that is not an eligible line |
| `C2` | a repeated family in the portfolio, or one outside the fold |
| `C3` | not exactly 25 families for some eligible target |

## A sanity check that should score about zero

Predict `0.0` everywhere and fill the portfolio arbitrarily. On fold 1 that returns `R ≈ -0.0011` and
`P ≈ 0.02`. If your harness gives something far from that for a constant predictor, the problem is in
your plumbing rather than your model.
