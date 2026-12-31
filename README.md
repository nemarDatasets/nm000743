[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000743-blue)](https://doi.org/10.82901/nemar.nm000743)

# Pushing the Boundaries of Background Functional Connectivity for Infant fNIRS Data: Evaluating Alternative Analytical Approaches

## Overview

BIDS-NIRS (`BIDS 1.10.0`, `DatasetType: raw`, SNIRF 1.1) conversion of `15` continuous-wave fNIRS recording(s) across `15` participant(s) (`1.8870` hours) from `10.17605/osf.io/zuprx` (Version `2025-07-15`, `CC-BY-4.0`), accompanying `10.31234/osf.io/h5znx`.

- **Cohort and recordings (`15` participant(s), `15` SNIRF recording(s), `1.8870` hours):** Converts all `15` infant raw continuous-wave Homer `.nirs` recordings (`task-ShapeOrder`, infants aged `5–7` months viewing temporally predictable and unpredictable visual sequences) available in `https://doi.org/10.17605/osf.io/zuprx`. Only `15` of the `33` infants listed in upstream `participant_data.xlsx` (`34` infants in Baek et al., 2022) have raw continuous-wave Homer `.nirs` time-series files in OSF `zuprx`; two infants have only Hitachi ETG `.TXT` exports, the remaining infants have only derived MATLAB or probe-position files, and the non-human `Data/model` head-model `.nirs` file is excluded. Acquired on a Shimadzu system at `13.3333 Hz (13.33 Hz)` across `24` sources and `24` detectors (`80` source-detector pairs measured at `780.0`, `805.0`, and `830.0` nm = `240` `NIRSCWAMPLITUDE` channels per SNIRF file, `units: n/a`; two recordings contain isolated upstream raw-intensity outlier samples `|x| > 1e10` on single source-detector pairs preserved unchanged from the OSF `.nirs` files). Includes a 4-file regular-Git `derivatives/neuralreport/` quality-control summary. NeuralReport QC (`derivatives/neuralreport/`): `qc_passed=True` (`15/15` SNIRF recordings loaded).
- **Omitted upstream files:** Upstream source `.zip` archives, MATLAB `.fig` and `.mat` analysis outputs, `.nii`/`.sd` head-model digitisation files, Hitachi `.TXT` exports without complete Homer `.nirs` probe structures, `participant_data.xlsx`, manuscript `.docx`/`.pdf`/image files, macOS `.DS_Store` debris, and internal `sourcedata/` crosswalks are omitted from this BIDS repository and remain available at `https://doi.org/10.17605/osf.io/zuprx`.

## Upstream data citation and published study

- **Upstream dataset (`SourceDatasets`):** Emberson, Lauren; Fiske, Abigail (2024). "Pushing the Boundaries of Background Functional Connectivity for Infant fNIRS Data: Evaluating Alternative Analytical Approaches". Open Science Framework (`osf.io/zuprx`), Version `2025-07-15`, https://doi.org/10.17605/osf.io/zuprx (`CC-BY-4.0`).
- **Published study (`ReferencesAndLinks`):** Fiske, A., & Emberson, L. (2024). *Pushing the Boundaries of Background Functional Connectivity for Infant fNIRS Data: Evaluating Alternative Analytical Approaches*. *PsyArXiv*, https://doi.org/10.31234/osf.io/h5znx (secondary analysis of infant fNIRS recordings originally collected in Baek, S., Jaffe-Dax, S., Bejjanki, V. R., & Emberson, L., 2022, *Journal of Cognitive Neuroscience*, 34(5), 766–775, https://doi.org/10.1162/jocn_a_01828).

## Licence and ethics status

- **Licence recorded for this deposit:** `CC-BY-4.0` (matching the upstream release `10.17605/osf.io/zuprx` Version `2025-07-15` and covering the converted BIDS-NIRS files and `derivatives/neuralreport/`; see `LICENSE`).
- **Ethics approvals recorded in `dataset_description.json`:** `"Princeton University Institutional Review Board (Protocol #7211; author confirmation from creator Lauren Emberson, 2026-11-26: "That was approved back at Princeton University, the protocol was 7211.")"` (see `10.31234/osf.io/h5znx`).

## Directory layout

- Root files: `dataset_description.json`, `README.md`, `CHANGES`, `LICENSE`, `participants.tsv`, `participants.json`, `task-ShapeOrder_events.json`.
- `sub-*/nirs/`: 15 infant subject directories (`sub-2342b` through `sub-911c`) containing 15 continuous-wave SNIRF recordings (`*_task-ShapeOrder_nirs.snirf`, 240 channels at 13.3333 Hz / 13.33 Hz) with per-file `*_nirs.json`, `*_channels.tsv`, `*_events.tsv`, `*_optodes.tsv`, and `*_coordsystem.json`.
- `code/`: BIDS conversion, processing, and QC scripts (`conversion/`, `processing/`, `qc/`, `README`, `summary.json`).
- `derivatives/neuralreport/`: 4-file NeuralReport quality-control summary (`report.html`, `summary.json`, `dataset_description.json`, `README.md`).

## Provenance and File Inventory

The dataset holds 15 SNIRF recordings from the OSF release `https://osf.io/zuprx` (`CC-BY-4.0`, Princeton University IRB `#7211`). Archives, images, documents and MATLAB files of the release are not included.

- Channel QC note: 21 channels across 5 recordings (`sub-2986b`: 3, `sub-3238b`: 6, `sub-3412a`: 6, `sub-3514a`: 3, `sub-911c`: 3) were marked `status="bad"` in `*_channels.tsv` using a `>20%` constant-window segment criterion.
- Four more channels are marked `bad` in `sub-3412a`: `S1_D9` and `S15_D11` at 805 and 830 nm receive practically no light for more than half of the recording. The signals are unchanged.
- Five channels stay `good` but receive less than 1% of the typical light for at least half of the recording: `S1_D2` at 780, 805 and 830 nm in `sub-3285a` and `S4_D21` at 780 and 830 nm in `sub-3514a`. A heartbeat cannot be tested reliably there. Check them before use.
