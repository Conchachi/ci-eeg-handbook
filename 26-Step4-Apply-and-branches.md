---
title: "Step 4 — Apply: the three branches"
tags: [handbook, pipeline, apply]
---

# Step 4 — Apply: the three branches

Code: `apply_session` and the `branch_*` functions in `combined_pipeline.m`.

`apply` takes the **signed-off decisions**, subtracts the rejected components from the data, and writes three kinds of output. Components are removed from the scalp channels and M1; the **eye leads keep their original (pre-ICA) signal**, because later steps (vigilance scoring) need the real blinks.

If an ICA was excluded, its branches are skipped. If a decisions file still has `REVIEW` rows, apply stops (unless `allow_review` is set, for testing only).

## Branch A — continuous cleaned data (every file)

The artifact-free stretches (at least 2 s each) after ICA cleaning. Used for 1/f, vigilance and the whole-file alpha/theta analyses. Saved in `branchA_continuous/`.

## Branch B — oddball ERPs

Applies to the three oddball tasks (chord, pure tone, vowel). Cleaned with the **ERP ICA**.

1. Low-pass at **30 Hz** (5th order) on the continuous data.
2. **Find the tones** from the trigger channel: the two most frequent trigger codes are used; the more frequent is the **standard**, the other the **deviant**.
3. **Epoch**: −200 ms before to `min(800 ms, time to the next tone − 50 ms)` after each tone. Epochs touching a marked artifact window are discarded.
4. **Baseline-correct** to −200…0 ms (done **after** ICA).
5. **Reject** epochs whose absolute amplitude exceeds **100 µV** on any scalp channel.
6. Average standards and deviants separately → `erp_std`, `erp_dev` (`branchB_erp/`).

If fewer than **30 deviant epochs** survive, a warning says the mismatch negativity is uninterpretable, and the result table marks `few_deviants`. If **no** standard or no deviant epochs survive, averaging fails (see [Known issues](40-Known-issues.md)).

## Branch C — sentence-locked (IEEE / SNR files)

Cleaned with the **session ICA**.

1. Find sentence triggers (the most common code); sentences arrive about every 4 s.
2. **Epoch** from −1.0 s to `min(3.5 s, gap − 0.6 s)`, keeping only epochs completely clear of artifact windows.
3. On a 30 Hz copy, reject epochs over **100 µV**.
4. **Sentence-onset ERP**: −0.2…1.0 s, baseline −0.2…0.
5. **Time-frequency power**: 4–30 Hz in 0.5 s Hanning windows, dB relative to a pre-sentence baseline (−0.7…−0.3 s).
6. Summary measures: central **alpha** (8–12 Hz at Cz, C3, C4) in 0.5–2.5 s, and frontal **theta** (4–8 Hz at Fz, Cz) in 0–1 s after sentence onset.

## What `apply` writes

| File | Contents |
|---|---|
| `branchA_continuous/<file>.mat` | `data_clean`, `meta` |
| `branchB_erp/<file>.mat` | `erp_std`, `erp_dev`, `meta` |
| `branchC_sentence/<file>.mat` | sentence ERP, time-frequency, `meta` |
| `<session>_apply_summary.csv` | one row per output: counts, rejection, flags |

Apply is **deterministic given the decisions**, so re-running it is safe; only changing the decisions changes the results.
