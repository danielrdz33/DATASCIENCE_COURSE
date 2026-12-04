# Feedback: Lab Topic 2_2

- Lab specification: `LABS/Lab Topic 2_2.pdf`
- Submission folder: `PHYS5394-Daniel`
- Review date: 2026-12-03
- Review method: Static inspection only; student and instructor code were not executed.

## Overview

The folder contains useful colored-noise and whitening demonstrations, but the reviewed files do not cover all three Lab Topic 2_2 tasks as specified. The colored-noise demo generates a target-PSD realization, and a live script explains filtering white noise into colored noise. The whitening live script uses a separate GW150914 HDF5 data segment rather than the provided `NOISE/testData.txt`, and no initial-LIGO noise simulation entry point was located. A focused lab script using the supplied data and sensitivity curve would make the assignment work easier to identify.

## Submission identification and files reviewed

Reviewed `NOISE/colGaussNoiseDemo.m`, `NOISE/simplecolnoise.mlx`, `NOISE/statgaussnoisegen.m`, `NOISE/testData.txt`, `NOISE/iLIGOSensitivity.txt`, and `GWDATA/whitening.mlx`. The two live scripts were inspected as stored document content without executing their cells. The colored-noise files map to Part 1; the whitening live script is a related demonstration but uses a different dataset and workflow from Part 2.

## Instructor reference material

- `DATASCIENCE_COURSE/NOISE/colGaussNoiseDemo.m`: colored-noise demonstration referenced by the lab.
- `DATASCIENCE_COURSE/NOISE/statgaussnoisegen.m`: reference FIR noise generator.

The student's `NOISE/colGaussNoiseDemo.m` and `NOISE/statgaussnoisegen.m` contain the same demonstration/generator pattern. Similarity to the reference is not treated as a defect; the lab-specific additions are assessed separately.

## Lab objectives and requirements

| Requirement | Status | Code evidence and feedback |
|---|---|---|
| Generate colored Gaussian noise from the prescribed PSD, estimate its PSD with Welch's method, compare larger record lengths, inspect the time series, and check its histogram (PDF section “Colored Gaussian Noise”) | Partially addressed | `NOISE/colGaussNoiseDemo.m` uses the target band and `statgaussnoisegen.m`, estimates a Welch PSD, and plots the noise. It uses only one record length and does not include the requested 2x/4x comparisons, a zoomed time view, or histogram. `NOISE/simplecolnoise.mlx` provides related filtered-noise, histogram, and lag examples, but does not show the requested record-length comparison or exact target workflow. Add these comparisons and plots to one clearly identified Part 1 entry point. |
| Estimate noise PSD from signal-free data in `testData.txt`, design a whitening filter, whiten the data, and compare time series and spectrograms (PDF section “Tasks”) | Partially addressed | `GWDATA/whitening.mlx` estimates a PSD from the first 10 seconds of an H1 GW150914 HDF5 record, designs a whitening filter, and plots whitened data. It does not use the supplied `NOISE/testData.txt` with the mystery signal after 5 seconds. Use that provided file, estimate its pre-5-second noise PSD, and show before/after time-series and spectrogram comparisons for the assigned signal. |
| Simulate initial-LIGO noise from `iLIGOSensitivity.txt` and overlay the estimated PSD with the target (PDF section “Simulating LIGO noise”) | Not found in reviewed files | `NOISE/iLIGOSensitivity.txt` and `NOISE/statgaussnoisegen.m` are present, but no script using the sensitivity curve to simulate and compare initial-LIGO noise was located. Add or identify that entry point and include the target-versus-Welch PSD plot. |

## Code correctness and suggested improvements

The most important limitation is scope rather than a confirmed code defect: the whitening live script uses a different source dataset from the one specified for this lab, and a Part 3 simulation script was not located. `colGaussNoiseDemo.m` is a compact example and does not contain the additional record-length and histogram comparisons requested by the assignment. No claim is made about runtime behavior.

## Documentation feedback

### What works well

`simplecolnoise.mlx` explains why filtering independent Gaussian samples creates correlated, colored noise, and the demo scripts identify the principal parameters and plotting steps.

### Suggested improvements

Add a Lab Topic 2_2 overview that identifies which script addresses each PDF part. Label the whitening HDF5 demonstration as separate practice unless it is extended to the supplied `testData.txt`. Document the PSD convention and the role of the two-sided target in the noise generator.

## Recommended next steps

1. Add the requested 1x/2x/4x PSD comparison, zoomed time series, and histogram for Part 1.
2. Apply the whitening workflow to `NOISE/testData.txt`, using only the pre-5-second segment for the noise PSD estimate.
3. Add a script that uses `iLIGOSensitivity.txt` to simulate and compare initial-LIGO noise.

## Review limitations

Student and instructor code were not executed. The live scripts were read from their stored document content; numerical outputs and plots were not independently reproduced. No dedicated initial-LIGO simulation script or Lab 2_2 report was located in the reviewed Daniel files.