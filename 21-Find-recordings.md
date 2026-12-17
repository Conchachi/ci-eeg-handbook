---
title: "Step 1 — Find recordings (manifest)"
tags: [handbook, pipeline, manifest]
---

# Step 1 — Find recordings (manifest)

Code: `update_manifest.m`, called by `combined_pipeline('update')` or the app's **Check for new data** button.

## What it does

The pipeline needs to know which recordings exist, whose they are, and which task each was. That list is the **manifest** (`manifest.csv`): one row per BDF file with participant, visit, task, group, the file path, and a **parking status**.

`update` scans the whole `data_root` folder, adds new files, keeps a backup of the old manifest, re-points existing rows if the data folder moved, and writes `update_report_<date>.txt`.

## How a file is identified

The participant, visit and task come from the **folder and file names** (e.g. `EEG24\6mo\EEG24_6mo_OddballChord.bdf`). Folder naming conventions are not perfectly consistent in the lab, so uncertainty is expected and handled by parking.

## Parking

A file is **parked**, not processed, when the scan is not sure it should be used. The reason is written in `parking_status`.

| Parking reason | Meaning |
|---|---|
| `deferred_cocktail_party` | the cocktail-party task is not analysed yet |
| `duplicate` | the same recording appears twice (e.g. an old copy in a `99_Old` folder); one is kept |
| `name_folder_mismatch` | the participant in the file name differs from the folder; needs a person to decide |
| `needs_review` | anything else unclear |
| other | e.g. test recordings of the trigger delay |

Parked files are skipped by compute and apply. A visit with **all** files parked shows "none — all files parked" in the status.

## Groups

Group (SSD / BHL / NH) is not in the file names. It comes from the `groups` list in `eeg_settings.json` for new participants, and from the existing manifest for old ones. A file without a group would be `UNKNOWN`; the pipeline should never leave a usable file `UNKNOWN`.

## When new files appear

A visit that gains a file after it was computed shows `recompute - new files: …`. Recompute it with `force` and review it again: component numbers change, and the old decisions are backed up.

## What to check after an update

1. Open the update report: how many files were new, how many parked, and why.
2. Look at the parked rows with `needs_review` or `name_folder_mismatch` and resolve them.
3. Confirm no usable file has group `UNKNOWN`.
