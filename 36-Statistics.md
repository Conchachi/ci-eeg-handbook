---
title: Statistics
tags: [handbook, analyses, statistics]
---

# Statistics

Code: `run_stats`, `run_longitudinal` in `postprocess_pipeline.m`. Output: `post/stats_results.csv` and `post/stats_summary.txt`.

## The model in plain words

Most participants contribute several files and visits, so the data points are **not independent**. A **linear mixed model** handles that: it estimates the effect of group, task, etc., while allowing each participant their own baseline (a **random intercept per participant**). Groups are coded against **NH** (normal hearing) as the reference.

> [!NOTE]
> All tests are **exploratory**. p-values are also given as **Benjamini–Hochberg q** across the whole family of tests (controls the false discovery rate), and cell counts are reported so sparse cells are visible.

## Families of tests

| Family | Outcome | Model |
|---|---|---|
| A | 1/f exponent (IRASA, mean of Fz/Cz/C3/C4) | A1: exponent ~ group × task type (rest / speech / oddball); A2: change from rest ~ group + task type |
| B | Section 2 (speech, change from rest) | Cz alpha and Fz theta re rest ~ group + condition; alpha CAI ~ group + condition |
| C | ERPs to standards at Cz | N1/P2 amplitude and latency ~ group + stimulus |
| D | Implant course (SSD and BHL only) | metric ~ phase (preop / post-implant) + group, for rest exponent, Cz alpha re rest, P2 amplitude, N1 latency |

Excluded: files flagged `low_data` (<60 s clean), IEEE-in-noise files with unknown SNR, and FOOOF (IRASA is primary).

## Longitudinal

Within-participant change across visits for SSD and BHL participants with at least two dated visits. Months since implant: preop 0, activation 0.5, 1mo 1, 3mo 3, 6mo 6, 12mo 12 (6_5yr left out). Model: `y ~ months + group + (1 | participant)`.

## Cautions

- **Small groups.** Many participants have only some visits; group effects are fragile.
- **Multiple comparisons.** Use the q-values, not the raw p-values.
- **Data quality is not random.** Visits with heavy artifact removal (see [Known issues](40-Known-issues.md)) may be excluded or noisier, which can bias group comparisons.
- Check `frac_removed`, the reference used and the `few_deviants` flag before interpreting a result.
