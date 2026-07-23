# Visualization

## Purpose

The visualization module is responsible for generating graphical representations of the scientific objects produced throughout NuSpec.

Its primary objective is to provide consistent and publication-quality visualizations while remaining completely independent of the numerical algorithms implemented elsewhere in the library.

The module never modifies scientific objects, performs numerical calculations, or recomputes physical quantities. It only translates existing data into graphical representations.

---

## Responsibilities

The visualization module is responsible for:

- Plotting individual spectra.
- Plotting fitting results.
- Comparing multiple scientific objects.
- Providing common plotting styles.

---

## Non-Responsibilities

The visualization module is not responsible for:

- Reading acquisition files.
- Peak fitting.
- Energy calibration.
- Detector characterization.
- Modifying scientific data.

---

## Module Structure

The visualization module is organized into independent components, each responsible for displaying a specific type of scientific object.

### `spectra.py`

Provides visualization utilities for individual `Spectrum` objects.

### `fits.py`

Provides visualization utilities for `FitResult` objects, displaying the fitted model together with the experimental data.

### `comparison.py`

Provides utilities for visually comparing multiple scientific objects through overlayed or multi-panel figures.

### `styles.py`

Defines common plotting styles used throughout NuSpec to ensure consistent figure appearance.

This modular organization allows new visualization utilities to be incorporated without affecting the numerical components of the library.

---

## Data Flow

The visualization workflow consists exclusively of rendering previously computed scientific objects.

1. A scientific object (`Spectrum`, `FitResult`, etc.) is provided.
2. The corresponding plotting function extracts the required information.
3. A Matplotlib figure is generated.
4. No data are modified during the process.

The workflow can be summarized as

```text
Scientific object
        │
        ▼
Visualization function
        │
        ▼
 Matplotlib figure
```

Visualization is therefore completely independent of reading, fitting and calibration.

---

## Public API

The visualization module exposes the following public functions.

### Plotting a spectrum

```python
from nuspec.visualization.spectra import plot

plot(spec)
```

---

### Plotting a fitting result

```python
from nuspec.visualization.fits import plot

plot(result, components=False, background=False)
```

**Parameters:**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `result` | `FitResult` | Required | Fitting result to display |
| `xlim` | `tuple` | `None` | Limits for the x-axis. If `None`, uses the full model range |
| `ylim` | `tuple` | `None` | Limits for the y-axis. If `None`, uses automatic limits |
| `components` | `bool` | `False` | If `True`, displays individual Gaussian components |
| `background` | `bool` | `False` | If `True`, displays the linear background |

When `components=True`, each individual Gaussian component is displayed as a separate curve, summed over the background, so that each curve represents the full contribution of that peak to the total fit.

When `background=True`, the linear background is displayed across the entire visible x-range using the stored `b0` and `b1` parameters, rather than only within the fitting interval.

---

### Comparing multiple spectra

```python
from nuspec.visualization.comparison import overlay
from nuspec.visualization.comparison import side_by_side
from nuspec.visualization.comparison import stacked
```

---

### Applying the default plotting style

```python
from nuspec.visualization.styles import paper_style

paper_style()
```

---

## Fit Visualization Behavior

The `fits.plot()` function accepts results from both `fit()` and `multifit()` without requiring any changes to the calling code.

The function automatically detects whether `result.peaks` contains a single peak or multiple peaks and adjusts the visualization accordingly.

### Single peak

When `result.peaks` contains one peak, the visualization displays:

- The experimental spectrum.
- The full fitted model.
- Optionally, the individual Gaussian component.
- Optionally, the linear background.

### Multiple peaks

When `result.peaks` contains multiple peaks, the visualization displays:

- The experimental spectrum.
- The full fitted model.
- Optionally, each individual Gaussian component (when `components=True`).
- Optionally, the linear background (when `background=True`).

The individual components are generated from the stored `components` attribute of `FitResult`, not recomputed during visualization.

---

## Background Visualization

The background is reconstructed using:

```python
background = result.b0 + result.b1 * (x_visible - np.mean(result.x_fit))
```

This reconstruction is performed over the entire visible x-range defined by `xlim`, not only over the fitting interval.

This ensures that the background line extends across the full plot, providing a consistent visual reference.

---

## Design Philosophy

Visualization is intentionally separated from every numerical component of NuSpec.

Plotting functions receive already computed scientific objects and never invoke fitting algorithms, calibration routines or file readers.

This separation guarantees that visualization remains lightweight, reusable and independent of the scientific computations performed by the library.

All model components, including individual Gaussian contributions and the background, are already computed during fitting and stored in `FitResult`. The visualization module never recalculates or estimates any physical quantity.

---

## Future Extensions

The current architecture was designed to accommodate future visualization capabilities without modifying the existing public API.

Possible future extensions include:

- Calibration plots.
- Residual plots.
- Interactive figures.
- Detector characterization summaries.
- Figure export utilities.
- Multi-detector comparison dashboards.
- Theme customization.
- Energy scale conversion.
- Efficiency curve visualization.
- Resolution curve visualization.

These features can be incorporated without affecting the existing plotting interface.