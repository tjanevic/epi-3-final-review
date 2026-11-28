---
name: heterogeneity-in-meta-analysis
description: Use when quantifying between-study variability in a meta-analysis, deciding whether heterogeneity is a problem, or investigating what's driving differences across study results.
---

## Overview

Statistical heterogeneity means the differences in study results are larger than would be expected from sampling error alone. Some real difference in effects is present across studies.

This matters because a pooled estimate summarizing heterogeneous studies can obscure more than it reveals. The variation between studies is sometimes the most interesting finding.

## When to Use

Use when evaluating whether a meta-analytic pooled estimate is trustworthy, when interpreting Q statistics and I2 from published work, or when designing sensitivity analyses to explain why studies disagree.

## Core Pattern

Two statistics do most of the work: Q tests whether heterogeneity exists, I2 quantifies how much of the total variance is between-study rather than within-study.

Q is a test. I2 is a descriptor. You need both.

## Step-by-Step Process

**Compute Q**

Q = sum over studies of: W_s * (B_pooled - B_s)^2

Where B_pooled is the fixed-effects pooled estimate and W_s = 1/Var(B_s).

Q follows a chi-squared distribution with (S-1) degrees of freedom under the null of no heterogeneity. A significant p-value suggests heterogeneity beyond chance.

**Compute I2**

I2 = 100 * (Q - df) / Q, where df = S - 1

I2 ranges 0-100%. Rough benchmarks: 0-25% low, 25-50% moderate, 50-75% substantial, 75-100% considerable. These are guidelines, not cutoffs.

I2 = 80% means 80% of the total variation across studies is due to heterogeneity rather than sampling error. The other 20% is what you'd expect from chance.

**Why both matter**

Q is sensitive to the number of studies. A meta-analysis with 30 studies will detect modest heterogeneity; one with 4 studies will miss substantial heterogeneity. I2 is not affected by the number of studies, which is why it's more comparable across meta-analyses.

**Investigate sources**

When I2 is high, the question is why. Possible sources:
- Different study designs (case-control vs. cohort)
- Different populations (age, sex, geography)
- Different exposure definitions or assessment methods
- Different outcome ascertainment
- Different covariate adjustment
- Different contrasts (quintile 5 vs. 1 vs. consumer vs. never)
- Different follow-up durations
- Effect modification by a third variable
- Bias operating differently across studies

**Sensitivity analyses**

Remove studies with unusual designs, populations, or quality scores. Recompute the pooled estimate. If it changes substantially, those studies were driving the result.

Stratify analyses by suspected moderator (study design, geographic region, assessment method). Compare pooled estimates across strata.

**Meta-regression**

Regress study-level effect estimates on study-level characteristics to explain variance. Treat studies as units. Works better with many studies (10+). Low power with few studies.

## Judgment & Heuristics

**Don't trust Q alone with few studies.** With 4 studies, Q has minimal power. A p-value of 0.30 does not mean no heterogeneity. Look at the forest plot and use I2.

**High I2 doesn't automatically invalidate the pooled estimate.** It means you should interpret it cautiously and investigate sources. If the direction of effect is consistent across studies even when magnitudes vary, that's meaningful.

**Low I2 doesn't mean you can ignore differences.** Studies can agree on average while differing importantly in subgroups or for specific populations.

**The forest plot is not decoration.** Visually inspect whether effect estimates and CIs overlap before trusting the statistics. A forest plot showing all studies on the same side of the null with overlapping CIs is reassuring even if I2 is 50%.

**Subgroup analyses explaining heterogeneity are hypothesis-generating.** Don't over-interpret a post-hoc finding that case-control studies show stronger effects than cohort studies without thinking through why that would make biological or methodological sense.

## Common Mistakes

**Reporting I2 without explanation.** "I2 = 62%" tells readers a number. They need to know what it means for interpreting the pooled estimate.

**Treating heterogeneity as a nuisance rather than a finding.** In observational epidemiology, heterogeneity often reflects real effect modification. Explaining it is the scientific contribution.

**Running many post-hoc subgroups to find where heterogeneity disappears.** This is p-hacking at the meta-analytic level. Pre-specify which subgroup analyses you'll run.

**Using I2 cutoffs mechanically.** I2 = 50% is not a bright line. Context matters: whether studies differ in direction vs. magnitude, the sample sizes involved, the biological plausibility of true effect variation.

## Quick Reference

| Statistic | Formula | Distribution | Limitation |
|---|---|---|---|
| Q | sum[W_s(B_pool - B_s)^2] | chi-squared, df=S-1 | Low power with few studies |
| I2 | 100*(Q-df)/Q | 0 to 100% | Noisy estimate with few studies |
| tau-squared | DerSimonian-Laird formula | Positive or 0 | Underestimated with small S |

| I2 Range | Rough Interpretation |
|---|---|
| 0-25% | Low heterogeneity |
| 25-50% | Moderate |
| 50-75% | Substantial |
| 75-100% | Considerable |

| Source of Heterogeneity | Investigation Approach |
|---|---|
| Study design | Stratify by design type |
| Population differences | Stratify by age, sex, geography |
| Exposure assessment | Stratify by assessment method |
| Adjustment differences | Stratify by adjustment factors |
| Effect modification | Meta-regression on moderator |
| Bias / quality | Exclude low-quality studies |