---
title: "Step 2b — Artifact windows and bad channels"
tags: [handbook, pipeline, artifacts]
---

# Step 2b — Artifact windows and bad channels

Code: `interpolate_bad_channels.m`, `reject_artifact_windows.m`, and `detection_copy` in `combined_pipeline.m`.

This step runs **before ICA**. It looks for two kinds of problem: a **channel that is bad for the whole recording**, and **short bursts** (pops, movement) that should not feed ICA or the analyses.

## The "detection copy"

Detection does not use the data as-is. It uses a copy where **Fz, Cz, C3 and C4 each have their shared signal removed** (the median of those four channels is subtracted at every sample). Reason: the forehead reference puts the same blink on every channel; subtracting what all four share removes it, so that only a problem in **one** electrode stands out. Fpz, M1, M2 and the eye leads are not used for detection (blinks and eye movements are expected there).

## Bad channels (whole recording)

`interpolate_bad_channels` compares each channel's typical size (median absolute deviation, MAD) against the others and against an absolute ceiling. A channel is bad when it is far larger than the rest, or exceeds the threshold for a large share of the recording. With only four channels the rules are strict:

- at most **one** channel is repaired (replaced by the average of its neighbours);
- if **more than one** is bad, the file is **excluded**.

## Short bursts (artifact windows)

`reject_artifact_windows` marks a stretch as bad when **any** of the four channels exceeds:

> median ± 8 × 1.4826 × MAD of that channel

MAD is a robust measure of spread (unlike the standard deviation it is not inflated by the very artifacts we are looking for). Then:

1. every flagged sample gets **1 second of padding on each side**;
2. what remains are "good" stretches; any shorter than **2 seconds is dropped**;
3. the fraction removed is saved per file (`frac_removed`).

The good stretches become the "good" mask used everywhere downstream: ICA training, continuous output, epoch rejection.

## What this removes in practice

For most recordings 5–15% of the data is removed (median across visits is about 10%). In some visits it is far more — see below.

> [!WARNING]
> **Known issue: Fz and blinks.** In a few visits (EEG-23 preop, EEG-19 1mo, NH-10, EEG-09 preop, EEG-22 1mo, …) most of the recording is removed. The cause found so far: after the shared signal is removed, **Fz still carries part of each blink** (it is closest to the eyes) while Cz, C3 and C4 are quiet, so Fz alone triggers the 8 × MAD threshold at every blink. The 1-second padding on both sides then turns each blink into ≥2 seconds of lost data, and gaps shorter than 2 s are dropped. In EEG-23 preop's vowel oddball recording 95% was removed, leaving 2 clean epochs and an error at apply time (`there are no trials in the input data`).
> Details and options: [Known issues](40-Known-issues.md).

## Where this differs from common practice

Most published pipelines leave blinks in the data, let ICA learn and remove them, and apply amplitude thresholds **after** ICA. Ours flags windows **before** ICA with a detector that sees blinks in Fz. See [Literature and other labs](50-Literature.md).
