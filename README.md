[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000995-blue)](https://doi.org/10.82901/nemar.nm000995)

# EEG+NIRS data set (scrolling text reading paradigm, fNIRS subset)

NEMAR BIDS release of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). Please cite the original release.

## Dataset type: derivative

- Preprocessed/epoched as released by the depositor: this copy converts the released derivative files, not a raw recording. The release holds only trial segments: one array of 120 trials x 250 samples x 18 channels per subject (Subject<k>_<oxy|deoxy|total>.mat, one chromophore per subject). The continuous recordings and the trial labels are not in the release. The paper describes a 2nd-order band-stop filter for EEG and NIRS; whether it was applied to the released arrays is not stated.
- dataset_description.json therefore says DatasetType "derivative", with this statement in GeneratedBy.
- Each released epoch (trial segment) is its own run (sidecar RecordingType "epoched"); epochs are separate segments, they were not joined, and the time between them is not in the release.

## Description (from the source, reviewed)

The EEG+NIRS dataset was collected at Atatürk University, Faculty of Sports Science. Eight healthy volunteers (five males and three females), aged between 19 and 38 years, participated in the experiments, conducted in 2022 (repository description; exact recording dates left out).


## Citation and contact

EBRU ERGUN. "EEG+NIRS data set". https://data.mendeley.com/datasets/npc3gjmd44. This deposit is a signal-identical BIDS conversion of that release.

## Source

- Repository: mendeley (mendeley:npc3gjmd44)
- Dataset DOI: https://doi.org/10.17632/npc3gjmd44
- URL: https://data.mendeley.com/datasets/npc3gjmd44
- Creators (repository metadata): ERGUN, EBRU
- Publication year: 2025
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1371/journal.pone.0334784 (A novel scrolling text reading paradigm for improving the performance of multiclass and hybrid brain computer interface systems) [paper link (confirmed, reverse)]


## Licence and ethics status (2026-12-02)

- Licence recorded for this deposit: CC-BY-4.0 (matching the upstream Mendeley Data record doi:10.17632/npc3gjmd44, Creative Commons Attribution 4.0 International).
- Ethics approvals recorded in dataset_description.json: The study protocol was reviewed and approved by the Karadeniz Technical University Ethics Committee, guaranteeing adherence to ethical guidelines and protection of participants’ rights throughout the research process. The study was conducted according to the tenets of the Declaration of Helsinki [ 20 ] and was approved by the Ethics Committee of Karadeniz Technical University. (Europe PMC PMC12614623 (doi:10.1371/journal.pone.0334784)).


## At a glance

- 6 participant(s); 720 SNIRF recording(s); task(s): scrollingtext; sampling 10.17 Hz (conversion is signal-identical; details in Conversion below).

## Contents of this copy

- Recordings converted: 720 of 720 selected (table files in the release); subjects: 6; total duration: 4.916 h.
- fNIRS recording files found by the census, by format: {'table': 6}. Only the table files were converted.
- Subject1_eeg.mat and Subject2_eeg.mat (EEG trial arrays, 120 x 6000 x 31) are not fNIRS and are not converted.
- Tasks (BIDS task labels): scrollingtext.
- Signal type (census): Hb concentration (table names/headers).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWHBR': 6480, 'MISC': 4320, 'NIRSCWHBO': 2160}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 6 converted subjects. Only participant_id is given as a column; see the notes below for what the release states about the participants.
- The paper states eight participants; the release holds NIRS trial files for six subject numbers (1, 2, 3, 4, 6, 7), each with one chromophore (HbR for 1, 2, 4; HbO for 6; HbT for 3, 7).

## Conversion

- Epoch-only release files (each epoch written as its own run) were written to SNIRF 1.1. Hemoglobin columns became processed channels (SNIRF dataType 99999 with dataTypeLabel HbO/HbR/HbT; BIDS types NIRSCWHBO/NIRSCWHBR, HbT as MISC); values are unchanged. The release states no source-detector pair per channel (the paper states 18 channels from 8 emitters and 8 detectors), so source/detector indices are the channel numbers of the arrays (S<k>_D<k>), not optode identities; no positions are stored (optodes n/a).
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled by this conversion (the released files are already processed by the depositor, see Dataset type). The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.
- Notes from the readers: Hb kind from the file name (HbO only in this file); Hb kind from the file name (HbR only in this file); Hb kind from the file name (HbT only in this file); one 250-sample epoch of an epochs x time x channels array per run; time = sample index / 10.17 Hz from the first sample of the epoch (paper PMC12614623: 'the NIRS data set consisted of 120 trials and 18 channels at a sampling rate of 10.17 Hz, also with a duration of 24-sec'); the epoch onset relative to the task is not stated in the release; signal arrays without a probe layout: source/detector indices are the channel numbers.

## Known issues

- The Hb unit is not stated in the release (channels.tsv units n/a).
- The probe wavelengths are not stated in the release or the paper (the paper names a NIRx device only), so the SNIRF files carry no wavelengths.
- Trial class labels (scroll direction) are not in the release, so the runs carry no events.
- 250 samples at the stated 10.17 Hz span 24.6 s; the paper says 24 s per trial.

## Optode positions

- The converted recording files carry no optode positions. Probe layouts or positions kept in other files of the release (for example probeInfo.mat or layout files) are not converted; optodes.tsv lists the optodes with n/a coordinates.
- Census position class: (e) none.

## Events

- 0 events over all runs.
- The converted files carry no events. The release stores no trial labels; the paper states four scroll-direction classes (right, left, up, down) presented in randomized order, six sessions of 20 trials per participant.

## Known gaps

- Epoch-only release: no continuous recording; each run is one released trial (run number = trial index in the array, 1.120); the order of trials across the paper's six sessions is not stated.
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- `mne.io.read_raw_snirf` (MNE-Python 1.13.2) still does not open these files because of their content (a data type or chromophore set the released reader does not accept; see mne-tools/mne-python pull requests 14562 and 14608). h5py or a SNIRF library reads them; they pass the pysnirf2 validator.
