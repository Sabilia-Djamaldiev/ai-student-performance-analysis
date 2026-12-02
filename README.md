# AI use and academic performance — statistical analysis in R

**Individual academic project · M1 BDEEM · R / exploratory analysis**

An exploratory analysis of whether the use of AI-based study tools is associated with final academic scores. The goal was to move from descriptive comparisons to an adjusted regression, **without equating an observational association with causality**.

## Research question

Are final scores different for students reporting AI tool use, and is time spent using AI associated with scores after accounting for daily study time?

## My contribution and analytical workflow

I used R to prepare the working dataset, inspect variables and missing values, compare score distributions, and estimate a multiple linear regression.

The script [`analysis.R`](analysis.R) documents the workflow:

1. Select the academic-performance, study-time and AI-use variables.
2. Remove observations with missing values in the selected variables.
3. Compare distributions using a histogram, a group box plot and a scatter plot with a fitted linear trend.
4. Calculate group-level descriptive statistics and estimate `final_score ~ ai_usage_time_minutes + study_hours_per_day`.

## Findings and interpretation

Average scores were nearly identical for AI users and non-users in the analysed dataset (approximately **56.80 versus 56.84** in the project results). The regression found no statistically significant association between AI usage time and final score after accounting for daily study time.

This **does not demonstrate that AI has no effect** on learning. Students can differ on unobserved factors, and the design cannot establish causality.

![Final academic score by AI use](Figures/Figure%202.jpeg)

*Figure: distribution of final scores for students reporting AI use and those not reporting it.*

![AI usage time and final score](Figures/Figure%203.jpeg)

*Figure: observed AI usage time plotted against final score.*

## Files and reproducibility

| Path | Purpose |
| --- | --- |
| [`analysis.R`](analysis.R) | Data preparation, descriptive statistics, figures and multiple linear regression |
| [`Figures/`](Figures/) | Curated figures from the project |
| [`.gitignore`](.gitignore) | Excludes local files and data |

To reproduce the script:

1. Install R and the `tidyverse` package.
2. Obtain the **Student Performance & Academic Trends Dataset** from its original Kaggle distribution, respecting its licence.
3. Prepare the input as `data/ai_student.csv` with the expected variable names.
4. Run `source("analysis.R")` from the repository root.

The dataset is not included here; therefore this repository is **not fully self-contained**. The script writes new PNG figures to the working directory. The curated graphics appear in `Figures/`.

## Limitations and reflection

- Filtering missing observations may change the sample composition.
- Self-reported use of AI does not reveal the quality or purpose of use.
- Other determinants of performance are not controlled for in this small regression model.
- A non-significant association is not evidence that the effect is exactly zero.
- I learned to distinguish descriptive comparisons, statistical associations and causal conclusions.

## Demonstrated skills

R · tidyverse · Data cleaning · Descriptive statistics · Linear regression · Critical interpretation

**Author:** Sabilia Djamaldiev · Behavioral and Digital Economics for Effective Management (BDEEM), Université Marie et Louis Pasteur  
[Professional contact](mailto:sabilia.djamaldiev@edu.univ-fcomte.fr) · [GitHub profile](https://github.com/Sabilia-Djamaldiev)
