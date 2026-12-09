# Scope and Limitations

## Use it for

- **Incompressible, smooth-wall, pressure-driven** wall-bounded flows: channel, pipe, zero-pressure-gradient boundary layers.
- **Plane Couette flow** ($R^2 = 0.97$–$0.99$\  see [[Corrections to the Article]]).
- The **inner layer**: $1\lt y^+\le\min(150,\ 0.3\ Re_\tau)$.
- A-priori dissipation estimates $\varepsilon \approx P/F(y^+)$, e.g. to replace the equilibrium assumption in wall functions.

## Be careful with

- **Strong adverse pressure gradients.** The peak of $P/\varepsilon$ falls as the Clauser parameter $\beta$ grows (from 1.74 to 1.49 over $\beta$ = 1.12–4.53), and the fixed curve does not follow it.
- **Very near the wall ($y^+\lt 5$).** The PySR expression is quadratic, not cubic, at the wall. For dissipation there, the M16 benchmark is better.

## Out of scope

- **Outer-wake region** — the closure is not an outer-wake model.
- **Separated flow**, rough walls, compressible flow — not demonstrated.
- **Coupled RANS performance** — the paper's validation is a priori, using DNS production\  it does not demonstrate behaviour inside a coupled RANS solver.

See also: [[The Closure]] · [[FAQ]]
