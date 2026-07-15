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

The visualization module exposes four public modules.

### Plotting a spectrum

```python
from nuspec.visualization.spectra import plot

plot(spec)
```

---

### Plotting a fitting result

```python
from nuspec.visualization.fits import plot

plot(result)
```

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

## Design Philosophy

Visualization is intentionally separated from every numerical component of NuSpec.

Plotting functions receive already computed scientific objects and never invoke fitting algorithms, calibration routines or file readers.

This separation guarantees that visualization remains lightweight, reusable and independent of the scientific computations performed by the library.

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

These features can be incorporated without affecting the existing plotting interface.