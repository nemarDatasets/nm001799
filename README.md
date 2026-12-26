[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001799-blue)](https://doi.org/10.82901/nemar.nm001799)

# Data from "Effects of a brief mindfulness-meditation intervention on neural measures of response inhibition in cigarette smokers", Plos One 2017

This raw BIDS dataset contains exactly **50 participants** (`sub-001`..`sub-050`), **0 sessions**, and **50 continuous BrainVision EEG recordings** (`task-gonogo`, `run-01`) totaling **12.6192 hours**. Recordings use a **512 Hz** sampling frequency and have **48 channels per recording**: **32 scalp EEG** channels, **15 external/physiological EEG-typed** channels (`EXG1`..`EXG8`, `GSR1`, `GSR2`, `Erg1`, `Erg2`, `Resp`, `Plet`, `Temp`), and **1 `Status` TRIG** trigger channel.

## Task and events

To address the 2026-12-18 denial, recordings were relabeled from `task-rest` to `task-gonogo` to match the smoking-related Go/NoGo protocol in doi:10.1371/journal.pone.0191661: 2 blocks of 240 trials featuring smoking and neutral picture cues, approximately 24% NoGo and 76% Go trials, a 200 ms cue, a 1000 ms response window, and a 1000-1500 ms inter-trial interval. All 50 recordings represent the 50-participant release from Zenodo doi:10.5281/zenodo.1044036.

BioSemi `Status` trigger events were extracted into `sub-*/eeg/*_task-gonogo_run-01_events.tsv` and documented in `task-gonogo_events.json`. The exact mapping is:

- `1` (`nogo_stim_block1`, 57/subj) and `3` (`nogo_stim_block2`, 58/subj): NoGo stimulus onsets.
- `2` (`go_stim_block1`, 183/subj) and `4` (`go_stim_block2`, 182/subj): Go stimulus onsets.
- `10`/`30`: NoGo correct withhold markers at +1000 ms; `11`/`31`: NoGo commission button presses.
- `20`/`40`: Go omission miss markers at +1000 ms; `21`/`41`: Go correct button presses.
- `250`, `65786`: recording/task start markers.

## Ethics

The local ethics committee approved the protocol of the study (number 2015–7) and participants provided written informed consent.

## Directory layout

```text
LICENSE
dataset_description.json
participants.tsv
participants.json
task-gonogo_events.json
CHANGES
README.md
sub-001/ .. sub-050/
  sub-*/sub-*_scans.tsv
  sub-*/eeg/sub-*_task-gonogo_run-01_channels.tsv
  sub-*/eeg/sub-*_task-gonogo_run-01_eeg.eeg
  sub-*/eeg/sub-*_task-gonogo_run-01_eeg.json
  sub-*/eeg/sub-*_task-gonogo_run-01_eeg.vhdr
  sub-*/eeg/sub-*_task-gonogo_run-01_eeg.vmrk
  sub-*/eeg/sub-*_task-gonogo_run-01_events.tsv
derivatives/neuralreport/
```

There are no custom conversion script directories (`code`) or archived `sourcedata` directories in this deposit.
