---
name: interaction-confounding-distinction
description: Use when determining whether a third variable Z should be treated as a confounder to control for, an effect modifier to stratify by, or a mediator on the causal pathway.
---

## Overview

Three different phenomena involve a third variable Z alongside exposure X and outcome Y. They require completely different analytic responses. Mixing them up produces wrong conclusions and wrong tables.

- **Confounding:** Z distorts the estimated X-Y association. It is a bias. You control for it.
- **Interaction (effect modification):** Z changes the magnitude of the X-Y association. It is a real feature of nature. You describe it with stratum-specific estimates.
- **Mediation:** Z is part of the causal pathway from X to Y. Controlling for it blocks the path you are trying to study.

## When to Use

Use this framework when a covariate Z is associated with both X and Y, and you are deciding what to do with it analytically. Also use it when a reviewer or collaborator says "did you control for Z" and you need to evaluate whether controlling is appropriate.

## Core Pattern

The question to ask for each Z:

1. Is Z on the causal pathway from X to Y? If yes, it is a mediator. Do not adjust for it in a main effects analysis.
2. Does Z distort the X-Y association (i.e., is it a common cause of X and Y, not caused by X)? If yes, it is a confounder. Adjust for it.
3. Does Z change the strength of the X-Y association? If yes, it is an effect modifier. Report stratum-specific estimates.

Confounding and interaction can coexist for the same variable. A variable can confound the main effect and also modify it. Standard practice: control for confounding first, then assess interaction within the confounding-adjusted framework.

## Step-by-Step Process

**Identifying confounding:**
A confounder must be associated with the exposure, associated with the outcome, and not caused by the exposure (not a mediator). On a DAG, it is a common cause of X and Y with no arrow from X to Z.

Analytic response: include Z in the regression model, or use stratification and pool (Mantel-Haenszel). Report the adjusted estimate.

**Identifying interaction:**
Stratify the analysis by Z. Calculate the measure of association (RR or RD) in each stratum. If the stratum-specific estimates differ meaningfully, interaction is present.

Analytic response: report stratum-specific estimates. Do not pool them into a single adjusted estimate. That would average over something that genuinely varies.

**Identifying mediation:**
On a DAG, Z sits on the arrow from X to Y. Adjusting for Z would block the very path through which X causes Y, producing a biased (usually attenuated) estimate of the total effect.

Analytic response: do not adjust for Z in total-effect analyses. Use mediation analysis methods if you want to decompose direct vs. indirect effects.

## Judgment & Heuristics

**Confounding is a bias to remove. Interaction is a result to report.** This is the cleanest way to remember the distinction. When you see confounding, you want to make it go away. When you see interaction, you want to put it front and center.

**DAGs are the right tool, not rules of thumb.** The "associated with both X and Y" criteria for confounding can mislead. Draw the DAG. If Z is a collider on a path between X and Y, adjusting for it opens a spurious association. The DAG tells you what to do; the simple criteria do not.

**Effect modification does not require a causal relationship between Z and Y.** Statistical interaction (effect modification) is present when associations vary across strata of Z, whether or not Z causes Y. Mechanistic interaction requires more.

**When in doubt about ordering:** If you suspect Z is both a confounder and an effect modifier, control for confounding first (within strata if needed), then assess heterogeneity of the confounder-adjusted estimates across strata of the effect modifier.

**DAGs for interaction are unsettled.** Several proposals exist in the literature for representing interaction on DAGs (e.g., Attia et al. 2022 propose a cross-product node X*Z pointing to Y). None is in common use yet. For now, interaction is mostly assessed in the data rather than read off a DAG.

## Common Mistakes

**Adjusting for an effect modifier as if it were a confounder.** This pools stratum-specific estimates that genuinely differ and produces a misleading average. The adjusted estimate is not wrong in the same way a confounded estimate is wrong, but it hides a real finding.

**Adjusting for a mediator.** Extremely common. If depression causes both smoking and heart disease and also mediates the effect of poverty on heart disease, adjusting for depression in a poverty-heart disease model blocks the path. The estimate you get is not the total effect.

**Reporting only the adjusted estimate when interaction is present.** If you find significant effect modification, the stratum-specific estimates are the result. A pooled adjusted number is not the answer.

**Assuming that a significant interaction term means confounding is absent.** Confounding and effect modification can both be present simultaneously for the same variable Z.

## Quick Reference

| Feature | Confounding | Interaction (Effect Modification) | Mediation |
|---|---|---|---|
| What it is | Bias, distortion | Real variation in effect | Causal pathway |
| Analytic response | Adjust/control | Describe stratum-specific | Do not adjust (total effect) |
| What to report | Adjusted estimate | Stratum-specific estimates | Total and/or direct effect |
| DAG position of Z | Common cause of X and Y | Any; modifies X-Y strength | On path from X to Y |
| Can coexist? | Yes, with interaction | Yes, with confounding | Yes, with confounding |
| Order of operations | Handle first | Assess after confounding handled | Separate analysis |