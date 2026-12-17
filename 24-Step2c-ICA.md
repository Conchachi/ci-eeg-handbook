---
title: "Step 2c — ICA"
tags: [handbook, pipeline, ICA]
---

# Step 2c — ICA

Code: `fit_ica`, `compute_erp_ica`, `score_session_components` in `combined_pipeline.m`.

## The idea

Imagine five microphones in a room where three people talk at once. Each microphone records a **mixture**. ICA finds the mixing and recovers the separate voices. Here the "microphones" are the electrodes and the "voices" are **sources**: brain rhythms, blinks, the cochlear implant's electrical artifact, noise. Each recovered source is a **component** with:

- a **weight map**: how strongly it shows on each electrode;
- a **time course**: how it changes over time.

You decide which components are not brain, remove them, and rebuild the electrode signals without them.

## What goes in

- Channels: the five scalp electrodes, M1 and M2 (when usable), and the four eye leads: up to 11. The number of components cannot exceed the true **rank** of the data (how many independent channels there are); interpolated channels or a mastoid-average reference reduce it. The code measures the rank and fits that many components.
- Data: the clean stretches only (outside artifact windows), **downsampled to 256 Hz**.
- Algorithm: **FastICA** (via FieldTrip), random seed **42**, up to **5000** iterations. Fixing the seed means the same computer gives the same answer every time; two computers can still differ slightly (different math libraries), so decisions should be reviewed on the computer that computed.

## Two ICAs per session

| ICA | Trained on | Cleans | Why separate |
|---|---|---|---|
| **Session ICA** | all files of the session, continuous | Branch A (continuous: 1/f, vigilance, alpha/theta) and Branch C (sentences) | one decomposition for everything continuous |
| **ERP ICA** | oddball tone **epochs** pooled across chord + pure tone + vowel, 30 Hz low-passed | Branch B (oddball ERPs) | learns from the data around the tones, where an implant artifact is time-locked. This follows the Iowa lab's epoch-based ICA for ERPs (stated in the code header). |

Sentence recordings (IEEE/SNR) have 4-second epochs every 4 seconds, which covers almost the whole recording, so an epoch-based ICA would learn from the same data; they use the session ICA.

## Why ICA is hard here

> [!IMPORTANT]
> With only five scalp electrodes you get about 11 components in total, and several are eye leads. Studies with 64 or 128 electrodes have about 60 components, which separates sources much better and lets them recognise an implant artifact from its **scalp map**. We cannot rely on the map, so we lean on **time behaviour** (time-locked to the sound, very early onset) and **spectrum** (see [Reviewing components](25-Step3-Reviewing-components.md)).

## What can go wrong

- A component may **mix** artifact and brain. Removing it then removes some brain signal.
- Too little clean data gives unstable components.
- Different computers can give slightly different components.
- Heavy blinking removed **before** ICA starves it of blink examples (see [Artifact windows](23-Step2b-Artifact-windows.md)).
- The components are **renumbered** every time a visit is recomputed; old decisions do not carry over.
