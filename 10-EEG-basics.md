---
title: EEG basics
tags: [handbook, concepts]
---

# EEG basics

Everything in the pipeline is a way of answering one question: **how much of what we recorded is the brain, and how much is something else?** This note gives the vocabulary for that.

## What EEG measures

Neurons that fire together create tiny electrical voltages. Electrodes on the scalp pick up a blurred sum of those voltages from millions of neurons. The unit is the **microvolt (µV)**, one millionth of a volt. Typical scalp EEG is tens of µV.

An electrode never measures voltage on its own. It measures a **difference between two points**: the electrode and a **reference**. Change the reference and every channel changes. See [Load, filter, re-reference](22-Step2a-Load-filter-reference.md).

## Channels, electrodes and montage

A **channel** is one recorded signal. A **montage** is the list of electrodes and where they sit. Names follow the 10–20 system: letters give the region (F frontal, C central, M mastoid), numbers give the side (odd left, even right, `z` midline). In this study **only five scalp electrodes carry real signal**: Fpz, Fz, Cz, C3, C4. See [The study and the recordings](11-Study-and-recordings.md).

## Time and frequency

- **Sampling rate:** how many times per second the voltage is measured. We record at **2048 Hz**; some steps use a downsampled 256 Hz copy.
- **Frequency:** how fast a rhythm oscillates, in Hz (cycles per second). Slow = low Hz.
- The same recording can be read **in time** (a voltage wave) or **in frequency** (how much power is in each rhythm). A **spectrum** (or power spectral density, PSD) shows power per frequency.

Common bands used in this study:

| Band | Range | Rough meaning |
|---|---|---|
| Theta | 4–8 Hz | frontal; linked to effort and cognitive load |
| Alpha | 8–12 Hz | idling / attention / listening effort; here measured centrally (Cz, C3, C4) |
| 1/f ("aperiodic") | slope across 2–40 Hz | background activity; see [1/f](31-Aperiodic-1f.md) |

## Filtering

A **filter** keeps some frequencies and removes others.

- **High-pass:** removes slow drift (sweat, electrode movement). We use 1 Hz.
- **Low-pass:** removes fast activity (muscle). We use 40 Hz, and 30 Hz for ERPs.
- **Notch:** removes one narrow band, here the 60 Hz mains hum (and its 120 Hz harmonic).

See [Load, filter, re-reference](22-Step2a-Load-filter-reference.md) for what each does to the data and why the cutoffs were chosen.

## What "drift" means

An electrode sits on skin, and the voltage between skin and electrode is never perfectly steady. It slowly creeps up or down over seconds to minutes because of sweat, skin temperature, the gel drying, or the head moving a little. This slow creeping is **drift**.

- **How it looks:** a slow ramp or wave in the trace, far slower than any brain rhythm of interest (slower than about 0.5 cycles per second).
- **How big:** often tens to hundreds of µV, which is **bigger than the brain signal** we want.
- **Why it matters:** if you leave it in, it dominates the spectrum at low frequencies and swamps ICA, which then spends its effort explaining drift.

Picture measuring tiny ripples on a lake while the whole lake level slowly rises. The rise is not ripples, so you subtract it first. A **high-pass filter** is that subtraction: it throws away everything slower than the cutoff (1 Hz here) and keeps the ripples.

## Evoked responses (ERPs)

An **event-related potential (ERP)** is the brain's response to a repeated event, such as a tone. A single response is buried in background activity, so we **epoch** the data (cut a window around every event, e.g. −200 ms to +800 ms), **baseline-correct** it (subtract the average voltage before the event), and **average across many epochs**. Random background averages toward zero; the response that is time-locked to the sound remains. Peaks are named by polarity and latency: **N1** (negative, ~100 ms), **P2** (positive, ~200 ms), **MMN** (mismatch negativity: the difference between a rare deviant tone and a common standard). See [ERPs](34-ERPs.md).

## Artifacts: the signal that is not brain

An **artifact** is anything recorded that is not brain activity.

| Artifact | Source | Looks like |
|---|---|---|
| Blink | the eye is an electric dipole; the lid moves it | big, slow, frontal, ~100–300 ms |
| Eye movement | same dipole, sideways | step-like, strongest near the eyes |
| Muscle | jaw, neck | fast, noisy, broad |
| Electrode pop / drift | poor contact | sudden jump or slow wander |
| Mains | 60 Hz power line | a clean 60 Hz line |
| **Cochlear implant (CI) artifact** | the implant's electric stimulation | time-locked to the sound, sharp, can look like a brain response |

The CI artifact is the special problem of this study. It is the reason so much of the pipeline exists. See [ICA](24-Step2c-ICA.md) and [Reviewing components](25-Step3-Reviewing-components.md).

## Independent Component Analysis (ICA), in one paragraph

With several channels you can ask: *which mixture of channels is behaving like one independent source?* ICA does this. It splits the channels into **components**, each with a **weight map** (how strongly it shows up on each electrode) and a **time course**. A blink becomes one component; a CI artifact may become another; brain rhythms form the rest. You then **remove the artifact components** and rebuild the channels without them. The catch: ICA works better with more channels. With five scalp electrodes we have little to work with. Full details in [ICA](24-Step2c-ICA.md).

## Why reproducibility is a concern

ICA starts from a random guess and can land on slightly different components on different runs or computers. We fix the random seed (42) so one computer gives the same answer every time, but two computers may still differ. This is why a **human reviews every set of components** and why decisions are saved in files.
