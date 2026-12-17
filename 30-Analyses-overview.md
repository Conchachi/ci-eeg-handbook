---
title: Analyses overview
tags: [handbook, analyses]
---

# Analyses overview

After step 4 each session has cleaned data. `postprocess_pipeline('all')` turns it into tables and figures. Per-file results are cached, so a re-run only computes new files. Run `postprocess_pipeline('participant', 'EEG-23')` for one participant; it writes to `post/participants/<id>/` and never changes the group tables.

| Analysis | Command | Question it answers | Note |
|---|---|---|---|
| 1/f slope | `aperiodic` | how "steep" is the background activity (excitation/inhibition balance proxy)? | [31](31-Aperiodic-1f.md) |
| Vigilance | `vigilance` | how alert is the participant over time? | [32](32-Vigilance.md) · provisional weights |
| Alpha / theta / effort | `section2` | does listening effort change alpha and theta as speech gets harder? | [33](33-Alpha-theta-effort.md) |
| ERPs | `erp` | N1, P2, mismatch negativity, and left–right asymmetry | [34](34-ERPs.md) |
| Section 3 | `section3` | ERP asymmetry vs alpha asymmetry | [34](34-ERPs.md) |
| IEEE sentences | `ieee` | EEG vs sentence difficulty and % correct | [35](35-Sentences-and-spectrograms.md) |
| Spectrograms | `spectrogram` | alpha/theta over time | [35](35-Sentences-and-spectrograms.md) |
| Longitudinal | `longitudinal` | change across visits after implantation | [36](36-Statistics.md) |
| Statistics | `stats` | linear mixed models on the above | [36](36-Statistics.md) |
| Publish | `publish` | copy finished tables/figures to the shared folder | new folder each time |

## Which electrodes for what

| Measure | Electrodes | Why |
|---|---|---|
| 1/f exponent | Fz, Cz, C3, C4 (Fpz left out) | Fpz has blink pickup |
| Alpha | Cz, C3, C4 | no posterior electrodes exist |
| Theta | Fz (vigilance); Fz and Cz (sentences) | frontal midline; no electrode feeds both alpha and theta in the vigilance ratio |
| ERPs | Fz, Cz (Cz usually chosen) | with a forehead reference Fz amplitudes are smaller, so the automatic choice picks Cz |
| Asymmetry | C3, C4 | left vs right central |

## Reading any result safely

1. Check the **quality columns** first: `frac_removed` (how much data was removed), `low_data` (<60 s clean), `few_deviants`, `low_confidence` (>25% removed), `fooof_qc_flag`.
2. Check the **reference** used for that session (`reference` in the files table). A one-mastoid session biases C3 vs C4.
3. Remember the **group sizes are small**, so all tests are exploratory; see [Statistics](36-Statistics.md).
4. Read [Known issues](40-Known-issues.md).
