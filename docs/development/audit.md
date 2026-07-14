# Code Audit

The purpose of these audits is to ensure that every implemented module satisfies the design principles of NuSpec before new functionality is added.

The objective is not only to detect implementation issues, but also to guarantee that every module follows a consistent architecture, exposes a clean public API, and remains maintainable as the library evolves.

---

# Audit Status

| Module | Status |
|----------|--------|
| Reading | ✅ Reviewed |
| Fitting | ⏳ Pending |
| Calibration | ⏳ Pending |
| Visualization | ⏳ Pending |

---

# Reading Module

**Audit date:** July 2026

## Overall Assessment

The reading module has a single, well-defined responsibility: importing experimental measurements and constructing `Spectrum` objects.

The module performs no numerical analysis, peak fitting, calibration, detector characterization, or visualization. Its only purpose is to provide a consistent interface between experimental acquisition files and NuSpec's internal data model.

The overall architecture is considered clean and provides a solid foundation for future extensions.

---

## Decisions

### Public API

The public interface of the reading module consists of two functions:

```python
from nuspec.reading import read
from nuspec.reading import catalog
```

`read()` imports a single experimental measurement.

`catalog()` imports all supported measurements contained in a directory.

Format-specific readers (such as `read_mca()`) are considered implementation details and should not be used directly by users.

This design allows additional acquisition formats to be incorporated without changing the public API.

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

Only the following attributes are considered essential:

- `channels`
- `counts`

All remaining attributes represent optional experimental metadata.

**Status:** ✅ Adopted

---

### Experimental Metadata

Experimental metadata extracted from the filename is considered the authoritative source of information.

The acquisition file metadata is preserved for completeness, but filename metadata takes precedence whenever both sources provide the same information.

Future versions may issue warnings when inconsistencies are detected.

**Status:** ✅ Adopted

---

### Traceability

Every `Spectrum` stores the original acquisition file path.

This preserves data provenance and facilitates reproducibility, debugging and future validation.

**Status:** ✅ Adopted

---

### Collections of Spectra

`catalog()` returns a standard Python `list` of `Spectrum` objects.

At the current stage of development this is considered sufficient for detector characterization workflows and allows users to take advantage of Python's native tools such as list comprehensions, `sorted()`, `filter()`, and `next()`.

Introducing a dedicated `Catalog` class has been intentionally postponed until a concrete need arises.

**Status:** ✅ Adopted

---

## Pending Improvements

The following items were identified during the audit but intentionally postponed.

### Filename parser

The current parser modifies an existing `Spectrum` object.

Although alternative designs may eventually be explored, the present implementation is simple, readable and fully compatible with the current architecture.

**Priority:** Low

---

### Metadata representation

The complete acquisition header is currently stored as a generic dictionary.

If metadata handling becomes substantially more sophisticated, a dedicated metadata class may eventually replace this dictionary.

**Priority:** Low

---

### Recursive directory loading

`catalog()` currently scans only the specified directory.

Recursive traversal of nested experimental folders may be incorporated in a future release.

**Priority:** Low

---

### File filtering

Future versions may allow filtering files by extension or filename pattern directly from `catalog()`.

Examples include:

- file extension
- glob patterns
- recursive search

**Priority:** Low

---

### Progress reporting

Loading very large collections of spectra could optionally display a progress bar.

This functionality is not currently necessary for the typical size of detector characterization campaigns.

**Priority:** Low

---

## Conclusion

No architectural changes are required before continuing the development of NuSpec.

The reading module now provides a clean, consistent and extensible foundation for importing experimental measurements while maintaining a minimal public API aligned with the overall philosophy of the project.
