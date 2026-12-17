---
title: Known issues and open questions
tags: [handbook, issues]
---

# Known issues and open questions

Read this before trusting any number. Status as of 17 Dec 2026.

## 1. Fz blinks drove heavy data loss (fixed 17 Dec 2026; recompute pending)

**What:** the artifact-window detector uses Fz, Cz, C3 and C4 before ICA. Fz keeps part of each blink even after the shared signal is removed, so Fz alone triggered the 8 × MAD threshold at every blink; 1 s padding on each side then removed at least 2 s per blink.

**Evidence (EEG-23 preop):** only Fz crossed the threshold; about 100% of the over-threshold moments coincided with a large vertical eye-lead movement. Across 40 computed visits the median file lost about 10%, but EEG-23 preop (mean 56%), EEG-22 1mo, EEG-19 1mo, EEG-09 preop and NH-10 lost far more. It was not specific to implanted participants (NH-10 is affected) or to EEG-22/23.

**Fix (commit `d9ebc0e`, default on):** a crossing within 0.25 s of a large vertical-eye deflection is not counted. Scratch test on four visits (computed from the same code with the option off and on):

| Visit | Data kept before | Data kept after | Clean deviant epochs per oddball file, before → after |
|---|---|---|---|
| EEG-23 preop | 37% | 95% | 2 / 6 / 0 → 10 / 10 / 10 |
| EEG-22 1mo | 51% | 95% | 0 / 2 / 4 → 8 / 7 / 10 |
| NH-10 | 52% | 95% | 5 / 5 / 7 → 10 / 9 / 10 |
| EEG-16 preop (typical) | 86% | 87% | unchanged |

Blink left in Fz after ICA (median across files, automatic rejections only): EEG-23 2.3 → 1.2 µV, EEG-22 3.7 → 4.7 µV, NH-10 2.5 → 2.5 µV, EEG-16 3.2 → 3.2 µV (before ICA 30–36 µV in the heavy visits). In the heavy visits the ICA weight maps change (some components match the earlier ones at 0.35–0.7), as expected from training on much more data; in the typical visit they match at 0.92–1.0.

**Not tested / open:**
- An electrode pop that coincides with a blink is no longer flagged. Its frequency is unknown.
- A post-ICA amplitude check on all four channels (as in HAPPE and MADE) is **not implemented**; a rough estimate says it would remove a median 3–19% of a file.
- **Visits computed before 17 Dec 2026 still use the earlier rule.** Recompute them (about 6 minutes each) and review their components again; the typical ones should change little.
- To go back: `combined_pipeline('compute', id, visit, struct('blink_aware', false))`, or the git tag `before-blink-aware` in the pipeline repository.

## 2. Crash when no clean standard or deviant epochs remain (open)

Apply stops with `there are no trials in the input data` (from FieldTrip's averaging) and the whole visit's outputs are not saved. A minimum of 30 deviant epochs is already flagged, but only after averaging succeeds. The blink-aware detection makes this far rarer, but a recording with no clean epochs for other reasons would still stop. Proposed fix: skip that recording's ERP, record "no clean epochs", and finish the rest of the visit. Not applied yet.

## 3. App status refresh after compute/apply/sign-off (fixed)

Earlier versions did not rewrite `pipeline_status.csv` after `compute`, `apply`, saving decisions or signing off, so the Visits table and Review dropdown stayed stale until **Refresh** was pressed. Fixed on 17 Dec 2026 (commit `c68b709`): `compute` and `apply` now call `write_status(C)`, and the app refreshes after saving and signing off.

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
