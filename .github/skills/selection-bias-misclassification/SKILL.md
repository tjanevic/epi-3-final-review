---
name: selection-bias-misclassification
description: Use when evaluating whether a case-control or cohort study estimate is biased due to how participants entered the study, left the study, or had their exposure or disease incorrectly measured.
---

## Overview

Bias in epidemiology splits into two families: selection bias (who gets into or out of your study) and information bias (how accurately you measured what matters once they're in).

They're distinct problems with distinct solutions. Mixing them up leads to wrong diagnoses of what went wrong.

## When to Use

Use when you need to assess whether an OR or RR is distorted, evaluate a measurement tool's sensitivity/specificity, determine if misclassification is differential or nondifferential, or identify whether participation patterns could explain a null or inflated result.

## Core Pattern

**Selection bias** is about how the OR in your observed data compares to the OR in the source population. It arises when selection into the study depends on both exposure and disease jointly. If selection probabilities depend on exposure alone, disease alone, or neither, the OR is preserved.

Formula: observed OR = (A * p11 * D * p00) / (B * p10 * C * p01)

If selection probabilities are the same across any row or column, they cancel. The only scenario that biases the OR is when p11/p10 differs from p01/p00.

**Information bias** is about errors in measuring exposure or disease. The key split:
- Nondifferential misclassification: measurement error does not depend on the value of the other variable. Biases toward the null with binary exposures, though the bias can be substantial enough to completely flatten a real effect.
- Differential misclassification: measurement error DOES depend on the other variable (e.g., cases recall exposure differently than controls). Can bias in any direction.

## Step-by-Step Process

**For selection bias:**
1. Identify selection probabilities for each cell (exposed cases, unexposed cases, exposed controls, unexposed controls). These are often not directly observable. Use recruitment records, nonresponse audits, or population data if available. Otherwise, treat them as thought experiment anchors: map the pathway for each cell and ask whether cases who were exposed were more or less likely to present, be referred, or agree to participate than cases who were unexposed. Repeat for controls.
2. Ask whether the process that brought someone into your study could have been influenced by both their exposure status and their disease status simultaneously. If yes, bias is plausible.
3. If you have assumed or estimated probabilities, check whether p11*p00 equals p10*p01. If yes, no selection bias.
4. If not, use sensitivity analysis. Assume plausible ranges for the four probabilities based on what you know about recruitment mechanisms, then compute the biased OR for each combination. This tells you whether any reasonable set of values could explain your result.
5. Compare to the true OR to assess direction and magnitude.

**For misclassification:**
1. Identify whether the error is in exposure or disease measurement.
2. Determine whether sensitivity and specificity are the same regardless of the other variable (nondifferential) or differ by it (differential).
3. For exposure misclassification, the rows are true exposure status. Apply the misclassification matrix:
   - Observed exposed = Sensitivity * True exposed + (1-Specificity) * True unexposed
   - Observed unexposed = (1-Sensitivity) * True exposed + Specificity * True unexposed
4. For disease misclassification, hold exposure group fixed and apply sensitivity and specificity across the case/control columns. Within each exposure row: Observed cases = Sensitivity * True cases + (1-Specificity) * True non-cases. Observed non-cases = (1-Sensitivity) * True cases + Specificity * True non-cases.
5. Recompute the OR in the observed table. Compare to true OR.

## Judgment & Heuristics

Nondifferential misclassification of a binary exposure biases toward the null. This happens because random measurement error dilutes the association. With low sensitivity and specificity together, you can completely erase a real effect. That's not a small bias. It's the whole game.

The hedge "almost always" covers edge cases involving extreme parameter values (sensitivity plus specificity summing to less than 1.0, meaning classification is worse than chance). Theoretically possible but essentially never encountered in practice. Treat it as a footnote.

Differential misclassification has no guaranteed direction. Recall bias in case-control studies (cases remember exposure better than controls) typically inflates the OR. But you work through the math each time, not assume direction.

In case-control studies, the gold standard for selection is that participation is independent of disease (you can't control exposure before recruitment, but you can try to ensure controls are drawn from the same source population that produced the cases). That's what density sampling targets.

Sensitivity = P(test positive | truly positive). Specificity = P(test negative | truly negative). Know these by reflex.

If sensitivity < 100% and specificity = 100%, misclassification only moves truly exposed into unexposed, diluting the exposed group. The OR moves toward 1.0.

## Common Mistakes

**Assuming selection bias requires differential participation.** It doesn't require differences by exposure AND disease separately. It requires that participation depends on exposure and disease jointly (the product of selection probabilities differs across cells).

**Calling all misclassification nondifferential by default.** In case-control studies, cases often have more motivated recall than controls. That's differential. It matters enormously for interpreting ORs.

**Confusing sensitivity/specificity of exposure vs. disease measurement.** When measuring exposure misclassification, the rows are true exposure status. When measuring disease misclassification, the columns are true disease status and you apply sensitivity/specificity within each exposure row separately. Keep the matrix orientation straight or you'll get the bias direction backwards.

**Assuming bias toward null is "safe."** A null result from a nondifferentially misclassified study may still be a type II error. Nondifferential misclassification masks real effects.

## Quick Reference

| Bias Type | Mechanism | Typical Direction | Key Check |
|-----------|-----------|------------------|-----------|
| Selection bias | p11*p00 ≠ p10*p01 | Any direction | Compare product of diagonal selection probs; ask if recruitment could depend on both exposure and disease |
| Nondifferential misclassification | Error same across other variable | Toward null | Same sensitivity/specificity regardless of case/control or exposed/unexposed |
| Differential misclassification | Error differs by other variable | Any direction | Sensitivity or specificity differs by case/control status (or exposure status) |
| Sensitivity | P(classified exposed | truly exposed) | N/A | Used to compute observed exposed count |
| Specificity | P(classified unexposed | truly unexposed) | N/A | Used to compute observed unexposed count |