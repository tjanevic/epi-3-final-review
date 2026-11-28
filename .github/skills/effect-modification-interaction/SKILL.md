---
name: effect-modification-interaction
description: Use when you need to assess whether a third variable changes the magnitude of an exposure-outcome association, distinguish additive from multiplicative interaction, compute an interaction contrast, or interpret joint effects using a common reference group.
---

## Overview

Effect modification and interaction describe the same empirical phenomenon from different angles. Effect modification asks: does the association between X and Y differ across strata of Z? Interaction asks: is the joint effect of X and Z on Y different from what you'd predict from their individual effects?

Both matter. Which framing you use depends on your research question.

## When to Use

Use when you have three variables (exposure X, outcome Y, potential modifier Z) and want to know whether Z changes how X affects Y. Use additive interaction when you care about absolute risk differences (public health relevance). Use multiplicative interaction when comparing relative risk ratios across strata.

## Core Pattern

Define four risks using the combinations of X and Z:
- R11: risk when X=1, Z=1
- R10: risk when X=1, Z=0
- R01: risk when X=0, Z=1
- R00: risk when X=0, Z=0 (the universal reference for joint effects)

**Stratified approach** (two separate reference groups): compute RD or RR within each stratum of Z. If they differ, there's interaction on that scale.

**Joint effects approach** (one common reference group R00): compute RD and RR for each exposure-modifier combination against R00.

## Step-by-Step Process

**Stratified analysis:**
1. Split the data by Z.
2. In Z=1 stratum: compute RD = R11 - R01, RR = R11/R01.
3. In Z=0 stratum: compute RD = R10 - R00, RR = R10/R00.
4. Compare RDs across strata for additive interaction. Compare RRs across strata for multiplicative interaction.
5. If RDs are equal: no additive interaction. If RRs are equal: no multiplicative interaction.

**Interaction Contrast (additive, joint effects):**

IC = R11 - R10 - R01 + R00

- IC = 0: no additive interaction
- IC > 0: super-additive (synergy)
- IC < 0: sub-additive (antagonism)

**Measure of Multiplicative Interaction (joint effects):**

MMI = RR11 / (RR10 * RR01)

- MMI = 1: no multiplicative interaction
- MMI > 1: super-multiplicative
- MMI < 1: sub-multiplicative

Note: RR10 = R10/R00, RR01 = R01/R00, RR11 = R11/R00.

## Judgment & Heuristics

Additive and multiplicative interaction can point in different directions. It's entirely possible to have no additive interaction but meaningful multiplicative interaction, or vice versa. Neither is universally "correct." Pick the scale that matches your question.

For public health decisions, additive interaction matters more. If two risk factors together cause more absolute cases than their individual effects summed, intervention on either one will reduce burden more than the individual RRs suggest.

For biological synergy arguments, additive interaction (the IC) is the right metric, not multiplicative. This surprises people who default to ratios. A nonzero IC signals that the two exposures act together in a way that can't be explained by their separate effects.

The stratified approach and joint effects approach are complementary. Stratified gives you effect estimates within each subgroup, each with its own reference group. Joint effects gives you a unified table with one reference, useful for comparing across all four combinations.

When Z is a true effect modifier (biological sense), you report stratum-specific estimates rather than a pooled estimate. Pooling would average across heterogeneous groups and produce a meaningless weighted average.

## Common Mistakes

**Using the wrong reference group.** Stratified analysis has two reference groups (R01 in Z=1, R00 in Z=0). Joint effects has one (R00). Mixing these up produces wrong interaction calculations.

**Concluding no interaction because the RR looks similar across strata.** Check the RD too. Additive and multiplicative interaction are independent assessments.

**Reporting a pooled estimate when interaction is present.** If RRs differ meaningfully by Z, report stratum-specific estimates. The pooled estimate obscures the finding.

**Confusing effect modification with confounding.** A confounder creates a spurious association. An effect modifier changes the magnitude of a real association. The analytical response is different: control confounders, report modifiers.

**Getting the IC formula wrong.** IC = R11 - R10 - R01 + R00. All four risks come from the joint effects table with R00 as reference. Don't subtract stratified RDs from each other directly.

## Quick Reference

| Concept | Formula | No Interaction | Synergy | Antagonism |
|---------|---------|---------------|---------|------------|
| Additive (stratified) | (R11-R01) vs (R10-R00) | RDs equal | Z=1 RD > Z=0 RD | Z=1 RD < Z=0 RD |
| Interaction Contrast | R11 - R10 - R01 + R00 | IC = 0 | IC > 0 | IC < 0 |
| Multiplicative (stratified) | (R11/R01) vs (R10/R00) | RRs equal | Z=1 RR > Z=0 RR | Z=1 RR < Z=0 RR |
| Multiplicative Measure | RR11 / (RR10 * RR01) | MMI = 1 | MMI > 1 | MMI < 1 |