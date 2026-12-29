[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000828-blue)](https://doi.org/10.82901/nemar.nm000828)

# EEG and functional NIRS data during Tetris gameplay across varied difficulty levels (fNIRS subset)

This derivative BIDS-NIRS dataset holds processed fNIRS hemoglobin concentration changes from 13 healthy young adults who played Tetris at three difficulty levels (easy, optimal, hard) in a study of the flow state. It is a conversion of a public figshare release by Saki Watanabe, Tatsuya Suzuki and Yumie Ono.

## Source

- Dataset record: figshare 28571420, version 1, https://doi.org/10.51068/data.abe.28571420.v1
- Licence of the record: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/). The `LICENSE` file holds the licence text.
- Paper: Watanabe S, Suzuki T, Ono Y (2024). Predicting the Intensity of the Flow State Using EEG and fNIRS Biomarkers. Advanced Biomedical Engineering 13:335. https://doi.org/10.14326/abe.13.335

Please cite the dataset record and the paper.

## Ethics

The paper states: "This study was approved by the Ethical Review Committee of Science and Technology, Meiji University (approval number: 22–558)."

## What was converted

- Converted: the 13 fNIRS time-series tables of the release (Table6), one per participant. Participant sex and age come from Table1.
- Not converted: trial order (Table2), flow scores (Table3), visual analog scale time series (Table4), EEG time series (Table5, 6 channels at 500 Hz) and MNI channel coordinates (Table7). They remain available from the figshare record. This copy therefore contains no EEG, although the title of the record names it.
- The source files themselves are not part of this copy.

## Recordings

- 13 participants (`sub-01` to `sub-13`), one recording each, no sessions, task `tetris`, 5.30 hours in total.
- Device: NIRx NIRSport2, 3 x 5 probe over the left prefrontal-parietal region.
- Sampling rate: 10.17 Hz in the paper and the record; the time column of the tables gives 10.1725 Hz, the value used in the sidecars. No resampling was done.
- 66 channels per recording: 22 oxy-Hb (`NIRSCWHBO`), 22 deoxy-Hb (`NIRSCWHBR`) and 22 total-Hb (`MISC`). In each SNIRF file the first data block (`data1`) holds the 44 oxy-Hb and deoxy-Hb channels and the second (`data2`) the 22 total-Hb channels, so a reader that opens only the first block shows 44.

## Processing before release

The signals are not raw light intensities. The figshare record states: "The systemic noise component of the raw fNIRS data was removed using the hemodynamic separation method."

In all 13 recordings deoxy-Hb equals -0.6 times oxy-Hb, so the two series are not independent measurements. The paper used only oxy-Hb for its analysis for this reason.

The conversion to SNIRF and BIDS did not filter, resample, crop or rescale the values.

## Events

Each recording has 12 events, triggers 1 to 12 once each, in three trials. The figshare record gives their meaning:

| trial_type | Meaning |
|---|---|
| 1, 5, 9 | Start of the Tetris task (trials 1, 2, 3) |
| 2, 6, 10 | Start of the rest period after the task |
| 3, 7, 11 | Start of the questionnaire |
| 4, 8, 12 | End of the questionnaire |

The task lasts about 5 minutes, the rest about 30 seconds and the questionnaire about 90 seconds. Durations are n/a because the source marks onsets only. The difficulty of each trial was randomized and is listed in Table2 of the record; it is not coded in `events.tsv`.

## Values not stated by the source

- Hemoglobin unit: the tables give no unit. `mM` was inferred from the size of the values.
- Wavelengths: 760 and 850 nm come from the NIRSport2 specification, not from the record or the paper.
- Optodes: the tables number channels and name no source-detector pairs. The indices `S1_D1` to `S22_D22` are channel numbers, not optode identities, and positions are n/a.

## Files that exist only in earlier commits

Some files were removed from the current tree but remain in earlier commits:

- The article PDF, distributed by J-STAGE under CC BY.
- Three quality-control plots (channel counts, signal-quality histograms, channel standard deviation). They show axes and aggregate values, with no names, dates or photographs.
- The figshare release archive `csvdata.zip` and its unpacked tables (CC BY 4.0).
- A 13-row table pairing each participant number of the release with the same number as BIDS label. It holds no names, initials or dates.

## Other folders

- `code/`: conversion, quality-control and review scripts and reports. The review reports describe the first conversion.
- `derivatives/neuralreport/`: quality-control report.
