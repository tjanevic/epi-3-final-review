---
name: pooled-analysis-individual-data
description: Use when combining individual-level data from multiple studies into a single analysis, deciding whether pooled analysis or meta-analysis is appropriate, or planning data harmonization across studies.
---

## Overview

A pooled analysis combines the raw individual-level data from multiple independent studies, harmonizes it into a common format, and analyzes it as a single dataset (or via a two-stage approach). This is fundamentally different from meta-analysis, which combines published effect estimates.

The distinction matters because access to individual data allows you to standardize exposure and outcome definitions, examine dose-response precisely, and run subgroup analyses that no individual study was powered to address.

The tradeoff: pooled analyses are expensive, slow, and require substantial coordination. Meta-analysis of the same studies would cost about 5x less and take roughly half the time.

## When to Use

Use when publication bias is a serious concern and unpublished data can be obtained, when exposure or outcome definitions are too heterogeneous across studies to combine meaningfully from published estimates, when dose-response analysis requires consistent exposure categories, or when subgroup analyses require sample sizes that no individual study can provide.

## Core Pattern

Recruit collaborating studies → obtain primary data → harmonize exposures, outcomes, covariates → analyze using lumped or two-stage approach → assess heterogeneity → report.

The analytic choices mirror meta-analysis, but the data management before analysis is the hard part.

## Step-by-Step Process

**Recruit participating studies and establish agreements**

Investigators need formal agreements covering intellectual property, authorship, data use, and publication rights. This takes time and is often the rate-limiting step. Studies need clear incentive to participate.

**Obtain and audit primary data**

Get outcome, exposure, and covariate data from each study. Immediately audit for errors: impossible values, inconsistent codings, missing data patterns that suggest data quality problems. Errors in original data are multiplied across the pooled analysis.

**Harmonize data**

Data standardization is best done prospectively (before collection). Data harmonization is what you do when data already exist. Goals: common variable definitions, common coding schemes, consistent units.

Physical activity is a classic hard case. One study asks about moderate and strenuous activity in hours/week. Another asks a single question about exercise frequency. A third has a detailed inventory of specific activities. Making these comparable requires documented assumptions and introduces error.

Biomarker measurements are similarly tricky. In the vitamin D/pancreatic cancer pooled analysis, samples from 6 of 8 cohorts were sent to a single laboratory to eliminate inter-lab measurement differences (mean 25(OH)D varied from 17 to 36 ng/ml across labs using the same samples). This is the gold standard when feasible.

**Choose analytical approach**

Two options:

*Lumped approach:* Combine all individual data into one dataset. Analyze as a single study, adding study site as a fixed effect covariate (or using GEE or multilevel models to account for clustering within study). Computationally simpler. Assumes the same model structure applies across studies.

*Two-stage approach:* Run study-specific analyses using a common protocol, then pool the study-specific estimates using fixed or random effects meta-analysis. This is mathematically equivalent to meta-analysis of published estimates, except you control the first-stage analysis. Allows study-specific confounding adjustment.

When there's no confounding or effect modification, both approaches give equivalent results. When confounders differ across studies in distribution or effect, two-stage handles this better by allowing study-specific estimates.

**Assess and investigate heterogeneity**

Same tools as meta-analysis: Q statistic, I2, sensitivity analyses by study subgroups. Advantage here is you can investigate heterogeneity at the individual level too (do within-study subgroup analyses and compare patterns).

## Judgment & Heuristics

**Is pooled analysis worth it?** The OC/ovarian cancer comparison is instructive: pooled analysis at $259K and 2+ years vs. meta-analysis at $49K and 26 weeks. Pooled analysis yielded 10 risk factors; meta-analysis yielded 1. That's the value proposition, but it requires rich, in-depth individual data and enough cases to study rare outcomes or subgroups.

**Standardized biomarkers are a major advantage.** When the exposure is a blood measurement, sending samples to one lab eliminates a dominant source of heterogeneity. Not always possible, but worth designing for.

**Prospective harmonization beats retrospective harmonization every time.** If you know you'll eventually pool data, design measurement instruments to be compatible across studies from the start. Retrospective harmonization introduces error and requires assumptions that are difficult to validate.

**Publication bias is reduced but not eliminated.** Studies that have already published null results are identifiable and can be recruited. But studies that were abandoned before publication may still be missing. And investigators of truly null studies may be less motivated to participate.

**The lumped approach needs study as a covariate.** Don't pool raw individual data and ignore study membership. Studies differ systematically in population and methods. At minimum, include study as a fixed effect. Consider random effects for study if the number of studies is large enough.

## Common Mistakes

**Underestimating data management time.** Data harmonization routinely takes longer than analysis. Plan for multiple rounds of cleaning, queries back to study sites, and unexpected coding differences.

**Harmonizing measures that aren't really comparable.** If physical activity instruments differ fundamentally, harmonizing them creates a variable that appears consistent but contains substantial measurement error. Better to be explicit about the differences than to paper over them.

**Waiting for all studies to publish before submitting the pooled paper.** Coordinating publication timing across many studies with independent authorship interests is a significant logistical challenge.

**Ignoring clustering in the lumped approach.** Individuals within the same study are not independent. Failure to account for this underestimates standard errors.

## Quick Reference

| Feature | Meta-Analysis | Pooled Analysis |
|---|---|---|
| Data combined | Published effect estimates | Individual-level raw data |
| Cost | Lower (~$50K in one comparison) | Higher (~$260K in same comparison) |
| Time | Months | Years |
| Exposure standardization | Limited (use published estimates) | High (recode at source) |
| Dose-response analysis | Often limited by published contrasts | Flexible, consistent categories |
| Subgroup analyses | Limited by published data | Flexible, powered if data rich |
| Publication bias | Remains a threat | Reduced (can include unpublished) |
| Biomarker comparability | Cannot re-run assays | Can send to central lab |
| Analytic approach | Fixed or random effects | Lumped or two-stage |
| When preferred | Speed, cost, initial synthesis | Rare outcomes, subgroups, harmonization needed |