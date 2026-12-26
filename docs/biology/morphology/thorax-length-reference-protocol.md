# Thorax Length — Reference Measurement Protocol

**Document ID:** GEL-BIO-MOR-001  
**Version:** 0.1  
**Status:** Proposed operational protocol; requires review against the selected primary study and available measurement resources

## 1. Purpose

This document defines how thorax length is to be treated as the initial quantitative phenotype. A phenotype must have an operational definition: the same anatomical landmarks and measurement procedure must be used consistently if measurements are to be compared.

This protocol supports the version 0.1 calibration context. Accepted decisions and limitations remain authoritative in [Model Decisions and Limitations — Version 0.1](../../architecture/decisions-and-limitations-v0.1.md).

## 2. Reference organism and sample scope

- **Species:** *Drosophila melanogaster*.
- **Reference sex:** female.
- **Developmental stage:** adult.
- **Measurement unit:** millimetres (mm).

The initial calibration is restricted to females because the selected reference dataset reports female thorax-length measurements. Do not mix male and female observations in one calibration unless sex is explicitly modelled or the source demonstrates that pooling is appropriate.

## 3. Rearing temperature

A rearing temperature of **17 °C** is selected as the initial reference condition because the selected study reports thorax-length data for female lines reared at this temperature as well as at a warmer condition.

This is a calibration choice, not a universal optimum or a claim that 17 °C is environmentally neutral. Temperature can affect development and body size in *D. melanogaster*. Keep temperature fixed in version 0.1; later experiments can vary it deliberately.

## 4. Age and developmental timing

For a controlled future laboratory measurement, use a clearly recorded adult age window and keep it constant across samples. A proposed operational window is **8–10 days after eclosion**, but this is a protocol choice that must be checked for compatibility with the primary dataset and the available experimental method before being treated as final.

If the project uses published measurements rather than collecting specimens, do not assume that the paper's age protocol matches this proposed window. Record the age or developmental timing exactly as reported by the source; if it is not reported, mark it as unavailable rather than infer it.

## 5. Anatomical measurement definition

Thorax length must be measured using the same anatomical landmarks throughout the dataset. The selected primary study's operational definition and imaging/measurement method should take precedence when extracting its data.

For any new measurements, document:

- the anterior and posterior landmarks used;
- specimen orientation and imaging setup;
- image calibration procedure and scale reference;
- software or instrument used;
- measurement precision and rounding rule;
- whether measurements are taken once or repeated by independent observers.

Do not substitute a different body-size proxy (such as wing length or overall body length) and label it thorax length.

## 6. Units and data recording

Store thorax length in millimetres. If source data are supplied in micrometres, convert using:

\[
1\,\mathrm{mm}=1000\,\mathrm{\mu m}.
\]

Retain the original value and unit in the source-extraction record so that the conversion can be audited. Do not round values earlier than necessary.

## 7. Reference empirical study

The selected reference is:

Lafuente, E., Duneau, D., & Beldade, P. (2018). “Genetic basis of thermal plasticity variation in *Drosophila melanogaster* body size.” *PLOS Genetics*.

The study examines variation in body size across genetic lines and rearing temperatures, including thorax-length measurements. It is relevant for establishing the approximate measurement scale and for demonstrating that genetic background and temperature can both matter.

The study does **not** identify the effects of the five artificial loci defined by this project. Its line-level observations must not be reinterpreted as estimates of the model's artificial \(\beta_i\) coefficients.

## 8. Data extraction requirements

Before using published measurements for calibration, extract and record:

- the exact thorax-length definition;
- sex and sample inclusion criteria;
- rearing temperature and other reported rearing conditions;
- developmental timing or adult age, if reported;
- number of lines and number of individuals per line, where available;
- whether values are individual measurements, line means, or another summary;
- units, uncertainty measures, and any exclusions;
- the exact table, figure, supplementary file, or dataset from which values were obtained.

Keep individual-level measurements separate from line means. A range of line means is not an observed range of all individuals and is not automatically a population distribution.

## 9. Protocol status

The reference species, sex, trait, unit, and initial temperature are selected for version 0.1. The proposed 8–10-day adult age window and exact anatomical landmark implementation remain subject to verification. No numerical baseline or locus-effect coefficient is established by this protocol.
