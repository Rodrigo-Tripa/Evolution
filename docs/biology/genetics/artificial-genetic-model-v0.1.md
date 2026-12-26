# Artificial Genetic Model — Version 0.1

**Document ID:** GEL-BIO-GEN-001  
**Version:** 0.1  
**Status:** Proposed initial specification

## 1. Purpose

This document defines the genetic representation used to generate the initial thorax-length phenotype. It is an abstract computational model inspired by basic diploid inheritance concepts. It is not a reconstruction of the actual genetic architecture of thorax length in *Drosophila melanogaster*.

The accepted decisions and limitations are recorded in [Model Decisions and Limitations — Version 0.1](../../architecture/decisions-and-limitations-v0.1.md). Real genes and pathways are biological background in [Body Size Genes](body-size-genes.md), not loci in this artificial model.

## 2. Diploid loci

The model contains five loci. Each locus contains two allele copies, representing a simplified diploid state. The genotype of an individual can be written as:

\[
G = (L_1,L_2,L_3,L_4,L_5),
\]

where each locus genotype is one of:

\[
L_i \in \{AA,Aa,aa\}.
\]

The model treats `Aa` and `aA` as the same genotype because allele order has no effect on phenotype in this version.

## 3. Artificial alleles

The two alleles are labelled `A` and `a`. These labels are symbolic. They do not encode DNA sequences and are not mapped to naturally occurring variants or specific genes.

The use of two alleles per locus is a design constraint for the initial model. Real populations can contain more than two alleles at a locus, and real genetic effects can be more complex than the representation used here.

## 4. Dominance rule

Complete dominance is assumed at every locus:

- `AA`: dominant expression state;
- `Aa`: dominant expression state;
- `aa`: recessive expression state.

Define the expression indicator for locus \(i\) as:

\[
e_i =
\begin{cases}
1, & L_i \in \{AA,Aa\},\\
0, & L_i = aa.
\end{cases}
\]

This rule describes phenotype expression only. It does **not** describe how alleles are transmitted to offspring. In a future reproductive model, transmission must be defined separately, with each parent contributing one allele copy per locus under the selected inheritance assumptions.

## 5. Locus-specific effects

Each locus has its own effect coefficient, \(\beta_i\), measured in millimetres. The five effects must be different in magnitude in the initial specification. Their signs are not predetermined: an effect may increase or decrease thorax length relative to the baseline.

Dominance and effect direction are separate concepts. Saying that `A` is dominant means that `Aa` has the same locus-level expression state as `AA`; it does not mean that `A` must increase the trait.

No numerical coefficients are assigned here. Values require a transparent calibration or simulation-design procedure and must not be described as measured effects of real genes.

## 6. Across-locus interaction

The initial model assumes additive combination across loci. There is no epistasis in version 0.1: the contribution assigned to one locus does not depend on the genotype at another locus.

This assumption is made to keep the genotype-to-phenotype mapping identifiable and easy to test. It is not a claim that real thorax development lacks gene interactions.

## 7. Linkage and recombination

The present individual-level model does not define chromosome positions, linkage, or recombination. It therefore makes no claim about physical genomic arrangement.

If reproduction is introduced, the first inheritance implementation may use independent segregation as an explicit simplifying assumption. A later model can introduce linkage and recombination if the scientific question requires them.

## 8. Genotype space

Each of the five loci has three possible unordered genotypes. The total number of multilocus genotype combinations is:

\[
N_G = 3^5 = 243.
\]

This finite state space is small enough to enumerate exhaustively during validation. Exhaustive checks should confirm that every possible genotype maps to a valid phenotype and that the dominance rule is applied consistently.

## 9. Explicit limitations

The model omits real DNA sequence, gene regulation, developmental pathways, multiple alleles, incomplete dominance, codominance, epistasis, linkage, recombination, mutation, and environmental effects. These omissions are intentional for version 0.1 and should be recorded whenever results are interpreted.
