---
title: "Step 3 — Reviewing components"
tags: [handbook, pipeline, review]
---

# Step 3 — Reviewing components

After compute, every ICA has a **decisions file** with one row per component and a suggested action. A person confirms it. This is the only manual step.

## The decisions file

`<session>_ica_decisions.csv` (session ICA) and `<session>_erp_ica_decisions.csv` (ERP ICA). Key columns:

| Column | Meaning |
|---|---|
| `component` | component number (changes on recompute) |
| `eog_abs_r`, `eog_channel` | correlation (absolute) with the eye lead it matches best (HEOG or VEOG) |
| `stim_locked_z` | how strongly the component responds to the sounds, vs a null of randomly placed triggers (z-score) |
| `stim_onset_ms`, `stim_peak_ms` | when that response starts and peaks |
| `topo_peak_channel` | electrode with the biggest weight (eye leads excluded) |
| `suggestion` / `reason` | automatic call: `keep`, `reject`, or `REVIEW`, with the text of the reason |
| `decision` | **your** call: `keep`, `reject` (a leftover `REVIEW` blocks sign-off) |
| `spec_exponent`, `alpha_peak_db`, `focal_channel`, `focal_share`, `spectral_flag` | spectral check for flat-spectrum noise (below) |
| `auto_reason` | the automatic reason, kept when you edit `reason` yourself |

## What the automatic rules look for

**Eye components**

| Rule | Result |
|---|---|
| \|r\| with HEOG/VEOG ≥ 0.50 | suggest **reject** ("eye") |
| 0.30 ≤ \|r\| < 0.50 | **REVIEW** ("possible eye") |

**Implant (CI) artifact** — only in sessions where the implant is on:

| Rule | Result |
|---|---|
| `stim_locked_z` ≥ 5 **and** (response onset ≤ 30 ms **or** the component's biggest weight is on a mastoid) | **REVIEW** ("possible implant artifact") |

Reasoning: a brain response to a sound cannot start within ~30 ms at the cortex, so a component that "responds" that early, or sits on the mastoid next to the implant, is suspicious. The implant artifact is **time-locked to the sound** and can look like a cortical response, so it is the most important thing to catch.

**Flat-spectrum noise**

Brain activity falls off with frequency (1/f). Electrode or amplifier noise is **flat**. A component is flagged "noise" when its 2–30 Hz exponent is below 0.3 **and** it has no alpha bump larger than 1.5 dB **and** its tone-locked z is under 3. Newly computed files get flagged rows suggested `reject` (unless already eye/implant flagged).

## How to review (in the app)

1. **3 Review** tab → pick a visit and **Session ICA** or **ERP ICA**.
2. Switch between the four figures: **weights** (maps), **spectra**, **response to tones**, **time course vs eyes**.
3. For every `REVIEW` row choose keep or reject. **Accept all suggestions** fills in the automatic calls first.
4. Click a **reason** cell to edit it (the automatic text stays in `auto_reason`). Write why in your own words; it is the audit trail.
5. **Save decisions** → **Sign off this ICA** (adds a line to `review_signoff.csv`: session, which ICA, reviewer, date).
6. Do both ICAs, then go to Visits and **Process everything due**.

### Excluding a whole ICA

If an ICA is unusable (for example the ERP ICA when few clean epochs exist), **Exclude this ICA** with a reason. The outputs that depend on it are then not produced and are moved to `_excluded` (never deleted). **Include this ICA again** reverses it. Exclusions are listed in `ica_exclusions.csv`.

### Rules of thumb for deciding

- **Eye components:** time course matches the eye lead; weight is largest frontal (Fpz/Fz); usually reject.
- **Implant artifact:** very sharp, locked to sound onset, strongest near the implant side or on a mastoid; reject.
- **Brain:** broad spectrum with a 1/f fall-off, often an alpha bump, spread over several electrodes; keep.
- When unsure, record why. A wrong "keep" leaves artifact in; a wrong "reject" removes some brain signal. Which error is worse depends on the analysis (the implant artifact threatens ERPs most).

See also the lab's guide *Judging ICA Components*.

## Reproducibility notes

- Decisions are tied to a specific computation. If a visit is recomputed, components are renumbered and the old decisions file is backed up. **Review again.**
- Two computers may produce slightly different components. Review the one you apply.
