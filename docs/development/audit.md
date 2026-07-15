# Code Audit

The purpose of these audits is to ensure that every implemented module satisfies the design principles of NuSpec before new functionality is added.

The objective is not only to detect implementation issues, but also to guarantee that every module follows a consistent architecture, exposes a clean public API, and remains maintainable as the library evolves.

---

# Audit Status

| Module | Status |
|--------|--------|
| Reading | ✅ Reviewed |
| Fitting | ⏳ Pending |
| Calibration | ⏳ Pending |
| Visualization | ⏳ Pending |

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

This design allows new acquisition formats to be incorporated without changing the public interface.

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

This convention follows the scientific Python ecosystem and improves long-term maintainability.

**Status:** ✅ Adopted

---

### Spectrum

A `Spectrum` represents a single experimental measurement.

Only the following attributes are considered mandatory:

- `channels`
- `counts`

All remaining attributes represent optional experimental metadata describing the acquisition conditions.

The `Spectrum` object currently stores metadata such as:

- source
- detector
- detector model
- serial number
- distance
- high voltage
- gain
- peaking time (`tp`)
- flat top width (`ftw`)
- acquisition times
- acquisition metadata
- original filename

Additional metadata may be incorporated in future releases without affecting the existing API.

**Status:** ✅ Adopted

---

### Experimental Metadata

Experimental metadata encoded in filenames is considered the authoritative source of information.

The acquisition file metadata is preserved for completeness, but whenever the same information exists in both sources, the filename takes precedence because it reflects the parameters intentionally chosen by the experimenter.

Future versions may optionally report inconsistencies between both metadata sources.

**Status:** ✅ Adopted

---

### Filename Convention

NuSpec adopts a standardized filename convention for experimental measurements.

The parser reconstructs experimental metadata directly from filenames instead of requiring users to provide metadata manually.

Optional acquisition parameters (such as gain, peaking time or flat top width) are parsed only when present.

Missing optional fields never prevent a spectrum from being imported.

This approach allows the filename convention to evolve over time while preserving backward compatibility.

**Status:** ✅ Adopted

---

### Traceability

Every `Spectrum` stores the original acquisition file path.

This preserves data provenance and facilitates reproducibility, debugging, and future validation.

**Status:** ✅ Adopted

---

### Collections of Spectra

`catalog()` returns a standard Python `list` of `Spectrum` objects.

At the current stage of development this is considered sufficient for detector characterization workflows and allows users to leverage Python's native tools such as list comprehensions, `sorted()`, `filter()`, and `next()`.

Introducing a dedicated `Catalog` class has intentionally been postponed until a concrete need arises.

**Status:** ✅ Adopted

---

## Pending Improvements

The following items were identified during the audit but intentionally postponed.

### Filename parser

The parser currently populates an existing `Spectrum` object.

Alternative designs may eventually be explored if filename metadata becomes substantially more complex.

The current implementation remains simple, readable, and fully compatible with the existing architecture.

**Priority:** Low

---

### Metadata representation

The complete acquisition header is currently stored as a generic dictionary.

If metadata handling becomes significantly more sophisticated, a dedicated metadata class may eventually replace this dictionary.

**Priority:** Low

---

### Automatic metadata validation

Future versions may compare metadata reconstructed from filenames with metadata stored inside acquisition files and issue warnings when inconsistencies are detected.

No automatic validation is currently performed.

**Priority:** Medium

---

### Recursive directory loading

`catalog()` currently scans only the specified directory.

Recursive traversal of nested experimental folders may be incorporated in a future release.

**Priority:** Low

---

### File filtering

Future versions may allow filtering files directly from `catalog()`.

Possible filters include:

- file extension
- filename pattern
- glob expressions
- recursive search

**Priority:** Low

---

### Progress reporting

Loading large collections of spectra could optionally display a progress bar.

This functionality is currently unnecessary for typical detector characterization campaigns.

**Priority:** Low

---

### Extensible filename metadata

The current parser already supports optional metadata fields.

Future experimental parameters may be incorporated without redesigning the architecture, including:

- shaping amplifier
- temperature
- detector position
- source angle
- collimator
- filter
- operator
- experimental campaign

**Priority:** Low

---

## Conclusion

No architectural changes are required before continuing the development of NuSpec.

The reading module now provides a clean, coherent, and extensible foundation for importing experimental measurements while maintaining a minimal public API. Its architecture cleanly separates file parsing, filename interpretation, and collection management, making it well prepared for future acquisition formats and increasingly rich experimental metadata.