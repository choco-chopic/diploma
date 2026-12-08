# EEG Connectivity Analysis

Research software for event-based spectral connectivity analysis of scalp EEG and cervical polygraphic (POLY/EMG) recordings. Developed as a university graduation research project.

## Current implementation

The current entry point is [eeg_mne.ipynb](eeg_mne.ipynb), a Jupyter notebook using MNE-Python and MNE-Connectivity. The previous command-line implementation is documented in [legacy methodology](docs/legacy-methodology.md) for historical reference; its scripts are not present in the current branch.

### Workflow

- Load CSV recordings and recover experimental event labels.
- Remove DC offsets, apply a 1–45 Hz band-pass filter and segment recordings into 3-second epochs.
- Reject epochs using a robust amplitude criterion.
- Compare EEG channel pairs in a reference dataset and EEG–POLY pairs by experimental event.
- Estimate coherence, imaginary coherence, PLV, PLI and weighted PLI across frequency bands.
- Export connectivity tables and generate bar charts and heatmaps.

```mermaid
flowchart LR
 A[CSV recordings] --> B[Event extraction]
 B --> C[Filtering and epoching]
 C --> D[Artifact rejection]
 D --> E[Spectral connectivity]
 E --> F[Event-level tables and plots]
```

## Getting started

```bash
git clone https://github.com/choco-chopic/eeg-connectivity-analysis.git
cd eeg-connectivity-analysis
python -m venv .venv
```

Activate the environment for your platform, then:

```bash
python -m pip install numpy pandas matplotlib mne mne-connectivity jupyter
python -m jupyter notebook eeg_mne.ipynb
```

Run the notebook from the repository root. In its configuration cell, change `KAGGLE_DIR = Path("kaggle")` to `Path("eeg_mne")` to match the current repository layout. The project recordings are in `data/`. Confirm sampling frequencies, channel names, reference montage, units and encoding against acquisition metadata before running the analysis. The notebook defaults to 128 Hz for the reference data and 500 Hz for project recordings.

## Repository layout

| Path | Purpose |
| --- | --- |
| `eeg_mne.ipynb` | Current analysis pipeline |
| `eeg_mne/` | Reference CSV files |
| `data/` | Experimental recordings |
| `analysis_results_mne_event_preprocessed/` | Saved connectivity tables |
| `docs/legacy-methodology.md` | Historical CLI methodology |

## Results and limitations

Saved outputs include `kaggle_mne_connectivity.csv`, `project_eeg_poly_pairs.csv` and `project_mne_eeg_poly_connectivity_by_event.csv`. The reference comparison is an exploratory sanity check, not an independent clinical validation. Cervical POLY measurements may contain strong muscle and movement artifacts. Statistical connectivity does not establish causality or a shared neural source. The notebook has not been rerun as part of this documentation update.

Research and educational use only. Before sharing or reusing recordings, confirm consent, anonymization and dataset redistribution rights.

**Stack:** Python · NumPy · pandas · Matplotlib · MNE-Python · MNE-Connectivity · Jupyter
