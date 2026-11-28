---
name: mechanistic-interaction-sufficient-cause
description: Use when interpreting what statistical interaction results mean causally, identifying synergistic causal types in a population, or deciding which scale (additive vs. multiplicative) corresponds to biological synergy.
---

## Overview

Statistical interaction is scale-dependent and model-dependent. Mechanistic interaction is not. It asks whether two factors work together within a single sufficient cause to produce disease. This is the causal question underneath all interaction analysis, and statistical interaction is only a proxy for it.

What's interesting here is that you cannot directly observe mechanistic interaction. You observe average risks. The goal is to use those averages to infer whether synergistic causal types exist in your population.

## When to Use

Use this framework when you want to move beyond "is the association different across strata" toward "do these two factors literally combine to cause disease in some individuals." Especially relevant for etiologic research, where identifying synergy has mechanistic and public health implications.

## Core Pattern

With two binary exposures (X, Z) and one binary outcome (Y), there are 16 possible response types (causal types) based on what an individual's outcome would be under each of the four exposure combinations.

The key types:
- **Type 1 (Doomed):** Gets disease regardless of X or Z
- **Type 16 (Immune):** Never gets disease
- **Type 8 (Causal synergism):** Gets disease only when BOTH X=1 and Z=1. Neither alone is sufficient.
- **Type 2 (Competitive/single plus joint):** Gets disease when either X=1 or Z=1 alone. Having both adds nothing because disease already occurred from the first cause.

The four average risks are sums of these p-types:
```
R11 = p1+p2+p3+p4+p5+p6+p7+p8
R01 = p1+p2+p3+p4+p9+p10+p11+p12
R10 = p1+p2+p5+p6+p9+p10+p13+p14
R00 = p1+p3+p5+p7+p9+p11+p13+p15
```

## Step-by-Step Process

**Step 1: Establish which scale maps to the causal framework.**

Assume no interacting types exist (i.e., only non-synergistic types: doomed, immune, X-only, Z-only, preventive). Under this assumption, risks add but do not multiply. The Interaction Contrast equals zero. Multiplicative interaction still appears even with no causal synergism.

Conclusion: the additive scale is the one consistent with the causal framework. Departures from additivity (IC ≠ 0 or RERI ≠ 0) signal the presence of interacting causal types.

**Step 2: Apply monotonicity assumption.**

If neither X nor Z can prevent disease (monotonicity), the average risks simplify:
```
R11 = p1+p2+p4+p6+p8
R01 = p1+p2+p4
R10 = p1+p2+p6
R00 = p1
```

Plugging into IC:
```
IC = R11 - R10 - R01 + R00 = p8 - p2
```

This is the key result. IC directly measures the net balance of synergists (p8) over competitive types (p2).

**Step 3: Interpret IC under monotonicity.**

- IC > 0 (superadditivity): p8 > p2. Synergistic types must be present.
- IC < 0 (subadditivity): p2 > p8. Competitive types dominate.
- IC = 0: Either no interaction types, or p8 and p2 perfectly balance. You cannot distinguish these without additional information.

Same logic applies to RERI.

## Judgment & Heuristics

**Multiplicative homogeneity does not mean no synergy.** Even with equal RRs across strata, synergistic causal types may be present. If neither factor is preventive, both perfect multiplicativity and supermultiplicativity imply superadditivity. This means RR homogeneity is consistent with mechanistic interaction.

**Superadditivity is sufficient but not necessary for synergy.** You can have synergists present and still observe IC = 0 if competitive types exactly balance them. So absence of additive interaction is not proof of no synergy.

**Monotonicity is an assumption, not a guarantee.** If one exposure could plausibly prevent disease in some subgroup, the simplified algebra breaks down and IC no longer cleanly maps to p8 - p2.

**Biological vs. mechanistic.** The term "biological interaction" was used in older texts to imply a known biological mechanism. "Mechanistic" is now preferred because you can have causal synergism even when the exact biology is unknown.

**Public health implication of additivity.** The additive scale captures absolute risk contributions. If exposures are superadditive, removing one exposure produces a larger-than-expected reduction in cases. This is why additive interaction matters for intervention planning, independent of statistical significance on the multiplicative scale.

## Common Mistakes

**Treating RR homogeneity as evidence of no biological interaction.** The logic runs exactly the wrong way: RR homogeneity is compatible with synergism, and only subadditivity rules it out (given monotonicity).

**Ignoring competitive interaction (type 2).** Competitive types pull IC negative. A negative IC does not mean "protective synergy" in any intuitive sense. It means redundant causation dominates.

**Confusing statistical with mechanistic interaction.** Statistical interaction is a feature of your model. Mechanistic interaction is a feature of the population. They overlap imperfectly, and the scale you're on determines how closely they track.

**Skipping the monotonicity check.** If you invoke the p8 - p2 interpretation, you are implicitly assuming monotonicity. State this assumption explicitly.

## Quick Reference

| IC / RERI value | Interpretation (with monotonicity) | Causal types present |
|---|---|---|
| > 0 (superadditive) | Synergistic types (p8) outnumber competitive (p2) | p8 must exist |
| = 0 | No net interaction, or p8 = p2 | Unclear without more info |
| < 0 (subadditive) | Competitive types (p2) outnumber synergistic (p8) | p2 must exist |
| RR homogeneous | No multiplicative interaction | Synergism still possible |
| RR supermultiplicative | Multiplicative interaction present | Superadditivity also implied (if no prevention) |