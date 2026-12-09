# Quickstart

You can use the closure in three ways. None needs model training, PySR, or a CFD simulation.

## 1. Google Colab (no install)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/JianouJiang/symbolic-regression-pe-closure/blob/v1.0.0/examples/five_minute_tutorial.ipynb)

Open the notebook and choose **Runtime → Run all**. It fetches the versioned public code and one 47 kB Lee–Moser DNS table, verifies its checksum, and compares the recommended closure, M16 and the equilibrium assumption.

## 2. Command line

```bash
git clone https://github.com/JianouJiang/symbolic-regression-pe-closure.git
cd symbolic-regression-pe-closure
python3 -m pip install -r requirements.txt   # numpy, scipy, matplotlib
python3 examples/quickstart.py
```

This reproduces the paper's nominal-$Re_\tau=550$ channel dissipation diagnostic on 49 points and writes `examples/output/quickstart.png`, `quickstart.pdf` and `metrics.json`. The recommended expression reduces dissipation RMSE by **94.61 %** on those points, matching the [clean-room audit](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/audit/CLEAN_ROOM_NUMERICAL_AUDIT.json).

**Offline use:** after the first download the verified table is cached in `examples/.cache/`. You can also supply the file yourself:

```bash
python3 examples/quickstart.py --data /path/to/LM_Channel_0550_RSTE_k_prof.dat
```

A download failure or checksum mismatch stops the example with an error\  it never substitutes synthetic data.

## 3. Use the closure in your own code

[`closure/pe_closure.py`](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/closure/pe_closure.py) is a stand-alone NumPy module:

```python
import numpy as np
from closure.pe_closure import f_pysr, f_m16, valid_domain

re_tau = 550
yplus = np.array([0.0, 5.0, 12.0, 30.0, 100.0, 200.0])
mask = valid_domain(yplus, re_tau)   # 1 < y+ <= min(150, 0.3 Re_tau)
F = f_pysr(yplus[mask])              # recommended closure
F_m16 = f_m16(yplus[mask])           # asymptotic benchmark

# A-priori dissipation estimate from a known production profile:
# eps = P / F(y+)
```

`python3 closure/pe_closure.py` prints a small reference table.

## What the tutorial shows

1. The DNS $P/\varepsilon$, the PySR expression, the M16 benchmark and the equilibrium assumption $P/\varepsilon=1$.
2. An a-priori dissipation estimate $\varepsilon=P_{\mathrm{DNS}}/F(y^+)$ compared with DNS dissipation and with $\varepsilon=P_{\mathrm{DNS}}$.
3. RMSE and $R^2$ on identical native DNS points for every model.

> **Note.** This Lee–Moser profile belongs to the **training family**. It illustrates how to use the fixed formulas\  it is not independent validation, and production is taken from DNS rather than from a coupled RANS solve.

## Data credit

Lee–Moser data: M. Lee and R. D. Moser, "Direct numerical simulation of turbulent channel flow up to $Re_\tau = 5200$," *J. Fluid Mech.* **774**, 395–415 (2015), [doi:10.1017/jfm.2015.268](https://doi.org/10.1017/jfm.2015.268). Data remain subject to the provider's terms.

See also: [tutorial guide](https://github.com/JianouJiang/symbolic-regression-pe-closure/blob/master/examples/README.md) · [[The Closure]] · [[Scope and Limitations]]
