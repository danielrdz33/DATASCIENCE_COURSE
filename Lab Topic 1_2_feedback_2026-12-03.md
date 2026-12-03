# Feedback: Lab Topic 1_2

- Lab specification: `LABS/Lab Topic 1_2.pdf`
- Submission folder: `PHYS5394-Daniel`
- Review date: 2026-12-03
- Review method: Static inspection only; student and instructor code were not executed.

## Overview

The Lab 1_2 project has code for all three parts: sampling the eight signals at the three requested rates, separating the three-tone input with FIR filters, and plotting spectrograms. The calculations and plot labels are documented clearly. One requirement to confirm is the handout's explicit instruction to use MATLAB `fir1` and `spectrogram`; this submission uses Python's SciPy alternatives instead.

## Submission identification and files reviewed

The corresponding work is in `SIGNALS/lab_2/`. Reviewed `signals.py`, `nyquist.py`, `filtering.py`, `spectrogram.py`, and `requirements.txt`. The functions and comments identify the scripts with the three sections of Lab Topic 1_2.

## Instructor reference material

- `DATASCIENCE_COURSE/DSP/LowPassFilterDemo.m`: FIR low-pass design and filtering example cited by the lab.
- `DATASCIENCE_COURSE/DSP/SpecgrmQCDemo.m`: MATLAB spectrogram example cited by the lab.
- `DATASCIENCE_COURSE/SIGNALS/testcrcbgenqcsig.m`: reference signal-generation and periodogram conventions.

## Lab objectives and requirements

| Requirement | Status | Code evidence and feedback |
|---|---|---|
| Estimate each signal's highest instantaneous frequency, then plot all signals in time and Fourier domains at Nyquist, 2x Nyquist, and 10x Nyquist (Part 1: “Application of Nyquist theorem”) | Addressed in code | `signals.py` defines eight signal entries and their maximum-frequency estimates; `nyquist.py` uses factors `[1, 2, 10]` and plots each sampled signal and its positive-frequency FFT magnitude. The code comments recognize that this frequency bound approximates, rather than strictly limits, bandwidth for modulated or finite-duration signals. |
| Build the specified 2048-sample, 1024-Hz sum, identify its maximum discrete-time sinusoid frequency, filter each component, and show input/output periodograms (Part 2: “Filtering”) | Partially addressed | `filtering.py` builds the three components at 100, 200, and 300 Hz with amplitudes 10, 5, and 2.5, reports the 512-Hz Nyquist limit, applies low-, band-, and high-pass FIR filters, and plots all four spectra. It uses SciPy `firwin` rather than the specifically named MATLAB `fir1`; confirm whether this language substitution is acceptable for the assignment. |
| Generate time-frequency plots for the coded signals at an appropriate sampling rate (Part 3: “Time frequency analysis”) | Partially addressed | `spectrogram.py` creates a spectrogram and time-series plot for every signal at 10x the estimated Nyquist rate. It uses SciPy `spectrogram` rather than the MATLAB function named in the instructions; confirm whether the equivalent implementation satisfies the required tool choice. |

## Code correctness and suggested improvements

No obvious syntax or semantic errors were identified in the reviewed code through static inspection. This does not establish runtime or numerical correctness. The two method differences above are assignment-compliance questions, not evidence that the SciPy calculations are incorrect.

## Documentation feedback

### What works well

The module docstrings explain each part's purpose. Variable names and comments make the sample rates, cutoff frequencies, and filter roles easy to follow. `requirements.txt` identifies NumPy, SciPy, and Matplotlib.

### Suggested improvements

Add a short written note explaining whether the Python equivalents were approved in place of the MATLAB functions specified in the handout. This will make the implementation choice clear to a reader or grader.

## Recommended next steps

1. Confirm whether SciPy `firwin` and `spectrogram` are accepted in place of MATLAB `fir1` and `spectrogram`.
2. If MATLAB functions are required, provide the corresponding MATLAB implementation; otherwise, document the approved substitution.

## Review limitations

Student and instructor code were not executed. Runtime behavior, numerical outputs, and generated plots were not independently verified. Assessment is based on static inspection of the listed files and the lab PDF.