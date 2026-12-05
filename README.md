<div align="center">

# EEG Signal Connectivity Analysis

**Time- and frequency-domain analysis of occipital EEG and cervical polygraphic signals**

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Numerical%20computing-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![SciPy](https://img.shields.io/badge/SciPy-Signal%20processing-8CAAE6?logo=scipy&logoColor=white)](https://scipy.org/)
[![pandas](https://img.shields.io/badge/pandas-Data%20analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![MNE](https://img.shields.io/badge/MNE--Python-External%20validation-005F73)](https://mne.tools/)
[![Status](https://img.shields.io/badge/Status-Research%20prototype-orange)](#project-status)

[Overview](#overview) · [Installation](#installation) · [Quick start](#quick-start) · [Methodology](#methodology) · [Validation](#validation) · [Limitations](#limitations)

</div>

---

## Overview

**EEG Signal Connectivity Analysis** is a Python-based research tool for estimating statistical relationships between simultaneously recorded electrophysiological signals. It was developed as part of a graduation research project investigating the relationship between EEG signals acquired at different electrode locations, with particular emphasis on occipital scalp channels (`O1`, `O2`) and cervical polygraphic channels (`POLY3`, `POLY4`).

The tool processes CSV recordings exported from Mitsar DATAStudio, computes time-domain and frequency-domain connectivity metrics, provides signal-quality indicators, and generates machine-readable reports for comparing experimental conditions.

The central research question is whether cervical recordings contain signal components that exhibit measurable statistical similarity to occipital EEG, and whether that similarity changes between eyes-open, eyes-closed and motor conditions.

> **Research scope:** Connectivity in this repository means statistical dependence or spectral association between recorded channels. It does not establish a causal relationship, a shared neural source, or the presence of brain-generated activity in cervical recordings. The software is intended for research and educational use, not clinical diagnosis.

## Table of contents

- [Features](#features)
- [Experimental setup](#experimental-setup)
- [Repository structure](#repository-structure)
- [Installation](#installation)
- [Quick start](#quick-start)
- [Input data](#input-data)
- [Configuration](#configuration)
- [Processing pipeline](#processing-pipeline)
- [Methodology](#methodology)
- [Output files](#output-files)
- [Interpreting the results](#interpreting-the-results)
- [Validation](#validation)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Project status](#project-status)
- [Contributing](#contributing)
- [Data privacy and licensing](#data-privacy-and-licensing)
- [References](#references)

## Features

| Component | Capabilities |
| --- | --- |
| Data ingestion | Batch processing of semicolon-delimited CSV exports, decimal-comma conversion, encoding detection attempts, Russian event-label recovery |
| Signal preprocessing | Missing-value interpolation, median removal, 50 Hz notch filtering, Butterworth band-pass filtering, robust normalization |
| Time-domain analysis | Pearson correlation, sliding-window correlation, energy-normalized cross-correlation with a configurable lag limit |
| Frequency-domain analysis | Welch power spectral density (PSD), absolute and relative band power in normalized units, magnitude-squared coherence, imaginary coherency |
| Quality assessment | Robust amplitude-outlier fraction, flat-sample fraction, beta2-to-alpha power ratio |
| Exploratory null model | Circular-shift surrogates and empirical 95th-percentile coherence thresholds |
| Reporting | Per-recording connectivity and quality tables, processing metadata, combined results and event-level summaries |
| External validation | Optional PhysioNet EEG Motor Movement/Imagery baseline analysis using MNE-Python |

## Experimental setup

### Acquisition system

| Parameter | Description |
| --- | --- |
| Acquisition hardware | Mitsar EEG system |
| Acquisition software | DATAStudio 1.11 |
| Scalp channels | `Fp1`, `Fp2`, `O1`, `O2` |
| Cervical channels | `POLY3`, `POLY4` |
| Ear electrode labels | `A1`, `A2` |
| Recorded conditions | Eyes closed, eyes open, hand movement / raised hand |
| Recording format | CSV; approximately 30 seconds per file in the example batch |
| Sampling frequency | Verify from acquisition/export metadata; use `--fs 500` for confirmed 500 Hz recordings |

Cervical polygraphic channels are treated as electrophysiological measurements that may contain substantial electromyographic (EMG), movement and electrode-contact artifacts. They are not assumed to be equivalent to scalp EEG channels.

### Default channel pairs

| Pair | Research purpose |
| --- | --- |
| `O1–O2` | Occipital scalp-to-scalp comparison; internal physiological control |
| `POLY3–POLY4` | Cervical-to-cervical comparison |
| `O1–POLY3` | Occipital-to-cervical comparison |
| `O2–POLY4` | Occipital-to-cervical comparison |

Additional combinations, such as `O1–POLY4`, `O2–POLY3` and frontal-to-cervical control pairs, can be added by editing `DEFAULT_CHANNEL_PAIRS` in the main script. The default pairs do not imply a left/right anatomical correspondence between the cervical channels and scalp electrodes.

### Montage and reference considerations

DATAStudio screenshots show scalp derivations with the `-Av` suffix (for example, `O1-Av`). This suggests an averaged-reference display montage, but the exact reference composition and the montage applied to exported CSV values must be independently verified. The presence of `A1` and `A2` columns alone does not establish that the exported signals are referenced to either ear electrode.

The current reader normalizes channel labels such as `O1-Av` to `O1`. It records the original column names in metadata but **does not reconstruct the acquisition montage or apply offline re-referencing**. Do not mix recordings with different montages without explicitly accounting for those differences.

### DATAStudio settings and offline equivalents

| Parameter | Visible DATAStudio setting | Python implementation |
| --- | --- | --- |
| Low-frequency cutoff | Approximately 0.53 Hz (0.3 s time constant) | 0.5 Hz default |
| High-frequency cutoff | 30 Hz | 30 Hz default |
| Mains rejection | 50 ± 5 Hz shown | 50 Hz IIR notch, Q = 30 |
| Correlation window | 4 s | 4 s default |
| Correlation calculation | Fourier transform option | Pearson and cross-correlation plus Welch spectral analysis |
| Delta band filter | 1.5–4 Hz, Hamming window, order 1024 | Spectral integration/averaging over 1.5–4 Hz |
| Band-pass filter scope | EEG signals only selected in band-filter settings | Offline filtering applied to recognized numeric signal columns |

These are **approximate offline equivalents**, not an exact reimplementation of DATAStudio. The screenshots do not prove which filters were applied to the exported samples. The offline Butterworth filter and DATAStudio's displayed Hamming-window band filter are distinct operations. Verify the export settings to avoid unintended double filtering.

## Repository structure

The active implementation consists of the following files. The `data/` directory is a suggested local convention and is not required by the CLI.

```text
.
├── eeg_connectivity_robust.py       # Main analysis pipeline and CLI
├── test_physionet_eegbci.py          # Optional external validation script
├── README.md                        # Project documentation
├── data/                            # Local, untracked CSV recordings (suggested)
└── eeg_results_robust/              # Generated reports (after execution)
```

Earlier versions of the project used `main_eeg_analysis.py`, `eeg_preprocessing.py`, `eeg_analysis.py` and `eeg_visualization.py`. Those modules belong to the legacy workflow and are not required to run the current standalone robust analyzer.

## Installation

### Requirements

- Python 3.9 or later (use package versions compatible with your interpreter).
- NumPy, pandas and SciPy.
- MNE-Python and an internet connection for the optional external dataset check.

A dedicated virtual environment is recommended. Dependency versions are not currently pinned; record the exact versions used for reproducible experiments.

### Windows (PowerShell)

Run the following commands from the repository directory:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install "numpy<2" pandas scipy
```

Install the optional validation dependency:

```powershell
.\.venv\Scripts\python.exe -m pip install mne
```

### Linux / macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install "numpy<2" pandas scipy
# Optional: external dataset validation
python -m pip install mne
```

The conservative NumPy constraint preserves compatibility with the current `np.trapz` implementation; newer dependency combinations should be tested separately. The exact environment compatibility matrix has not yet been established.

## Quick start

### 1. Prepare the input files

Place CSV files exported from DATAStudio in the repository directory or provide their full paths. Confirm the sampling frequency, signal units, montage and export-filter settings before running the analysis.

### 2. Analyze a single recording

For a recording with a **confirmed** sampling frequency of 500 Hz:

```bash
python eeg_connectivity_robust.py 251215_000008_EEG_1.csv --fs 500 --out eeg_results_robust
```

On Windows, if you followed the virtual-environment instructions without activating it, replace `python` with `.\.venv\Scripts\python.exe`.

### 3. Analyze multiple recordings

```bash
python eeg_connectivity_robust.py 251215_000008_EEG_1.csv 251215_000008_EEG_2.csv 251215_000008_EEG_3.csv --fs 500 --out eeg_results_robust
```

To process every CSV in a local directory using PowerShell:

```powershell
$files = Get-ChildItem .\data\*.csv -File | ForEach-Object { $_.FullName }
python eeg_connectivity_robust.py $files --fs 500 --out eeg_results_robust
```

### 4. Inspect the results

Start with `combined_connectivity_summary.csv`, `event_pair_report.csv` and each recording's `channel_quality.csv`. Check the duration and event labels in `metadata.json` before interpreting connectivity values.

> **Sampling rate warning:** The current CLI defaults to **200 Hz**, not 500 Hz. It does not infer the sampling frequency automatically. For a 15,337-sample recording, 500 Hz corresponds to 30.674 seconds, whereas 200 Hz gives 76.685 seconds. An incorrect sampling rate distorts the frequency axis, digital-filter cutoffs, window lengths and lag estimates. The example recording lengths and event timestamps are consistent with approximately 500 Hz, but acquisition metadata remains the authoritative source.

## Input data

### CSV format

The reader expects a semicolon-separated header and one row per sample. Decimal commas and decimal points are supported. The following is an **illustrative synthetic example**, not measured participant data:

```csv
Fp1;Fp2;O1;O2;POLY3;POLY4;A1;A2;event
12,4;11,8;18,3;17,9;6,1;5,2;0,2;0,3;Eyes closed
12,1;11,5;19,0;18,2;6,4;5,5;0,1;0,2;
11,9;11,2;19,6;18,8;6,7;5,7;0,2;0,1;
```

The loader attempts UTF-8 with BOM, Windows-1251, Windows-1252 and Latin-1 encodings. Auxiliary columns with names beginning with `event`, `video`, `audio`, `time`, `timestamp`, `sample` or `unnamed` are excluded from signal analysis. Numeric columns are retained when at least 80% of their values can be parsed as numbers.

### Event labels

| Example label | Experimental interpretation |
| --- | --- |
| `Глаза закрыты` | Eyes closed (EC) |
| `Глаза открыты` | Eyes open (EO) |
| `Рука` | Hand-related condition; consult the experiment log for exact posture and eye state |

Event positions are extracted by row position rather than by DataFrame index label. Their relative timestamps are calculated as `sample / sampling_rate`.

The current implementation analyzes each file as a single interval and concatenates all nonempty event labels into one `event_label`. It does not automatically segment a multi-event recording or normalize equivalent event labels. For condition-level aggregation, use separate files with consistent condition annotations and preserve subject/repetition identifiers externally.

### CSV integrity checklist

Before analysis, confirm that:

- Each data row has exactly as many fields as the header, accounting for quoted fields and trailing separators.
- No signal column has accidentally become the pandas index.
- The first and last samples match the original export and channel labels have not shifted.
- Channels have valid numeric samples, known units and the expected sampling frequency.
- Each file contains a single intended experimental condition.

## Configuration

Run `python eeg_connectivity_robust.py --help` for the available command-line options.

| Argument | Default | Description |
| --- | ---: | --- |
| `csv` | Required | One or more input CSV paths |
| `--out` | `eeg_results_robust` | Destination directory |
| `--fs` | `200.0` | Sampling frequency in Hz |
| `--low` | `0.5` | Offline band-pass lower cutoff, Hz |
| `--high` | `30.0` | Offline band-pass upper cutoff, Hz |
| `--window` | `4.0` | Window duration, seconds |
| `--surrogates` | `100` | Number of circular-shift surrogates; 0 skips surrogate estimation |
| `--max-lag-ms` | `250.0` | Maximum absolute lag, milliseconds |

Other parameters are defined by the `EEGConfig` dataclass: overlap (50%), artifact threshold (6 robust z units), minimum good-sample fraction for windowed Pearson correlation (70%), notch Q (30), and random seed (42). The band definitions are also configured in Python. Changing `--low` or `--high` does not automatically redefine these bands.

## Processing pipeline

```mermaid
flowchart TD
    A[DATAStudio CSV recordings] --> B[CSV ingestion and event extraction]
    B --> C[Channel normalization and numeric conversion]
    C --> D[Interpolation, median removal and filtering]
    D --> E[Robust normalization]
    E --> F[Channel quality indicators]
    E --> G[Pairwise time-domain analysis]
    E --> H[Pairwise spectral analysis]
    H --> I[Circular-shift surrogate thresholds]
    F --> J[Per-recording CSV and JSON reports]
    G --> J
    H --> J
    I --> J
    J --> K[Combined connectivity summary]
    K --> L[Event and channel-pair aggregation]
```

### Preprocessing

1. Parse numeric signal columns and extract event annotations.
2. Interpolate missing values linearly and fill remaining edge gaps.
3. Subtract the signal median to reduce DC offsets.
4. Apply the optional 50 Hz IIR notch filter and Butterworth band-pass filter using forward-backward filtering.
5. Normalize using the median and median absolute deviation (MAD), with a standard-deviation fallback for small MAD values.
6. Estimate amplitude-outlier and flat-sample fractions and frequency-band quality indicators.

The pairwise Pearson calculations use a joint good-sample mask. Sliding windows with less than 70% good samples are not used in the windowed correlation summary. **The current cross-correlation and spectral calculations still use the full preprocessed signals.** Quality flags are not equivalent to complete artifact rejection.

## Methodology

### Frequency bands

| Rhythm | Frequency range (Hz) | Analytical relevance |
| --- | ---: | --- |
| Delta (δ) | 1.5–4 | Low-frequency activity; susceptible to drift and movement |
| Theta (θ) | 4–8 | Low-frequency oscillatory activity |
| Alpha (α) | 8–13 | Primary band for investigating occipital eyes-open/eyes-closed differences |
| Beta 1 (β1) | 13–20 | Higher-frequency activity |
| Beta 2 (β2) | 20–30 | Higher-frequency activity potentially affected by muscle contamination |

Gamma is excluded from the default band configuration because the offline upper cutoff is 30 Hz. Only the delta band limits are directly confirmed by the supplied DATAStudio band-filter screenshot; other limits are the research implementation's defaults. The current band masks include both boundaries, so adjacent bands may share boundary bins.

### Pearson correlation

Pearson's coefficient quantifies zero-lag linear association:

$$
r_{xy} = \frac{\sum_{i=1}^{N}(x_i-\bar{x})(y_i-\bar{y})}{\sqrt{\sum_{i=1}^{N}(x_i-\bar{x})^2\sum_{i=1}^{N}(y_i-\bar{y})^2}}
$$

Values range from −1 to +1. The pipeline computes correlation across valid paired samples and summarizes sliding-window correlations using the median and interquartile range (IQR). A low coefficient does not rule out frequency-specific dependence. Conventional sample-level Pearson p-values are descriptive here because EEG samples are temporally autocorrelated.

### Energy-normalized cross-correlation

For mean-centered signals, the implemented normalization is:

$$
R_{xy}[k] = \frac{\sum_n x[n]y[n-k]}{\sqrt{\sum_n x[n]^2\sum_n y[n]^2}}
$$

The numerator sums overlapping samples. The denominator uses full-signal energy rather than the largest correlation peak. This avoids forcing the maximum absolute correlation to 1 by construction. The peak is selected within the configured lag range (±250 ms by default). Estimated lags are descriptive and must not be interpreted as neural transmission delays.

### Power spectral density (PSD)

The Welch method estimates power spectral density by averaging modified periodograms of overlapping windows. The implementation uses Hamming windows, 50% overlap and constant detrending. For a complete four-second segment, the nominal Fourier bin spacing is 0.25 Hz.

Band power is estimated by integrating the PSD over the corresponding frequency interval:

$$
P_B = \int_{f_l}^{f_h} S_{xx}(f)\,df
$$

Relative band power is calculated against total power within the configured analysis band. Since the pipeline normalizes each channel before spectral analysis, its absolute power is in normalized signal units, **not calibrated μV² or V²**.

### Magnitude-squared coherence (MSC)

Coherence estimates the consistency of linear frequency-domain relationships between two signals:

$$
C_{xy}(f) = \frac{|S_{xy}(f)|^2}{S_{xx}(f)S_{yy}(f)}
$$

Here, $S_{xx}$ and $S_{yy}$ are autospectral densities, and $S_{xy}$ is the cross-spectral density. MSC ranges from 0 to 1. The implementation reports both the mean and maximum coherence within each frequency band.

Unlike a single broadband correlation coefficient, coherence can reveal frequency-specific relationships. However, shared references, common noise and volume conduction can inflate coherence, and finite-segment estimates can be nonzero even for independent signals.

### Imaginary coherency

The imaginary part of complex coherency is calculated as:

$$
I_{xy}(f) = \operatorname{Im}\left(\frac{S_{xy}(f)}{\sqrt{S_{xx}(f)S_{yy}(f)}}\right)
$$

For each band, the tool reports the mean absolute value of this component. Imaginary coherency is less sensitive to ideal instantaneous mixing than ordinary coherence, but it does not eliminate delayed artifacts or prove a neural origin. It can also miss genuine zero-phase relationships. The implementation includes a small numerical stabilizer in the denominator.

### Surrogate-based coherence comparison

The tool circularly shifts one signal relative to the other, recalculates band-averaged coherence for each surrogate, and reports the empirical 95th percentile of the surrogate distribution.

An observed value above that threshold receives an `*_coh_above_surrogate` flag. This is an exploratory comparison, not a fully calibrated hypothesis test. Circular shifts may preserve spectral relationships in narrowband or strongly periodic signals, and the current implementation does not correct for multiple comparisons across pairs and frequency bands.

### Cervical signal quality

The beta2-to-alpha power ratio is defined as:

$$
Q_{\beta_2/\alpha} = \frac{P_{20-30\,\mathrm{Hz}}}{P_{8-13\,\mathrm{Hz}}}
$$

It is used together with amplitude-outlier and flat-sample fractions as an exploratory quality indicator. An elevated ratio can indicate high-frequency contamination, but it is not a validated EMG detector and cannot separate muscle activity from neural activity. The 30 Hz upper cutoff further limits assessment of broadband EMG.

## Output files

The main analyzer produces tabular results and JSON metadata. It does not generate plots in the current standalone version.

```text
eeg_results_robust/
├── combined_connectivity_summary.csv
├── event_pair_report.csv
├── 251215_000008_EEG_1/
│   ├── connectivity_summary.csv
│   ├── channel_quality.csv
│   └── metadata.json
├── 251215_000008_EEG_2/
│   ├── connectivity_summary.csv
│   ├── channel_quality.csv
│   └── metadata.json
└── 251215_000008_EEG_3/
    ├── connectivity_summary.csv
    ├── channel_quality.csv
    └── metadata.json
```

| File | Contents |
| --- | --- |
| `connectivity_summary.csv` | One row per available channel pair, with time- and frequency-domain metrics |
| `channel_quality.csv` | One row per recognized numeric channel, with quality and band-power measurements |
| `metadata.json` | Original column names, encoding, event positions/timestamps and analysis configuration |
| `combined_connectivity_summary.csv` | Concatenated pairwise results across successfully analyzed recordings |
| `event_pair_report.csv` | Mean of selected connectivity metrics grouped by exact event label and channel pair |

### Main result columns

| Column | Meaning |
| --- | --- |
| `channel_pair` | Analyzed channel combination |
| `event_label` | Concatenated event annotations from the input file |
| `duration_sec` | Number of samples divided by configured sampling frequency |
| `pearson_r_whole` | Masked full-recording Pearson correlation |
| `pearson_p_whole` | Conventional Pearson p-value; not autocorrelation-adjusted |
| `n_good_samples`, `good_fraction` | Samples retained by the pairwise amplitude mask |
| `windowed_r_median`, `windowed_r_iqr` | Median and IQR of valid windowed Pearson values |
| `best_lag_ms` | Lag at maximum absolute energy-normalized cross-correlation |
| `max_abs_corr` | Magnitude of the selected cross-correlation peak |
| `signed_corr_at_best_lag` | Signed cross-correlation at the selected lag |
| `alpha_coh_mean` | Mean MSC in the alpha band |
| `alpha_coh_max` | Maximum MSC in the alpha band |
| `alpha_imag_coh_mean_abs` | Mean absolute imaginary coherency in the alpha band |
| `alpha_coh_p95_surrogate` | Empirical 95th-percentile alpha MSC of shifted signals |
| `alpha_coh_above_surrogate` | Whether observed alpha MSC exceeds that threshold |

Equivalent band-specific columns are generated for delta, theta, beta1 and beta2. The quality table additionally includes `artifact_fraction`, `flat_fraction`, `quality_alpha_power`, `quality_alpha_relative`, `beta2_alpha_ratio` and analogous power columns for the remaining bands. Relative powers and fractions are represented on a 0–1 scale, not a 0–100 percentage scale.

## Interpreting the results

A recommended analysis sequence is:

1. Verify the sampling frequency, duration, event label and CSV column alignment.
2. Inspect channel-quality indicators and the original recordings for flatlines, discontinuities and movement artifacts.
3. Use `O1–O2` as an internal control and assess occipital alpha power during EC and EO conditions.
4. Compare cervical-to-occipital coherence against cervical-to-cervical and, where added, frontal-to-cervical controls.
5. Compare ordinary coherence with imaginary coherency and surrogate thresholds.
6. Evaluate repeatability across recordings and participants rather than selecting the largest individual metric.

A coherence value of 0.8 is not a statement that 80% of the recorded signal is EEG or that two anatomical regions are 80% connected. No universal coherence cutoff establishes physiological significance; the interpretation depends on the acquisition montage, noise, window count and null model.

## Validation

Validation is separated into numerical correctness, physiological plausibility and applicability to cervical measurements. A validation script is supplied, but successful execution and performance on the external dataset have not been independently established in this README.

### External dataset: PhysioNet EEG Motor Movement/Imagery

The optional script loads eyes-open and eyes-closed baseline EEG from the public [EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/) using MNE-Python. It uses the sampling frequency stored in the external recording, applies an average reference, and runs the same preprocessing and core connectivity functions used by the main analyzer.

```bash
python test_physionet_eegbci.py --subject 1 --out physionet_validation
```

The script downloads baseline runs 1 (eyes open) and 2 (eyes closed), calculates occipital relative alpha power (`O1`, `O2`, `Oz`, when available), evaluates `O1–O2` connectivity, and writes:

```text
physionet_validation/
├── mne_data/
└── physionet_eegbci_validation.csv
```

The expected physiological trend is an increase in occipital relative alpha power during eyes-closed rest compared with eyes-open rest. The script prints `PASS` if this condition holds for the selected subject or `CHECK` otherwise. This single-subject sanity check is not a statistical validation of the full pipeline. PhysioNet EEGBCI has scalp EEG channels but no equivalent `POLY3`/`POLY4` cervical measurements.

### Recommended numerical test suite (planned)

| Test signal | Expected behavior |
| --- | --- |
| Identical nonconstant signals | Pearson and MSC near 1; imaginary coherency near 0 |
| Independent broadband noise | Pearson near 0; MSC follows finite-sample null behavior rather than necessarily equaling 0 |
| Shared noisy 10 Hz oscillation | Increased alpha-band association relative to unrelated frequencies |
| Known delayed broadband signal | Cross-correlation peak near the injected lag, subject to sign convention and sampling resolution |
| Phase-shifted oscillation | Nonzero imaginary coherency near the relevant frequency, depending on phase shift |
| Constant channel | Invalid/undefined association flagged rather than interpreted as connectivity |
| Malformed CSV or extra separator | Explicit parsing failure or verified correction without silent channel shifting |

These tests describe proposed acceptance criteria; they are not yet a bundled automated test suite. A broader validation should include multiple subjects, repeated conditions, controlled EMG recordings, and comparison against a trusted independent connectivity implementation.

## Troubleshooting

| Problem | Recommended action |
| --- | --- |
| Recording duration appears 2.5 times longer than expected | Check `--fs`; the CLI defaults to 200 Hz |
| `invalid literal for int()` when extracting an event | Use the updated v2 reader, which uses row positions; also verify the CSV structure |
| Cyrillic event labels are corrupted | Check the original file encoding; inspect the decoded event labels in metadata |
| `No files were analyzed` | Read the preceding per-file errors, verify paths and input structure |
| Missing requested channel pairs | Check original headers, normalized channel names and numeric parsing |
| Unexpectedly low or high coherence | Verify column alignment, recording quality, reference montage, sampling rate and number of spectral windows |
| Surrogate flags remain false with `--surrogates 0` | Threshold estimation is disabled; false flags do not imply an evaluated null hypothesis |
| PhysioNet download fails | Check MNE installation, internet access and dataset download permissions |

The v2 reader fixes the event-index conversion error, but pandas can still infer an unintended index when rows have extra fields. Correcting event positions alone does not establish that all signal columns have been parsed correctly.

## Limitations

- **Montage:** The reference configuration is not reconstructed or automatically corrected. Shared references and volume conduction may confound connectivity measures.
- **Data ingestion:** Malformed CSV rows, duplicate normalized channel names and unintended indexes require explicit checking; the current reader is not a strict schema validator.
- **Artifact handling:** Amplitude masking affects Pearson correlation only. Cross-correlation, PSD and coherence still include potentially contaminated intervals. Interpolation can alter spectral content and obscure missing data.
- **Muscle contamination:** Cervical recordings may contain substantial EMG. Beta2/alpha is a proxy, not a source-separation method.
- **Spectral estimation:** Very short recordings can yield too few independent Welch segments and misleading coherence estimates. The current implementation does not enforce a minimum segment count for observed coherence.
- **Statistics:** Conventional Pearson p-values ignore autocorrelation; circular-shift thresholds are exploratory, without multiple-comparison correction or subject-level inference.
- **Condition aggregation:** Exact event labels are grouped using simple means. There is no automatic subject-aware repeated-measures model or within-file event segmentation.
- **Reproducibility:** Dependency versions are not pinned, and exact equivalence with DATAStudio processing has not been demonstrated.
- **Clinical scope:** The tool does not diagnose neurological disorders, establish functional brain connectivity, or prove that cervical signals are of neural origin.

## Project status

The current version is a research prototype. The following roadmap distinguishes implemented code from planned improvements:

| Status | Component |
| --- | --- |
| Implemented | Batch CSV processing and event extraction |
| Implemented | Time-domain correlation and spectral connectivity metrics |
| Implemented | Quality indicators and circular-shift surrogate comparisons |
| Implemented | CSV/JSON reporting and optional external validation script |
| Planned | Strict CSV schema validation and regression tests for export formats |
| Planned | Explicit montage configuration and reference-aware analysis |
| Planned | Artifact rejection before spectral estimation; minimum usable epoch criteria |
| Planned | All relevant scalp-to-cervical and frontal control pairs |
| Planned | Expanded phase-based measures, alpha-envelope correlation and subject-level statistics |
| Planned | Publication-ready plots, pinned dependencies and automated numerical tests |

## Contributing

Contributions and methodological feedback are welcome. Before submitting a change, document the motivation, include reproducible test inputs where possible, and explain how the modification affects existing metrics. Use synthetic or appropriately anonymized example data rather than identifiable participant recordings. Proposed signal-processing changes should be checked against known synthetic relationships and an independent implementation whenever practical.

## Data privacy and licensing

Do not commit identifiable EEG recordings, participant identifiers, video/audio streams, or experimental notes containing personal information to a public repository without appropriate authorization. Keep raw research data and generated participant-level reports outside version control unless sharing is explicitly permitted. For example, the following patterns can be added to `.gitignore` if these directories are used:

```gitignore
.venv/
__pycache__/
*.pyc
data/
eeg_results_robust/
physionet_validation/
```

**Software license:** No explicit software license has been specified for the supplied project. Public repository visibility does not by itself grant permission to reuse or redistribute the source code. Add a `LICENSE` file only after confirming the applicable ownership and licensing requirements, including any university requirements.

Third-party datasets and libraries remain subject to their respective terms. Follow the PhysioNet dataset's licensing and citation requirements when using external data.

## References

- [SciPy — Magnitude-squared coherence](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.coherence.html).
- [SciPy — Welch power spectral density estimation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.welch.html).
- [SciPy — Cross-correlation](https://docs.scipy.org/doc/scipy/reference/generated/scipy.signal.correlate.html).
- Nolte, G., et al. (2004). *Identifying true brain interaction from EEG data using the imaginary part of coherency*. Clinical Neurophysiology, 115(10), 2292–2307.
- Welch, P. D. (1967). *The use of fast Fourier transform for the estimation of power spectra: A method based on time averaging over short, modified periodograms*. IEEE Transactions on Audio and Electroacoustics, 15(2), 70–73.
- [PhysioNet — EEG Motor Movement/Imagery Dataset](https://physionet.org/content/eegmmidb/1.0.0/).
- [MNE-Python — EEGBCI dataset loader](https://mne.tools/stable/generated/mne.datasets.eegbci.load_data.html).

---

<div align="center">

**EEG Signal Connectivity Analysis**  
Graduation research project · Electrophysiological signal processing · Python

</div>
