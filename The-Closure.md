# The Closure

## Recommended expression

$$
F_{\mathrm{PySR}}(y^+)=\frac{\tanh(0.128\ y^+)}{\tanh(0.053\ y^+-0.620)+5.78/y^+}
$$

$F(y^+)$ approximates the turbulent-kinetic-energy production-to-dissipation ratio $P/\varepsilon$ as a function of the inner-scaled wall distance $y^+$.

### Domain

$$
1\lt y^+\le\min(150,\ 0.3\ Re_\tau)
$$

for **incompressible, smooth-wall, pressure-driven** flows. Use `valid_domain(yplus, re_tau)` to build this mask.

## The paired family and the M16 benchmark

Both printed formulas belong to one family with exponent $m$:

$$
F_m(y^+)=\frac{\tanh^m(\alpha_1 y^+)}{\tanh(\alpha_2 y^+-\alpha_3)+\alpha_4/y^+}
$$

| Form | $m$ | $\alpha_1$ | $\alpha_2$ | $\alpha_3$ | $\alpha_4$ | Role |
|---|---|---|---|---|---|---|
| **PySR** | 1 | 0.128 | 0.053 | 0.620 | 5.78 | Recommended predictive closure |
| **M16** | 2 | 0.111 | 0.052 | 0.443 | 2.888 | Physics-constrained asymptotic benchmark |

**Wall behaviour.** M16's squared numerator enforces the exact kinematic **cubic** wall exponent, $P/\varepsilon\sim(y^+)^3$ as $y^+\to0$. The PySR expression approaches the wall **quadratically**. Over the finite domain the PySR form is the better predictor (see [[Formula Selection]])\  below $y^+=5$, M16 is the better choice for dissipation (see [[Corrections to the Article]]).

## How to use it

The closure is used a priori to estimate dissipation from a known production profile:

$$
\varepsilon \approx \frac{P}{F(y^+)}
$$

which replaces the equilibrium assumption $P=\varepsilon$ used in standard wall functions.

```python
from closure.pe_closure import f_pysr, valid_domain
mask = valid_domain(yplus, re_tau)
eps = P[mask] / f_pysr(yplus[mask])
```

## Where it comes from

The expression was found by **symbolic regression (PySR)** on Lee–Moser channel DNS energy budgets and then tested, with coefficients frozen, on independent channel, pipe and boundary-layer databases. A sparse-regression (STLSQ/SINDy) check, bootstrap confidence intervals for the wall exponent, a wall-weighted refit and a Pareto ablation are archived under [`supplementary/`](https://github.com/JianouJiang/symbolic-regression-pe-closure/tree/master/supplementary).

![Collapse of P/ε across geometries](https://raw.githubusercontent.com/JianouJiang/symbolic-regression-pe-closure/master/figures/fig_pe_collapse.png)

See also: [[Scope and Limitations]] · [[Quickstart]]
