# Independent parity audit: what we confirmed, what we refuted, what we fixed

Date: 2026-12-19. An independent Neon (`gemini-4-neon-high`) audit was asked one question — where
else does what the solver is *told* differ from what the sandbox or the checker *does*, in a way
that could cost a correct solver points — after being given the two already-fixed instances and
told not to re-report them. It returned seven score-changing claims and five lesser ones.

**Every claim below was re-verified against the code or by probing the real sandbox before
anything was changed.** One was refuted, and one was materially wrong in the direction that
matters. The raw report is `audits/parity_class_20261219/REPORT.md`.

## Confirmed and fixed

| # | Claim | How it was verified | Fix |
|---|---|---|---|
| 1 | Single-thread pinning is undocumented | Probe inside the sandbox: `OMP_NUM_THREADS='1'` while `os.cpu_count()` reports **256** and affinity agrees | §4 and `instruction.md` now say to budget the 30 minutes against **one** thread |
| 2 | `RLIMIT_AS` is address space, not "32 GiB host RAM" | Probe: `RLIMIT_AS = (34359738368, 34359738368)`; the documents promised "host RAM" | Both now say "32 GiB of **address space** (`RLIMIT_AS`, not resident memory)" |
| 3c | Gate `A2` rejects valid arrays at random | **Demonstrated**: a `.npy` holding the ordinary weight `0.0010035968152806163` (bytes `1f 8b 83 3a`) was rejected while an identical array with a different first weight passed | `gzipped()` now also requires CM = 8 and clear reserved FLG bits; see below |
| 4 | `importlib.metadata` is unavailable | Probe: `PackageNotFoundError` for all four packages, `distributions()` empty | Both documents now warn against a defensive version check and point to `numpy.__version__` |
| 5 | The filesystem is stripped | Probe: `PATH=/env/bin`, and `/usr`, `/bin`, `/etc` all absent | Documented |

The `A2` finding is the most serious of them and the one the audit earned its cost on. `packed()`
tested for the **two-byte** gzip signature, and `native()` applies `packed()` to raw array
payloads as well as to file headers. In little-endian float32 those two bytes are the low
mantissa bits of the first weight, effectively uniform, so a legitimate array was thrown out with
probability 1/65,536 — **0.15 % per 100 arrays, 3.0 % at 2,000** — with no diagnostic, while the
handout *advises* shipping arrays in `.npz`. The narrowed test excludes no gzip stream any
decompressor would accept, so a gzip payload hidden in a `.npy` data region is still rejected, and
the change can only accept more, never newly reject. `package/tests/test_artifact_checks.py`
pins both directions: 11/11.

Because the harness was patched while grading was still in flight, the change was then **proved a
no-op on the existing results**: old and new `native()` were run over every file of every
submitted program — **1,520 files across 97 programs, zero verdict changes** — so every score
already computed is identical under the new harness.

## Refuted

| # | Claim | Measurement |
|---|---|---|
| 6 | Cleared `LANG`/`LC_ALL` drops text encoding to ASCII | **False on this image.** The probe reports `LANG = None`, `LC_ALL = None` and preferred encoding **`utf-8`**: Python 3.13 defaults to UTF-8 regardless. Recorded in the documents as a verified non-issue, with the note that it was checked *because* an audit predicted otherwise. |

## Confirmed as a fact, but the audit drew the wrong conclusion

| # | Claim | What is actually true |
|---|---|---|
| 7 | The live package's `instruction.md` is stale and hashed in `manifest.json`, a "packaging sync defect" | The staleness is real: the lane copies were 8,715 bytes against the repository's corrected 15,648. But the audit treated it as something that could produce a wrong grade. It cannot. `grade.py:41-46` verifies `sha(manifest)` against `private/trusted.sha256` and then **every** recorded file hash, and `grade.py:47` additionally verifies `pin() == meta["versions"]`. A desynchronized handout makes the grader **refuse to run**, not grade wrongly. |

We proved this the hard way: syncing the corrected handout into the lanes without rebuilding the
manifest made `grade.py` abort with `derivative mismatch instruction.md` on the next four
attempts. The lanes were restored to the attested build — all 45 manifest entries match — so that
every graded score comes from one verified package, and rebuilding the manifest was left where it
belongs, with the release build and the §14 expert sign-off.

`tools/release_parity.py` is new: it reports *which* file disagrees with the build record and
exits non-zero, which `grade.py`'s own check does not do as clearly, and it runs without needing
to start a grading run.

## Not acted on

- **3a, 3b** (object-dtype arrays and TorchScript/`torch.export` archives rejected at `A2`) are
  correct readings of `native()`, but they are the check working as specified: §4 says "a model
  container may hold its native serialization data only" and rejects extra packing layers. They
  are a documentation gap, not a bug, and the handout's existing advice — arrays in `.npz`,
  hyper-parameters in JSON — already steers around them. Recorded for the release review rather
  than changed, because narrowing `A2` further would weaken a real defence.
- **3d** (compressed `joblib` inconsistency: `compress="gzip"` is rejected while `compress=3` is
  accepted) is correct and is a consequence of the same specification. Same disposition.
- **Part 2 items** are wording and completeness points; the gate-code legend they ask for was
  already added to `instruction.md` on 2026-12-18.

## What this round says about the method

Five of seven score-changing claims held up, one was a fact with a wrong conclusion attached, and
one was simply wrong. That is a good yield for one audit, and it is also the reason each claim was
re-measured rather than accepted: the refuted claim and the misread one were both stated with the
same confidence as the one that turned out to be a demonstrable scoring bug.
