---
name: meta-analysis-fundamentals
description: Use when conducting a meta-analysis, interpreting one, or deciding whether a meta-analysis is the right synthesis approach for a research question.
---

## Overview

A meta-analysis statistically combines results from multiple independent studies to estimate a summary effect. The goal is a more precise, objective estimate than any single study can provide, plus the ability to examine why results differ across studies.

Distinct from a narrative review (qualitative, subjective, selective) and from a pooled analysis (which combines raw individual-level data). Meta-analysis works from published estimates.

The steps are mostly sequential but iteration happens. You'll often revisit inclusion criteria or analysis choices after seeing heterogeneity.

## When to Use

Use when there are multiple studies on the same exposure-outcome relationship with inconsistent or underpowered individual results, when a quantitative summary is needed for policy or regulatory purposes, or when evaluating dose-response or subgroup effects across the published literature.

## Core Pattern

Formulate question → define criteria → register protocol → search literature → screen studies → assess quality → extract data → analyze (fixed or random effects) → assess heterogeneity → present with PRISMA.

The analytic core: compute a weighted average of log-transformed effect estimates across studies, where weight = inverse of each study's variance.

## Step-by-Step Process

**1. Formulate the question**
Not too broad ("diet and diabetes") and not so narrow almost no studies qualify ("vitamin D in pregnancy and offspring T2D in adulthood"). Aim for: specific enough to have a defined answer, broad enough to find 5+ studies.

**2. Define PICO criteria**
Participants, Interventions/exposures, Comparators, Outcomes. Write these down before searching. Criteria that shift post-hoc are a bias risk.

**3. Register the protocol**
PROSPERO (https://www.crd.york.ac.uk/prospero/). This locks in your methods before you've seen results.

**4. Search systematically**
Use MeSH terms. Search at least two databases (PubMed, EMBASE minimum). Document search strings exactly. A librarian is genuinely useful here.

**5. Screen in two stages**
Abstract screen, then full-text review. Use two independent reviewers at each stage. Calculate Cohen's kappa to report agreement. Resolve conflicts by discussion or third reviewer.

**6. Assess study quality**
Many tools exist (Cochrane RoB, Newcastle-Ottawa for observational studies). Use quality assessment to: exclude studies below a threshold, weight results, or explore quality as a source of heterogeneity.

**7. Extract data**
Two reviewers independently. Pull: study design, population, exposure/outcome definitions, adjustment factors, effect estimate, variance or CI. Also extract what you'll need for heterogeneity investigation.

**8. Analyze**
Convert all estimates to the same scale (typically log RR or log OR). Compute weighted average. Choose fixed or random effects. Test and quantify heterogeneity. Present forest plot. Report PRISMA flow diagram.

## Judgment & Heuristics

**Which effect model?** See the fixed vs. random effects skill file. Short version: random effects is almost always more defensible for observational studies.

**How many studies is enough?** No hard rule, but fewer than 5 studies makes summary estimates fragile and heterogeneity tests underpowered. Fewer than 10 makes funnel plots unreliable.

**When heterogeneity is high**, the pooled estimate shifts from headline to diagnostic. You always compute it, but how you report it depends on whether the heterogeneity itself tells a story. If I wouldn't act on the pooled number without knowing which study context I'm in, I shouldn't lead with it. Instead, invest in sensitivity analyses and meta-regression to understand what moderators predict the direction or magnitude of effects. Present those patterns explicitly. The forest plot still appears, but framed as a heterogeneous distribution rather than a single answer. The pooled estimate becomes context, not conclusion.

**Publication bias is structural, not accidental.** It enters at multiple stages: studies dropped before submission, desk rejections, reviewer bias, non-indexed publication. Funnel plot asymmetry and Egger's test both have low power with small meta-analyses. A symmetric funnel doesn't prove no bias.

**Multiple exposures and contrasts** (like the soy/breast cancer example with protein, tofu, isoflavones, urinary excretion) require standardization before pooling. Convert to a common unit using published conversion data, then derive a per-unit estimate.

## Common Mistakes

**Changing inclusion criteria after seeing results.** This is why registration matters.

**Ignoring heterogeneity.** Reporting I2 = 75% and then presenting the pooled estimate as a clean conclusion is misleading. The heterogeneity is often the finding.

**Treating narrative review as equivalent.** It isn't. Narrative reviews are subjective, selectively inclusive, and the path from data to conclusion is opaque.

**Combining incommensurable contrasts.** If one study compares highest vs. lowest quintile and another compares consumers vs. never-users, pooling them directly produces noise. Standardize first.

**Funnel plots with small N.** Both funnel plots and Egger's test have low power when fewer than 10 studies are included. Don't declare "no publication bias" based on a symmetric plot from 6 studies.

## Quick Reference

| Step | Key Output | Common Tool |
|---|---|---|
| Question formulation | PICO statement | PICO framework |
| Protocol registration | Registered protocol ID | PROSPERO |
| Literature search | Search string + hit counts | PubMed, EMBASE |
| Screening | Kappa statistic | Covidence, Rayyan |
| Quality assessment | RoB scores per study | Cochrane RoB, NOS |
| Data extraction | Standardized data table | Spreadsheet / REDCap |
| Analysis | Forest plot, pooled estimate | R (meta), Stata (metan) |
| Heterogeneity | Q, I2 | Same software |
| Publication bias | Funnel plot, Egger's p | Same software |
| Reporting | PRISMA flow diagram | PRISMA checklist |