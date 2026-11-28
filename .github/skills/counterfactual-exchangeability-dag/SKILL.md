---
name: counterfactual-exchangeability-dag
description: Use when forming a causal research question, reasoning about potential outcomes, evaluating whether a comparison group is valid, or interpreting directed acyclic graphs (DAGs) with confounders, mediators, and colliders.
---

## Overview

Causal inference in epidemiology starts with a simple question: what would have happened to this person under a different exposure? That counterfactual framing is what separates causal questions from purely descriptive ones.

Every individual has two potential outcomes: what actually happened (the factual) and what would have happened under the other exposure (the counterfactual). You can never observe both for the same person. The whole problem of causal inference is reconstructing that missing counterfactual using a comparison group.

Exchangeability means the unexposed group has the same potential outcome distribution as the exposed group would have had if they'd been unexposed. When exchangeability holds, the unexposed stand in as a valid counterfactual. When it doesn't, you have confounding.

## When to Use

Use when you need to: decide what to control for in a model, interpret a DAG, distinguish confounders from mediators from colliders, or evaluate whether a study comparison group is valid.

## Core Pattern

Three node types appear on DAGs. Getting them wrong ruins the analysis.

**Confounder:** causes both X and Y. Opens a backdoor path. Control for it.

**Mediator:** X causes Z, Z causes Y. Z is on the causal pathway. Do NOT control for it if you're estimating the total effect. Control for it only in mediation analysis to isolate the direct effect.

**Collider:** two arrows converge on the same node, and that node sits on a path from X to Y. The path is naturally blocked. If you condition on a collider, you open the path and induce spurious association. This is the counterintuitive one.

## Step-by-Step Process

1. Draw the DAG before touching the data. List all known causes of exposure and outcome.
2. Identify every path from X to Y (causal and non-causal).
3. For each path, classify every node as confounder, mediator, or collider.
4. Decide what to control for based on your research question:
   - Total effect of X on Y: block backdoor paths (confounders), leave causal paths open (don't control mediators).
   - Direct effect of X on Y: control the mediator AND any confounders of the mediator-outcome relationship.
5. Never condition on a collider unless you have a specific reason and can account for the bias it introduces.

## Judgment & Heuristics

The strength of a risk factor's effect is not fixed. It depends on how common its causal partners are in the population you're studying. A causal partner that's rare will make the exposure look weak. A causal partner that's common will make it look strong. This is why results don't perfectly replicate across populations, and it's not necessarily a flaw in either study.

When you see heterogeneity across studies, ask: could the populations differ in prevalence of causal partners? That's usually a better first explanation than assuming one study is wrong.

For mediation questions (what fraction of X's effect on Y goes through Z?), you must control for confounders of the Z-Y relationship, not just X-Y confounders. These are often different variables.

Psychosocial stress that affects both exposure and outcome is a confounder. Inflammation caused by an exposure is likely a mediator. Conditioning on a birth outcome when studying prenatal exposures is a classic collider trap.

## Common Mistakes

**Controlling for mediators when estimating total effects.** If you want to know whether air pollution causes preeclampsia, don't adjust for inflammation if inflammation is how air pollution causes preeclampsia. You'll block the very effect you're trying to measure.

**Ignoring colliders.** Colliders are blocked by default. The mistake is adjusting for them in a model (or stratifying on them) and then concluding there's no confounding because you "controlled for everything."

**Assuming exchangeability without checking.** Randomization gives you exchangeability by design. Observational studies need it to be argued, not assumed. Confounders break exchangeability.

**Conflating effect modification with confounding.** A variable that changes the magnitude of an effect across its strata is an effect modifier. A variable that creates a spurious association is a confounder. The same variable can be both.

## Quick Reference

| Node Type | Definition | What to Do |
|-----------|-----------|------------|
| Confounder | Causes both X and Y | Control for it |
| Mediator | X causes it, it causes Y | Do NOT control (total effect); DO control (direct effect) |
| Collider | Two variables on the same path both cause it | Do NOT control; conditioning opens spurious path |
| Exchangeability | Unexposed have same potential outcomes as exposed counterfactual | Required for valid causal comparison |
| Causal partner prevalence | Common causal partners = stronger apparent effect | Explains heterogeneity across studies |