# Fitting

## Purpose

The fitting module is responsible for estimating the parameters of spectral peaks from experimental measurements.

Its primary objective is to fit analytical models to selected regions of a `Spectrum` and return the estimated parameters together with their statistical uncertainties and goodness-of-fit metrics.

The module operates exclusively on `Spectrum` objects produced by the reading module and remains completely independent of acquisition file formats and experimental metadata.

The fitting module performs no detector calibration, detector characterization, visualization, or file input/output. Its sole responsibility is parameter estimation.

---

## Responsibilities

The fitting module is responsible for:

- Fitting analytical models to experimental spectra.
- Estimating model parameters.
- Computing parameter uncertainties.
- Computing goodness-of-fit statistics.
- Returning standardized fit results.

---

## Non-Responsibilities

The fitting module is not responsible for:

- Reading acquisition files.
- Energy calibration.
- Detector characterization.
- Scientific visualization.
- Automatic peak finding.
- Data preprocessing.

---

## Module Structure

The fitting module is organized into independent components.

### `fit.py`

Implements the fitting algorithms.

Its responsibility is to perform numerical optimization and construct a `FitResult` object.

---

### `models.py`

Defines the analytical functions used during fitting.

These functions contain only mathematical expressions and perform no optimization.

---

### `results.py`

Defines the data structures used to store fitting results.

These classes contain no numerical algorithms and serve only as containers for fitted parameters and statistical information.

---

## Data Flow

The fitting workflow follows the sequence below.

1. A `Spectrum` object is provided.
2. The user selects the fitting interval.
3. Initial parameter estimates are computed.
4. The analytical model is optimized.
5. Statistical quantities are computed.
6. A `FitResult` object is returned.

```
Spectrum
    │
    ▼
Interval selection
    │
    ▼
Initial parameter estimation
    │
    ▼
Model optimization
    │
    ▼
Statistical analysis
    │
    ▼
FitResult
```

---

## Public API

The fitting module currently exposes a single public function.

### Fit a peak

```python
from nuspec.fitting import fit

result = fit(spec, x1=120, x2=180)
```

The returned object contains the complete information associated with the fit, including fitted peaks, covariance matrix, fitted curves, uncertainties, and goodness-of-fit statistics.

---

## Design Philosophy

The fitting module separates numerical optimization from analytical models and result storage.

This separation makes it possible to introduce new fitting algorithms or analytical models without modifying the remaining components of the library.

The module deliberately requires the fitting interval to be provided by the user.

Automatic peak detection is considered a separate problem and is intentionally outside the scope of the current implementation.

---

## Future Extensions

The current architecture allows future developments such as:

- Simultaneous fitting of multiple peaks.
- Additional analytical models.
- Detector response functions.
- Constrained optimization.
- Robust fitting methods.
- Automatic initial parameter estimation.
- Automatic peak detection.
- Alternative optimization algorithms.

These extensions can be incorporated while preserving the existing public API.