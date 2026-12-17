---
title: Alpha, theta and listening effort
tags: [handbook, analyses, alpha, theta]
---

# Alpha, theta and listening effort

Code: `run_section2`, `alpha_cai`, `run_section3` in `postprocess_pipeline.m`.

## The idea

When speech is harder to understand (more noise), listeners work harder. In the literature, **alpha** power over parietal/central regions and **frontal theta** change with that effort. We look at whether these change across task difficulty and across the implant course.

## Conditions compared

`rest`, `ieee` (sentences in quiet), `snr10`, `snr4` (and the other SNR levels where present). Each is compared with the **same visit's rest** recording, so each number is a **change from rest in dB**.

## Measures

| Measure | Definition |
|---|---|
| **Resting PSD** (2.1) | power spectrum at Cz and Fz during rest |
| **Effort Index** (2.2) | quiet minus rest, within the visit |
| **Alpha CAI** (2.3) | alpha asymmetry, `(C3 − C4) / (\|C3\| + \|C4\|)`; positive = more alpha on the left |
| **SNR gradient** (2.4) | Cz alpha and Fz theta (dB re rest) as SNR gets harder |
| **Section 3** | ERP CAI compared with alpha CAI at +4 dB |

The Section-2 results cache is saved in the **same format** as the older `psd_cache_full_cohort.mat`, so the older figure scripts run on it unchanged.

## Cautions

- **Alpha is central**, not parietal, so it also contains the sensorimotor mu rhythm.
- Asymmetry (CAI) depends on the **reference**. A one-mastoid reference biases C3 vs C4. Flag those sessions.
- Files with more than 25% of the recording removed are marked **low confidence**.
- The 4 s spectral windows leave gaps where data were removed (blank in figures).
