# Formula Selection: PySR vs M16

The **original printed PySR expression** is the single formula recommended for practical finite-domain prediction. **M16** is kept only as a physics-constrained asymptotic benchmark.

## Decision rule

Both printed formulas were evaluated on the same materialised profiles, point masks and source-hashed **179-row manifest**. The decision population was the **19 intended-domain external profiles** from four independent source families. Adverse-pressure-gradient, separated-flow and Couette cases were reported as stress tests but did not vote.

## Result

- M16 won only **1 of 19** paired comparisons, in both $R^2$ and RMSE.
- Median of source-family median $\Delta R^2 = R^2_{\mathrm{M16}} - R^2_{\mathrm{PySR}}$: **−0.0043843**.
- Median of source-family median relative RMSE change: **+17.759 %** (M16 worse).
- M16 lost every paired comparison in the UPM channel, KTH ZPG boundary-layer and El Khoury pipe families\  it won the single Yao high-$Re$ pipe profile.

The exact cubic exponent is therefore reported as M16's analytical advantage, not used to hide its finite-domain predictive loss. This comparison adjudicates the two printed coefficient sets\  it does not claim that every possible cubic recalibration is inferior.

## Records

| Record | SHA-256 |
|---|---|
| [`replay/results/formula_comparison_exact_replayed.json`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/replay/results/formula_comparison_exact_replayed.json) | `d25ab68a4b64840aad9c41ca210c3ceeaa9ce00dccdb09d3ef0bba75eb50b5c0` |
| [`replay/results/pressure_transport_replayed.json`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/replay/results/pressure_transport_replayed.json) | `7e54dfc0360ae092fc99412b28013877a23621676c7b4e37eb2b250a2c17fffa` |
| [`replay/results/wall_aeh_replayed.json`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/replay/results/wall_aeh_replayed.json) | `e93959e2f439e30059e56f5e9acb547129b4f8231325ebf3d2c288bb65c13dc3` |
| [`replay/replay_evidence.py`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/replay/replay_evidence.py) | `fe028a555661dd5bc0fc078561a8e79809262cffe2a14419dbce8e2cafa2e233` |

Full text: [`FORMULA_DECISION.md`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/FORMULA_DECISION.md)
