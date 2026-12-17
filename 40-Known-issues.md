---
title: Known issues and open questions
tags: [handbook, issues]
---

# Known issues and open questions

Read this before trusting any number. Status as of 17 Dec 2026.

## 1. Fz blinks drive heavy data loss (open — decision pending)

**What:** the artifact-window detector uses Fz, Cz, C3 and C4 before ICA. Fz keeps part of each blink even after the shared signal is removed, so Fz alone triggers the threshold at blinks; 1 s padding on each side then removes ≥2 s per blink.

**Evidence (EEG-23 preop):** only Fz crossed the threshold; ~100% of the over-threshold moments coincide with a large vertical eye-lead movement. Without Fz in the detection, removal falls from 34–95% to 0–13% per file. Across 40 computed visits the median file loses about 10%, but EEG-23 preop (mean 56%), EEG-22 1mo, EEG-19 1mo, EEG-09 preop and NH-10 lose far more; the median share of Fz threshold crossings that line up with a blink is 90%. It is **not** specific to implanted participants (NH-10 is also affected) or to EEG-22/23.

**Consequences:** less data for 1/f, vigilance and ERPs; a crash when an oddball recording ends with zero clean standards or deviants.

**Options discussed (none applied):**

1. Leave as is.
2. Exclude Fz from the **pre-ICA** detection (as Fpz already is). Fast; Fz blink content then relies on ICA.
3. **Blink-aware detection:** flag a window only if the channel crosses the threshold and the vertical eye lead is *not* deflecting; add a post-ICA amplitude check on all four channels (the order used by HAPPE and MADE).

All options change which data survive in every visit, so every ICA would be recomputed and re-reviewed. A scratch test of option 3 has not been run.

## 2. Crash when no clean standard or deviant epochs remain

Apply stops with `there are no trials in the input data` (from FieldTrip's averaging) and the whole visit's outputs are not saved. A minimum of 30 deviant epochs is already flagged, but only after averaging succeeds. Proposed fix: skip that recording's ERP, record "no clean epochs", and finish the rest of the visit. Not applied yet.

## 3. App status refresh after compute/apply/sign-off

Earlier versions did not rewrite `pipeline_status.csv` after `compute`, `apply`, saving decisions or signing off, so the Visits table and Review dropdown stayed stale until **Refresh** was pressed. Fixed in the lab package on 17 Dec 2026; the fix may not be in every checkout (check `combined_pipeline.m`: the `compute` and `apply` cases should call `write_status(C)`).

## 4. One-mastoid reference biases left–right measures

When a session has no usable forehead lead and one floating mastoid, a reviewer may approve the other mastoid alone. This can bias C3 against C4. Group results do not flag it. Example: EEG-24 6-month (EXG8 not recorded, EXG7 ~210 µV in all files, M2 floating in rest).

## 5. Latency offset

Trigger-to-sound delay is unmeasured (~80 ms estimated). N1/P2 latencies are relative, not absolute.

## 6. Montage limits

Only five scalp electrodes: alpha is central, ICA has ~11 components, topography cannot be used to recognise implant artifact the way 64-channel studies do.

## 7. ICA reproducibility across computers

Seed fixed (42) but two computers may still give different components. Review decisions are tied to the computer that computed.

## 8. Vigilance weights provisional

See [Vigilance](32-Vigilance.md).

## 9. High-pass filter effects

1 Hz removes slow activity, so delta and sustained responses cannot be studied and slow eye movements are under-counted.

## 10. Housekeeping

- A processed folder may contain a participant's name in its folder name from an early naming mistake (a duplicate of an `NH` visit). Rename or remove it before sharing; use study IDs only.
- The older `EEG_PROCESSING_GUIDE.md` and the lab package must be kept in step with the code.
