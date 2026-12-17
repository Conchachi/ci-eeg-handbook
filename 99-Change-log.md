---
title: Change log
tags: [handbook, changelog]
---

# Change log

Newest first. Record **what changed in the handbook** and, for processing changes, **which results are affected**.

| Date | Change | Results affected |
|---|---|---|
| 2026-12-17 | **Blink-aware artifact detection is now the default** (pipeline commit `d9ebc0e`; the earlier rule is the tag `before-blink-aware`, or `blink_aware = false`). Notes 23 and 40 updated. | Visits computed earlier must be recomputed and re-reviewed. In heavy blinkers data kept rises from ~37–52% to ~95%; typical visits change by about 1 point. |
| 2026-12-17 | Pipeline notes renamed to match step numbers (21-Step1 … 26-Step4, 30-Step5). Handbook started: overview, basics, study, pipeline steps 1–4, analyses, known issues, literature, glossary. Written against `eeg_pipeline` commit `2c996e1`. | none (documentation only) |
