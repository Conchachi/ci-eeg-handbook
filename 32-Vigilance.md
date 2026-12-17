---
title: Vigilance (alertness) scoring
tags: [handbook, analyses, vigilance]
---

# Vigilance (alertness) scoring

Code: `run_vigilance`, `score_vigilance`, `eye_events` in `postprocess_pipeline.m`.

> [!WARNING]
> The weights are **provisional and unvalidated**. Treat this as exploratory.

## The idea

When someone gets drowsy, alpha tends to rise or slow, theta rises, the 1/f slope changes, and slow rolling eye movements appear. The score combines these within each recording.

## How it is computed

Per **4.5 s epoch** of a cleaned recording:

1. **Alpha** power (8–12 Hz, mean of Cz, C3, C4) and **theta** power (4–8 Hz, Fz) from a spectrum.
2. **Alpha/theta ratio**, log-transformed and **z-scored within the file**.
3. **Aperiodic exponent** per epoch (2–40 Hz, alpha and theta bins excluded so it is independent of the two band powers), expressed relative to the file's median.
4. **Eye events** from the original (not ICA-cleaned) eye leads:
   - **Blinks**: events on the mean of the two below-eye leads (LO1, LO2) shorter than 400 ms.
   - **Slow eye movements (SEM)**: events on HEOG (IO1 − IO2) lasting 400 ms or more.
   - Threshold: median + 5 robust SD over the file.
5. Combine: `raw = z − 0.5 × (how much flatter than median) − 1.0 × (any SEM in epoch)`, then a logistic function maps to a 0–1 **vigilance index**.
6. **Stage**: Alert (index > 0.66 and no SEM), Drowsy (index < 0.33 or any SEM), otherwise Transitional.

Per file, `vigilance_files.csv` gives the share of epochs in each stage.

## Cautions

- Alpha is **central** (Cz/C3/C4), partly mu rhythm, so the alpha/theta ratio is a **noisier** alertness marker than occipital alpha.
- Because the ratio is z-scored within each file, the file's mean index sits near 0.5 **by construction**. It ranks epochs inside a file; it is **not comparable across files**.
- The 1 Hz high-pass removes much of the slowest eye rolling, so SEM counts are under-estimated.
- A check run on a visit with a noted episode of falling asleep (`vigcheck`) is available to sanity-test the scoring.
