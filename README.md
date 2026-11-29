# Sprints-Graduate-Employment-Readiness-Analysis
End-to-end data analysis project evaluating learner performance, skill mastery, and employment readiness using Python, Pandas, NumPy, and interactive visualizations.

## Project Overview
This project analyzes learner performance and evaluates employment readiness by comparing learner assessment results with employer requirements.

The analysis focuses on identifying skill mastery levels, evaluating cohort performance, exploring demographic patterns, and estimating learner eligibility for available job roles.

## Business Objectives
- Evaluate learner performance across different training modules.
- Calculate a Skill Mastery Index (SMI) for each learner.
- Compare learner performance across cohorts and demographic groups.
- Assess learner eligibility against employer job requirements.
- Identify high-performing training tracks and areas for improvement.

## Dataset Description
The project uses two main data sources:

1. **Learner Dataset:** Contains learner IDs, cohort information, enrollment and graduation dates, demographic groups, training tracks, engagement scores, module assessment scores, and capstone scores.
2. **Employer Requirements Dataset:** Contains 50 job roles, required skills, minimum assessment thresholds, company tiers, industries, and priority weights.

**Data Limitation:** The provided learner dataset contains 26 raw records, including 2 exact duplicates, resulting in 24 unique learners after cleaning. This is smaller than the 5,000+ records specified in the project brief.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly
- PyGWalker
- Google Colab

## Data Analysis Workflow
1. Business problem definition.
2. Data collection and loading.
3. Data cleaning and preprocessing.
4. Feature engineering and Skill Mastery Index calculation.
5. Exploratory Data Analysis (EDA).
6. Cohort and demographic performance analysis.
7. Employer requirements matching.
8. Data visualization and dashboard development.
9. Business insights and recommendations.

## Key Analysis & Findings

### 1. Skill Mastery Analysis
- Calculated the Skill Mastery Index using the average of 10 module assessment scores with equal weights.
- Overall average Skill Mastery Index: **83.22**.

### 2. Employer Readiness Analysis
- Analyzed 24 learners against 50 employer job roles.
- Generated 1,200 learner-role comparisons.
- Learner eligibility rates ranged from 0% to 100%.

### 3. Track Performance
Average job eligibility rates by training track:

| Training Track | Eligibility Rate |
|---|---:|
| AI & Machine Learning | 82.0% |
| Advanced Data Analysis | 48.6% |
| Full Stack Web Development | 48.0% |

### 4. Data Visualization
The project includes:
- Learner readiness ranking charts.
- Skill mastery and capstone performance analysis.
- Cohort performance comparisons.
- Demographic performance analysis.
- Module score distributions.
- Correlation heatmap.
- Interactive Plotly dashboard.
- Interactive exploratory analysis using PyGWalker.

## Methodology Note
Employment readiness is estimated using a threshold-based comparison between learner assessment performance and employer minimum assessment requirements.

The available data does not include a detailed mapping between individual training modules and employer-required skills. Therefore, the results represent an initial eligibility indicator, not a complete skill-by-skill matching system or a prediction of actual hiring outcomes.

## Project Deliverables
- `Sprints_Graduate_Readiness_Analysis.ipynb` — Main analysis notebook.
- `Sprints_Employment_Readiness_Dashboard.html` — Interactive dashboard.
- `Sprints_Graduate_Readiness_Report.pdf` — Final analysis report.
- `cleaned_learner_data.csv` — Cleaned learner dataset.
- `learner_job_matching.csv` — Learner-job matching results.
- `learner_readiness_summary.csv` — Learner readiness summary.
- `cohort_performance_analysis.csv` — Cohort performance results.
- `demographic_performance_analysis.csv` — Demographic performance results.

## Recommendations
- Provide targeted learning support for learners with lower assessment scores.
- Focus on improving engagement and capstone performance.
- Strengthen alignment between training curricula and employer skill requirements.
- Expand the dataset to support more reliable and representative conclusions.

## Conclusion
This project demonstrates an end-to-end data analysis workflow, from data cleaning and feature engineering to exploratory analysis, employer readiness assessment, and interactive visualization.

The findings provide an initial understanding of learner performance and potential employment readiness while highlighting important data limitations.

---
**Project:** Sprints Advanced Data Analysis Capstone  
**Year:** 2026
