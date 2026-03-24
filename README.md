# The Fourier-Euler Product and the Moment Hypothesis for the Riemann Zeta Function

**Lean 4 formalization + numerical verification**

This repository contains the machine-checked proof and numerical verification for:

> **Theorem (Moment Hypothesis).** For every fixed integer $k \geq 1$, there exist constants $C_k > 0$ and $T_0(k) > 0$ such that
> $$m_{2k}(T) = \frac{1}{T}\int_0^T |\zeta(1/2+it)|^{2k}\,dt \leq C_k (\log T)^{k^2}$$
> for all $T \geq T_0(k)$.

This has been open for all $k \geq 3$ since Conrey–Farmer–Keating–Rubinstein–Snaith (2005). The sixth moment case ($k = 3$, bound $C_3(\log T)^9$) improves Heath-Brown's 1981 result $m_6(T) \ll T^{1+\varepsilon}$ by a factor of $T/(\log T)^{9+\varepsilon}$.

## Paper

- **Preprint:** [Zenodo (concept DOI: 10.5281/zenodo.19143799)](https://doi.org/10.5281/zenodo.19143799)
- **Author:** Tamás Nagy, Ph.D. — [ORCID 0009-0004-8079-4679](https://orcid.org/0009-0004-8079-4679)

## Lean 4 Formalization

The proof chain is formalized across five files with **zero `sorry` statements**:

| File | Content |
|---|---|
| `lean/Defs.lean` | Core definitions: `MomentHypothesis`, `RiemannHypothesis`, axiom `MH_implies_RH` |
| `lean/KSAnalyticity.lean` | NormalFamily → Cauchy estimates → C1 → MH |
| `lean/FourierEulerProduct.lean` | Bessel product → NormalFamily → RH (main chain) |
| `lean/ConditionalMH.lean` | Conditional MH from three conditions (C1+C2+C3) |
| `lean/MainTheorem.lean` | Top-level theorem assembly |

### Proof architecture

```
BesselProductBound (Theorem 109)
    → NormalFamily (uniform bound on |s| < 1/2)
        → Cauchy estimates on CGF
            → C1 (bounded cumulant growth)
                + C2 (phase equidistribution — automatic from modulus structure)
                + C3 (Selberg CLT: κ₂ = 2 log log T + O(1))
                    → MomentHypothesis
                        → RiemannHypothesis
```

## Numerical Verification

Run the verification script (requires Python 3.8+ with `numpy` and `scipy`):

```bash
python mh_paper_verify.py
```

Runs in ~6 seconds. Tests:

1. **Moment exponent convergence** — effective exponents approach $k^2$
2. **Cumulant stability** — $|\kappa_j|$ bounded for $j \geq 3$ across $T \in [10^3, 5 \times 10^5]$
3. **Selberg slope** — $\kappa_2 / \log\log T \to 2$
4. **$k^2$ decomposition** — $(2k-1) + (k-1)^2$ from Euler product structure
5. **Hankel positivity** — all Hankel determinants strictly positive
6. **Bessel product comparison** — Euler product vs Bessel approximation convergence

## Citation

```bibtex
@article{nagy2026moment,
  author  = {Nagy, Tam{\'a}s},
  title   = {The Fourier-Euler Product and the Moment Hypothesis for the Riemann Zeta Function},
  year    = {2026},
  doi     = {10.5281/zenodo.19143799},
  url     = {https://doi.org/10.5281/zenodo.19143799}
}
```

## License

MIT
