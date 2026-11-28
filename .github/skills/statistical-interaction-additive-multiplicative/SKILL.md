---
name: statistical-interaction-additive-multiplicative
description: Use when assessing whether two exposures interact to produce disease risk, choosing between additive and multiplicative scales, or interpreting stratified and joint-effects analyses.
---

## Overview

Interaction means the effect of exposure X on outcome Y depends on the value of a third variable Z. This is different from confounding (which distorts the truth) and mediation (which explains the pathway). Interaction is a fact of nature worth describing, not a bias to correct.

Two strategies exist for evaluating statistical interaction: stratification and joint effects. They answer slightly different questions and produce different table structures.

## When to Use

Use stratified analysis when asking: "Does the X-Y association differ across subgroups of Z?" Each stratum gets its own reference group.

Use joint effects when asking: "Is the combined risk of X and Z greater than expected from their individual effects?" All groups share one reference: the doubly unexposed (R00). This approach is preferred. It gives more information, avoids misleading comparisons from different reference groups, and makes calculating interaction contrasts straightforward.

## Core Pattern

Four average risks drive everything:

- R11 = risk when X=1, Z=1
- R10 = risk when X=1, Z=0
- R01 = risk when X=0, Z=1
- R00 = risk when X=0, Z=0 (reference)

Interaction is scale-dependent. The same data can show interaction on one scale and not the other. This is not a contradiction, it is a property of ratio vs. difference measures.

## Step-by-Step Process

**Additive interaction (risk differences)**

Stratified: compare (R11 - R01) vs. (R10 - R00). Equal = no additive interaction.

Interaction Contrast (IC):
```
IC = R11 - R10 - R01 + R00
```
- IC = 0: no additive interaction
- IC > 0: superadditive (synergy)
- IC < 0: subadditive

RERI (for use when you only have ratio measures from logistic/Cox models):
```
RERI = RR11 - RR10 - RR01 + 1
```
where RR11 = R11/R00, etc. Same interpretation: RERI > 0 is superadditive.

**Multiplicative interaction (risk ratios)**

Stratified: compare (R11/R01) vs. (R10/R00). Equal = no multiplicative interaction.

Measure of Multiplicative Interaction:
```
MMI = RR11 / (RR10 * RR01)
```
- MMI = 1: no multiplicative interaction
- MMI > 1: supermultiplicative
- MMI < 1: submultiplcative

## Judgment & Heuristics

**Scale combinations matter.** If both exposures cause the outcome, you cannot have no interaction on both scales simultaneously. Homogeneity on one scale forces heterogeneity on the other. The one "No/No" cell in the 2x2 scenario table only appears when one exposure is not associated with the outcome.

**The interaction fallacy.** Heterogeneous odds ratios across strata can suggest interaction that does not exist among the corresponding risk ratios. This happens when disease prevalence is high in one stratum, making OR a poor approximation of RR. Do not use ORs to assess additive interaction without checking this.

**Sample size.** Tests for statistical interaction require much larger samples than main-effect tests. Absence of a significant interaction term does not mean absence of interaction.

**Order of operations.** Control for confounding before evaluating interaction. A confounded estimate of the main effect produces a distorted baseline for comparison.

**Regression shortcuts.** Additive interaction: use linear model with cross-product term, assess via t-test. Multiplicative interaction: use logistic or Cox with cross-product term, assess via Wald test or LRT. For additive interpretation from a multiplicative model, use indicator variables and compute RERI with confidence intervals.

## Common Mistakes

**Using different reference groups in stratified analysis.** Each stratum has its own reference (R01 in Z=1 stratum, R00 in Z=0 stratum). This can mislead. The joint effects table with one common reference (R00) avoids this.

**Concluding no interaction from RR homogeneity.** RR homogeneity across strata does not mean no mechanistic interaction. It only means no multiplicative interaction. Additive interaction may still be present.

**Ignoring scale when interpreting cross-product terms.** A product term in a logistic model tests multiplicative interaction, not additive. Reporting it as evidence of "interaction" without specifying scale is incomplete.

**Reporting a pooled (adjusted) estimate when interaction is present.** If interaction exists, stratum-specific estimates are the finding. A pooled estimate averages across strata that genuinely differ and obscures the story.

## Quick Reference

| Test | Formula | No interaction | Superadditive/multiplicative |
|---|---|---|---|
| Interaction Contrast (IC) | R11 - R10 - R01 + R00 | IC = 0 | IC > 0 |
| RERI | RR11 - RR10 - RR01 + 1 | RERI = 0 | RERI > 0 |
| Stratified RD | (R11-R01) = (R10-R00) | Equal | Z=1 stratum larger |
| Stratified RR | (R11/R01) = (R10/R00) | Equal | Z=1 stratum larger |
| Measure of Mult. Interaction | RR11 / (RR10 * RR01) | = 1 | > 1 |