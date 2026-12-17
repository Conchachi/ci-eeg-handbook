---
title: 1/f slope (aperiodic activity)
tags: [handbook, analyses, aperiodic]
---

# 1/f slope (aperiodic activity)

Code: `run_aperiodic`, `compute_aperiodic`, `ei_summary` in `postprocess_pipeline.m`.

## The idea

A brain power spectrum has two parts: **rhythms** (bumps, e.g. alpha near 10 Hz) and a smooth **background** that falls as frequency rises, roughly as 1/frequency. On a log–log plot the background is a straight line:

> log₁₀(power) = offset − exponent × log₁₀(frequency)

The **exponent** is the steepness. A steeper slope (bigger exponent) is thought to reflect more inhibition relative to excitation; a flatter slope more excitation or noise. Here it is used as a marker of the **E/I balance** and is compared across groups, tasks and implant course. (Interpretation is a hypothesis of the lab's analysis plan, not a measured fact.)

## How it is computed

For each file (cleaned continuous Branch A data) and each of Fz, Cz, C3, C4:

1. Cut the data into **2 s segments with 50% overlap**.
2. Fit the aperiodic line over **2–40 Hz** with two methods:
   - **IRASA** (primary): separates the fractal background from rhythms by resampling the data, then a log–log line fit gives exponent, offset and R².
   - **FOOOF** (FieldTrip's fixed-mode fit): also gives exponent, offset and R².
3. **FOOOF fits with R² < 0.5 are flagged** (`fooof_qc_flag`), not dropped. IRASA is the headline measure.
4. Files with less than **60 s of clean data** are flagged `low_data` and left out of the statistics.

`ei_summary.csv` then takes the mean exponent over the four electrodes per file, and subtracts the same session's **rest** recording, so the headline number is the **change from rest** for speech and oddball tasks.

## Cautions

- 1/f depends on the **reference** and on remaining artifact (muscle flattens it). Check `frac_removed`.
- The 1 Hz high-pass and 40 Hz low-pass mean the fit uses 2–40 Hz, so a flat line is partly noise.
- Fpz is not used because of blink pickup.
- The **E/I interpretation** needs care; the exponent is also affected by age, task, drowsiness and recording quality.
