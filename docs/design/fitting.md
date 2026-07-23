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

The fitting module currently exposes two public functions.

### Fit a single peak

```python
from nuspec.fitting import fit

result = fit(spec, x1=120, x2=180)
```

### Fit multiple peaks simultaneously

```python
from nuspec.fitting import multifit

result = multifit(
    spec,
    x1=720,
    x2=960,
    mus=[790, 890]
)
```

In both cases, the returned object contains the complete information associated with the fit, including fitted peaks, covariance matrix, fitted curves, uncertainties, and goodness-of-fit statistics.

### `multifit` Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `spec` | `Spectrum` | Spectrum object to fit |
| `x1` | `int` | Left boundary of fitting interval |
| `x2` | `int` | Right boundary of fitting interval |
| `mus` | `list[float]`, optional | Initial centroid estimates. If `None`, peaks are detected automatically |
| `n_peaks` | `int`, optional | Maximum number of peaks to fit (only used if `mus` is `None`) |

---

## Analytical Models

The module currently supports two analytical models.

### Single Gaussian with Linear Background

Used by `fit()`:

```
y(x) = b0 + b1*(x - mean) + A*exp(-0.5*((x - mu)/sigma)^2)
```

### Multiple Gaussians with Shared Linear Background

Used by `multifit()`:

```
y(x) = b0 + b1*(x - mean) + sum_i A_i*exp(-0.5*((x - mu_i)/sigma_i)^2)
```

Parameters are provided in the format:

```
mu1, sigma1, A1, mu2, sigma2, A2, ..., b0, b1
```

The background uses the same centered formulation in both models:

```
b0 + b1*(x - mean(x_fit))
```

This ensures consistency between single and multiple peak fitting.

---

## Models Implementation

### `gaussian_linear_background()`

```python
def gaussian_linear_background(x, mu, sigma, amplitude, b0, b1):
    return b0 + b1*(x - mu) + amplitude * np.exp(-0.5*((x - mu)/sigma)**2)
```

### `multi_gaussian_linear_background()`

```python
def multi_gaussian_linear_background(x, *params):
    b0, b1 = params[-2], params[-1]
    y = b0 + b1*(x - mean(x))
    for i in range(n_peaks):
        mu = params[3*i]
        sigma = params[3*i+1]
        amplitude = params[3*i+2]
        y += amplitude * np.exp(-0.5*((x - mu)/sigma)**2)
    return y
```

---

## Result Object: `FitResult`

Both `fit()` and `multifit()` return a `FitResult` object with the following attributes:

| Attribute | Type | Description |
|-----------|------|-------------|
| `spec` | `Spectrum` | Original spectrum |
| `peaks` | `list[Peak]` | List of fitted peaks |
| `b0`, `b1` | `float` | Background parameters |
| `s_b0`, `s_b1` | `float` | Background uncertainties |
| `chi2` | `float` | Chi-squared statistic |
| `reduced_chi2` | `float` | Reduced chi-squared |
| `ndof` | `int` | Number of degrees of freedom |
| `covariance` | `np.ndarray` | Covariance matrix |
| `x_fit`, `y_fit` | `np.ndarray` | Data used in fit |
| `x1`, `x2` | `float` | Fitting interval |
| `x_model` | `np.ndarray` | Model x-axis |
| `y_model` | `np.ndarray` | Full model (background + peaks) |
| `background` | `np.ndarray` | Background component |
| `components` | `list[np.ndarray]` | Individual Gaussian components |

### Peak Object

Each `Peak` in `peaks` contains:

| Attribute | Description |
|-----------|-------------|
| `mu` | Centroid |
| `sigma` | Standard deviation |
| `amplitude` | Peak amplitude |
| `s_mu`, `s_sigma`, `s_amplitude` | Uncertainties |
| `fwhm` | Full Width at Half Maximum |
| `s_fwhm` | FWHM uncertainty |
| `area` | Peak area (integral) |
| `s_area` | Area uncertainty |

---

## Design Philosophy

The fitting module separates numerical optimization from analytical models and result storage.

This separation makes it possible to introduce new fitting algorithms or analytical models without modifying the remaining components of the library.

The module deliberately requires the fitting interval to be provided by the user.

Automatic peak detection is considered a separate problem and is intentionally outside the scope of the current implementation.

---

## Future Extensions

The current architecture allows future developments such as:

- Simultaneous fitting of multiple peaks (already implemented).
- Additional analytical models (e.g., skewed Gaussians, step functions).
- Detector response functions.
- Constrained optimization.
- Robust fitting methods.
- Automatic initial parameter estimation.
- Automatic peak detection.
- Alternative optimization algorithms.
- Bounds for physically reasonable parameters.
- Energy calibration integration.

These extensions can be incorporated while preserving the existing public API.