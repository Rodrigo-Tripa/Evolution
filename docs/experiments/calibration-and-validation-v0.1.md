# Calibration and Validation Plan — Version 0.1

**Document ID:** GEL-EXP-001  
**Version:** 0.1  
**Status:** Proposed plan

## 1. Purpose

This document defines how the initial genotype-to-thorax-length function should be parameterised and checked. Calibration and validation are separate tasks: calibration selects parameter values, while validation checks whether the model behaves according to its specification and whether its outputs are defensible for the intended use.

The calibration procedure does not change the accepted model decisions in [Model Decisions and Limitations — Version 0.1](../architecture/decisions-and-limitations-v0.1.md). The empirical measurement definition is maintained in [Thorax Length — Reference Measurement Protocol](../biology/morphology/thorax-length-reference-protocol.md).

## 2. Parameters to calibrate

The phenotype function is:

\[
T=T_0+\sum_{i=1}^{5}\beta_i e_i.
\]

The parameters are:

- \(T_0\): baseline thorax length, in mm;
- \(\beta_1,\ldots,\beta_5\): distinct locus-specific effects, in mm.

No numerical values are fixed in version 0.1. Assigning values without a documented rationale would create false empirical precision.

## 3. What the empirical study can and cannot support

The selected *D. melanogaster* study by Lafuente, Duneau, and Beldade (2018) provides thorax-length observations across genetic lines and rearing temperatures. It can inform the approximate scale of the phenotype and motivate the later inclusion of environmental effects.

It cannot directly estimate the effects of the five artificial loci. The study's natural genetic backgrounds are not equivalent to the model's five abstract binary loci. In particular, a range of line means cannot be decomposed into five locus coefficients without an appropriate genotype-to-phenotype dataset and a specified statistical model.

## 4. Calibration options

Two parameterisation routes are possible, and they must not be conflated.

### 4.1 Synthetic model calibration

Choose coefficients for a controlled computational experiment. The values are synthetic and are selected to produce interpretable variation while keeping all predicted lengths positive and within a deliberately chosen plausible scale. Label them as **synthetic model parameters**, not measured biological effects.

This route is suitable for testing the mathematics, enumerating genotypes, and developing later population experiments.

### 4.2 Empirical parameter estimation

Estimate parameters from a dataset only if the dataset contains the necessary genotype information and compatible thorax-length measurements. The analysis would need a defensible mapping between measured genetic variants and the model's loci, plus an appropriate statistical design.

The selected reference study alone does not provide a direct mapping to the five artificial loci. Therefore, empirical estimation of these five \(\beta_i\) values is not currently justified.

## 5. Baseline interpretation

\(T_0\) is the predicted phenotype for the all-recessive model genotype (`aa` at all five loci). It must not be set automatically to the midpoint of a published range. A midpoint is not necessarily a sample mean, a population mean, or the phenotype of a particular genotype.

If synthetic parameters are used, define \(T_0\) explicitly as a design parameter. If an empirical baseline is later estimated, specify the population, sex, rearing conditions, genotype reference, estimator, and uncertainty.

## 6. Validation plan

### 6.1 Structural validation

Enumerate all 243 multilocus genotypes and verify that each produces exactly one finite phenotype value.

### 6.2 Dominance validation

For each locus, verify that `AA` and `Aa` have the same contribution and that `aa` has zero contribution relative to the baseline.

### 6.3 Additivity validation

Change one locus at a time while holding the other four fixed. The difference in predicted thorax length must equal the corresponding \(\beta_i\). Changing two loci must produce the sum of their individual effects.

### 6.4 Range validation

Check the minimum and maximum predicted values over all 243 genotypes. All values must be positive. Compare the resulting scale with the chosen empirical reference, while avoiding the claim that the observed sample range is a universal biological limit.

### 6.5 Sensitivity analysis

Vary one coefficient at a time and quantify how much the phenotype range changes. This identifies whether the model is dominated by one locus and whether the selected coefficients produce interpretable variation.

## 7. Reproducibility record

Every calibration run should record:

- model version;
- parameter values and units;
- whether parameters are synthetic or empirically estimated;
- data source and extraction location, if applicable;
- transformations and exclusions;
- calculation or estimation method;
- software and analysis version;
- validation results.

## 8. Acceptance criteria for version 0.1

The model is ready for implementation only when the phenotype function, parameter meanings, parameter provenance, and validation tests are understood. It is not necessary to claim that the artificial coefficients represent real genes. Scientific transparency is more important than superficial biological realism.
