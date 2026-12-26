# Initial Organism Model

**Document ID:** GEL-ARCH-001  
**Version:** 0.1  
**Status:** Proposed initial specification

## 1. Purpose

This document defines the first organism-level model for Genome Evolution Lab. The immediate objective is not to simulate a complete animal. It is to define a small, explicit genotype-to-phenotype model that can later become one component of a population-evolution simulator.

This document provides integration scope. The accepted decisions are authoritative in [Model Decisions and Limitations — Version 0.1](decisions-and-limitations-v0.1.md); genetic representation is detailed in [Artificial Genetic Model — Version 0.1](../biology/genetics/artificial-genetic-model-v0.1.md); and the equation is defined in [Genotype-to-Phenotype Function — Version 0.1](../mathematics/genotype-phenotype-function-v0.1.md).

The initial organism is represented using a simplified diploid genetic state and one quantitative phenotype: thorax length. The biological reference species is *Drosophila melanogaster* because thorax length is measurable and published studies provide empirical measurements in this species.

## 2. Scope of the first model

The first model covers:

- one virtual organism at a time;
- five diploid loci;
- two artificial alleles per locus, represented by `A` and `a`;
- complete dominance of `A` over `a` at each locus;
- different locus-specific contributions to thorax length;
- additive combination of locus contributions;
- thorax length represented in millimetres (mm).

The first model does **not** yet simulate population dynamics, survival, fitness, reproduction, inheritance between parents and offspring, mutation, recombination, competition, or environmental variation. These are later model layers and must not be implied by the present specification.

## 3. Conceptual pipeline

For this initial stage, the operational pipeline is:

```text
Artificial diploid genotype
          ↓
Per-locus expression state
          ↓
Additive phenotype function
          ↓
Thorax length (mm)
```

The longer-term project may extend this into:

```text
Genome → Phenotype → Environment → Fitness → Survival
       → Reproduction → Inheritance / Mutation / Recombination
       → Next generation
```

That longer pipeline is a project objective, not functionality defined by this document.

## 4. Reference organism and phenotype

- **Reference species:** *Drosophila melanogaster*.
- **Initial phenotype:** thorax length.
- **Measurement unit:** millimetres.
- **Reference sex for the initial calibration dataset:** female, to keep the first calibration internally consistent with the selected reference study.

The 17 °C context is used as the reference rearing condition for calibration. It is not an input to the version 0.1 phenotype function. See [Thorax Length — Reference Measurement Protocol](../biology/morphology/thorax-length-reference-protocol.md).

The sex choice is a modelling and dataset-consistency decision. It does not imply that males are biologically irrelevant or that the same calibration applies to both sexes.

## 5. Genetic representation

The genotype contains five loci, indexed from 1 to 5. Each locus has two allele copies because the model represents a diploid organism. Each copy is either `A` or `a`.

At each locus, the possible unordered genotypes are `AA`, `Aa`, and `aa`. Therefore, the number of possible multilocus genotype combinations is:

\[
3^5 = 243.
\]

The symbols are abstract labels. They do not refer to known nucleotide sequences, named genes, or specific natural alleles in *D. melanogaster*.

## 6. Genotype-to-phenotype principle

The model uses complete dominance within each locus and additive contributions across loci. A locus contributes its defined effect when at least one `A` allele is present. The `aa` genotype contributes no effect relative to the chosen baseline.

This is a deliberately simplified quantitative-genetic construction. Complete dominance at individual loci does not mean that all loci have the same effect, and it does not determine whether an effect increases or decreases thorax length.

## 7. Environmental treatment

Environmental variation is held constant and is not an input to the initial phenotype function. This is a scope restriction, not a biological claim that thorax length is independent of temperature, nutrition, developmental conditions, or other environmental factors.

A later version should introduce environmental variables explicitly and test genotype-by-environment effects rather than silently absorbing them into genetic coefficients.

## 8. Scientific status of model elements

| Element | Status |
|---|---|
| *D. melanogaster* has measurable thorax morphology | Established biological fact |
| Thorax length varies among genetic backgrounds and rearing conditions | Supported by empirical research |
| The model has five loci | Model assumption |
| Each locus has two artificial alleles | Model assumption |
| `A` is completely dominant over `a` | Model assumption |
| Locus effects combine additively | Model assumption |
| The model uses one fixed environment initially | Deliberate simplification |
| The five loci correspond to five real thorax-length genes | Not claimed; unsupported |

## 9. Extension criteria

The model should only be extended when the current version has clear definitions, tests, and interpretable outputs. The next biological layers are likely to include explicit allele transmission, reproduction, mutation, recombination, population-level allele frequencies, and environmental effects. Their exact order should be decided after the individual genotype-to-phenotype model has been reviewed and validated.
