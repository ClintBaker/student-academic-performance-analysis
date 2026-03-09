# Student Academic Performance Analysis

Portfolio project using R to examine which student habits and conditions are associated with academic outcomes through exploratory data analysis and linear regression.

## Project Overview

This project analyzes how study time, sleep duration, test preparation, and internet access relate to student performance. Academic outcomes are measured using math, reading, and writing scores, plus a derived average score used for modeling.

## View Full Report

- [Open the PDF report](student-academic-performance-analysis.pdf)

## Video Overview

- [Watch the project overview on YouTube](https://youtu.be/LFD-l6VyNJw)

## Preview

![Project preview](sapa-preview.png)

## Research Question

Which factors are most strongly associated with student academic performance?

## Dataset

- **Source:** Kaggle
- **Author:** Bchbchbchl (Honk Honk Plack)
- **Dataset:** *Students Academic Performance - January 2026*
- **Rows:** 7,000
- **Columns:** 13
- **Link:** [Students Academic Performance - January 2026](https://www.kaggle.com/datasets/bchbchbchl/students-academic-performance-january-2026)

## Repository Contents

- `student-academic-performance-analysis.Rmd` - analysis source code and narrative
- `student-academic-performance-analysis.html` - rendered report
- `student_academic_performance.csv` - dataset used in the analysis
- `student_academic_performance_analysis.Rproj` - RStudio project file
- `.gitignore` - excludes local/temporary R and OS files

## Methods

- Data loading and validation
- Data cleaning and filtering for core score variables
- Feature engineering (`Avg_Score`)
- Exploratory data analysis with summary stats and visualizations
- Multiple linear regression:
  - outcome: `Avg_Score`
  - predictors: `Study Time per Week`, `Daily Sleep Duration`, `Test Preparation`, `Internet Access`

## Key Findings

- Students who completed test preparation tended to have higher average scores.
- EDA suggested small positive trends for study time and sleep duration.
- Internet access showed limited differences, with fewer observations in one group.
- In the multivariable linear regression, predictors were not statistically significant at the 0.05 level.
- These variables alone explain very little performance variance in this dataset.

## Tech Stack

- R
- RStudio
- `tidyverse`
- `rmarkdown` / `knitr`

## How to Run

1. Open `student_academic_performance_analysis.Rproj` in RStudio.
2. Ensure required packages are installed:
   - `install.packages(c("tidyverse", "rmarkdown", "knitr"))`
3. Knit `student-academic-performance-analysis.Rmd` to HTML (or PDF).

You can also render from the R console:

```r
rmarkdown::render("student-academic-performance-analysis.Rmd")
```

## Quick View

If you only want to review results, open:
- `student-academic-performance-analysis.html`
