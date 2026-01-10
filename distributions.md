# Distribution Properties

The table below summarizes key characteristics for each log-return distribution
implemented in this project.

| Distribution | # Params | Symmetric? | Skew Control | Kurtosis / Tails | MGF Domain | Notes |
|--------------|---------:|------------|--------------|------------------|------------|-------|
| Normal | 2 (μ, σ) | Yes | None | Fixed 3 (light tails) | Entire ℝ | Baseline Gaussian |
| Logistic | 2 (μ, scale) | Yes | None | Fixed 4.2 (sub-exponential) | |u| < 1/scale | Fast-decaying, heavier than normal |
| Laplace | 2 (μ, scale) | Yes | None | Fixed 6 (double-exponential) | |u| < 1/scale | Sharp peak, heavy tails |
| Hyperbolic secant | 2 (μ, scale) | Yes | None | Fixed 5 (sech tails) | |u| < π/(2 scale) | Sech-shaped tails |
| Champernowne | 3 (μ, scale, d) | Yes | None | Kurtosis varies with d (heavy tails for d<0) | Finite for |u| < 1/scale | Requires numerical normalization |
| GED | 3 (μ, scale, p) | Yes | None | Kurtosis from Laplace (p=1) to normal (p=2) | Exists for |u| < scale^{-p/(p-1)} | Controls peak/tail weight |
| Johnson SU | 4 (a, b, loc, scale) | No | 1 skew (a) | Wide range incl. heavy tails | Entire ℝ (via normal transform) | Flexible 4-parameter family |
| Tukey lambda | 3 (loc, scale, λ) | Yes | None | Tail varies; finite moments depend on λ | Finite support when λ>0 | Support may miss strike grid |
| Hyperbolic | 4 (α, β, δ, μ) | No | β | Heavy but finite tails | Limited by α−|β| | Lévy hyperbolic law |
| Generalized hyperbolic | 5 (λ, α, β, δ, μ) | No | β | Controls both skew/tails widely | Limited by α−|β| | Includes NIG, hyperbolic |
| Variance gamma | 4 (μ, θ, σ, ν) | No | θ | Infinite kurtosis, semi-heavy tails | |u| < 1/(σ^2 ν + θ ν u) | Lévy subordinator model |
| Normal-inverse Gaussian | 4 (α, β, δ, μ) | No | β | Infinite kurtosis, semi-heavy tails | α>|β| | Closed-form pdf/cdf |
| CGMY | 6 (C, G, M, Y, scale, μ) | No | G vs M | Tempered power-law tails (Y) | |u| < min(G, M) | Tempered stable |
| NEF-GHS | 4 (μ, scale, κ, θ) | No | θ | Heavy, log-sech-like tails | |θ| < 1 | Natural exponential family |
| GSH | 3 (μ, scale, t) | Yes | None | Tails controlled by t | Finite for |u| < π/(2 scale) | Generalized secant hyperbolic |
| SGSH | 4 (μ, scale, t, skew) | No | skew | Same as GSH | Finite for |u| < π/(2 scale) | Skewed GSH |
| Skew normal | 3 (shape, loc, scale) | No | shape | Kurtosis near 3 | Entire ℝ | Slight skew capability |
| Skew-t (Jones–Faddy) | 4 (a, b, loc, scale) | No | (a−b) | Heavy tails (df control) | Exists for a,b>0 | Skewed Student-t |
| Asymmetric Laplace | 3 (κ, loc, scale) | No | κ | Heavy exponential tails | |u| < 1/scale | Different decay rates |
| Noncentral t | 3 (df, nc, scale) | No | nc | Heavy algebraic tails | Requires df>2 for variance | Student-t with location shift |
