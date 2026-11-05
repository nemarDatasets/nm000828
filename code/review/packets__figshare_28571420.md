# Review packet: figshare_28571420

- cid: figshare:28571420 | family: table | census format: generic:csv | device: unknown | licence: CC-BY-4.0 | census hours unknown | census participants unknown
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_28571420/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/ca02b73ce3/scripts/fnirs_bids (commit ca02b73ce3)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/ca02b73ce3/scripts/fnirs_bids/configs/figshare_28571420.json

## Gate report
```json
{
 "id": "figshare_28571420",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 391,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 273,
   "warning:JSON_KEY_RECOMMENDED": 118
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 13,
  "ok": 13,
  "data_exact": 13,
  "n_times_ok": 13,
  "time_equal": 13,
  "mne_ok": 0
 },
 "events": {
  "expected": 156,
  "tsv": 156,
  "src_stim_rows": 156,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0,
  "onsets_beyond_recording": 0,
  "onset_unparsable": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 84,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 84,
 "bytes": 106998348,
 "subjects": 13,
 "hours": 5.296,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format table; formats seen {'table': 13, 'duplicates_by_fingerprint': 0}; selected 13; ok 13; fail 0; subjects 13 (census measured unknown); hours 5.296; subject rules {'regex': 13}
- errors: 0
- first and last recordings (of 13):
  - {"bids": "sub-01/nirs/sub-01_task-tetris_nirs.snirf", "n_times_src": 14606, "n_times_out": 14606, "n_ch_src": 66, "data_exact": true, "time_equal": true, "events_src": 12, "events_tsv": 12, "events_from": "reader_stim", "fs": 10.1725, "duration_s": 1435.83, "pos_dim": 0, "mne_ok": false, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers"], "types": {"NIRSCWHBO": 22, "NIRSCWHBR": 22, "MISC": 22}}
  - {"bids": "sub-10/nirs/sub-10_task-tetris_nirs.snirf", "n_times_src": 14642, "n_times_out": 14642, "n_ch_src": 66, "data_exact": true, "time_equal": true, "events_src": 12, "events_tsv": 12, "events_from": "reader_stim", "fs": 10.1725, "duration_s": 1439.37, "pos_dim": 0, "mne_ok": false, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers"], "types": {"NIRSCWHBO": 22, "NIRSCWHBR": 22, "MISC": 22}}
  - {"bids": "sub-11/nirs/sub-11_task-tetris_nirs.snirf", "n_times_src": 14645, "n_times_out": 14645, "n_ch_src": 66, "data_exact": true, "time_equal": true, "events_src": 12, "events_tsv": 12, "events_from": "reader_stim", "fs": 10.1725, "duration_s": 1439.66, "pos_dim": 0, "mne_ok": false, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers"], "types": {"NIRSCWHBO": 22, "NIRSCWHBR": 22, "MISC": 22}}
  - {"bids": "sub-08/nirs/sub-08_task-tetris_nirs.snirf", "n_times_src": 15062, "n_times_out": 15062, "n_ch_src": 66, "data_exact": true, "time_equal": true, "events_src": 12, "events_tsv": 12, "events_from": "reader_stim", "fs": 10.1725, "duration_s": 1480.65, "pos_dim": 0, "mne_ok": false, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers"], "types": {"NIRSCWHBO": 22, "NIRSCWHBR": 22, "MISC": 22}}
  - {"bids": "sub-09/nirs/sub-09_task-tetris_nirs.snirf", "n_times_src": 15328, "n_times_out": 15328, "n_ch_src": 66, "data_exact": true, "time_equal": true, "events_src": 12, "events_tsv": 12, "events_from": "reader_stim", "fs": 10.1725, "duration_s": 1506.8, "pos_dim": 0, "mne_ok": false, "notes": ["signal table without a probe layout: source/detector indices are the table channel numbers"], "types": {"NIRSCWHBO": 22, "NIRSCWHBR": 22, "MISC": 22}}
- aggregates over recordings: {'data_exact': 13, 'time_equal': 13, 'mne_ok': 0, 'optodes_differ_from_first_run': 0, 'pos_dim_0': 13, 'events_from_reader_stim': 13}

## Tree (top level + first subject; tree total 84 files)
- .bidsignore
- .git
- .gitignore
- .nemar
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-06
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- task-tetris_events.json
- sub-01/nirs/sub-01_task-tetris_events.tsv
- sub-01/nirs/sub-01_coordsystem.json

## dataset_description.json
```
{
  "Name": "EEG and functional NIRS data during Tetris gameplay across varied difficulty levels",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Saki Watanabe",
    "Tatsuya Suzuki",
    "Yumie Ono"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.51068/data.abe.28571420.v1",
    "https://doi.org/10.14326/abe.13.335"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "ca02b73ce3",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.51068/data.abe.28571420.v1"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.14326/abe.13.335)."
}

```
## participants.tsv
```
participant_id	sex	age
sub-01	F	20
sub-02	F	30
sub-03	M	20
sub-04	F	21
sub-05	F	21
sub-06	F	23
sub-07	F	24
sub-08	M	23
sub-09	M	23
sub-10	F	22
sub-11	M	21
sub-12	M	22
sub-13	M	22

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  },
  "sex": {
    "Description": "Sex as given in the source"
  },
  "age": {
    "Description": "Age as given in the source (participants.tsv, or the recording file header)",
    "Units": "year"
  }
}

```
## README
```
# EEG and functional NIRS data during Tetris gameplay across varied difficulty levels

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Source

- Repository: figshare (figshare:28571420)
- Dataset DOI: https://doi.org/10.51068/data.abe.28571420.v1
- Authors (from the source dataset description; the repository account list differs): Saki Watanabe; Tatsuya Suzuki; Yumie Ono
- Publication year: 2025
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/)
- Associated paper: doi:10.14326/abe.13.335 (Predicting the Intensity of the Flow State Using EEG and fNIRS Biomarkers) [paper link (confirmed, repo)]

## Contents of this copy

- Recordings converted: 13 of 13 selected (table files in the release); subjects: 13; total duration: 5.296 h.
- fNIRS recording files found by the census, by format: {'table': 13}. Only the table files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 42}. They stay available from the source repository.
- Tasks (BIDS task labels): tetris.
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBO': 286, 'NIRSCWHBR': 286, 'MISC': 286}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 13 converted subjects. Columns sex, age come from the source participants.tsv or the recording file headers (13 subjects).
- sex and age from Table1 Participant information.csv of the release

## Conversion

- signal tables were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR/HbT; BIDS types NIRSCWHBO/NIRSCWHBR, HbT as MISC); values are unchanged. The tables carry no probe pair list, so source/detector indices are the channel numbers of the export (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a). Event codes from the marker (or Task) column became stim groups.
- Per-subject fNIRS csv (Table6): header 'time [s],trigger,ch<k>: oxy-Hb,ch<k>: deoxy-Hb,ch<k>: total-Hb' for 22 channels, time step 0.0983 s; trigger column holds event codes.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 0 of 13 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: signal table without a probe layout: source/detector indices are the table channel numbers.

## Known issues

- 13 of 13 converted files do not open with mne.io.read_raw_snirf (MNE-Python): the SNIRF files carry no probe wavelengths and mne.io.read_raw_snirf needs at least two (the BIDS validator accepts them).
- The release does not state the unit of the HbO/HbR/HbT values: channels.tsv gives units n/a and the values are stored as released (their magnitudes alone do not identify the unit).

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (e) none.

## Events

- 156 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- trial_type is the raw trigger code (1-12, once each per run); the release does not define the codes. The order of the three difficulty levels (easy/optimal/hard) per subject is in Table2 Trial order.csv and flow scores in Table3 Flow score.csv of the source; neither is mapped to events.

## Known gaps

- Hb unit not stated in the header (EEG columns state uV, Hb columns state none); no README in the release.
- no source/detector pairs in the table (channel k = ch<k>); per-subject MNI channel coordinates (Table MNI coordinate csv) not converted.
- EEG (Table5, 6 channels, 500 Hz) and VAS (Table4) time series of the same sessions are other modalities and not converted; trial order/flow score tables not mapped to events.


```
## sample sub-01/nirs/sub-01_task-tetris_nirs.json
```
{
  "TaskName": "tetris",
  "SamplingFrequency": 10.1725,
  "NIRSChannelCount": 44,
  "NIRSSourceOptodeCount": 22,
  "NIRSDetectorOptodeCount": 22,
  "RecordingDuration": 1435.83,
  "RecordingType": "continuous",
  "MiscChannelCount": 22
}

```
## sample sub-01/nirs/sub-01_task-tetris_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 hbo	NIRSCWHBO	S1	D1	n/a	n/a	good
S1_D1 hbr	NIRSCWHBR	S1	D1	n/a	n/a	good
S1_D1 hbt	MISC	S1	D1	n/a	n/a	good
S2_D2 hbo	NIRSCWHBO	S2	D2	n/a	n/a	good
S2_D2 hbr	NIRSCWHBR	S2	D2	n/a	n/a	good
S2_D2 hbt	MISC	S2	D2	n/a	n/a	good
S3_D3 hbo	NIRSCWHBO	S3	D3	n/a	n/a	good
S3_D3 hbr	NIRSCWHBR	S3	D3	n/a	n/a	good
S3_D3 hbt	MISC	S3	D3	n/a	n/a	good
S4_D4 hbo	NIRSCWHBO	S4	D4	n/a	n/a	good
S4_D4 hbr	NIRSCWHBR	S4	D4	n/a	n/a	good
S4_D4 hbt	MISC	S4	D4	n/a	n/a	good
S5_D5 hbo	NIRSCWHBO	S5	D5	n/a	n/a	good
S5_D5 hbr	NIRSCWHBR	S5	D5	n/a	n/a	good
S5_D5 hbt	MISC	S5	D5	n/a	n/a	good
S6_D6 hbo	NIRSCWHBO	S6	D6	n/a	n/a	good
S6_D6 hbr	NIRSCWHBR	S6	D6	n/a	n/a	good
S6_D6 hbt	MISC	S6	D6	n/a	n/a	good
S7_D7 hbo	NIRSCWHBO	S7	D7	n/a	n/a	good
S7_D7 hbr	NIRSCWHBR	S7	D7	n/a	n/a	good
S7_D7 hbt	MISC	S7	D7	n/a	n/a	good
S8_D8 hbo	NIRSCWHBO	S8	D8	n/a	n/a	good
S8_D8 hbr	NIRSCWHBR	S8	D8	n/a	n/a	good
S8_D8 hbt	MISC	S8	D8	n/a	n/a	good
S9_D9 hbo	NIRSCWHBO	S9	D9	n/a	n/a	good
S9_D9 hbr	NIRSCWHBR	S9	D9	n/a	n/a	good
S9_D9 hbt	MISC	S9	D9	n/a	n/a	good
S10_D10 hbo	NIRSCWHBO	S10	D10	n/a	n/a	good
S10_D10 hbr	NIRSCWHBR	S10	D10	n/a	n/a	good
S10_D10 hbt	MISC	S10	D10	n/a	n/a	good
S11_D11 hbo	NIRSCWHBO	S11	D11	n/a	n/a	good
S11_D11 hbr	NIRSCWHBR	S11	D11	n/a	n/a	good
S11_D11 hbt	MISC	S11	D11	n/a	n/a	good
S12_D12 hbo	NIRSCWHBO	S12	D12	n/a	n/a	good
S12_D12 hbr	NIRSCWHBR	S12	D12	n/a	n/a	good
S12_D12 hbt	MISC	S12	D12	n/a	n/a	good
S13_D13 hbo	NIRSCWHBO	S13	D13	n/a	n/a	good
S13_D13 hbr	NIRSCWH
```
## sample sub-01/nirs/sub-01_task-tetris_events.tsv
```
onset	duration	trial_type	value
57.50783992	n/a	1	1.0
359.6943359	n/a	2	1.0
392.921088	n/a	3	1.0
488.767488	n/a	4	1.0
521.99424	n/a	5	1.0
826.4417281	n/a	6	1.0
859.275264	n/a	7	1.0
952.3691521	n/a	8	1.0
985.6942079	n/a	9	1.0
1289.25696	n/a	10	1.0
1329.168384	n/a	11	1.0
1424.228352	n/a	12	1.0

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z	template_x	template_y	template_z
S1	source	n/a	n/a	n/a	n/a	n/a	n/a
S2	source	n/a	n/a	n/a	n/a	n/a	n/a
S3	source	n/a	n/a	n/a	n/a	n/a	n/a
S4	source	n/a	n/a	n/a	n/a	n/a	n/a
S5	source	n/a	n/a	n/a	n/a	n/a	n/a
S6	source	n/a	n/a	n/a	n/a	n/a	n/a
S7	source	n/a	n/a	n/a	n/a	n/a	n/a
S8	source	n/a	n/a	n/a	n/a	n/a	n/a
S9	source	n/a	n/a	n/a	n/a	n/a	n/a
S10	source	n/a	n/a	n/a	n/a	n/a	n/a
S11	source	n/a	n/a	n/a	n/a	n/a	n/a
S12	source	n/a	n/a	n/a	n/a	n/a	n/a
S13	source	n/a	n/a	n/a	n/a	n/a	n/a
S14	source	n/a	n/a	n/a	n/a	n/a	n/a
S15	source	n/a	n/a	n/a	n/a	n/a	n/a
S16	source	n/a	n/a	n/a	n/a	n/a	n/a
S17	source	n/a	n/a	n/a	n/a	n/a	n/a
S18	source	n/a	n/a	n/a	n/a	n/a	n/a
S19	source	n/a	n/a	n/a	n/a	n/a	n/a
S20	source	n/a	n/a	n/a	n/a	n/a	n/a
S21	source	n/a	n/a	n/a	n/a	n/a	n/a
S22	source	n/a	n/a	n/a	n/a	n/a	n/a
D1	detector	n/a	n/a	n/a	n/a	n/a	n/a
D2	detector	n/a	n/a	n/a	n/a	n/a	n/a
D3	detector	n/a	n/a	n/a	n/a	n/a	n/a
D4	detector	n/a	n/a	n/a	n/a	n/a	n/a
D5	detector	n/a	n/a	n/a	n/a	n/a	n/a
D6	detector	n/a	n/a	n/a	n/a	n/a	n/a
D7	detector	n/a	n/a	n/a	n/a	n/a	n/a
D8	detector	n/a	n/a	n/a	n/a	n/a	n/a
D9	detector	n/a	n/a	n/a	n/a	n/a	n/a
D10	detector	n/a	n/a	n/a	n/a	n/a	n/a
D11	detector	n/a	n/a	n/a	n/a	n/a	n/a
D12	detector	n/a	n/a	n/a	n/a	n/a	n/a
D13	detector	n/a	n/a	n/a	n/a	n/a	n/a
D14	detector	n/a	n/a	n/a	n/a	n/a	n/a
D15	detector	n/a	n/a	n/a	n/a	n/a	n/a
D16	detector	n/a	n/a	n/a	n/a	n/a	n/a
D17	detector	n/a	n/a	n/a	n/a	n/a	n/a
D18	detector	n/a	n/a	n/a	n/a	n/a	n/a
D19	detector	n/a	n/a	n/a	n/a	n/a	
```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "n/a",
  "NIRSCoordinateSystemDescription": "The source file stores no optode positions; optodes.tsv coordinates are n/a."
}

```
