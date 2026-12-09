# Corrections to the Article

Three corrections to the published version were found after publication (28 September 2026). They do **not** change the closure, its coefficients or the recommendation to use the PySR expression, and one of them **widens** the closure's demonstrated range. The scripts in [`corrections/`](https://github.com/JianouJiang/symbolic-regression-pe-closure/tree/master/corrections) reproduce both the published and the corrected numbers.

## 1. Plane Couette flow — the closure works there

The Couette budgets of Lee and Moser (2018) were read with the wrong column (turbulent transport instead of dissipation). With the correct column, $P/\varepsilon$ in plane Couette flow follows the channel curve (peak 1.72–1.76 near $y^+\approx11$), and the recommended expression gives, **without refitting**:

| $Re_\tau$ | 93 | 220 | 500 |
|---|---|---|---|
| PySR $R^2$ | 0.992 | 0.993 | 0.972 |
| M16 $R^2$ | 0.997 | 0.993 | 0.981 |

Script: [`couette_check.py`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/corrections/couette_check.py)

## 2. Range of the dissipation result

The **88–95 %** reduction in dissipation-prediction RMSE holds over **$5\lt y^+\lt 80$**. Over the whole inner-layer domain the reduction is **53–64 %**, because below $y^+=5$ the PySR expression approaches the wall quadratically rather than cubically (40–47 % for $1\lt y^+\le5$). M16 gives 87–96 % over the whole domain and is the better choice for dissipation below $y^+=5$.

Script: [`dissipation_by_region.py`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/corrections/dissipation_by_region.py)

## 3. Figure 3(d)

The published panel showed five zero-pressure-gradient profiles instead of the five adverse-pressure-gradient series of Bobke et al. (2017). The numbers quoted for these series (Sec. IV C, Table V, Figs. 4c, 5a) were computed from the correct data and are unchanged. In the corrected panel, each curve is the station of largest $\beta$ in its series ($\beta$ = 1.12, 1.62, 2.19, 2.80, 4.53), and the peak of $P/\varepsilon$ falls from 1.74 to 1.49 as $\beta$ grows.

![Corrected Fig. 3](https://raw.githubusercontent.com/JianouJiang/symbolic-regression-pe-closure/master/figures/fig_pe_collapse.png)

Script: [`apg_panel.py`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/corrections/apg_panel.py) · Vector file: [`fig_pe_collapse_corrected.pdf`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/corrections/fig_pe_collapse_corrected.pdf)

## Text changes

The full table of what should change in the abstract, Secs. I, II E, IV C, V C, VI, Table V and Fig. 3(d) is in the [README](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/README.md#corrections-to-the-published-article).

> The records under `replay/results/` reproduce the article **as published**, including its Couette rows, which were computed from archives built with the column error.
