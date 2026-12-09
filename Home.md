# Symbolic regression P/ε closure — Wiki

Welcome to the wiki for **"Combining symbolic regression and turbulence physics to develop a compact inner-layer production–dissipation closure"** by **Jianou Jiang** and **Budimir Rosic** (Department of Engineering Science, University of Oxford).

> *Physics of Fluids* **38**, 095140 (2026) · **Featured Article** · [doi:10.1063/5.0347368](https://doi.org/10.1063/5.0347368) · Software archive: [doi:10.5281/zenodo.22806787](https://doi.org/10.5281/zenodo.22806787)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JianouJiang/symbolic-regression-pe-closure/blob/v1.0.0/examples/five_minute_tutorial.ipynb)
[![Software DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.22806787.svg)](https://doi.org/10.5281/zenodo.22806787)

![Turbulent channel flow and the inner-layer energy budget](https://raw.githubusercontent.com/JianouJiang/symbolic-regression-pe-closure/master/figures/fig_3d_channel.png)

## In one sentence

A compact, symbolic-regression-derived formula for the turbulent-kinetic-energy **production-to-dissipation ratio** $P/\varepsilon$ as a function of wall distance $y^+$, valid across channel, pipe and boundary-layer flows in the inner layer.

$$
F_{\mathrm{PySR}}(y^+)=\frac{\tanh(0.128\ y^+)}{\tanh(0.053\ y^+-0.620)+5.78/y^+},
\qquad 1\lt y^+\le\min(150,\ 0.3\ Re_\tau)
$$

## Start here

| If you want to… | Go to |
|---|---|
| Run the closure in five minutes | [[Quickstart]] |
| Understand the formula, its domain and the M16 benchmark | [[The Closure]] |
| Know why the PySR form is recommended over M16 | [[Formula Selection]] |
| See what changed since publication | [[Corrections to the Article]] |
| Know where the closure should and should not be used | [[Scope and Limitations]] |
| Regenerate every number in the paper | [[Reproducibility]] |
| Find your way around the code | [[Repository Layout]] |
| Watch the talks | [[Talks and Media]] |
| Cite the work | [[Citation]] |
| Get answers to common questions | [[FAQ]] |

## Key results at a glance

- $P/\varepsilon$ collapses onto the same inner-layer curve across **channel, pipe and zero-pressure-gradient boundary-layer** flows\  the closure reproduces it without refitting.
- Used as $\varepsilon = P/F(y^+)$, it reduces dissipation-prediction RMSE by **88–95 % over $5\lt y^+\lt 80$** relative to the equilibrium assumption $P=\varepsilon$ (53–64 % over the whole inner-layer domain — see [[Corrections to the Article]]).
- It also describes **plane Couette flow** ($R^2 = 0.97$–$0.99$, corrected result).
- Accuracy deteriorates under **strong adverse pressure gradients**, and it is **not an outer-wake model**.

![Production–dissipation ratio across flow geometries](https://raw.githubusercontent.com/JianouJiang/symbolic-regression-pe-closure/master/figures/fig_pe_collapse.png)

*Figure 3 of the article, with panel (d) corrected.*

## Links

- 📄 Article: [doi:10.1063/5.0347368](https://doi.org/10.1063/5.0347368)
- 💻 Code: [repository](https://github.com/JianouJiang/symbolic-regression-pe-closure) · [README](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/README.md) · [CHANGELOG](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/CHANGELOG.md)
- 📰 News: [University of Oxford, Department of Engineering Science](https://eng.ox.ac.uk/news/oxford-researchers-use-machine-learning-to-simplify-a-longstanding-turbulence-problem)
- 🎥 Talks: [[Talks and Media]]
