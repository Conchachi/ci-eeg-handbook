---
title: "Evoked responses: N1, P2, MMN, CAI"
tags: [handbook, analyses, ERP]
---

# Evoked responses: N1, P2, MMN, CAI

Code: `run_erp` and helper functions in `postprocess_pipeline.m`. The measures follow the lab's earlier oddball analysis (`SSDAnalysis_090926_GS.m`), with the maths unchanged.

## Components of the response

| Name | Window | What it is |
|---|---|---|
| **N1** | 60–150 ms | first big negative wave after a sound; early auditory cortex |
| **P2** | 150–250 ms | positive wave after N1 |
| **MMN** (mismatch negativity) | 100–300 ms | the **deviant minus standard** difference; reflects detection of a change |

The ERP is the average of many epochs (see [Branch B](26-Step4-Apply-and-branches.md)). Negative is plotted up, as is convention in this field.

## How amplitude and latency are measured

For each ERP the code finds the peak in the window and takes the **mean over ±10 ms around it** (a "peri-peak mean", more stable than the single maximum). If the extreme sits on the window edge without turning around, there is no measurable peak and the value is `NaN`; latencies within 2 ms of a window edge are flagged as probably not real peaks.

The main electrode is chosen automatically (the one with the larger mean N1), and with a forehead reference this is usually Cz.

## CAI

**ERP CAI** = `(|N1 at C3| − |N1 at C4|) / (|N1 at C3| + |N1 at C4|)`. It measures left–right asymmetry of the response, relevant for single-sided deafness where sound reaches one hemisphere differently.

## Quality flags

- `n_std`, `n_dev`: epochs kept. **Fewer than 30 deviants** → `few_deviants`, MMN uninterpretable.
- Many removed epochs mean noisy data; check `frac_removed` of the same file.

## Cautions

> [!WARNING]
> **Latency offset.** Latencies are measured from the trigger. The delay between the trigger and the sound reaching the ear has not been measured (estimated ~80 ms). Compare latencies **between** conditions and groups, but do not quote them as absolute.

- **CI artifact.** The artifact is time-locked to the sound, so a leftover artifact looks exactly like an early ERP wave. This is why the ERP ICA exists and why its review matters most.
- Different group sizes and missing visits make ERP comparisons fragile; see [Statistics](36-Statistics.md).
