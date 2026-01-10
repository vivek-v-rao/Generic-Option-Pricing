# Distribution Properties

The table below summarizes key characteristics for each log-return distribution
implemented in this project.

| Distribution | # Params | Symmetric? | Skew Control | Kurtosis / Tails |
|--------------|---------:|------------|--------------|------------------|
| Normal | 2 (μ, σ) | Yes | None | Fixed 3 (light tails) |
| Logistic | 2 (μ, scale) | Yes | None | Fixed 4.2 (sub-exponential) |
| Laplace | 2 (μ, scale) | Yes | None | Fixed 6 (double-exponential) |
| Hyperbolic secant | 2 (μ, scale) | Yes | None | Fixed 5 (sech tails) |
| Champernowne | 3 (μ, scale, d) | Yes | None | Kurtosis varies with d (heavy tails for d<0) |
| GED | 3 (μ, scale, p) | Yes | None | Kurtosis from Laplace (p=1) to normal (p=2) |
| Johnson SU | 4 (a, b, loc, scale) | No | 1 skew (a) | Wide range incl. heavy tails |
| Tukey lambda | 3 (loc, scale, λ) | Yes | None | Tail varies; finite moments depend on λ |
| Hyperbolic | 4 (α, β, δ, μ) | No | β | Heavy but finite tails |
| Generalized hyperbolic | 5 (λ, α, β, δ, μ) | No | β | Controls both skew/tails widely |
| Variance gamma | 4 (μ, θ, σ, ν) | No | θ | Potentially infinite kurtosis (depends on ν) |
| Normal-inverse Gaussian | 4 (α, β, δ, μ) | No | β | Potentially infinite kurtosis (depends on α,β) |
| CGMY | 6 (C, G, M, Y, scale, μ) | No | G vs M | Tempered power-law tails (moments exist when Y < order) |
| NEF-GHS | 4 (μ, scale, κ, θ) | No | θ | Heavy, log-sech-like tails |
| GSH | 3 (μ, scale, t) | Yes | None | Tails controlled by t |
| SGSH | 4 (μ, scale, t, skew) | No | skew | Same as GSH |
| Skew normal | 3 (shape, loc, scale) | No | shape | Kurtosis near 3 |
| Skew-t (Jones–Faddy) | 4 (a, b, loc, scale) | No | (a−b) | Heavy tails; κ depends on a,b |
| Asymmetric Laplace | 3 (κ, loc, scale) | No | κ | Heavy exponential tails |
| Noncentral t | 3 (df, nc, scale) | No | nc | Heavy algebraic tails (finite moments when df permits) |
