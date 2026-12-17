---
title: Pipeline overview
tags: [handbook, pipeline]
---

# Pipeline overview

Two MATLAB programs do the work, plus an optional point-and-click app:

| Program | Does | Notes |
|---|---|---|
| `combined_pipeline.m` | steps 1–4: find files, clean, ICA, review files, apply | one session at a time |
| `postprocess_pipeline.m` | step 5: all analyses, statistics, publishing | works on the cleaned data of many sessions |
| `eeg_pipeline_app.m` | the app: a window with four tabs wrapping the commands above | no code needed |

```mermaid
flowchart TD
    A[Raw BDF recordings on Box] --> B[1 Find recordings: manifest]
    B --> C[2 Compute per visit]
    C --> C1[Filter, re-reference]
    C1 --> C2[Bad channel check, artifact windows]
    C2 --> C3[Session ICA and ERP ICA]
    C3 --> D[Two decision files per visit: keep / reject / REVIEW]
    D --> E[3 Human review and sign-off]
    E --> F[4 Apply: remove rejected components]
    F --> G1[Branch A: continuous cleaned data]
    F --> G2[Branch B: oddball ERPs]
    F --> G3[Branch C: sentence ERPs and time-frequency]
    G1 --> H[5 Analyses and statistics]
    G2 --> H
    G3 --> H
    H --> I[Tables, figures, shared results folder]
```

## The five steps

| # | Step | Command | What you get |
|---|---|---|---|
| 1 | [Find recordings](21-Step1-Find-recordings.md) | `combined_pipeline('update')` | a file list (manifest); uncertain files are **parked** with a reason |
| 2 | Compute: [load/filter/reference](22-Step2a-Load-filter-reference.md), [artifact windows](23-Step2b-Artifact-windows.md), [ICA](24-Step2c-ICA.md) | `combined_pipeline('compute', 'EEG-23', 'preop')` | cleaned prep files, 2 ICAs, figures, 2 decision files with suggestions |
| 3 | [Review components](25-Step3-Reviewing-components.md) | in the app's Review tab, or edit the CSVs | your keep/reject decisions + sign-off |
| 4 | [Apply](26-Step4-Apply-and-branches.md) | `combined_pipeline('apply', 'EEG-23', 'preop')` | the three output branches |
| 5 | [Analyses](30-Step5-Analyses-overview.md) | `postprocess_pipeline('all')` | result tables and figures |

`combined_pipeline('status')` rewrites `pipeline_status.csv`: one row per visit with the **next step**. `combined_pipeline('batch')` does only what is due and never repeats finished work.

## Design principles (why it looks like this)

- **One ICA per session, not per file.** One recording has too little data for a stable ICA; pooling a session's files helps, and cuts the number of reviews from ~126 files to ~27 sessions × 2.
- **Every decision is a file, never a prompt.** Component decisions, sign-offs, exclusions and reference approvals are CSV files, so the whole path is auditable and re-runnable.
- **Humans decide; the code suggests.** Automatic rules flag eye and implant components; a reviewer confirms. Hand-edited decisions are never overwritten (a backup is made first).
- **Nothing is deleted.** Excluded outputs are moved to `_excluded`; recomputing backs up old decisions.
- **Never write into the raw data folder**, and **never overwrite the shared results folder**: each publish makes a new `initials_date_time` folder.
- **Study IDs only** in all outputs.

## The folders the pipeline creates (under `output_root`)

| Folder / file | Contents |
|---|---|
| `manifest.csv` | the file list |
| `prep/<session>/` | per-file cleaned (pre-ICA) data, the two ICAs, spectra |
| `<session>_ica_decisions.csv`, `<session>_erp_ica_decisions.csv` | components + suggestions + your decision |
| `review_signoff.csv`, `ica_exclusions.csv`, `ref_approvals.csv` | who signed off, excluded ICAs, approved one-mastoid references |
| `branchA_continuous/`, `branchB_erp/`, `branchC_sentence/` | the outputs of step 4 |
| `<session>_apply_summary.csv` | per-file summary of what was applied |
| `post/` | result tables (`aperiodic.csv`, `erp_results.csv`, …) |
| `pipeline_status.csv` | next step per visit |
