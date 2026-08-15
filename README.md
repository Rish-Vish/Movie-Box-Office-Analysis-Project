# Movie Budget vs. Box Office Revenue Analysis

A statistical analysis exploring whether higher-budget films actually earn more at the box office, done as a final project for **STAT 240 (Statistical Modeling & Inference)** at UW–Madison in Fall 2025.

## The question

Studios pour hundreds of millions of dollars into big-budget films hoping for equally big payoffs — but does that actually work? Is there a real, measurable relationship between what a movie costs to make and what it earns?

**Formal question:** Is production budget a statistically significant predictor of box office revenue?

## Data

- **Source:** TMDB (The Movie Database) via the GroupLens dataset
- **File:** `movies_metadata.csv` (~34 MB, thousands of films)
- **Variables used:** `budget` (independent), `revenue` (dependent)
- **Cleaning:** Filtered out rows where budget or revenue was zero (missing data disguised as legitimate values)

## Method

We used simple linear regression: `revenue ~ budget`

**Hypotheses:**
- **H₀:** β₁ = 0 (no linear relationship)
- **Hₐ:** β₁ ≠ 0 (there is a relationship)

**Model checks:**
- **Linearity** — mostly holds but with clear noise
- **Independence** — each film treated as independent
- **Constant variance (homoskedasticity)** — visibly violated; variance in revenue clearly grows with budget (a fan-shaped scatter)

## Results

| Metric | Value |
|---|---|
| p-value for β₁ | < 2 × 10⁻¹⁶ |
| Conclusion | Reject H₀ — statistically significant positive relationship |

Films with higher production budgets do earn more at the box office on average, and the relationship is strong enough that it's extremely unlikely to be due to chance.

## Caveats

The biggest limitation is **heteroskedasticity** — the assumption of constant error variance is clearly violated. This doesn't bias the slope estimate itself, but it does make the standard errors (and therefore the p-values and confidence intervals) unreliable. The correct fix is to use **heteroskedasticity-robust standard errors** (e.g., White / HC-family estimators) instead of the default OLS ones.

Budget also only explains part of the story. Marketing spend, star power, genre, franchise status, and release timing all almost certainly matter, and none of them are in this model.

## Repo contents

```
├── Final_Project.Rmd                        # The full analysis
├── Final_Project.html                       # Rendered report
├── final_project_draft_presentation.Rmd     # Draft slides
├── movies_metadata.csv                      # TMDB dataset
└── README.md
```

## How to reproduce

You need R and RStudio (or any R environment) with these packages:

```r
install.packages(c("dplyr", "ggplot2", "readr", "scales"))
```

Then knit `Final_Project.Rmd` — it produces `Final_Project.html`.

## Team

Group project by **Ethan Hayes, Riann Sarno, Gabriel Deng, and Rishik Vishwakarma** for STAT 240 at UW–Madison (Fall 2025).

## What I took away

- How to walk a real dataset through the full statistical pipeline: cleaning → visualization → model specification → assumption checking → inference → honest discussion of limitations.
- That "statistically significant" and "explains everything" are very different claims. A p-value < 2×10⁻¹⁶ tells you the relationship is real, not that budget is a complete story.
- Why residual diagnostics matter — the fan shape in the scatter plot was the whole reason we knew our default standard errors were suspect.
