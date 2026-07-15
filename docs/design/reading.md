# Reading

## Purpose

The reading module is responsible for importing experimental measurements into NuSpec.

Its primary objective is to convert raw acquisition files into well-defined `Spectrum` objects, providing a consistent internal representation of an experimental measurement. Besides reading the spectral data, the module reconstructs the experimental context by combining metadata stored within the acquisition file with metadata encoded in the filename according to the NuSpec filename convention.

By isolating file handling and metadata interpretation within a dedicated module, the remaining components of NuSpec operate exclusively on `Spectrum` objects, independently of file formats, acquisition software, or laboratory-specific acquisition systems.

The reading module performs no numerical analysis, peak fitting, calibration, detector characterization, or visualization. Its sole responsibility is to provide a reliable interface between heterogeneous experimental data sources and the internal data model of the library.

---

## Responsibilities

The reading module is responsible for:

- Importing experimental acquisition files.
- Reading spectral data from supported file formats.
- Reconstructing the experimental context from acquisition metadata and filename metadata.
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

The current implementation consists of three modules.

### `readers.py`

Implements the file readers supported by NuSpec.

Each reader extracts spectral data and acquisition metadata from a specific file format, constructs a `Spectrum` object, and delegates filename interpretation to the parser.

### `parser.py`

Extracts and normalizes experimental metadata encoded in filenames according to the NuSpec filename convention.

The parser reconstructs acquisition parameters such as the radiation source, detector identification, high voltage, gain, peaking time, flat top width, and any additional experimental information encoded in the filename.

Filename metadata complements the metadata contained within acquisition files and provides a consistent representation of the experimental conditions.

### `catalog.py`

Provides utilities for importing complete collections of experimental measurements.

It automatically discovers supported acquisition files within a directory, ignores unsupported files, and returns a collection of `Spectrum` objects ready for further analysis.

This modular organization allows new acquisition formats to be incorporated by implementing additional readers while keeping the remaining components of the library unchanged.

---

## Data Flow

The reading workflow follows a simple sequence of independent operations.

1. A supported acquisition file is selected.
2. The appropriate file reader extracts the spectral data together with any metadata contained within the acquisition file.
3. A `Spectrum` object is constructed.
4. The filename parser extracts additional experimental metadata encoded according to the NuSpec filename convention.
5. The parser enriches the existing `Spectrum` object.
6. The completed `Spectrum` is returned to the user.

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

This design deliberately separates acquisition file parsing from filename interpretation. As a result, new acquisition formats and new filename conventions can evolve independently while preserving the public API.

---

## Public API

The reading module exposes two public functions.

### Reading a single measurement

```python
from nuspec.reading import read

spectrum = read("measurement.mca")
```

`read()` automatically selects the appropriate reader according to the acquisition file format and returns a populated `Spectrum` object.

---

### Reading a collection of measurements

```python
from nuspec.reading import catalog

spectra = catalog("measurements/")
```

`catalog()` imports every supported acquisition file contained in a directory and returns a list of `Spectrum` objects sorted by filename.

Unsupported file formats are silently ignored, allowing acquisition directories to contain notebooks, spreadsheets, logs, or other auxiliary files.

---

## Design Philosophy

The reading module is intentionally independent of every subsequent stage of the analysis pipeline.

Its only responsibility is to reconstruct experimental measurements and their associated metadata.

The module makes no assumptions regarding how spectra will later be fitted, calibrated, visualized, or analyzed.

Experimental metadata encoded in filenames is considered part of the measurement itself and is reconstructed automatically whenever possible. This minimizes manual user input while improving reproducibility across experiments.

By ensuring that every subsequent module operates exclusively on `Spectrum` objects, NuSpec cleanly separates data acquisition from scientific analysis, resulting in a simpler, more maintainable, and more extensible architecture.

---

## Future Extensions

The current architecture was designed to accommodate future developments without modifying the public interface.

Planned extensions include:

- Support for additional acquisition formats.
- Recursive directory traversal.
- File filtering by extension or filename pattern.
- Optional progress reporting during large imports.
- Automatic validation of inconsistencies between acquisition metadata and filename metadata.
- Support for additional experimental metadata encoded in filenames (e.g. shaping amplifier, temperature, position, angle, collimator, filter, operator).

These features can be incorporated while preserving the existing public API, ensuring backward compatibility for user code.