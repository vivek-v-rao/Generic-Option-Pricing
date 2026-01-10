# Distribution Properties

The table below summarizes key characteristics for each log-return distribution
implemented in this project.

| Distribution | # Params | Symmetric? | Skew Control | Kurtosis / Tails | MGF Domain |
|--------------|---------:|------------|--------------|------------------|------------|
| Normal | 2 (μ, σ) | Yes | None | Fixed 3 (light tails) | Entire ℝ |
| Logistic | 2 (μ, scale) | Yes | None | Fixed 4.2 (sub-exponential) | |u| < 1/scale |
| Laplace | 2 (μ, scale) | Yes | None | Fixed 6 (double-exponential) | |u| < 1/scale |
| Hyperbolic secant | 2 (μ, scale) | Yes | None | Fixed 5 (sech tails) | |u| < π/(2 scale) |
| Champernowne | 3 (μ, scale, d) | Yes | None | Kurtosis varies with d (heavy tails for d<0) | Finite for |u| < 1/scale |
| GED | 3 (μ, scale, p) | Yes | None | Kurtosis from Laplace (p=1) to normal (p=2) | Exists for |u| < scale^{-p/(p-1)} |
| Johnson SU | 4 (a, b, loc, scale) | No | 1 skew (a) | Wide range incl. heavy tails | Entire ℝ (via normal transform) |
| Tukey lambda | 3 (loc, scale, λ) | Yes | None | Tail varies; finite moments depend on λ | Finite support when λ>0 |
| Hyperbolic | 4 (α, β, δ, μ) | No | β | Heavy but finite tails | Limited by α−|β| |
| Generalized hyperbolic | 5 (λ, α, β, δ, μ) | No | β | Controls both skew/tails widely | Limited by α−|β| |
| Variance gamma | 4 (μ, θ, σ, ν) | No | θ | Infinite kurtosis, semi-heavy tails | |u| < 1/(σ^2 ν + θ ν u) |
| Normal-inverse Gaussian | 4 (α, β, δ, μ) | No | β | Infinite kurtosis, semi-heavy tails | α>|β| |
| CGMY | 6 (C, G, M, Y, scale, μ) | No | G vs M | Tempered power-law tails (Y) | |u| < min(G, M) |
| NEF-GHS | 4 (μ, scale, κ, θ) | No | θ | Heavy, log-sech-like tails | |θ| < 1 |
| GSH | 3 (μ, scale, t) | Yes | None | Tails controlled by t | Finite for |u| < π/(2 scale) |
| SGSH | 4 (μ, scale, t, skew) | No | skew | Same as GSH | Finite for |u| < π/(2 scale) |
| Skew normal | 3 (shape, loc, scale) | No | shape | Kurtosis near 3 | Entire ℝ |
| Skew-t (Jones–Faddy) | 4 (a, b, loc, scale) | No | (a−b) | Heavy tails (df control) | Exists for a,b>0 |
| Asymmetric Laplace | 3 (κ, loc, scale) | No | κ | Heavy exponential tails | |u| < 1/scale |
| Noncentral t | 3 (df, nc, scale) | No | nc | Heavy algebraic tails | Requires df>2 for variance |
