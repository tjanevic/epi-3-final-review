---
name: publication-bias-detection
description: Use when evaluating whether publication bias may be distorting a meta-analysis, interpreting funnel plots and Egger's test, or designing a synthesis strategy to minimize bias from selective reporting.
---

## Overview

Publication bias is the tendency for studies with positive or statistically significant results to be published, while null or negative results stay unpublished. In a meta-analysis that draws only from published literature, this inflates summary effect estimates.

What's interesting is that bias enters the system at multiple independent points, not just at the journal acceptance stage.

## When to Use

Use when assessing the validity of a meta-analytic summary estimate, interpreting funnel plot asymmetry, deciding whether to register a protocol, or explaining why pooled analysis reduces (but doesn't eliminate) publication bias.

## Core Pattern

Publication bias occurs at every gate between "study conducted" and "results cited." Detection relies on funnel plots and Egger's test, both of which have real limitations with small meta-analyses. The best prevention is prospective registration and active pursuit of unpublished data.

## Step-by-Step Process

**Understand where bias enters**

Bias doesn't require editorial misconduct. It accumulates through individual decisions:
- Project dropped when preliminary analyses look negative
- Authors don't submit the null paper
- Editor desk-rejects based on lack of novelty (often code for null result)
- Peer reviewers request additional analyses that the null result can't survive
- Author doesn't resubmit after rejection
- Published in a small non-indexed journal (invisible to searches)
- Journal delays publication
- Results ignored by science news and policy summaries

Each of these is defensible individually. Together they produce systematic underrepresentation of null findings.

**Visualize with funnel plots**

A funnel plot shows each study's effect estimate (x-axis) against a measure of precision, usually standard error or sample size (y-axis). Without publication bias, the plot should be symmetric: small studies scatter widely, large studies cluster near the true effect.

Asymmetry suggests publication bias. Missing studies in the lower left (small studies with null/negative results) produce a pooled estimate that's too large.

In the example from Sterne 2001: without publication bias, pooled OR = 0.6. With publication bias (small null studies missing), pooled OR = 0.4. That's a meaningful distortion.

**Test with Egger's test**

Egger's test regresses effect size estimates on their standard errors (weighted by precision). A significant result indicates small-study effects: smaller studies show systematically larger effects.

This can reflect publication bias, but also genuine effect modification (small studies may be conducted in higher-risk populations) or other methodological differences correlated with study size.

**Critical limitation: power with few studies**

Both funnel plots and Egger's test have low power when the meta-analysis includes fewer than 10 studies. With 6 studies, a symmetric funnel is essentially uninformative. Don't declare absence of publication bias on this basis.

**Search strategies to reduce bias**

- Search multiple databases (not just PubMed)
- Search gray literature: conference proceedings, theses, government reports
- Contact authors in the field directly
- Search trial registries for registered but unpublished trials
- Use pooled analysis to obtain unpublished data from study investigators

## Judgment & Heuristics

**A symmetric funnel is not proof of no bias.** It's evidence against large publication bias detectable at this sample size. Different thing.

**Small-study effects and publication bias are related but not identical.** Small studies may show larger effects because they're conducted in specialized populations, use more intensive interventions, or have better outcome ascertainment. Funnel asymmetry could reflect this rather than missing null studies.

**Prospective registration is the most effective prevention.** Once studies are registered before data collection, they become visible regardless of results. This is standard for RCTs (ClinicalTrials.gov), less consistent for observational studies.

**Meta-analysts should report what they did to detect publication bias, not just the funnel plot.** Document the search strategy, gray literature search, and any author contact attempts.

## Common Mistakes

**Running Egger's test with 5 studies and declaring no bias.** The test doesn't have power to detect what it's testing at that sample size.

**Treating funnel plot interpretation as objective.** Funnel plots require judgment about what counts as asymmetry. Two analysts looking at the same plot often disagree.

**Only searching PubMed.** EMBASE, PsycINFO, CINAHL, and gray literature contain studies not indexed in PubMed. Single-database searches miss a systematic subset of the evidence.

**Assuming pooled analysis eliminates publication bias.** It reduces it (unpublished data from participating studies are included) but doesn't eliminate it. Studies never initiated, or abandoned pre-analysis, remain invisible.

## Quick Reference

| Bias Source | Prevention | Detection |
|---|---|---|
| Project abandoned | Grant registries | Cannot detect |
| Author non-submission | Author contact | Difficult |
| Editorial rejection | Trial registration | Partly via funnel |
| Non-indexed publication | Gray literature search | Partly via search |
| Delayed publication | Registry search | Time-lag analysis |

| Detection Method | What It Detects | Limitation |
|---|---|---|
| Funnel plot | Visual asymmetry | Subjective; low power <10 studies |
| Egger's test | Small-study effects | Low power <10 studies; not specific to publication bias |
| Trim and fill | Missing studies estimate | Assumes specific mechanism |
| Gray literature search | Unpublished work | Incomplete; labor intensive |
| Protocol registration | Prevents future bias | Only works prospectively |