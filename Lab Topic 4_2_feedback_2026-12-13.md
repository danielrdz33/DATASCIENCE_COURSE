# Feedback: Lab Topic 4_2

- Lab specification — `LABS/Lab Topic 4_2.pdf`
- Submission folder — `PHYS5394-Daniel`
- Review date — 2026-12-13
- Review method — Static inspection only. Student and instructor code were not executed.

## Overview

No corresponding submission was located in the reviewed files. The existing chirp generator and PSD-weighted inner-product helpers provide a starting point for the lab. If you have the lab in a different location or branch, please identify the entry scripts so they can be reviewed.

## Submission identification and files reviewed

The recursive search included MATLAB source, stored MATLAB live-script contents, Python source, and documentation in the folder, including `DETEST`, `NOISE`, `SIGNALS`, and `DSP`. The nearby files `DETEST/GLRTcalc.m`, `DETEST/innerprodpsd.m`, `DETEST/normsig4psd.m`, `NOISE/statgaussnoisegen.m`, and `SIGNALS/crcbgenqcsig.m` cover components of the workflow. `DETEST/glrtPSOGW170817.mlx` applies a different signal model to GW170817. The local working tree and Git history provided no newer lab-specific code or December 13 instructor edits for this lab.

## Instructor reference material

- `DATASCIENCE_COURSE/DETEST/GLRTcalc.m` shows the fixed-parameter GLRT and its PSD-weighted normalization.
- `DATASCIENCE_COURSE/DETEST/normsig4psd.m`, `DATASCIENCE_COURSE/DETEST/innerprodpsd.m`, and `DATASCIENCE_COURSE/NOISE/statgaussnoisegen.m` provide the building blocks for the fitness and noise realization. PDF pp. 3 and 10–17 provide the PSO wrapper example.

## Lab objectives and requirements

| Requirement | Status | Code evidence and feedback |
|---|---|---|
| Colored-noise quadratic-chirp fitness and coordinate and waveform outputs (PDF pp. 5–8) | Not found in reviewed files | Adapt the fixed-parameter calculation to rows of standardized chirp coefficients. |
| Compare the fitness with the earlier GLRT (PDF p. 8) | Not found in reviewed files | Use the same data, PSD, and chirp parameters on both sides. Compare the negative fitness with the positive GLRT statistic. |
| SNR-10 data and a first-coefficient sweep (PDF p. 9) | Not found in reviewed files | Keep the other two coefficients at their injected values and mark the injected first coefficient on the plot. |
| Best-of-M seeded PSO and signal reconstruction (PDF pp. 3, 10–17) | Not found in reviewed files | Save each run's coefficients, fitness, reconstructed signal, and evaluation count, then select the lowest fitness. |
| 512 samples at 512 Hz, eight 1,000-iteration runs, and a three-trace overlay (PDF pp. 19–22) | Not found in reviewed files | Use the handout's toy PSD and search bounds. Include the noisy data, injected chirp, and best estimate. |

## Code correctness and suggested improvements

The located helpers could be reused when assembling a lab driver. There was no lab-specific implementation to assess for correctness.

## Documentation feedback

When supplying the lab, include a short README naming the independent fitness check, sweep, and final driver. Give the MATLAB working folder or helper paths and identify which script produces each figure.

## Recommended next steps

1. Point to the submission if it is in a separate location or branch.
2. Start with the fitness and same-input comparison, then use that objective in the best-of-eight driver and waveform overlay.

## Review limitations

The review covers the local files and available Git history. No student or instructor code was executed, and no runtime or numerical output was verified.
