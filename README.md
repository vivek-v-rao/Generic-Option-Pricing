# Non-Normal Option Pricing Playground

`xnonnormal_option_prices.py` is a self-contained comparison harness that
computes European option prices, Black–Scholes implied volatilities, and
distribution moments when the terminal **log-price** follows many different
parametric families rather than the usual normal law. It also includes
`xfit_distributions.py` plus `fit_distributions.py`, which can simulate data
and fit the same distribution families via SciPy or custom MLE routines.

## Highlights

- **Distribution catalog**: normal, logistic, Laplace, hyperbolic secant,
  Champernowne, generalized error (GED), Johnson SU, Tukey lambda, hyperbolic,
  generalized hyperbolic (GH), variance gamma (VG), NIG, CGMY, NEF–GHS,
  generalized/secant hyperbolic (GSH/SGSH), skew-t, skew normal, asymmetric
  Laplace, plus others added over time.
- **Option pricing**: numeric integration of payoffs under the specified
  log-return density with consistent risk-neutral drifts and variance matching.
- **Implied vols**: converts the resulting call (or put/straddle via parity)
  back to a Black–Scholes implied volatility using `scipy.optimize.brentq`.
- **Diagnostics**: tables of prices, implied vols, log-return and terminal-price
  moments, implied-vol smoothness metrics, plus optional plots saved to PNG.
- **Data fitting**: `xfit_distributions.py` simulates a Gaussian mixture,
  fits a list of candidate densities (SciPy + custom fits like CGMY, GSH, SGSH,
  NEF–GHS, VG), records fit statistics to CSV, and optionally plots true vs.
  fitted densities.

## Requirements

- Python 3.11+
- `numpy`, `pandas`, `scipy`, `matplotlib` (for plotting)

Install dependencies with:

```bash
python -m pip install -r requirements.txt
```

*(Create `requirements.txt` if needed; current scripts only rely on NumPy,
Pandas, SciPy, and Matplotlib.)*

## Running the option-comparison script

```bash
python xnonnormal_option_prices.py
```

Key settings live near the top of the file:

- `s0`, `r`, `q`, `t`, `sigma`: original underlying parameters.
- `requested`: list of distribution families to include (e.g.,
  `["normal", "vg", "gh"]`).
- Distribution-specific parameter lists (`vg_thetas`, `gh_shapes`, etc.) control
  which variants are priced.
- `PLOT_*` and CSV constants control whether prices/vols are printed, plotted,
  or saved.

The script prints:

1. A price table by strike and distribution.
2. An implied-volatility table.
3. Log-return and terminal-price moment tables.
4. Optional warnings for distributions that could not be calibrated.

If `PLOT_*` filenames are set, density/volatility curves are saved instead of
shown. Implied-vol statistics (mean/std/min/max + curvature energy) are also
written to CSV for further analysis.

## Running the fitting workflow

```bash
python xfit_distributions.py
```

That script:

1. Simulates mixture data.
2. Fits each distribution listed in `candidates`.
3. Logs fit quality (log-likelihood, KS stats, parameters, fit time).
4. Writes a `fit_summary.csv` table with parameter names, density moments,
   number of fitted parameters, and timing.
5. Saves an optional density overlay plot (`fit_densities.png` by default).

You can adjust `nobs`, mixture components, or the `candidates` list to explore
different fitting combinations (e.g., include `"skew_normal"` to fit
`scipy.stats.skewnorm`).

## Custom distributions and extensions

- Custom MLE routines in `fit_distributions.py` are registered via the
  `CUSTOM_FITTERS` dictionary; add new entries there to extend `xfit_distributions.py`.
- New option-pricing densities require:
  1. Implementing pdf/MGF/tail helpers inside `distributions.py`.
  2. Adding their pricing logic to `option_pricing.py`.
  3. Registering them in `xnonnormal_option_prices.py`’s `requested` builder.

## License & status

This is an exploratory research tool rather than production code. Numerical
integration tolerances, parameter grids, and plotting defaults are tuned for
robustness but can be slow for very heavy-tailed densities—feel free to adjust
`quad_limit`, strike grids, or distribution lists as needed.

Contributions and suggestions for additional distributions or calibration
methods are welcome.
