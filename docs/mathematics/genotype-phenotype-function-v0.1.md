# Genotype-to-Phenotype Function — Version 0.1

**Document ID:** GEL-MATH-001  
**Version:** 0.1  
**Status:** Proposed mathematical specification

## 1. Variables and units

Let the five-locus genotype be \(G=(L_1,L_2,L_3,L_4,L_5)\), where each \(L_i\) is `AA`, `Aa`, or `aa`.

Define:

- \(T\): predicted thorax length, in millimetres (mm);
- \(T_0\): baseline thorax length, in mm;
- \(\beta_i\): effect coefficient for locus \(i\), in mm;
- \(e_i\): expression indicator for locus \(i\), dimensionless and equal to 0 or 1.

## 2. Dominance indicator

Under the complete-dominance assumption:

\[
e_i =
\begin{cases}
1, & L_i=AA \text{ or } L_i=Aa,\\
0, & L_i=aa.
\end{cases}
\]

The heterozygote therefore has the same locus-level contribution as the `AA` genotype.

## 3. Phenotype function

The initial genotype-to-phenotype mapping is:

\[
\boxed{T(G)=T_0+\sum_{i=1}^{5}\beta_i e_i}
\]

Expanded:

\[
T(G)=T_0+\beta_1e_1+\beta_2e_2+\beta_3e_3+\beta_4e_4+\beta_5e_5.
\]

The coefficients are locus-specific and must not all be assigned the same value. They may be positive or negative. The model is additive across loci and contains no interaction terms.

This equation contains no temperature, sex, age, nutrition, or genotype-by-environment term. A 17 °C rearing temperature may provide calibration context for the empirical scale, but it is not a variable in \(T(G)\). See [Model Decisions and Limitations — Version 0.1](../architecture/decisions-and-limitations-v0.1.md) and [Calibration and Validation Plan — Version 0.1](../experiments/calibration-and-validation-v0.1.md).

## 4. Interpretation

\(T_0\) is the model's reference phenotype when all five loci are in the `aa` state. It is not automatically the population mean, the midpoint of a published range, or the mean of a particular experimental group. Its interpretation depends on the calibration design.

Each \(\beta_i\) is the change in predicted thorax length associated with changing locus \(i\) from the `aa` expression state to the dominant expression state, holding the other loci fixed. Since the alleles are artificial, this is a model coefficient rather than an empirically established effect of a named gene.

## 5. Parameter constraints

The following constraints should be enforced during calibration:

1. All predicted thorax lengths must be positive.
2. The parameter values must produce a range that is compatible with the intended biological reference scale, while recognizing that a published sample range is not a universal biological bound.
3. The five \(\beta_i\) values must differ in magnitude, as required by the current model design.
4. Units must remain consistent: \(T_0\) and every \(\beta_i\) are in mm.
5. Parameter values must be stored with provenance: source, calculation, or explicit synthetic-design rationale.

## 6. Exhaustive validation

Because there are only 243 possible multilocus genotypes, all combinations can be enumerated. Validation should verify:

- every locus maps to the correct indicator;
- `AA` and `Aa` have identical contributions at the same locus;
- `aa` contributes zero relative to \(T_0\);
- changing one locus changes the phenotype by exactly its \(\beta_i\), with all other loci fixed;
- the phenotype is independent of allele order (`Aa` versus `aA`);
- all outputs are finite and positive for the selected parameter set.

## 7. Deliberately excluded terms

Version 0.1 does not include environmental terms, random developmental variation, epistasis, sex effects, age effects, or measurement error. A later extension could use a structure such as:

\[
T = T_0 + \sum_i \beta_i e_i + E + \sum_i \gamma_i e_iE + \varepsilon,
\]

but this expression is only a possible future direction. It is not part of the current model and should not be implemented until the required variables and evidence are defined.
