# Feedback: Lab Topic 2_1

- Lab specification: `LABS/Lab Topic 2_1.pdf`
- Submission folder: `PHYS5394-Daniel`
- Review date: 2026-12-03
- Review method: Static inspection only; student and instructor code were not executed.

## Overview

The reviewed folder contains probability demonstrations in MATLAB live scripts, including a bivariate-normal discussion of covariance and linear combinations of Gaussian variables. I did not locate a dedicated script for the assigned `rand`/`randn` histogram and seed-reproducibility exercise, nor a written derivation of the general identities. The most useful next step is to add a focused Lab 2_1 script and clearly state which mathematical results are being shown.

## Submission identification and files reviewed

Reviewed `NOISE/bivarnorm.mlx`, `NOISE/univariateExpectationsAnim.m`, and `NOISE/univariatePdfAnim.m`. The live script discusses a bivariate normal distribution and constructs correlated Gaussian variables as linear combinations. The animation scripts draw normal samples and display empirical distributions or running sample statistics, so they are related course material, but they do not form a dedicated Lab 2_1 submission.

## Instructor reference material

None needed for identifying the reviewed material. The lab's central requirements are derivations and a basic random-number exercise; no instructor code template is specified.

## Lab objectives and requirements

| Requirement | Status | Code evidence and feedback |
|---|---|---|
| Derive expectation linearity, the constant-shift and scaling rules, variance scaling, and the variance of a sum (PDF sections “Simple identities Pt. 1”) | Partially addressed | `NOISE/bivarnorm.mlx` discusses covariance for linear combinations of independent standard normals, while `NOISE/univariateExpectationsAnim.m` illustrates a running sample mean and standard deviation. These are related concepts, but the reviewed files do not show the requested general derivations or the full variance-of-a-sum identity. Add a short derivation or identify the written solution. |
| Generate 10,000 values each from `rand` and `randn`, plot histograms, then reset `rng` before two 5,000-value `randn` sets and compare them (PDF section “Pseudo-random numbers”) | Partially addressed | `NOISE/univariatePdfAnim.m` draws normal samples and visualizes their empirical distribution; `NOISE/univariateExpectationsAnim.m` also uses `randn`. No matching `rand`/`randn` histogram pair or same-seed comparison of two 5,000-value sets was located. A single focused script would make the requested workflow clear. |
| Show that the sum of two independent Gaussian variables is Gaussian using convolution (PDF section “Sum of Gaussian random variables”) | Partially addressed | `bivarnorm.mlx` states that linear combinations of Gaussian variables are Gaussian and develops covariance properties for two such combinations. It does not explicitly derive the PDF of the sum of two independent Gaussian variables via convolution. Add that result or identify a separate written derivation. |
| Prove independent random variables have zero covariance using the joint PDF (PDF section “Simple identities Pt. 1,” covariance) | Partially addressed | The bivariate-normal discussion notes that zero correlation implies independence for a bivariate normal and computes covariance for particular linear combinations. The requested result is the converse direction for arbitrary independent variables; show the joint-PDF factorization and the two centered expectations explicitly. |

## Code correctness and suggested improvements

No clear syntax or semantic defect was identified in the relevant code through static inspection. This does not establish runtime or numerical correctness. The reviewed scripts are demonstrations rather than direct implementations of the requested tasks, so completeness cannot be inferred from them.

## Documentation feedback

### What works well

`bivarnorm.mlx` provides explanatory text alongside covariance-matrix definitions, linear combinations, and example code. The univariate animation scripts use comments to identify the distribution and running statistics.

### Suggested improvements

Add a Lab 2_1 entry point with a title and sections matching the assignment: expectation/variance identities, pseudorandom numbers, Gaussian sums, and independent-variable covariance. Include the `rand` comparison and seed-reset check, and cite any source used for the pseudorandom-number reading task.

## Recommended next steps

1. Add the specified `rand`/`randn` histograms and same-seed 5,000-value comparison.
2. Provide explicit derivations for the four identity results, Gaussian convolution, and the general independence-covariance result.
3. Keep the bivariate-normal discussion as supporting context, clearly distinguishing its special-case result from the general covariance statement.

## Review limitations

The live script's stored document content was inspected without executing its cells. Student and instructor code were not executed; runtime behavior and numerical outputs were not verified. No dedicated Lab 2_1 report was located in the reviewed Daniel files.