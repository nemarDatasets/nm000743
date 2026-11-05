VERDICT: FIX

# QA review: osf_zuprx (Fiske & Emberson, infant background FC; data of Baek et al. 2022), converter snapshot 4efc8a880f, no dataset config

## Summary
The Homer .nirs -> SNIRF path is exact: 16/16 round trips, 252/252 events, 240 channels (80 pairs x 780/805/830 nm) at 13.33 Hz,
and no dates or names in the outputs. One of the 16 "subjects" is not an infant, though. `sub-p016` is `Data/model/.../ShapeOrder_model.nirs`,
from the `model` folder, which holds head-model digitisation files. `model` is absent from the source participant table (33 infant codes), and the census counts 15.
The README also says nothing about the infant population, the 18 of 33 infants without a .nirs file, or the per-infant trial table.

## Findings

### P1
1. **Non-participant `model` recording converted as a subject** (conv/subject_map.tsv `ShapeOrder_model` -> p016)
   - Evidence: the census record lists `Data/model/ShapeOrder_1/ShapeOrder_model.nirs` among the 16 .nirs files. The `model` folder holds only
     model_loc.txt (landmarks of a model head) and probe/position files (digits.txt, POS.mat, SD.SD). The source `participant_data.xlsx`
     (subName column, 33 rows) has no `model` entry. The census measured 15 participants, and the converter's own report shows `subjects 16 (census measured 15)`.
     Its signal scale also differs from the infant files (sub-p016 mean intensity about 20 vs about 839 for sub-p001). It is
     probably a phantom/model-head or montage test. Either way it is not an infant participant.
   - Fix (config): `exclude_regex` `/model/` (tested: matches only that path) and `subjects_expected` 15 with evidence.

### P2
2. **Population and task not stated**
   - Evidence: the source description (README excerpt) says "fNIRS data collected from 34 infants (5 – 7 months) whilst they completed a visual
     task ...", but participants.tsv/README never state that the participants are infants. All files are named `ShapeOrder_<code>.nirs`, yet the
     task label is `unknown`.
   - Fix (config): `task` "ShapeOrder" (the source file-name label) and a `participants_note` (see config). The forbidden token
     `ShapeOrder` came from the stem-based subject rule. With the subject_regex below (raw code = digits+letter, tested on all 15
     paths), the Labeler adds no forbidden token, so the task label does not trip the privacy gate. Re-run the gate after the change.
3. **README misstates what the release holds about participants and coverage**
   - Evidence: the README says "The release has no per-subject demographic table". That is true for demographics, but `participant_data.xlsx` is a
     per-infant trial-inclusion table (trial indices, original and kept trial counts, percent included) for 33 infants. Only 15 infants
     have a .nirs file. Two more infant folders have only the Hitachi ETG `.TXT` raw export,
     and the rest have positions only or a `ShapeOrder_1.mat`. The source description says 34 infants. The README just says "16 of 16
     selected" with no coverage statement.
   - Fix (config): `not_converted_note` + `known_gaps` (see config). Hitachi `.TXT` reading is NEEDS_CODE.

### P3
4. **Source codes replaced by p###**: the infant codes (digits + a letter) are not personal identifiers, but they fail SAFE_LABEL, so the labels lose their link
   to participant_data.xlsx. The mapping is kept privately, so this is acceptable. NEEDS_CODE: allow `\d{1,5}[a-z]` as a safe code.
5. **Condition names**: trial_type condition_1 / condition_2 (8 each per infant). The source description (predictable vs unpredictable videos) and the included
   Baek et al. 2022 PDF hold the meaning. Add an `events_note` without guessing the mapping.
6. **Positions**: per-infant digitised 3-D positions (mm, frame not stated) are kept as `Other`, which is correct. The release also has polToPOS/
   reference_position files (digitiser output), which could later document the frame.

## Checks performed
- Read the packet, the census row and record (16 paths), conv/subject_map.tsv and forbidden_tokens.txt.
- Listed the source zip per subject folder (36 folders: 33 infant codes, `model`, plus extras). Counted the .nirs (16) and TXT-only (2) folders.
  Read the header keys of one Hitachi .TXT, which holds a measured date and a name field. They are not converted, and I did not copy them.
- Read participant_data.xlsx with openpyxl: header and ID column only (33 codes, no `model`). No values copied.
- Read with h5py the SNIRF files sub-p001 and sub-p016: wavelengths [780, 805, 830] with 80 channels each, metaDataTags MeasurementDate/Time `unknown`,
  stim names condition_1/2, intensity scale.
- Gates: the round trip compares the source reader with the re-read SNIRF (independent), the event counts come from the source stims, validator 0 errors, privacy 0 findings.
  None of the gates checks whether a recording belongs to a participant, which is how `model` passed.
- dataset_description: CC-BY-4.0, authors and the confirmed preprint link are correct.

## Not covered
- What exactly the model recording is (phantom vs test). Reading `ShapeOrder_1.mat` / `.TXT` content beyond headers. The MNE load (coordinator).

## PROPOSED_CONFIG
```json
{
  "formats": ["nirs"],
  "exclude_regex": "/model/",
  "task": "ShapeOrder",
  "subject_regex": "ShapeOrder_(\\d+[a-z])\\.nirs$",
  "subjects_expected": 15,
  "subjects_evidence": "15 infant folders hold a ShapeOrder_<code>.nirs file; the 16th .nirs is in Data/model/ (head-model digitisation folder, not in participant_data.xlsx, which lists 33 infant codes); census measured 15 participants.",
  "participants_note": [
    "Source description: infants aged 5-7 months (34 infants in the original study of Baek et al. 2022), visual task with temporally predictable or unpredictable videos; no per-infant age or sex is given in the release.",
    "The source participant_data.xlsx gives per-infant trial inclusion (trial indices, original and retained trial counts, percent included) for 33 infants; it is not carried into participants.tsv."
  ],
  "events_note": "trial_type condition_1 and condition_2 are the Homer stim columns of the source files (no condition names stored); the source description and the Baek et al. (2022) paper included in the release describe the predictable and unpredictable video conditions.",
  "not_converted_note": "Only infants with a Homer .nirs file are converted (15 of 33 listed in participant_data.xlsx). Two infants have only the Hitachi ETG raw .TXT export, others only probe-position files or a ShapeOrder_1.mat; the Data/model folder (head-model digitisation and one model .nirs recording) is excluded. Analysis .mat/.fig/.csv files, MATLAB scripts and figures stay at the source.",
  "known_gaps": [
    "18 of the 33 infants in participant_data.xlsx have no .nirs file in the release and are not in this copy (2 have Hitachi .TXT raw exports that the converter cannot read yet)."
  ]
}
```

## NEEDS_CODE
- Hitachi ETG `.TXT` raw export reader. It would add 2 infants. Its header holds a measured date and a name field, so the reader must drop both.
- SAFE_LABEL: accept lab codes of the form `\d{1,5}[a-z]` so that labels stay linkable to the source participant tables.
