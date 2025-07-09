
# OVRO-LWA Solar Data Format Description

This document describes the file naming conventions and associated metadata for data products from the **OVRO-LWA Solar** project. Two primary data types are provided: **interferometric images** and **dynamic spectra**.

---

## 1. Image Data

<img width="1062" alt="image" src="https://github.com/user-attachments/assets/031b70b1-689a-4984-aff1-862fe3f79833" />

```ovro-lwa-352.level1_<channel><integration>.YYYY-MM-DDThhmmssZ.image<pol>.hdf```


### Field Breakdown

| Field                     | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `ovro-lwa-352`           | Instrument and number of antennas used (352, full array)                   |
| `level1`                 | Processing level                                                            |
| `<channel>`              | Channel type:                                                              |
| `<channel>:mfs`          | • `mfs`: Multi-frequency subband image (4.8 MHz bandwidth, better image quality) |
| `<channel>:fch`          | • `fch`: Fine channel image (0.3 MHz bandwidth, finer frequency resolution, lower SNR) |
| `<integration>`          | Integration time (typically `10s`; cadence options: 20s, 30s, or 1 min)     |
| `YYYY-MM-DDThhmmssZ`     | Central time tag in UTC (ISO 8601 format)                                   |
| `image_<pol>`            | Data type (`image`) and polarization (`I`, `Q`, `U`, `V`)     |
| `.hdf`                   | File format (HDF5)                                                          |

### Notes
- Image files are generated using the **full 352-antenna array**.
- Images are typically produced with a cadence of 20s, 30s, or 1 minute.

---

## 2. Dynamic Spectrum Data

<img width="1059" alt="image" src="https://github.com/user-attachments/assets/8127cb9f-2613-4929-bb55-73cb7b4f99d4" />

```ovro-lwa.level1_bmf_<timeres>_<freqres>YYYY-MM-DD.dspec<pol>.fits```


### Field Breakdown

| Field                     | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `ovro-lwa`               | Instrument name                                                             |
| `level1`                 | Processing level                                                            |
| `bmf`                    | Beamformed data                                                             |
| `<timeres>`              | Time resolution (e.g., `256ms`)                                             |
| `<freqres>`              | Frequency resolution (e.g., `96kHz`)                                        |
| `YYYY-MM-DD`             | Observation date                                                            |
| `dspec_<pol>`            | Data type (`dspec`) and polarization (`I` in current release)               |
| `.fits`                  | File format (FITS)                                                          |

### Notes
- Beamformed data is generated using ~256 antennas tracking the Sun.
- High time and frequency resolution are suitable for studying fine-scale solar radio bursts.

---

## Release Notes (as of July 2025)

- Only **Stokes I (`I`)** is included in the first data release.
- Support for full Stokes parameters (`I`, `Q`, `U`, `V`) is planned for future releases.
