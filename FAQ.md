# FAQ

**What does the closure predict?**
The ratio of turbulent-kinetic-energy production to dissipation, $P/\varepsilon$, as a function of $y^+$ in the inner layer. Given a production profile, $\varepsilon \approx P/F(y^+)$.

**Do I need PySR to use it?**
No. The formula is fixed\  [`closure/pe_closure.py`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/closure/pe_closure.py) needs only NumPy.

**PySR or M16 — which should I use?**
Use the **PySR** expression for general prediction over the stated domain. Use **M16** when the exact cubic wall behaviour matters, or for dissipation below $y^+=5$. See [[Formula Selection]].

**What happens outside $1\lt y^+\le\min(150,\ 0.3Re_\tau)$?**
The formula is not validated there. Use `valid_domain()` to mask points.

**Does it work in adverse pressure gradients?**
Mild ones, yes\  accuracy deteriorates as the APG becomes strong. See [[Scope and Limitations]].

**Does it work in plane Couette flow?**
Yes — the article originally reported a failure, but that came from reading the wrong budget column. Corrected $R^2$ is 0.97–0.99. See [[Corrections to the Article]].

**Has it been tested inside a RANS solver?**
Not in the paper. The validation is a priori, using DNS production.

**Why are the DNS data not in the repository?**
They belong to their providers. The manifest records the expected path and SHA-256 digest of every file so you can stage and verify them. See [[Reproducibility]].

**Where do I report a problem or ask a question?**
Open an [issue](https://github.com/JianouJiang/symbolic-regression-pe-closure/issues).
