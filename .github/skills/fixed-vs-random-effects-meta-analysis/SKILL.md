---
name: fixed-vs-random-effects-meta-analysis
description: Use when choosing between fixed and random effects models for a meta-analysis, interpreting pooled estimates under each model, or explaining why variance estimates differ between them.
---

## Overview

Both models produce a weighted average of study-specific effect estimates. The difference is in what they assume about the distribution of true effects and how they weight each study.

Fixed effects assumes one true underlying effect. All studies estimate that same value. Variability across study results is purely from sampling error.

Random effects assumes each study has its own true effect, and those true effects are drawn from a distribution around a mean. Variability across study results comes from sampling error *plus* real between-study differences.

## When to Use

Use when selecting an analytical model for meta-analysis, interpreting confidence intervals from published meta-analyses, or explaining to a collaborator why two analyses of the same studies produced different pooled estimates.

## Core Pattern

Both models compute:

Pooled estimate = sum(Ws * B_s) / sum(Ws)

The only difference is how Ws is defined.

- Fixed effects: Ws = 1 / Var(B_s)
- Random effects: Ws = 1 / [Var(B_s) + tau-squared]

Tau-squared is the estimated between-study variance. When tau-squared = 0, the two models are identical.

## Step-by-Step Process

**Fixed effects weighting**

Weight each study by the inverse of its within-study variance. Larger studies have smaller variances (more participants, tighter estimates), so they get larger weights. A study with 10,000 participants will dominate a study with 200.

Formula: W_s = [Var(B_s)]^-1

Pooled variance: Var(pooled) = 1 / sum(W_s)

**Random effects weighting (DerSimonian-Laird)**

Estimate tau-squared first, using the Q statistic:

tau-squared = max(0, [Q - (S-1)] / [sum(W_s) - sum(W_s^2)/sum(W_s)])

Where Q = sum(W_s * (B_pooled_fixed - B_s)^2)

Then add tau-squared to each study's variance before inverting:

W_s = [Var(B_s) + tau-squared]^-1

Result: large studies are down-weighted relative to fixed effects. Small studies get relatively more weight. CIs are wider.

**Consequences of model choice**

When tau-squared is large, all studies are weighted more equally under random effects. The pooled estimate becomes a weighted average of study effects rather than a precision-weighted estimate of a single truth.

Random effects CIs are always at least as wide as fixed effects CIs, and often considerably wider.

## Judgment & Heuristics

**For observational epidemiology, random effects is almost always more appropriate.** Studies differ in design, population, exposure assessment, and adjustment. Assuming they all estimate one true effect is hard to defend.

**Fixed effects has a clean interpretation when it applies.** If you genuinely believe all studies are estimating the same underlying parameter (e.g., a well-controlled RCT replicated in multiple sites with identical protocols), fixed effects weights optimally.

**When heterogeneity is high, both models are problematic.** Under high tau-squared, random effects weights become approximately equal across studies, and the pooled estimate has a wide CI. This isn't a failure of the model; it's an accurate reflection of the evidence. The right response is to investigate sources of heterogeneity, not to switch models.

**Small studies and random effects.** Under random effects, small studies get relatively larger weight than under fixed effects. This can amplify publication bias effects, since small studies with positive results are more likely to be published.

**Controversial area.** The choice of between-study variance estimator (DerSimonian-Laird vs. REML vs. others) affects results, particularly with few studies. DerSimonian-Laird is standard but known to underestimate tau-squared in small meta-analyses.

## Common Mistakes

**Running both models and reporting whichever gives the significant result.** Pick based on the conceptual question, not the p-value.

**Assuming random effects is always "more conservative."** It is when there's heterogeneity. When tau-squared = 0, they're identical. And the wider CIs aren't conservatism for its own sake; they reflect real uncertainty.

**Treating the DerSimonian-Laird tau-squared estimate as precise.** With fewer than 10 studies, this estimate is noisy. Report it with appropriate humility.

**Forgetting that model choice doesn't fix heterogeneity.** Random effects accounts for heterogeneity in the weighting; it doesn't explain it. You still need sensitivity analyses.

## Quick Reference

| Feature | Fixed Effects | Random Effects |
|---|---|---|
| Assumption | One true effect | Distribution of true effects |
| Weight formula | 1/Var(B_s) | 1/[Var(B_s) + tau-squared] |
| Between-study variance | Not estimated (assumed 0) | Estimated as tau-squared |
| CI width | Narrower | Wider (often considerably) |
| Large study weighting | Higher relative weight | Down-weighted relative to fixed |
| When tau-squared = 0 | Same as random effects | Same as fixed effects |
| Appropriate for | Homogeneous RCTs | Most observational meta-analyses |
| Standard method | Inverse variance | DerSimonian-Laird (1986) |