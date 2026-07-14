# Reading

## Purpose

The reading module is responsible for importing experimental measurements into NuSpec.

Its primary objective is to convert raw acquisition files into well-defined `Spectrum` objects, providing a consistent internal representation of an experimental measurement. Besides reading the spectral data, the module reconstructs the experimental context by collecting and organizing relevant metadata from both the acquisition file and the file naming convention adopted by the laboratory.

By isolating file handling and metadata interpretation within a dedicated module, the remaining components of NuSpec operate exclusively on `Spectrum` objects, independently of file formats, acquisition software, or laboratory-specific naming conventions.

The reading module performs no numerical analysis, peak fitting, calibration, detector characterization, or visualization. Its sole responsibility is to provide a reliable interface between heterogeneous experimental data sources and the internal data model of the library.

---

## Responsibilities

The reading module is responsible for:

- Importing experimental acquisition files.
- Reconstructing the experimental context from available metadata.
- Building consistent `Spectrum` objects.
- Providing a unified interface for supported file formats.

---

## Non-Responsibilities

The reading module is not responsible for:

- Peak fitting.
- Energy calibration.
- Detector characterization.
- Scientific visualization.
- Modifying experimental data.

---

## Module Structure

The reading module is organized into independent components, each with a single well-defined responsibility. This separation simplifies maintenance, facilitates future extensions, and prevents file format handling, metadata extraction, and data organization from becoming tightly coupled.

The current implementation consists of three modules:

### `readers.py`

Implements the file readers supported by NuSpec.

Each reader is responsible for extracting the information contained within a specific acquisition file format and constructing the corresponding `Spectrum` object.

### `parser.py`

Extracts and normalizes experimental metadata encoded in file names according to the naming convention adopted by the laboratory.

This information complements the metadata stored in the acquisition files and provides a consistent representation of the experimental conditions.

### `catalog.py`

Provides utilities for importing complete collections of experimental measurements.

It automatically discovers supported acquisition files within a directory, ignores unsupported files, and returns a collection of `Spectrum` objects ready for further analysis.

This modular organization allows new acquisition formats to be incorporated by implementing additional readers while keeping the remaining components of the library unchanged.

---

## Data Flow

The reading workflow follows a simple sequence of independent operations.

1. A supported acquisition file is selected.
2. The corresponding file reader extracts the spectral data and the metadata stored within the acquisition file.
3. A `Spectrum` object is constructed.
4. The filename parser extracts additional experimental metadata encoded in the filename.
5. The parser enriches the previously created `Spectrum` object.
6. The fully populated `Spectrum` is returned to the user.

The complete workflow can be summarized as

```text
Acquisition file
        │
        ▼
 File reader
        │
        ▼
  Spectrum
        │
        ▼
Filename parser
        │
        ▼
Enriched Spectrum
```

This design deliberately separates file parsing from filename interpretation. As a result, support for new acquisition formats can be added independently from the conventions used to organize experimental datasets.

---

## Public API

The reading module exposes two public functions.

### Reading a single measurement

```python
from nuspec.reading import read

spec = read("measurement.mca")
```

`read()` automatically selects the appropriate reader according to the acquisition file format and returns a `Spectrum` object.

---

### Reading a collection of measurements

```python
from nuspec.reading import catalog

spectra = catalog("measurements/")
```

`catalog()` imports every supported acquisition file contained in a directory and returns a list of `Spectrum` objects sorted by filename.

Unsupported files are silently ignored, allowing experimental directories to contain notebooks, logs, spreadsheets, or other auxiliary files.

---

## Design Philosophy

The reading module is intentionally independent of every subsequent stage of the analysis pipeline.

Its only responsibility is to reconstruct experimental measurements and their associated metadata.

No assumptions are made regarding how the spectra will later be fitted, calibrated, visualized, or analyzed.

By ensuring that every subsequent module operates exclusively on `Spectrum` objects, NuSpec decouples data acquisition from scientific analysis, resulting in a cleaner architecture and a more maintainable codebase.

---

## Future Extensions

The current architecture was designed to accommodate future developments without modifying the public interface.

Planned extensions include:

- Support for additional acquisition formats.
- Recursive directory traversal.
- File filtering by extension or filename pattern.
- Optional progress reporting during large imports.
- Additional metadata extraction strategies.
- Validation of inconsistencies between acquisition metadata and filename metadata.

These features can be incorporated while preserving the existing public API, ensuring backward compatibility for user code.
