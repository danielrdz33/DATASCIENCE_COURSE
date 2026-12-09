# Feedback: Lab Topic 3_1

- Lab specification: `LABS/Lab Topic 3_1.pdf`
- Submission folder: `PHYS5394-Daniel`
- Review date: 2026-12-07
- Review method: Static inspection only; student and instructor code were not executed.

## Overview

The reviewed folder contains a `DETEST/` directory with the instructor template scripts (e.g., `SNRcalc.m`, `GLRTcalc.m`, `roc_demo.mlx`) and some additional DETEST/GW scripts, but I did not find the required *modified* deliverables for Lab Topic 3_1 (e.g., `roc_demo_wun.mlx`, `SNRcalcMod1.m`, `SNRcalcMod2.m`, a completed significance-estimation script for the provided `data1.txt`/`data2.txt`/`data3.txt`, or a PDF note with the analytic LR derivation).

If the intended Lab Topic 3_1 work exists under a different path or filename, adding a short README pointing to the entry points would make the submission straightforward to review.

## Submission identification and files reviewed

The folder was searched recursively for files matching Lab Topic 3_1 keywords (ROC, WUN, SNRcalcMod, GLRT, significance, Lab3, 3_1). The following potentially related files were identified:

- `DETEST/roc_demo.mlx`
- `DETEST/SNRcalc.m`
- `DETEST/GLRTcalc.m`

These appear to match the instructor-provided templates, rather than the requested modified scripts.

## Instructor reference material

The following instructor files were consulted to interpret the expected deliverables:

- `DATASCIENCE_COURSE/DETEST/roc_demo.mlx`
- `DATASCIENCE_COURSE/DETEST/SNRcalc.m`
- `DATASCIENCE_COURSE/DETEST/GLRTcalc.m`
- `DATASCIENCE_COURSE/DETEST/innerprodpsd.m`
- `DATASCIENCE_COURSE/DETEST/normsig4psd.m`

## Lab objectives and requirements

| Requirement | Status | Code evidence and feedback |
|---|---|---|
| ROC curve: implement DC-signal LR test in white uniform noise (WUN), plot ROC curves for two signal values, and submit analytic LR derivation in a PDF note (PDF “ROC curve”, page 2) | Not found | `DETEST/roc_demo.mlx` is present but no `roc_demo_wun.mlx` (or equivalent) and no LR-derivation PDF note were located. |
| Set 1: `SNRcalcMod1.m` using an assigned earlier-lab signal, keeping the original noise generation, plus time series / periodogram / spectrogram plots (PDF “Tasks: Set 1”, page 5) | Not found | `DETEST/SNRcalc.m` is present, but no `SNRcalcMod1.m` (or equivalent) was located. |
| Set 2: `SNRcalcMod2.m` using the assigned signal and initial-LIGO sensitivity PSD with `interp1` (PDF “Tasks: Set 2”, page 6) | Not found | No `SNRcalcMod2.m` (or equivalent) and no visible PSD-interpolation implementation were located. |
| Set 3: write `glrtqcsig.m` (quadratic chirp GLRT with unknown amplitude) following `DETEST/GLRTcalc.m` (PDF “Tasks: Set 3”, page 7) | Not found | No `glrtqcsig.m` was located. |
| Set 4: compute GLRT for `data1.txt`, `data2.txt`, `data3.txt`, then estimate significance via many H0 trials and increase M until stabilization (PDF “Tasks: Set 4”, page 8) | Not found | No script implementing the GLRT-on-provided-data + significance estimation workflow was located. |

## Code correctness and suggested improvements

Because the required Lab Topic 3_1 deliverables were not located, code correctness for those tasks could not be assessed.

Suggested improvement: add a short top-level note (e.g., `README.md` in `PHYS5394-Daniel/`) listing the entry-point script(s) for each required set (ROC curve + Sets 1–4).

## Documentation feedback

### Suggested improvements

- Add a short README identifying which files correspond to Lab Topic 3_1 and how they map to the four task sets.

## Recommended next steps

1. Add `roc_demo_wun.mlx` (or equivalent) and the LR-derivation PDF note.
2. Add `SNRcalcMod1.m` and `SNRcalcMod2.m` (or equivalent) plus the required plots.
3. Add `glrtqcsig.m` and the Set 4 script that computes GLRTs for `data1.txt`–`data3.txt` and estimates significance with increasing M.

## Review limitations

Student and instructor code were not executed, and runtime behavior / numerical outputs were not verified.

No files clearly labeled as Lab Topic 3_1 deliverables were identified beyond the template scripts, so this review is limited to reporting what could be found via static inspection.

