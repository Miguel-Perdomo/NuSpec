# Code Audit

The purpose of these audits is to ensure that every implemented module satisfies the design principles of NuSpec before new functionality is added.

The objective is not only to detect implementation issues, but also to guarantee that every module follows a consistent architecture, exposes a clean public API, and remains maintainable as the library evolves.

---

# Audit Status

| Module | Status |
|----------|--------|
| Reading | ✅ Reviewed |
| Fitting | ✅ Reviewed |
| Calibration | ✅ Reviewed |
| Visualization | ✅ Reviewed |
| Processing | 🟡 In Progress |

---

# Reading Module

**Audit date:** July 2026

## Overall Assessment

The reading module has a single, well-defined responsibility: importing experimental measurements and constructing `Spectrum` objects.

It performs no numerical analysis, peak fitting, calibration, detector characterization, or visualization. Its sole purpose is to provide a consistent interface between heterogeneous acquisition files and NuSpec's internal data model.

The module architecture is clean, modular, and sufficiently extensible to accommodate additional acquisition formats and richer experimental metadata without modifying the public API.

---

## Decisions

### Public API

The public interface of the reading module consists of two functions.

```python
from nuspec.reading import read
from nuspec.reading import catalog
```

`read()` imports a single experimental measurement.

`catalog()` imports every supported measurement contained in a directory.

Format-specific readers (such as `_read_mca()`) remain internal implementation details and should not be used directly by users.

**Status:** ✅ Adopted

---

### Language

All source code is written in English.

This includes:

- module names
- function names
- variable names
- class names
- comments
- docstrings
- error messages

**Status:** ✅ Adopted

---

### Spectrum

A `Spectrum` represents a single experimental measurement.

Only `channels` and `counts` are mandatory.

All remaining attributes correspond to optional experimental metadata.

The current implementation stores:

- source
- detector
- detector model
- serial number
- distance
- high voltage
- gain
- peaking time (`tp`)
- flat top width (`ftw`)
- acquisition metadata
- acquisition times
- original filename

**Status:** ✅ Adopted

---

### Experimental Metadata

Filename metadata is considered authoritative whenever duplicate information exists inside the acquisition file.

The acquisition metadata is nevertheless preserved for traceability.

**Status:** ✅ Adopted

---

### Filename Convention

Experimental metadata is reconstructed automatically from filenames.

Optional metadata fields are parsed only when present, preserving backward compatibility as the filename convention evolves.

**Status:** ✅ Adopted

---

### Traceability

Every `Spectrum` stores its original acquisition file path.

**Status:** ✅ Adopted

---

### Collections of Spectra

`catalog()` returns a standard Python list of `Spectrum` objects.

A dedicated catalog class has intentionally been postponed.

**Status:** ✅ Adopted

---

## Pending Improvements

- Dedicated metadata class. *(Low)*
- Automatic metadata validation. *(Medium)*
- Recursive directory loading. *(Low)*
- File filtering. *(Low)*
- Progress reporting. *(Low)*
- Additional filename metadata. *(Low)*

---

# Fitting Module

**Audit date:** July 2026

## Overall Assessment

The fitting module has a single responsibility: estimating analytical model parameters from a selected region of a `Spectrum`.

Its architecture cleanly separates numerical optimization, analytical models, and result containers.

The module is sufficiently modular to support future fitting algorithms and analytical models without changing the public API.

---

## Decisions

### Public API

The public interface currently consists of two functions.

```python
from nuspec.fitting import fit
from nuspec.fitting import multifit
```

`fit()` fits a single Gaussian peak with a linear background.

`multifit()` fits multiple Gaussian peaks simultaneously, sharing a common linear background.

Both functions return a `FitResult` object containing every quantity produced during the optimization.

**Status:** ✅ Adopted

---

### Separation of Responsibilities

The fitting module is divided into three components.

- `fit.py` performs numerical optimization.
- `models.py` defines analytical models.
- `results.py` stores fitting results.

Each module has a single responsibility.

**Status:** ✅ Adopted

---

### Result Representation

Every fit returns a `FitResult`.

A `FitResult` contains:

- original spectrum
- fitted peaks (list of `Peak` objects)
- covariance matrix
- background parameters
- statistical uncertainties
- goodness-of-fit metrics
- fitted curves
- individual Gaussian components
- background component

This representation is independent of the analytical model.

**Status:** ✅ Adopted

---

### Analytical Models

Analytical models contain only mathematical expressions.

They perform no optimization and store no results.

This separation allows new peak models to be introduced independently of the fitting algorithms.

The module currently provides two models:

- `gaussian_linear_background()` for single peaks
- `multi_gaussian_linear_background()` for multiple peaks

**Status:** ✅ Adopted

---

### User-Controlled Fitting

The fitting interval is intentionally selected by the user.

Automatic peak finding is considered a separate problem and is outside the scope of the current implementation.

**Status:** ✅ Adopted

---

## Pending Improvements

- Improved initial parameter estimation in `multifit()`. *(Medium)*
- Bounds for physically reasonable parameters. *(Medium)*
- Automatic sigma estimation from FWHM. *(Medium)*
- Automatic peak detection. *(Low)*
- Additional analytical models (Lorentzian, Voigt). *(Low)*
- Alternative optimizers. *(Low)*

---

# Visualization Module

**Audit date:** July 2026

## Overall Assessment

The visualization module has a single, well-defined responsibility: generating graphical representations of the scientific objects produced throughout NuSpec.

It performs no numerical calculations, modifies no scientific data, and remains completely independent of the reading, fitting, and calibration modules.

The architecture cleanly separates visualization routines according to the type of object being displayed, providing a simple and extensible interface for producing publication-quality figures.

---

## Decisions

### Public API

The visualization module exposes four independent components.

```python
from nuspec.visualization.styles import paper_style

from nuspec.visualization.spectra import plot

from nuspec.visualization.fits import plot

from nuspec.visualization.comparison import (
    overlay,
    side_by_side,
    stacked,
)
```

Each component is responsible for visualizing a specific scientific object or providing common plotting utilities.

**Status:** ✅ Adopted

---

### Separation of Responsibilities

The visualization module performs no scientific computations.

Plotting functions never:

- read acquisition files;
- perform fitting;
- compute calibrations;
- modify scientific objects.

They simply render existing objects.

**Status:** ✅ Adopted

---

### Object-Oriented Visualization

Visualization functions operate directly on NuSpec objects.

The current implementation supports:

- `Spectrum`
- `FitResult`

Additional scientific objects may introduce their own visualization modules while preserving the same design philosophy.

**Status:** ✅ Adopted

---

### Uniform Plotting Interface

Different visualization modules expose functions with identical names whenever possible.

For example,

```python
plot(spec)

plot(result)
```

The imported module determines how each object is visualized.

This provides a simple, consistent, and predictable public API.

**Status:** ✅ Adopted

---

### Common Plotting Style

A single plotting style is shared across the entire library through `paper_style()`.

This guarantees visual consistency among spectra, fitting results, and future visualization modules.

**Status:** ✅ Adopted

---

### Fit Visualization

`fits.plot()` accepts results from both `fit()` and `multifit()` without requiring changes to the calling code.

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `result` | `FitResult` | Required | Fitting result to display |
| `xlim` | `tuple` | `None` | Limits for the x-axis |
| `ylim` | `tuple` | `None` | Limits for the y-axis |
| `components` | `bool` | `False` | If `True`, displays individual Gaussian components |
| `background` | `bool` | `False` | If `True`, displays the linear background |

When `components=True`, each individual Gaussian component is displayed as a separate curve, summed over the background.

When `background=True`, the linear background is reconstructed using stored `b0` and `b1` parameters over the entire visible x-range.

**Status:** ✅ Adopted

---

## Pending Improvements

- Calibration plots. *(Medium)*
- Residual visualization. *(Medium)*
- Interactive figures. *(Low)*
- Figure export utilities. *(Low)*
- Additional visualization themes. *(Low)*

---

# Calibration Module

**Audit date:** July 2026

## Overall Assessment

The calibration module has a single responsibility: determining the relationship between detector channel and physical energy.

Its architecture clearly separates numerical optimization, analytical calibration models, reference data, and result containers.

The current implementation supports linear energy calibration and provides a stable foundation for more sophisticated calibration models without requiring changes to the public API.

---

## Decisions

### Public API

The public interface currently consists of two objects.

```python
from nuspec.calibration import calibrate
from nuspec.calibration import REFERENCE_ENERGIES
```

`calibrate()` performs the numerical optimization and returns a `CalibrationResult`.

`REFERENCE_ENERGIES` provides a curated collection of commonly used gamma-ray reference energies.

**Status:** ✅ Adopted

---

### Separation of Responsibilities

The module is divided into four components.

- `calibrate.py` performs numerical optimization.
- `models.py` defines analytical calibration models.
- `reference_energies.py` stores bibliographic reference energies.
- `results.py` stores calibration results and provides conversion utilities.

Each file has a single, well-defined responsibility.

**Status:** ✅ Adopted

---

### Result Representation

Every calibration returns a `CalibrationResult`.

The result stores:

- calibration coefficients
- parameter uncertainties
- covariance matrix
- calibration points
- fitted calibration curve

It also provides methods for converting:

- channel → energy
- energy → channel
- channel widths → energy widths
- energy widths → channel widths

A calibration can also be applied to a `Spectrum`, producing a calibrated copy without modifying the original measurement.

**Status:** ✅ Adopted

---

### Analytical Models

Analytical calibration models are defined independently from the numerical optimization.

They contain only mathematical expressions and perform no fitting or statistical analysis.

This separation allows new calibration models to be introduced without modifying the fitting algorithm.

**Status:** ✅ Adopted

---

### Reference Energies

Reference gamma-ray energies are stored separately from the calibration algorithm.

The calibration module never attempts to identify peaks automatically.

Selecting the appropriate calibration lines is always the user's responsibility.

This design keeps numerical optimization independent from experimental interpretation.

**Status:** ✅ Adopted

---

## Pending Improvements

- Weighted calibration. *(Medium)*
- Additional calibration models (polynomial, spline). *(Medium)*
- Automatic calibration. *(Low)*
- Calibration persistence. *(Low)*

---

# Processing Module

**Audit date:** July 2026

## Overall Assessment

The processing module handles deterministic preprocessing operations on `Spectrum` objects.

Its primary responsibility is to provide operations that transform spectra without modifying the original objects.

The module performs no fitting, calibration, or characterization. It operates exclusively on the numerical data contained in `Spectrum` objects, preserving all experimental metadata throughout the transformation.

---

## Decisions

### Public API

The public interface currently consists of:

```python
from nuspec.processing import subtract_background
```

`subtract_background()` removes a previously acquired background spectrum from an experimental measurement.

```python
result = subtract_background(spec, background, scale=1.0)
```

If `scale` is not provided, the function scales the background using the ratio of acquisition live times.

**Status:** ✅ Adopted

---

### Immutable Transformations

Processing operations never modify the original `Spectrum`.

Every transformation returns a new `Spectrum` object containing the transformed counts and all original metadata.

**Status:** ✅ Adopted

---

### Metadata Preservation

All experimental metadata from the original spectrum is preserved during processing.

The original filename is retained, and the transformed spectrum contains the same metadata attributes as the source spectrum.

**Status:** ✅ Adopted

---

### Uncertainty Propagation

Uncertainty propagation is not yet implemented.

Current operations assume Poisson statistics for the processed result.

**Status:** 🟡 Pending

---

## Pending Improvements

- Uncertainty propagation during subtraction. *(High)*
- Spectrum arithmetic utilities (addition, subtraction, scaling). *(Medium)*
- Rebinning routines. *(Medium)*
- Live-time normalization. *(Medium)*
- Dead-time correction. *(Low)*
- Baseline correction. *(Low)*
- Unit tests. *(Medium)*
- User documentation examples. *(Medium)*
- Additional preprocessing operations. *(Low)*

---

## Conclusion

The calibration module provides a clean and extensible foundation for energy calibration in NuSpec.

Its architecture cleanly separates numerical optimization, analytical models, reference data, and calibration results, allowing future calibration methods to be incorporated while maintaining a stable and intuitive public API.

The processing module is under active development, with background subtraction already implemented and uncertainty propagation planned as the next priority.