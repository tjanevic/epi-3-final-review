---
name: case-control-sampling-strategies
description: Use when designing a case-control study, choosing between cumulative, case-cohort, or density sampling, or determining what causal measure the odds ratio approximates under each design.
---

## Overview

Case-control studies are efficient because you sample from cases and controls rather than following an entire cohort. But how you sample controls determines what the OR estimates, whether you need the rare disease assumption, and what regression model is appropriate.

This is not a minor detail. Getting the sampling strategy wrong means your OR estimates the wrong thing.

## When to Use

Use when planning the control selection strategy in a case-control study, deciding whether a rare disease assumption is needed, or choosing between logistic regression and other analytic models.

## Core Pattern

Three main strategies:

**Cumulative sampling:** controls are sampled from non-cases at the end of follow-up. The OR approximates the risk ratio only if the rare disease assumption holds (outcome prevalence low). Use logistic regression.

**Case-cohort sampling:** controls are a random sample of the entire cohort at baseline, regardless of eventual outcome. OR approximates the risk ratio without the rare disease assumption. Requires specialized variance methods in analysis. Start with Cox-based cohort models, not logistic regression.

**Density sampling (nested case-control):** controls are sampled from those at risk at the moment each case occurs (risk set sampling). The OR directly estimates the rate ratio without requiring the rare disease assumption. Analyzed with Cox proportional hazards.

## Step-by-Step Process

1. Define your source population and the risk period.
2. Identify all cases arising from the source population during follow-up.
3. Choose sampling strategy based on:
   - Is the disease rare? If yes, cumulative sampling is acceptable.
   - Do you want to estimate rate ratio directly? Use density sampling.
   - Do you want risk ratio without rare disease assumption? Use case-cohort.
4. Sample controls according to strategy. Document selection probabilities.
5. Choose analytic model:
   - Cumulative + unmatched: logistic regression
   - Cumulative + matched: conditional logistic regression
   - Multiple case types: polytomous logistic regression
   - Case-cohort or density: Cox proportional hazards

## Judgment & Heuristics

Density sampling is often the most defensible design for case-control studies nested within cohorts. Controls are sampled from the risk set at the time each case occurs, mirroring how cohort studies work. The OR estimates the rate ratio directly, no rare disease assumption needed.

Cumulative sampling is simpler to execute but requires the rare disease assumption for the OR to approximate a risk ratio. If you're studying a common outcome, the OR will overestimate the risk ratio, sometimes substantially.

In case-control studies, selection bias is avoided when controls are selected independently of exposure status. This is why hospital-based controls are tricky: hospital admission may be associated with exposures you're studying, biasing the control group.

Matching in case-control studies controls confounding by design but requires conditional logistic regression in analysis. If you match and then use standard logistic regression, you undo the matching and can produce biased estimates.

## Common Mistakes

**Using logistic regression for density-sampled or case-cohort controls.** Density and case-cohort sampling require cohort-based models like Cox regression, not logistic regression. Using the wrong model misidentifies what the OR estimates.

**Assuming OR approximates RR when disease is common.** The rare disease assumption is a threshold, not a guarantee. For outcomes with 10%+ prevalence, the approximation breaks down meaningfully.

**Sampling controls from a different source population than cases.** Cases and controls must come from the same source population. If a case would have been in your study had they become a control, then controls who become cases belong in the case group.

**Ignoring the matched design in analysis.** Matching without conditional logistic regression wastes the efficiency gains from matching and can bias results.

## Quick Reference

| Sampling Strategy | OR Estimates | Rare Disease Assumption? | Regression Model |
|-------------------|-------------|--------------------------|------------------|
| Cumulative | Risk Ratio | Yes (for OR to approx RR) | Logistic; conditional logistic if matched |
| Case-cohort | Risk Ratio | No | Cox (cohort models) |
| Density (nested CC) | Rate Ratio | No | Cox (cohort models) |