# Processing

## Purpose

The processing module is responsible for applying deterministic transformations to experimental spectra before quantitative analysis.

Its primary objective is to operate on `Spectrum` objects while preserving the experimental context reconstructed by the reading module. Processing operations modify the spectral data themselves (e.g. counts), but never alter the physical meaning of the measurement or perform any scientific interpretation.

By isolating spectrum manipulation into a dedicated module, subsequent analysis stages—such as peak fitting, calibration, detector characterization, or visualization—operate on spectra that have already undergone any required preprocessing.

The processing module performs no numerical optimization, parameter estimation, detector characterization, or plotting. Its sole responsibility is to transform experimental spectra into new, analysis-ready `Spectrum` objects.

---

## Responsibilities

The processing module is responsible for:

- Applying deterministic transformations to spectra.
- Returning new `Spectrum` objects while preserving the originals.
- Preserving all experimental metadata during processing.
- Performing physically meaningful preprocessing operations.
- Providing reusable preprocessing routines independent of subsequent analysis.

---

## Non-Responsibilities

The processing module is not responsible for:

- Reading acquisition files.
- Peak fitting.
- Energy calibration.
- Detector characterization.
- Scientific visualization.
- Statistical interpretation of experimental results.

---

## Module Structure

The processing module is organized into independent processing routines, each responsible for a single transformation applied to a `Spectrum`.

Current implementation consists of one module.

### `background.py`

Implements background subtraction routines.

The module subtracts an experimentally acquired background spectrum from an experimental measurement while preserving all associated metadata.

Background spectra may optionally be scaled before subtraction, either automatically using the acquisition live times or by a user-specified scaling factor.

The subtraction never modifies the original spectrum. Instead, a new `Spectrum` object is returned, ensuring reproducibility throughout the analysis workflow.

---

## Data Flow

Processing operations always receive one or more `Spectrum` objects as input and return a new processed `Spectrum`.

The typical workflow is

```text
Experimental Spectrum      Background Spectrum
          │                         │
          └──────────────┬──────────┘
                         │
                         ▼
              Processing routine
                         │
                         ▼
            Processed Spectrum
```

This design allows preprocessing operations to be chained naturally without modifying the original experimental measurements.

---

## Public API

### Background subtraction

```python
from nuspec.processing import subtract_background

corrected = subtract_background(
    spectrum,
    background,
)
```

The background spectrum is automatically scaled using the ratio of live acquisition times whenever available.

Alternatively, a custom scaling factor may be supplied.

```python
corrected = subtract_background(
    spectrum,
    background,
    background_scale=0.75,
)
```

Both input spectra remain unchanged.

---

## Design Philosophy

The processing module follows the same architectural principles adopted throughout NuSpec.

Every processing routine performs one well-defined operation and returns a new `Spectrum` object rather than modifying existing data in place.

This immutable workflow improves reproducibility, simplifies debugging, and allows different preprocessing strategies to be compared without repeatedly importing the original acquisition files.

Processing routines operate exclusively on the spectral data while preserving all experimental metadata reconstructed by the reading module.

By separating preprocessing from scientific analysis, subsequent modules remain independent of how spectra were prepared.

---

## Future Extensions

The current architecture has been intentionally designed to accommodate additional preprocessing operations without changing the public interface.

Planned extensions include:

- Spectrum addition and subtraction.
- Live-time normalization.
- Dead-time correction.
- Rebinning.
- Energy window extraction.
- Baseline correction.
- Statistical smoothing filters.
- Digital filtering.
- Count-rate normalization.
- Propagation of statistical uncertainties through processing operations.

These features can be incorporated while preserving the existing public API, ensuring backward compatibility for user code.