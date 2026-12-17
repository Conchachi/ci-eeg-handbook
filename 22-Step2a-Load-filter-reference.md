---
title: "Step 2a — Load, filter, re-reference"
tags: [handbook, pipeline, filtering, reference]
---

# Step 2a — Load, filter, re-reference

Code: `load_reref` and `lead_check` in `combined_pipeline.m`. This happens first for every recording in a session.

## 1. Filtering

Each file is filtered as a **continuous** recording before it is cut into pieces (cutting first and filtering each piece distorts the edges of every piece; an older version of the pipeline did that).

| Filter | Setting | What it removes |
|---|---|---|
| High-pass | 1 Hz, 3rd-order Butterworth | slow [drift](10-EEG-basics.md#what-drift-means) |
| Low-pass | 40 Hz, 5th-order Butterworth | muscle and other fast noise |
| Notch | 59–61 Hz and 119–121 Hz | the mains hum and its harmonic |
| Demean | — | subtracts the average of each channel |

ERPs get an extra 30 Hz low-pass later (see [Apply](26-Step4-Apply-and-branches.md)).

### Why 1 Hz?

ICA is badly affected by slow drift, so a 1 Hz high-pass is common practice before ICA. The cost is that anything slower than about 1 Hz is gone: very slow eye rolling is partly removed (so the slow-eye-movement count in [vigilance](32-Vigilance.md) under-detects), and slow brain activity such as delta or sustained responses can't be studied. For theta, alpha, the 1/f slope and the N1/P2 ERPs this does not matter.

### Our filter vs the Iowa lab's, in plain words

Both do the same job: remove the slow wandering below 1 Hz and keep everything above. They differ in how.

- **Ours** is a small formula that is applied forward and then backward in time (I believe FieldTrip's default, **(check)** in the code's filter direction setting). The backward pass undoes the timing shift of the forward pass, so nothing moves in time. It cuts slow drift **very hard**: at 0.5 Hz about −36 dB, i.e. nearly gone.
- **Iowa's** (Choi lab papers, 2023) is a "moving weighted average" over a 1-second window (2048 samples), also built so nothing moves in time. It cuts **more gently**: at 0.5 Hz about −12 dB with a typical window (the papers don't state the window, so this is an estimate).
- **Same at 1 Hz:** both are at −6 dB at the cutoff. Above about 2 Hz both leave the signal alone.
- **Low-pass:** theirs is at 50 Hz, ours 40 Hz plus the 60 Hz notch. This makes no difference for our bands (theta, alpha, ERPs at 30 Hz).

So the practical difference is small: ours removes a little more of the slowest activity. It would only matter if you studied activity below ~1 Hz. The one thing both share is that a no-time-shift filter looks in both directions in time, so a very sharp event such as a CI artifact can smear slightly **before** it truly starts.

## 2. The reference

EEG is always a difference between an electrode and a reference. Our rule, in order:

1. **Forehead lead(s)** `EXG7` (and `EXG8`, averaged, when both are recorded), **if usable in every file of the session.** Used because it is the lab's protocol for CI participants and applied to everyone so preop, post-implant and normal-hearing sessions share one reference. After implant only one forehead lead is placed (on the side away from the implant), so `EXG8` is empty.
2. Otherwise the **average of M1 and M2** (mastoids), **only if both are usable** in every file.
3. Otherwise, if **exactly one mastoid** is usable, it may be used **alone, but only after a reviewer approves it** in the app (a pop-up asks; the approval and the reviewer's initials are written to `ref_approvals.csv`). This was added because a session such as EEG-24 6-month has no good forehead lead and one floating mastoid.
4. Otherwise the session cannot be processed.

> [!WARNING]
> A one-mastoid reference is one-sided: it can bias **C3 against C4** and therefore the left–right asymmetry measures (alpha CAI and ERP CAI). Group results do not flag this. Note it when interpreting those sessions.

### What "usable" means

`lead_check` reads each lead for the whole file, filters it 1–40 Hz, takes the standard deviation in 2-second windows and then the median over windows. A lead is usable if that is **between 1 and 150 µV.**

- **Below ~1 µV:** an empty slot (reads about 0.2 µV).
- **Above 150 µV:** floating or badly connected (hundreds of µV or more). A second chance is given if the large signal is shared by all channels (a bad ground contact): the lead is re-tested against the median of the scalp channels.

Example: in EEG-24 6-month, `EXG8` reads 0.2 µV in all 9 files (not connected) and `EXG7` reads 170–230 µV in all 9 files (too noisy), so no forehead lead is usable. `M2` floats in the rest file (4102 µV), so only `M1` could serve.

### Why the reference matters

Subtracting the forehead lead puts that lead's blinks into **every** channel, upside down, because blinks are strong there. That is the reason the artifact detection described in [Step 2b](23-Step2b-Artifact-windows.md) works on a copy with the shared part removed.

## 3. What is kept

After re-referencing, the channels kept are the five scalp electrodes, M1 and M2 (unless floating), and the four eye leads. The forehead leads are used only to subtract and are then dropped.
