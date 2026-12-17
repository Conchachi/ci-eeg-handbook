---
title: The study and the recordings
tags: [handbook, study, data]
---

# The study and the recordings

## Participants and groups

Participants are identified only by study ID: `EEG-NN` for study participants and `NH-NN` for normal-hearing volunteers. The pipeline assigns each to a **group** (this is how the lab's group labels are used in the code; confirm the wording with the study lead **(check)**):

| Group | Meaning |
|---|---|
| **SSD** | single-sided deafness (one deaf ear, one hearing ear) **(check)** |
| **BHL** | bilateral hearing loss **(check)** |
| **NH** | normal hearing |

New participants are assigned a group through `groups` in `eeg_settings.json` (e.g. `{"EEG17": "SSD"}`).

## Visits (timepoints)

CI participants are recorded across the implant course. Names in the folders and code:

| Visit | Meaning |
|---|---|
| `preop` | before implantation |
| `activation` | the day the implant is switched on |
| `1mo`, `3mo`, `6mo`, `12mo` | months after activation |
| `6_5yr` | a long-term follow-up |
| (none) | normal-hearing volunteers have a single visit |

A **session** (or **visit**) = one participant at one timepoint, e.g. `EEG-23_preop`. Almost everything in the pipeline is done per session.

Implant status matters for the CI artifact check: the pipeline only looks for implant artifact in sessions where the implant is on (`CI_on`).

## What happens in a session (the recordings)

Each session is several separate recordings (BDF files), one per task:

| Task (condition) | What the participant hears | Used for |
|---|---|---|
| `rest` / quiet | nothing, or silence | baseline 1/f, alpha, theta |
| `ieee` (quiet) | IEEE sentences in quiet | listening effort, sentence ERP |
| `snr10`, `snr6`, `snr4`, `snrneg2`, `snrneg4` … | IEEE sentences in noise at different signal-to-noise ratios | effort vs difficulty |
| `oddball_chord`, `oddball_puretone`, `oddball_vowel` | many standard sounds with occasional deviants | ERPs: N1, P2, MMN |
| `cocktail_party` | attention task | currently **deferred**: not processed |

The SNR levels are set per visit from the participant's performance, so recordings are compared by **relative difficulty** (quiet / medium / hard), not by absolute SNR. See [Sentences](35-Sentences-and-spectrograms.md).

## The recording system

- **BioSemi ActiveTwo**, recorded at **2048 Hz**, stored as `.bdf` files.
- A trigger channel (`STATUS`) marks the time of each sound. Latencies are measured from the trigger; **the delay between trigger and sound reaching the ear has not been measured** (estimated ~80 ms), so absolute N1/P2 latencies are provisional. See [Known issues](40-Known-issues.md).

## Electrodes: only five carry scalp signal

The cap has many slots, but **in every session only five scalp electrodes are connected**; the other slots are empty or floating. This was confirmed in a montage survey on 8 Nov 2026 (file `montage_survey.txt` in the output folder).

| Channel | Where | Role in the pipeline |
|---|---|---|
| Fpz | forehead, midline | strongest blink pickup; ICA input, analysis only for some outputs |
| Fz | frontal midline | theta site; ERP site |
| Cz | vertex | main ERP site; alpha |
| C3 | left central | alpha, asymmetry (CAI) |
| C4 | right central | alpha, asymmetry (CAI) |
| M1, M2 | mastoids (behind each ear) | data channels; fallback reference |
| LO1, LO2 | **below** the left/right eye | blink (vertical eye) |
| IO1, IO2 | **outer corners** of the left/right eye | horizontal eye movement |
| EXG7, EXG8 | forehead | the **reference** (EXG8 not recorded after implant) |

The eye-lead names are non-standard in this lab. Normally LO/IO mean lower/inferior orbit; here **LO = below the eye** and **IO = outer corner**. The code derives **HEOG = IO1 − IO2** (horizontal) and **VEOG = Fpz − mean(LO1, LO2)** (vertical).

> [!IMPORTANT]
> Because there are no posterior electrodes, **alpha is measured centrally** (Cz/C3/C4), where it mixes with the sensorimotor mu rhythm. It is a weaker marker than the occipital alpha most papers describe. Keep this in mind when comparing to the literature.

## Where the files live

| What | Where |
|---|---|
| Raw recordings | the lab Box folder, `…/EEG Patient Data/01_EEG Data/<participant>/<visit>/*.bdf` (never edited) |
| Your processed output | `output_root` from `eeg_settings.json` (on your own computer) |
| Figures | `figure_root` |
| Finished results shared with the lab | `publish_root`, a new `initials_date_time` folder every time (nothing overwritten) |

The pipeline refuses to write inside the raw data folder.
