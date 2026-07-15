# Calibration

The `calibration` module converts detector channel positions into physical energies.

It currently implements linear energy calibration using experimentally identified reference peaks, while maintaining an architecture that can naturally support more sophisticated calibration models in the future.

---

# Module Structure

```text
calibration/
├── calibrate.py
├── models.py
├── reference_energies.py
└── results.py
```

Each file has a single responsibility.

---

# Public API

```python
from nuspec.calibration import calibrate
from nuspec.calibration import REFERENCE_ENERGIES
```

The calibration routine returns a `CalibrationResult` object containing the fitted calibration parameters together with convenience methods for converting between channels and energies.

---

# calibrate.py

Performs the numerical calibration.

Responsibilities include:

- validating user input
- estimating initial parameters
- fitting the calibration model
- computing parameter uncertainties
- constructing the fitted calibration curve
- returning a `CalibrationResult`

The numerical optimization currently relies on `scipy.optimize.curve_fit`.

---

# models.py

Contains analytical calibration models only.

These functions define the mathematical relationship between channel and energy.

They perform no optimization and contain no statistical analysis.

Current model:

- Linear calibration

Future versions may include:

- polynomial calibration
- spline calibration
- detector-specific calibration functions

---

# reference_energies.py

Stores reference gamma-ray energies used during calibration.

This module contains only bibliographic data.

It performs no calculations and does not automatically identify peaks.

Selection of calibration lines is always performed by the user.

---

# results.py

Defines the `CalibrationResult` class.

A calibration result stores:

- fitted coefficients
- parameter uncertainties
- covariance matrix
- experimental calibration points
- fitted calibration curve

It also provides convenience methods for converting between:

- channels ↔ energies
- channel widths ↔ energy widths

Finally, a calibration can be applied to a `Spectrum`, producing a calibrated copy while preserving the original measurement.

---

# Current Calibration Model

The current implementation assumes

\[
E = a_0 + a_1 C
\]

where

- \(C\) is the ADC channel
- \(E\) is the energy (keV)

Only linear calibration is currently implemented.

The architecture intentionally separates analytical models from numerical optimization so that additional calibration models can be incorporated without modifying the public API.

---

# Design Principles

The calibration module follows several architectural principles.

- Single responsibility for every module.
- Numerical optimization separated from analytical models.
- Result objects contain data but perform no optimization.
- Original spectra are never modified in place.
- Calibration is completely independent of visualization.
- Public API remains stable as additional calibration models are introduced.

---

# Future Development

Potential extensions include:

- polynomial calibration
- weighted least-squares fitting
- uncertainty propagation
- automatic calibration using identified peaks
- calibration persistence (save/load)
- detector-specific calibration models