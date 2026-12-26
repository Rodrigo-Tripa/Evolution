# Model Decisions and Limitations — Version 0.1

**Document ID:** GEL-ARCH-002  
**Version:** 0.1  
**Status:** Decision record

## 1. Accepted decisions

| ID | Decision | Rationale | Status |
|---|---|---|---|
| D-001 | Use *Drosophila melanogaster* as the biological reference | A tractable model organism with published thorax-length measurements | Accepted for v0.1 |
| D-002 | Use thorax length as the first phenotype | Quantitative and measurable; empirical reference data exist | Accepted for v0.1 |
| D-003 | Express thorax length in millimetres | Direct, interpretable metric scale | Accepted for v0.1 |
| D-004 | Use five diploid loci | Small, exhaustively testable genotype space | Accepted for v0.1 |
| D-005 | Use two artificial alleles per locus (`A`, `a`) | Keeps the first genetic state space simple | Accepted for v0.1 |
| D-006 | Assume complete dominance of `A` over `a` at each locus | Explicit introductory expression rule | Accepted for v0.1 |
| D-007 | Give loci different effect magnitudes | Avoids treating all loci as interchangeable | Accepted for v0.1 |
| D-008 | Combine locus effects additively | Provides a transparent baseline before epistasis | Accepted for v0.1 |
| D-009 | Hold environment fixed in the initial function | Isolates genotype-to-phenotype behaviour | Accepted as a temporary simplification |
| D-010 | Use female reference observations for initial calibration | Maintains consistency with the selected reference dataset | Accepted for v0.1 |
| D-011 | Use 17 °C as the initial reference rearing temperature | Provides a defined condition represented in the selected study | Accepted for v0.1 |

## 2. Decisions not yet final

- The proposed adult age window of 8–10 days after eclosion must be checked against the exact primary-study protocol and any new measurement protocol.
- The precise anatomical landmarks and measurement implementation must be transcribed from the selected study or defined for new measurements.
- Numerical values for \(T_0\) and \(\beta_i\) remain unset.
- The later inheritance model, including independent assortment versus linkage, remains outside this version.

## 3. Core limitations

### 3.1 Artificial loci

The five loci are abstract variables. They are not five identified genes controlling thorax length. No gene names or natural variants should be assigned to them without a separate evidence-based genetic model.

### 3.2 Simplified dominance

Complete dominance is assumed at each locus. Real genetic effects can include additive dosage, incomplete dominance, codominance, and more complex regulation. The chosen rule is a modelling assumption, not a universal law.

### 3.3 Additive effects

The model excludes epistasis. Real developmental traits can depend on interactions among genes and pathways. Additivity is used here as a tractable baseline.

### 3.4 Environment excluded from the function

The initial function does not include temperature, nutrition, developmental conditions, or genotype-by-environment interaction. This is a deliberate isolation of one mechanism. It must not be interpreted as evidence that the environment has no effect on thorax length.

### 3.5 No inheritance yet

Diploidy and allele pairs are represented, but transmission from parents to offspring is not implemented by this specification. Dominance determines expression; it does not determine segregation or inheritance.

### 3.6 Calibration limits

Published phenotypic ranges can guide scale, but they do not automatically identify the model's artificial genetic coefficients. Synthetic parameters must be labelled as such.

## 4. Scientific interpretation rules

When reporting results, distinguish:

1. **Established biological facts:** supported by reproducible biological evidence.
2. **Model assumptions:** rules deliberately selected for the simulation.
3. **Experimental hypotheses:** predictions to be tested by controlled runs.
4. **Simplifications:** omitted mechanisms that constrain interpretation.
5. **Speculative extensions:** ideas not yet supported or implemented.

A simulation result demonstrates the behaviour of the specified model under its assumptions. It does not prove that real *D. melanogaster* populations, or evolution generally, behave identically.

## 5. Change control

If a decision changes, update this document and the affected specification documents together. Record the reason, evidence, and consequences. Do not silently change a model assumption in code without updating its documentation.
