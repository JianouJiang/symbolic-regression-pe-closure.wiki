# Reproducibility

The compact records in the repository already contain **every number quoted in the article**. This page explains how to regenerate them from the underlying DNS/LES data.

## 1. Stage the public datasets

The datasets are **not redistributed**. Each expected path and its SHA-256 digest are recorded in [`records/manifest/profile_manifest_freeze.json`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/records/manifest/profile_manifest_freeze.json)\  the originating research groups are credited and cited in the article.

| Path | Contents |
|---|---|
| `codes/results/` | Preprocessed profile archives (NumPy `.npz`) built from the public DNS/LES databases |
| `codes/data_processing/` | Downloaded budget tables and caches |
| `related_papers/` | Pipe-flow budget tables |
| `records/manifest/source_cache/` | Adverse-pressure-gradient source archive |

## 2. Replay

With Python 3, NumPy and SciPy, from the repository root:

```bash
python3 replay/replay_evidence.py
python3 audit/recompute_clean_room_metrics.py
```

The first command verifies every recorded source digest and regenerates the four evidence records under [`replay/results/`](https://github.com/JianouJiang/symbolic-regression-pe-closure/tree/master/replay/results):

1. Exact paired PySR–M16 formula comparison (179 frozen rows)
2. Matched-training calibration diagnostic (five Lee–Moser training profiles)
3. Pressure-transport audit (five Reynolds numbers)
4. Wall-asymptote / attached-eddy record

The second regenerates the independent [clean-room audit](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/audit/CLEAN_ROOM_NUMERICAL_AUDIT.json).

## 3. Check

Compare regenerated files against [`SHA256SUMS.txt`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/SHA256SUMS.txt):

```bash
shasum -a 256 -c SHA256SUMS.txt
```

## Corrections

The [`corrections/`](https://github.com/JianouJiang/symbolic-regression-pe-closure/tree/master/corrections) scripts reproduce both the published and the corrected numbers — see [[Corrections to the Article]].
