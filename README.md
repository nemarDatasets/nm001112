[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001112-blue)](https://doi.org/10.82901/nemar.nm001112)

# Surface electromyogram (sEMG) dataset recorded from forearm for 9 hand movements and three electrode array positions

Eight-channel forearm surface EMG of 10 able-bodied adults performing 9 hand movements, each recorded at three positions of the electrode array, converted to BIDS-EMG from the Zenodo record of Miljković and Isaković (2020).

## Source

- Zenodo record 4039550, version 1 (published 2020-09-20; it is the only version of the record): https://doi.org/10.5281/zenodo.4039550. Creators: Nadica Miljković, Milica S. Isaković.
- Licence: CC BY 4.0, as stated on the record; this copy is released under the same licence (`License`: CC-BY-4.0).
- Article: Miljković, N. and Isaković, M.S. (2021). Effect of the sEMG electrode (re)placement and feature set size on the hand movement recognition. *Biomedical Signal Processing and Control* 64:102292, https://doi.org/10.1016/j.bspc.2020.102292 (preprint: https://arxiv.org/abs/2005.02105).

## Recording (from the record and the article)

10 healthy volunteers (5 females, 5 males). Eight circular Ag/AgCl surface electrode pairs were placed around the forearm of the dominant arm. Signals were amplified with a gain of 1000 (amplifier by Biovision, Wehrheim, Germany, as named in the article) and sampled at 1000 Hz with 16-bit resolution. Each file holds at least 10 repetitions of one movement, starting from a relaxed resting position. The record and article do not state a reference electrode, hardware filter settings or the unit of the values in the text files.

## Task labels

Each recording is one movement at one electrode array position. The BIDS task label is the source movement code followed by the position code, in lower case (source file `ID<n>_<movement>_<position>.txt` -> `task-<movement><position>`), for example `ID1_3F_P1.txt` -> `sub-01_task-3fp1_emg.bdf`.

Source version: Zenodo record `4039550`, version `v1` (`https://zenodo.org/records/4039550`, DOI: `10.5281/zenodo.4039550`). This conversion covers all 10 subjects and their available forearm sEMG recordings. See [Conversion and what changed](#conversion-and-what-changed) for the conversion notes.

| Code | Movement (record wording) |
|---|---|
| `ps` | spherical power grasp (PS) |
| `3f` | three finger sphere grasp (3F) |
| `pp` | two finger prismatic grasp (PP) |
| `fl` | wrist flexion (FL) |
| `ex` | wrist extension (EX) |
| `rd` | radial deviation (RD) |
| `ud` | ulnar deviation (UD) |
| `pr` | pronation (PR) |
| `su` | supination (SU) |

Positions `p1`, `p2`, `p3` are the three recording positions of the electrode array, P1, P2 and P3 (described in the article).

## What is in this dataset

- 10 participants, `sub-01` to `sub-10` = source folders `ID1` to `ID10`.
- 267 BDF recordings: 27 per participant (9 movements x 3 positions), except `sub-07` with 24, because, as the record states, the three wrist-extension (EX) recordings of ID7 were corrupted.
- 8 EMG channels per recording, `EMG1` to `EMG8` = source columns CH1 to CH8, 1000 Hz. 6.58 h in total (sum of `RecordingDuration`).
- There are no event files: the source text files contain no repetition markers.

## Conversion and what changed

- The source text values were divided by 1000 (the amplifier gain) and written to BDF with MNE-BIDS. Read back (all 267 files compared on 2026-12-05), every value equals the source value / 1000 to within 3e-7 of the source's own units (the source gives 3 or 6 decimal places). Because the source does not state the unit of its values, `units` in `*_channels.tsv` is `n/a`; MNE and other BDF readers return the stored numbers labelled as volts, which is an assumption of this conversion, not a fact from the source. To recover the source numbers, multiply by 1000.
- 84 of the 189.6 million source values, in 23 files of ID5 and ID6, are not plain numbers: 47 empty cells and 14 malformed values (for example `0.0.044778`) were written as 0, and 23 values with a doubled decimal point (for example `0..233209`) were read as the number with one point.
- BDF stores whole seconds, so each file ends with up to 1 s of padding after the last source sample, marked with a `BAD_ACQ_SKIP` annotation; `RecordingDuration` gives the source length.
- No filtering, resampling or re-referencing was applied. No acquisition date is in the source; the BDF start date is a placeholder (1985-01-01) and `acq_time` is `n/a`.
- Not included: the record's `movies hand movements.7z` (nine explanatory videos of the movements) and its `README.txt`.

## Ethics

The article (preprint arXiv:2005.02105) states: "All volunteers signed an Informed Consent and the study was performed in compliance with the Code of Ethics of the University of Belgrade, which provides guidelines for studies involving human beings and is in accordance with the Declaration of Helsinki." `EthicsApprovals` quotes this statement verbatim. Neither the record nor the article names an approving committee or an approval number.

## File organization

- `dataset_description.json`, `CHANGES`, `LICENSE`, `README`, `participants.tsv`, `participants.json`: BIDS root metadata, official CC-BY-4.0 license text, and participant table (`sub-01` through `sub-10`).
- `sub-XX/sub-XX_scans.tsv` and `sub-XX/emg/`: Per-subject BIDS-EMG directories holding 267 `.bdf` recordings (8 EMG channels per recording at 1000 Hz) with `*_emg.json` and `*_channels.tsv` sidecars (no `*_events.tsv` files are present).
- `derivatives/neuralreport/`: Automated NeuralReport quality-control summary (`README.md`, `dataset_description.json`, `report.html`, `summary.json`) generated during curation, not part of the upstream Zenodo release.
