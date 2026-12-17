---
title: Literature and other labs
tags: [handbook, references]
---

# Literature and other labs

> [!NOTE]
> These references were found by web search (17 Dec 2026). Only search-result summaries and, for two Iowa papers, the Methods sections were read. **Open the source before quoting it in a methods section.** Not yet found: Luck's ERP guidance, COBIDAS-MEEG, Keil et al. 2014.

## Order of ICA and artifact rejection; blinks

- Makoto Miyakoshi's preprocessing pipeline (a personal recommendation, not official EEGLAB guidance): <https://sccn.ucsd.edu/wiki/Makoto's_preprocessing_pipeline>
- EEGLAB mailing list, "EOG artifact removal before ICA?": do not remove EOG before ICA; ICA needs blink examples. <https://sccn.ucsd.edu/pipermail/eeglablist/2015/009047.html>
- EEGLAB artifact and ICA tutorial: reject large muscle events, keep stereotyped blinks for ICA. <https://sccn.ucsd.edu/githubwiki/files/eeglab2016_tb_artifact_and_ica.pdf>
- EEGLAB list thread on interpolation vs ICA order (2026; opinions differ). <https://sccn.ucsd.edu/pipermail/eeglablist/2026/019038.html>
- Pontifex et al. 2017, automating ICA artifact rejection (topography-only methods can confuse blink components with frontal brain components). <https://pmc.ncbi.nlm.nih.gov/articles/PMC5397386>
- Preprocessing to lessen eye-artifact influence (correction plus rejection did not improve decoding in most cases). <https://arxiv.org/pdf/2411.12092>

## Pipelines that threshold after ICA

- HAPPE (Harvard; high-artifact, short developmental recordings). <https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5835235/>
- MADE (Maryland; developmental EEG). <https://pmc.ncbi.nlm.nih.gov/articles/PMC12758016> (paper not opened)
- Comparison noting HAPPE, MADE and EPOS use fixed thresholds that handle heavy motion poorly. <https://orbi.umons.ac.be/bitstream/20.500.12907/43258/1/LaFisca_HybridPreprocEEG_2022.pdf>

## Cochlear implant artifact methods (other groups)

- ICA for the CI artifact in CAEPs (2006). <https://www.sciencedirect.com/science/article/abs/pii/S1388245706001647>
- CORSICA: component ranking by cross-correlation with the speech stimulus. <https://iopscience.iop.org/article/10.1088/1741-2552/aea36e>
- EEMD-ICA hybrid, CI-affected channels only (IEEE TNSRE 2024). <https://doi.org/10.1109/tnsre.2024.3438149>
- Filtering before ICA affects CI artifact separation (2017). <https://www.rmib.mx/index.php/rmib/article/view/42>

## Iowa (Inyong Choi lab) EEG methods — what could be read

Two 2023 papers; neither lists Francis Smith or Anhyeon Choi as authors.

- Shim et al., *Hearing Research*: <https://pmc.ncbi.nlm.nih.gov/articles/PMC9842477>
- Berger et al., *Ear & Hearing*: <https://pmc.ncbi.nlm.nih.gov/articles/PMC10426791>

| Step | Iowa (as stated in those papers) | This lab |
|---|---|---|
| Channels | 64 or 128 electrodes (about 55 used in Shim) | 5 scalp + 2 mastoid + 4 eye |
| Reference | average of all electrodes (Berger) | forehead lead, else mastoids |
| Filter | 1–50 Hz, 2048-point zero-phase FIR | 1 Hz high-pass (3rd-order Butterworth, forward-backward), 40 Hz low-pass, 60/120 Hz notch |
| Sampling | 2048 Hz, epochs downsampled to 256 Hz | same (ICA at 256 Hz) |
| Pre-ICA window rejection | not stated | yes (Fz/Cz/C3/C4) |
| ICA | EEGLAB, ~60 components, 2–22 removed | FastICA, ~11 components, usually 2–3 removed |
| CI artifact | chosen by eye (sharp, time-locked to onset and offset, consistent across trials, topography) | flagged by tone-locked z and early onset, then reviewed; this lab's ERP ICA is epoch-based following Iowa |
| Blinks | visual inspection of components | automatic \|r\| with eye leads, then review |
| Epoch rejection | 100 µV after ICA (Shim) | 100 µV after ICA |
| Baseline | −200…0 ms | −200…0 ms |
| Analysis site | Cz (Berger) or global field power (Shim) | Fz, Cz |

Shim et al. state that their checks support a negligible CI-artifact effect but that residual artifact cannot be ruled out.

## Spectrograms

- Ng, Jing & Westover 2022: 4 s window, 1 s step spectrograms. <https://pmc.ncbi.nlm.nih.gov/articles/PMC8901534/>
