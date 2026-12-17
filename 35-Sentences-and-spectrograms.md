---
title: Sentences in noise (IEEE) and spectrograms
tags: [handbook, analyses, speech, spectrogram]
---

# Sentences in noise (IEEE) and spectrograms

Code: `run_ieee`, `run_spectrogram`, `run_sentence_tfr` in `postprocess_pipeline.m`.

## IEEE sentences

Participants hear IEEE sentences in quiet and in noise. The signal-to-noise ratio (SNR) is **set per visit from the participant's own performance** (REDCap fields `snr_medium` and `snr_hard`), so files are compared by **relative difficulty**:

| Label | Meaning |
|---|---|
| quiet | sentences in quiet |
| medium | the easier SNR of that visit |
| hard | the harder SNR of that visit |

Two sets of outcomes per file:

- **Sentence-locked** (Branch C): N1/P2 at Cz after sentence onset; central alpha and frontal theta change (dB) during the sentence compared with the pre-sentence baseline.
- **Whole-file** (Section 2): Cz alpha and Fz theta, dB re the visit's rest.

Percent-correct scores come from `behavior_ieee.csv`, made from a REDCap export by `redcap_to_behavior.py`, which copies **only** study ID, visit, implant side, and IEEE scores/SNRs (no dates of birth, addresses or notes). Commands:

```text
python redcap_to_behavior.py <REDCap export.csv> <output_root>\behavior_ieee.csv
```

## Spectrograms

A **spectrogram** shows how power in each frequency changes over time. Here:

- **Window and step:** 4 s Hann window, 1 s step, in dB (following Ng, Jing & Westover 2022, [PMC8901534](https://pmc.ncbi.nlm.nih.gov/articles/PMC8901534/)).
- **Frequency range:** up to 30 Hz.
- **Per file:** frontal theta (Fz), central alpha (Cz, C3, C4), and band-power traces; gaps where artifact was removed are left blank.
- **Group averages** by visit, and **sentence-onset time-frequency grids** (4–30 Hz) from Branch C, in a grid of rows = visit and columns = group.
- Per-file figures are made for one participant by default and off for the whole group (they are slow, ~10 s each) unless requested.

Output folder: `Figures/Combined/post/spectrograms`.

## Cautions

- Spectrograms of data with removed stretches have gaps; interpret group averages only where most participants contribute.
- The trigger marks sentence onset to within about 20 ms in new-format recordings (checked in one participant). Older recordings may differ.
