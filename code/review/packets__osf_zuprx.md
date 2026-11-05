# Review packet: osf_zuprx

- cid: osf:zuprx | family: homer_nirs | census format: nirs | device: unknown | licence: CC-BY-4.0 | census hours 2.05 | census participants 15
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/osf_zuprx/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/9e7e522ee7/scripts/fnirs_bids (commit 9e7e522ee7)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/9e7e522ee7/scripts/fnirs_bids/configs/osf_zuprx.json

## Gate report
```json
{
 "id": "osf_zuprx",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 451,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 315,
   "warning:JSON_KEY_RECOMMENDED": 136
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 15,
  "ok": 15,
  "data_exact": 15,
  "n_times_ok": 15,
  "time_equal": 15,
  "mne_ok": 15
 },
 "events": {
  "expected": 240,
  "tsv": 240,
  "src_stim_rows": 240,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 96,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 96,
 "bytes": 184271026,
 "subjects": 15,
 "hours": 1.887,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format nirs; formats seen {'nirs': 15, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 15; ok 15; fail 0; subjects 15 (census measured 15); hours 1.887; subject rules {'bids': 15}
- errors: 0
- first and last recordings (of 15):
  - {"bids": "sub-2342b/nirs/sub-2342b_task-ShapeOrder_nirs.snirf", "n_times_src": 5592, "n_times_out": 5592, "n_ch_src": 240, "data_exact": true, "time_equal": true, "events_src": 16, "events_tsv": 16, "events_from": "reader_stim", "fs": 13.3333, "duration_s": 419.4, "pos_dim": 3, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted", "procResult (processed output) in the source is not converted"], "types": {"NIRSCWAMPLITUDE": 240}}
  - {"bids": "sub-2986b/nirs/sub-2986b_task-ShapeOrder_nirs.snirf", "n_times_src": 5771, "n_times_out": 5771, "n_ch_src": 240, "data_exact": true, "time_equal": true, "events_src": 16, "events_tsv": 16, "events_from": "reader_stim", "fs": 13.3333, "duration_s": 432.825, "pos_dim": 3, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted", "procResult (processed output) in the source is not converted"], "types": {"NIRSCWAMPLITUDE": 240}}
  - {"bids": "sub-3179a/nirs/sub-3179a_task-ShapeOrder_nirs.snirf", "n_times_src": 5958, "n_times_out": 5958, "n_ch_src": 240, "data_exact": true, "time_equal": true, "events_src": 16, "events_tsv": 16, "events_from": "reader_stim", "fs": 13.3333, "duration_s": 446.85, "pos_dim": 3, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted", "procResult (processed output) in the source is not converted"], "types": {"NIRSCWAMPLITUDE": 240}}
  - {"bids": "sub-3893a/nirs/sub-3893a_task-ShapeOrder_nirs.snirf", "n_times_src": 6245, "n_times_out": 6245, "n_ch_src": 240, "data_exact": true, "time_equal": true, "events_src": 16, "events_tsv": 16, "events_from": "reader_stim", "fs": 13.3333, "duration_s": 468.375, "pos_dim": 3, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted", "procResult (processed output) in the source is not converted"], "types": {"NIRSCWAMPLITUDE": 240}}
  - {"bids": "sub-911c/nirs/sub-911c_task-ShapeOrder_nirs.snirf", "n_times_src": 5238, "n_times_out": 5238, "n_ch_src": 240, "data_exact": true, "time_equal": true, "events_src": 16, "events_tsv": 16, "events_from": "reader_stim", "fs": 13.3333, "duration_s": 392.85, "pos_dim": 3, "mne_ok": true, "notes": ["Homer .nirs MATLAB v5", "aux channels in the source (.nirs aux) are not converted", "procResult (processed output) in the source is not converted"], "types": {"NIRSCWAMPLITUDE": 240}}
- aggregates over recordings: {'data_exact': 15, 'time_equal': 15, 'mne_ok': 15, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 15, 'events_from_reader_stim': 15}

## Tree (top level + first subject; tree total 96 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-2342b
- sub-2986b
- sub-3179a
- sub-3214a
- sub-3238b
- sub-3285a
- sub-3412a
- sub-3506a
- sub-3507a
- sub-3514a
- sub-3529a
- sub-3623a
- sub-3788a
- sub-3893a
- sub-911c
- task-ShapeOrder_events.json
- sub-2342b/nirs/sub-2342b_task-ShapeOrder_channels.tsv
- sub-2342b/nirs/sub-2342b_coordsystem.json
- sub-2342b/nirs/sub-2342b_task-ShapeOrder_events.tsv
- sub-2342b/nirs/sub-2342b_task-ShapeOrder_nirs.json

## dataset_description.json
```
{
  "Name": "Pushing the Boundaries of Background Functional Connectivity for Infant fNIRS Data: Evaluating Alternative Analytical Approaches",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Emberson, Lauren",
    "Fiske, Abigail"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.17605/osf.io/zuprx",
    "https://osf.io/zuprx",
    "https://doi.org/10.31234/osf.io/h5znx"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "9e7e522ee7",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.17605/osf.io/zuprx",
      "URL": "https://osf.io/zuprx"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.31234/osf.io/h5znx)."
}

```
## participants.tsv
```
participant_id
sub-2342b
sub-2986b
sub-3179a
sub-3214a
sub-3238b
sub-3285a
sub-3412a
sub-3506a
sub-3507a
sub-3514a
sub-3529a
sub-3623a
sub-3788a
sub-3893a
sub-911c

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Pushing the Boundaries of Background Functional Connectivity for Infant fNIRS Data: Evaluating Alternative Analytical Approaches

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

This project seeks to undertake a secondary analysis of data reported by Baek et al. (2022) in the Journal of Cognitive Neuroscience. The dataset consists of fNIRS data collected from 34 infants (5 – 7 months) whilst they completed a visual task where videos of temporally predictable or [...]

## Source

- Repository: osf (osf:zuprx)
- Dataset DOI: https://doi.org/10.17605/osf.io/zuprx
- URL: https://osf.io/zuprx
- Creators (repository metadata): Emberson, Lauren; Fiske, Abigail
- Publication year: 2024
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.31234/osf.io/h5znx (Pushing the Boundaries of Background Functional Connectivity for Infant fNIRS Data: Evaluating Alternative Analytical Approaches) [paper link (confirmed, repo;reverse;title)]

## Contents of this copy

- Recordings converted: 15 of 15 selected (nirs files in the release); subjects: 15; total duration: 1.887 h.
- fNIRS recording files found by the census, by format: {'nirs': 15}. Only the nirs files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'mat': 81, 'csv': 74, 'ds_store': 64, 'fig': 43, 'm': 37, 'sd': 25, 'jpg': 22, 'png': 14, 'pdf': 10, 'nii': 8, 'docx': 2, 'xlsx': 1}. They stay available from the source repository.
- Only infants with a Homer .nirs file are converted (15 of 33 listed in participant_data.xlsx). Two infants have only the Hitachi ETG raw .TXT export, others only probe-position files or a ShapeOrder_1.mat; the Data/model folder (head-model digitisation and one model .nirs recording) is excluded. Analysis .mat/.fig/.csv files, MATLAB scripts and figures stay at the source.
- Tasks (BIDS task labels): ShapeOrder.
- Wavelengths (census, nm): 780; 805; 830.
- Signal type (census): Hb concentration (Homer procResult/dc); raw CW intensity (Homer .nirs d).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 3600}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 15 converted subjects. Only participant_id is given as a column; see the notes below for what the release states about the participants.
- Source description: infants aged 5-7 months (34 infants in the original study of Baek et al. 2022), visual task with temporally predictable or unpredictable videos; no per-infant age or sex is given in the release.
- The source participant_data.xlsx gives per-infant trial inclusion (trial indices, original and retained trial counts, percent included) for 33 infants; it is not carried into participants.tsv.

## Conversion

- Homer .nirs files (MATLAB) were written to SNIRF 1.1: raw intensity `d` -> dataTimeSeries (dataType 1), `t` -> time, SD.MeasList -> measurementList, SD.Lambda -> wavelengths, SD.SrcPos/DetPos -> probe positions when non-zero, `s` onsets -> stim groups (CondNames when present). Durations are not stored in Homer `s`, so events.tsv duration is n/a.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 15 of 15 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: Homer .nirs MATLAB v5; aux channels in the source (.nirs aux) are not converted; procResult (processed output) in the source is not converted.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (b) 3D positions, subject/unstated frame.

## Events

- 240 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- trial_type condition_1 and condition_2 are the Homer stim columns of the source files (no condition names stored); the source description and the Baek et al. (2022) paper included in the release describe the predictable and unpredictable video conditions.

## Known gaps

- 18 of the 33 infants in participant_data.xlsx have no .nirs file in the release and are not in this copy (2 have Hitachi .TXT raw exports that the converter cannot read yet)..


```
## sample sub-2342b/nirs/sub-2342b_task-ShapeOrder_nirs.json
```
{
  "TaskName": "ShapeOrder",
  "SamplingFrequency": 13.3333,
  "NIRSChannelCount": 240,
  "NIRSSourceOptodeCount": 24,
  "NIRSDetectorOptodeCount": 24,
  "RecordingDuration": 419.4,
  "RecordingType": "continuous"
}

```
## sample sub-2342b/nirs/sub-2342b_task-ShapeOrder_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 780	NIRSCWAMPLITUDE	S1	D1	780.0	n/a	good
S1_D2 780	NIRSCWAMPLITUDE	S1	D2	780.0	n/a	good
S1_D3 780	NIRSCWAMPLITUDE	S1	D3	780.0	n/a	good
S1_D9 780	NIRSCWAMPLITUDE	S1	D9	780.0	n/a	good
S2_D1 780	NIRSCWAMPLITUDE	S2	D1	780.0	n/a	good
S2_D2 780	NIRSCWAMPLITUDE	S2	D2	780.0	n/a	good
S2_D4 780	NIRSCWAMPLITUDE	S2	D4	780.0	n/a	good
S2_D17 780	NIRSCWAMPLITUDE	S2	D17	780.0	n/a	good
S3_D3 780	NIRSCWAMPLITUDE	S3	D3	780.0	n/a	good
S3_D5 780	NIRSCWAMPLITUDE	S3	D5	780.0	n/a	good
S3_D6 780	NIRSCWAMPLITUDE	S3	D6	780.0	n/a	good
S4_D4 780	NIRSCWAMPLITUDE	S4	D4	780.0	n/a	good
S4_D21 780	NIRSCWAMPLITUDE	S4	D21	780.0	n/a	good
S4_D24 780	NIRSCWAMPLITUDE	S4	D24	780.0	n/a	good
S5_D5 780	NIRSCWAMPLITUDE	S5	D5	780.0	n/a	good
S5_D7 780	NIRSCWAMPLITUDE	S5	D7	780.0	n/a	good
S6_D5 780	NIRSCWAMPLITUDE	S6	D5	780.0	n/a	good
S6_D6 780	NIRSCWAMPLITUDE	S6	D6	780.0	n/a	good
S6_D7 780	NIRSCWAMPLITUDE	S6	D7	780.0	n/a	good
S6_D10 780	NIRSCWAMPLITUDE	S6	D10	780.0	n/a	good
S7_D7 780	NIRSCWAMPLITUDE	S7	D7	780.0	n/a	good
S7_D8 780	NIRSCWAMPLITUDE	S7	D8	780.0	n/a	good
S7_D11 780	NIRSCWAMPLITUDE	S7	D11	780.0	n/a	good
S8_D8 780	NIRSCWAMPLITUDE	S8	D8	780.0	n/a	good
S8_D12 780	NIRSCWAMPLITUDE	S8	D12	780.0	n/a	good
S9_D6 780	NIRSCWAMPLITUDE	S9	D6	780.0	n/a	good
S9_D9 780	NIRSCWAMPLITUDE	S9	D9	780.0	n/a	good
S9_D10 780	NIRSCWAMPLITUDE	S9	D10	780.0	n/a	good
S9_D13 780	NIRSCWAMPLITUDE	S9	D13	780.0	n/a	good
S10_D7 780	NIRSCWAMPLITUDE	S10	D7	780.0	n/a	good
S10_D10 780	NI
```
## sample sub-2342b/nirs/sub-2342b_task-ShapeOrder_events.tsv
```
onset	duration	trial_type	value
54.6	n/a	condition_1	1.0
78.225	n/a	condition_1	1.0
100.725	n/a	condition_1	1.0
126.3	n/a	condition_1	1.0
146.925	n/a	condition_1	1.0
168.525	n/a	condition_1	1.0
194.1	n/a	condition_1	1.0
214.725	n/a	condition_1	1.0
245.625	n/a	condition_2	1.0
262.875	n/a	condition_2	1.0
285.525	n/a	condition_2	1.0
307.125	n/a	condition_2	1.0
331.725	n/a	condition_2	1.0
353.25	n/a	condition_2	1.0
373.875	n/a	condition_2	1.0
396.525	n/a	condition_2	1.0

```
## sample sub-2342b/nirs/sub-2342b_optodes.tsv
```
name	type	x	y	z
S1	source	-49.0	-83.6667	17.6667
S2	source	0.0	-102.333	23.6667
S3	source	-50.6667	-61.6667	52.6667
S4	source	50.6667	-61.6667	52.6667
S5	source	-45.6667	-17.6667	64.3333
S6	source	-62.0	-40.0	48.6667
S7	source	-59.0	3.66667	39.6667
S8	source	-51.0	46.3333	1.66667
S9	source	-23.6667	-44.6667	75.3333
S10	source	-22.6667	10.3333	69.6667
S11	source	0.0	29.0	60.0
S12	source	0.0	64.6667	25.6667
S13	source	-30.6667	-82.3333	47.6667
S14	source	23.6667	-44.6667	75.3333
S15	source	22.6667	10.3333	69.6667
S16	source	-20.3333	50.6667	43.3333
S17	source	0.0	-67.3333	64.3333
S18	source	0.0	-26.3333	78.0
S19	source	43.0	27.3333	46.3333
S20	source	15.6667	72.0	-4.66667
S21	source	62.0	-40.0	48.6667
S22	source	59.0	3.66667	39.6667
S23	source	20.3333	50.6667	43.3333
S24	source	45.6667	-17.6667	64.3333
D1	detector	-28.3333	-103.0	-0.666667
D2	detector	29.3333	-93.3333	26.3333
D3	detector	-29.3333	-93.3333	26.3333
D4	detector	52.3333	-78.3333	-8.33333
D5	detector	-46.3333	-37.3333	64.3333
D6	detector	-59.3333	-64.3333	30.3333
D7	detector	-62.0	-20.3333	46.6667
D8	detector	-55.3333	26.3333	25.6667
D9	detector	0.0	-85.0	47.6667
D10	detector	-28.6667	-62.6667	67.6667
D11	detector	-26.3333	-15.6667	74.3333
D12	detector	0.0	50.3333	45.6667
D13	detector	28.6667	-62.6667	67.6667
D14	detector	26.3333	-15.6667	74.3333
D15	detector	-23.6667	28.6667	59.6667
D16	detector	-19.0	69.0	19.6667
D17	detector	-52.3333	-78.3333	-8.33333
D18	detector	0.0	-46.0	74.0
D19	detector	0.0	7.0	71.0
D20	dete
```
## sample sub-2342b/nirs/sub-2342b_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
