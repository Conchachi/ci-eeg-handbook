---
title: EEG Handbook — Home
tags: [eeg, handbook, index]
---

# EEG Handbook (Jiam / Barrett lab, cochlear implant EEG study)

This handbook explains, from the beginning, how a raw EEG recording from this study becomes a result in a figure or a statistics table. It assumes **no background in EEG, signal processing or MATLAB**. Each note explains one component: what it is, why it exists, exactly what our code does, and what can go wrong.

> [!NOTE]
> **How current is this?** Written 17 Dec 2026 against the `eeg_pipeline` folder on branch `claude/lab-workflow-comparison-010c94` (commit `2c996e1`). Numbers in tables (thresholds, windows) are copied from the code, so if the code changes, update the note and add a line to the [change log](99-Change-log.md).
> Every claim marked **(check)** was inferred and not verified in the code or the data.

## Read in this order if you are new

1. [EEG basics](10-EEG-basics.md) — what the signal is, and the handful of ideas everything else depends on.
2. [The study and the recordings](11-Study-and-recordings.md) — who is recorded, what they hear, which electrodes exist.
3. [Pipeline overview](20-Pipeline-overview.md) — the whole path on one page.
4. The steps, in order:
   - [Step 1 — Find recordings (manifest)](21-Step1-Find-recordings.md)
   - [Step 2a — Load, filter, re-reference](22-Step2a-Load-filter-reference.md)
   - [Step 2b — Artifact windows and bad channels](23-Step2b-Artifact-windows.md)
   - [Step 2c — ICA](24-Step2c-ICA.md)
   - [Step 3 — Reviewing components](25-Step3-Reviewing-components.md)
   - [Step 4 — Apply: the three branches](26-Step4-Apply-and-branches.md)
5. The analyses that use the cleaned data:
   - [Analyses overview](30-Step5-Analyses-overview.md)
   - [1/f slope (aperiodic activity)](31-Aperiodic-1f.md)
   - [Vigilance (alertness) scoring](32-Vigilance.md)
   - [Alpha, theta and listening effort](33-Alpha-theta-effort.md)
   - [Evoked responses: N1, P2, MMN, CAI](34-ERPs.md)
   - [Sentences in noise (IEEE) and spectrograms](35-Sentences-and-spectrograms.md)
   - [Statistics](36-Statistics.md)
6. [Known issues and open questions](40-Known-issues.md) — read before trusting any number.
7. [Literature and other labs](50-Literature.md)
8. [Glossary](90-Glossary.md)

## Using this handbook in Obsidian and on GitHub

See [Obsidian and GitHub workflow](01-Obsidian-and-GitHub.md). Short version: open this folder as an Obsidian vault, edit notes there, commit and push with git. Links are ordinary relative markdown links so they work in both places.

## Rules for everything written here

- **Study IDs only** (e.g. `EEG-23`, `NH-05`). Never names, dates of birth, or anything that identifies a person.
- **Never put raw data, the manifest, or results tables in this folder.** Those live on Box.
- If you change a processing rule, say in the [change log](99-Change-log.md) which results are affected.
