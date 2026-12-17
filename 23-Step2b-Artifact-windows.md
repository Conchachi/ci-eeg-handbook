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

> [!NOTE]
> **Blink-aware detection (from 17 Dec 2026, commit `d9ebc0e`).** Fz keeps part of every blink after the shared signal is removed, and it alone used to cross the threshold at each blink; the 1-second padding then turned each blink into at least 2 s of lost data. In EEG-23 preop only 37% of the data survived, the vowel oddball recording kept 5%, and apply failed with `there are no trials in the input data`.
> **Now:** a threshold crossing within **0.25 s of a large vertical-eye deflection** (VEOG = Fpz − mean(LO1, LO2), larger than median + 5 robust SD of its absolute value) is **not counted**. Blinks stay in the data and ICA removes them. Electrode pops and movement are still caught. `combined_pipeline('compute', id, visit, struct('blink_aware', false))` restores the earlier rule.
> **Visits computed before this date used the earlier rule** and must be recomputed (and their components reviewed again) to match. Details and test results: [Known issues](40-Known-issues.md).

## Where this differs from common practice

Most published pipelines leave blinks in the data, let ICA learn and remove them, and apply amplitude thresholds **after** ICA. Ours still flags windows **before** ICA, but since 17 Dec 2026 it ignores blinks (see above). A post-ICA amplitude check on all four channels, as HAPPE and MADE do, has not been added. See [Literature and other labs](50-Literature.md).
