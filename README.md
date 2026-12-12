<div align="center">

# HR Data Analysis & Visualization

### From raw employee data to statistical insight to an interactive dashboard

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-analysis-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-statistics-8CAAE6?logo=scipy&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-dashboard-FF6384?logo=chartdotjs&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-notebook-F37626?logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Weeks%202%20%26%203-complete-2F855A)

![Dashboard preview](outputs/week3_figures/dashboard_preview.png)

</div>

---

## Table of Contents
1. [Project Overview](#1-project-overview)
2. [Highlights](#2-highlights)
3. [Dataset and Data Dictionary](#3-dataset-and-data-dictionary)
4. [Repository Structure](#4-repository-structure)
5. [Part A - Statistical Analysis (Week 2)](#5-part-a---statistical-analysis-week-2)
6. [Part B - Dashboard and Reporting (Week 3)](#6-part-b---dashboard-and-reporting-week-3)
7. [Key Findings](#7-key-findings)
8. [Recommendations](#8-recommendations)
9. [Getting Started](#9-getting-started)
10. [Publish the Dashboard Online (GitHub Pages)](#10-publish-the-dashboard-online-github-pages)
11. [Use Your Own Data](#11-use-your-own-data)
12. [Reproducibility and Design Decisions](#12-reproducibility-and-design-decisions)
13. [Troubleshooting](#13-troubleshooting)
14. [Limitations](#14-limitations)
15. [Future Work](#15-future-work)
16. [Tech Stack](#16-tech-stack)
17. [Author](#17-author)

---

## 1. Project Overview
HR teams collect large amounts of employee data, but the value is in knowing what it means and what to do about it. This project answers practical questions:

- Who is leaving, and when are they most likely to leave?
- Do overtime, pay, satisfaction, training and work mode change the chance of leaving or the level of performance?
- Which departments need attention first?
- How can these findings be shown so that HR professionals **without a technical background** can use them?

The work has two parts that build on each other:

| Part | Focus | Main outputs |
|---|---|---|
| **A. Week 2** | Statistical analysis and trend identification | Notebook, analysis script, 19-sheet Excel export, 9 charts, Word report |
| **B. Week 3** | Data visualization and reporting | Interactive dashboard, 9 annotated charts, one-page static dashboard, Word report |

## 2. Highlights
- **Complete analysis pipeline**: descriptive statistics, normality checks, outlier detection, correlation, t-tests, ANOVA with post-hoc tests, chi-square tests and logistic regression.
- **Effect sizes with every p-value** (Cohen's d, eta squared, Cramer's V), because with 1,000 records even tiny differences become "significant".
- **Interactive dashboard** with department, work-mode and gender filters, five KPI cards, eight charts and an insight panel that rewrites itself for the selected group.
- **Single-file dashboard**: opens in any browser, no Python, server or installation needed.
- **Designed for non-technical readers**: chart titles state the finding in plain language, colours carry meaning, every chart has labels and a recommended action.
- **Fully reproducible**: scripts, notebook and a fixed random seed regenerate every table, chart and file.
- **Locked-down-laptop friendly**: no scikit-learn or other compiled dependencies that corporate or college security policies often block. Logistic regression is implemented with NumPy.

## 3. Dataset and Data Dictionary
`data/hr_clean.csv`: 1,000 employee records, 17 columns, no missing values, no duplicate IDs. The data is a simulated, cleaned HR dataset (generator: `src/generate_dataset.py`, seed 42).

| Column | Type | Description |
|---|---|---|
| `employee_id` | text | Unique ID (EMP1000 to EMP1999) |
| `age` | number | Age in years |
| `gender` | category | Male / Female |
| `department` | category | Engineering, Sales, HR, Finance, Marketing, Operations, Customer Support |
| `education` | category | Diploma, Bachelor, Master, PhD |
| `work_mode` | category | Onsite, Hybrid, Remote |
| `years_at_company` | number | Tenure in years |
| `total_experience` | number | Total work experience in years |
| `hire_date` | date | Date of joining |
| `monthly_salary` | number | Monthly salary in INR |
| `overtime_hours` | number | Overtime hours per month |
| `training_hours` | number | Training hours per year |
| `absenteeism_days` | number | Days absent per year |
| `satisfaction_score` | number | 1 (low) to 10 (high) |
| `performance_rating` | number | 1 (low) to 5 (high) |
| `promotions_last5` | number | Promotions in the last five years |
| `attrition` | category | Yes = left the company, No = stayed |

**Derived fields** created during analysis: `tenure_band` (0-1, 1-3, 3-5, 5-10, 10+ years), `overtime_group` (high if more than 20 hours/month), `attrition_flag` (0/1), `hire_year`.

## 4. Repository Structure
```
hr-data-analysis-and-visualization/
├── data/
│   └── hr_clean.csv                              # Input dataset
├── src/
│   ├── analysis.py                               # Week 2 pipeline: stats, charts, Excel export
│   ├── stats_helpers.py                          # Effect sizes, outlier rules, logistic regression (NumPy)
│   ├── generate_dataset.py                       # Optional simulated dataset generator
│   ├── dashboard.py                              # Week 3: builds the interactive dashboard
│   └── week3_charts.py                           # Week 3: annotated charts + static dashboard
├── notebooks/
│   └── week2_statistical_analysis.ipynb          # Step-by-step documented notebook
├── outputs/
│   ├── hr_dashboard.html                         # Interactive dashboard (open in a browser)
│   ├── hr_analysis_results.xlsx                  # 19-sheet export of every statistical output
│   ├── results.json                              # Machine-readable results summary
│   ├── figures/                                  # Week 2 charts (9 PNG)
│   └── week3_figures/                            # Week 3 annotated charts + static dashboard
├── report/
│   ├── Week2_Statistical_Analysis_Report.docx    # Week 2 written report
│   ├── Week3_Data_Visualization_Report.docx      # Week 3 written report
│   ├── build_report.js                           # Optional: rebuilds the Week 2 report
│   └── build_report_w3.js                        # Optional: rebuilds the Week 3 report
├── requirements.txt
└── README.md
```

## 5. Part A - Statistical Analysis (Week 2)

### 5.1 Methods and rationale
| Step | Technique | Why it was chosen |
|---|---|---|
| Descriptive statistics | Mean, median, mode, std, variance, IQR, CV, skewness, kurtosis | Summarise centre, spread and shape |
| Normality | Shapiro-Wilk | Decide between parametric and non-parametric tests |
| Outliers | 1.5 x IQR rule and z-score (abs > 3) | Flag anomalies without deleting valid data |
| Correlation | Pearson and Spearman | Linear and rank-based relationships (ratings are ordinal) |
| Two groups | Welch t-test, Mann-Whitney U | Robust to unequal variances and skewed data |
| 3+ groups | One-way ANOVA, Kruskal-Wallis, Tukey HSD | Compare groups, then find which pairs differ |
| Categorical association | Chi-square test | Attrition vs department and vs overtime group |
| Effect sizes | Cohen's d, eta squared, Cramer's V | Show practical size, not just significance |
| Confidence intervals | 95% CI of the mean | Quantify estimate uncertainty |
| Attrition drivers | Logistic regression on standardised features | Rank drivers by odds ratio |
| Trends | Group summaries by department, tenure, work mode, hire year | Identify hot-spots and patterns |

Significance level: alpha = 0.05.

### 5.2 Hypothesis tests performed
| Test | Method | Result | Effect size |
|---|---|---|---|
| Salary: leavers vs stayers | Welch t-test | Significant (p < 0.001) | Cohen's d about -0.61 (medium) |
| Satisfaction: leavers vs stayers | Welch t-test | Significant (p < 0.001) | Cohen's d about -0.87 (large) |
| Overtime: leavers vs stayers | Welch t-test | Significant (p < 0.001) | Cohen's d about 0.60 (medium) |
| Salary: male vs female | Welch t-test | Not significant | Negligible (unadjusted) |
| Performance across departments | One-way ANOVA | Not significant | Eta squared about 0.01 |
| Salary across departments | One-way ANOVA | Significant (p < 0.001) | Eta squared about 0.23 |
| Satisfaction across work modes | One-way ANOVA | Significant (p < 0.001) | Eta squared about 0.04 |
| Attrition vs department | Chi-square | Not significant (p about 0.105) | Cramer's V about 0.10 |
| Attrition vs overtime group | Chi-square | Significant (p < 0.001) | Cramer's V about 0.24 |
| Performance vs promotions | Spearman | Significant, weak | rho about 0.13 |

### 5.3 Selected correlations
| Pair | Pearson r | Reading |
|---|---|---|
| Experience and salary | 0.65 | Strong: experience drives pay |
| Overtime and satisfaction | -0.41 | Moderate: more overtime, lower satisfaction |
| Training hours and performance | 0.34 | Moderate: more training, higher ratings |
| Satisfaction and performance | 0.33 | Moderate |

### 5.4 Attrition drivers (logistic regression, odds ratio per +1 SD)
| Feature | Odds ratio | Effect |
|---|---|---|
| Satisfaction | 0.52 | Lowers the risk of leaving |
| Salary | 0.53 | Lowers the risk of leaving |
| Overtime hours | 1.45 | Raises the risk of leaving |
| Years at company | 0.81 | Lowers the risk of leaving |
| Training hours | 0.95 | Slightly lowers |
| Performance, promotions | 1.02 / 1.01 | Negligible |

## 6. Part B - Dashboard and Reporting (Week 3)

### 6.1 The interactive dashboard
`outputs/hr_dashboard.html` is a single HTML file (data embedded, Chart.js loaded from a CDN).

- **Filters**: department, work mode, gender, plus a reset button.
- **KPI cards**: employees, attrition rate, average satisfaction, average salary, average performance.
- **Eight charts**: attrition by department, tenure and overtime; satisfaction by overtime and by work mode; salary by department; performance by training hours; hiring trend by year.
- **Insight panel**: plain-language findings that rewrite themselves for the selected group. Comparisons are hidden when a group has fewer than 15 people, to avoid misleading percentages.
- **Accessibility**: labelled axes and values, high-contrast palette, aria-labels on charts, automatic dark mode.

### 6.2 Visual design principles
1. **One message per chart**, with the finding written in the title.
2. **Colour with meaning**: green to red on tenure and overtime charts shows low to high risk; other charts use distinct colours so categories are easy to tell apart.
3. **Never colour alone**: every bar carries a value label, and legends are shown where colours encode meaning.
4. **Honest scales**: bars start at zero, satisfaction uses its full 1-10 range.
5. **Right chart for the question**: horizontal bars for categories, vertical bars for ordered groups, lines for trends, density curves for comparing two groups.
6. **Annotations**: company-average line and call-outs on the key bars.

### 6.3 Static charts and one-page dashboard
`outputs/week3_figures/` contains nine annotated charts (department, tenure, overtime and satisfaction, salary, training and performance, work mode, stayers vs leavers, attrition drivers, hiring trend) and a one-page static dashboard for slides and printing.

| | |
|---|---|
| ![Tenure](outputs/week3_figures/02_attrition_by_tenure.png) | ![Overtime](outputs/week3_figures/03_overtime_attrition_satisfaction.png) |
| ![Drivers](outputs/week3_figures/08_attrition_drivers.png) | ![Training](outputs/week3_figures/05_training_vs_performance.png) |

### 6.4 Reports
- `report/Week2_Statistical_Analysis_Report.docx`: methodology, descriptive statistics, tests, trends, recommendations, limitations.
- `report/Week3_Data_Visualization_Report.docx`: metric choices, design rationale, a "why this chart / what it shows / insight / action" section for each visual, a non-technical summary table and guidance on using the dashboard in HR decisions.

## 7. Key Findings
*(Included dataset; overall attrition rate 17.7%.)*

| Finding | Evidence |
|---|---|
| **Overtime above 20 hours a month is the biggest risk** | Attrition 14.1% (0-10 h), 14.8% (10-20 h), 37.6% (20-30 h), 60.0% (30+ h); satisfaction falls from 7.2 to 5.2 |
| **The first year is the riskiest** | Attrition 40.7% in year 1, 29.2% in years 1-3, 7.1% after 10 years |
| **Low satisfaction signals leaving** | Leavers average 6.0 vs 7.1 for stayers (large effect) |
| **Pay varies sharply by department** | Engineering about Rs 69,700 vs Customer Support about Rs 33,900 |
| **Training goes with performance** | Average rating 3.8 (0-20 h) rising to 4.6 (60+ h) |
| **Flexible work goes with satisfaction** | Remote 7.3, hybrid 7.1, onsite 6.6 |
| **Hot-spots** | Operations 25.5% and Customer Support 20.0% attrition (department difference alone is not statistically significant) |
| **No significant raw gender pay gap** | Unadjusted comparison; adjust for role and experience before concluding |

## 8. Recommendations
1. **Control overtime**: soft cap near 20 hours a month, tracked monthly, with staffing reviews for teams that exceed it.
2. **Fix the first year**: structured onboarding, mentors, and 30/60/90-day check-ins.
3. **Monitor satisfaction**: quarterly pulse surveys and stay interviews for employees scoring below about 5.5.
4. **Review pay bands**, starting with Customer Support and Operations.
5. **Expand training**, beginning with employees under 20 hours a year, and track the effect on ratings.
6. **Offer flexibility** where roles allow.
7. **Audit pay equity properly** with a regression adjusted for role, experience and education.

## 9. Getting Started

**Requirements:** Python 3.10 or newer (tested on 3.12).

```bash
# 1. Clone the repository
git clone https://github.com/aabithataj06-bot/hr-data-analysis-and-visualization.git
cd hr-data-analysis-and-visualization

# 2. Install dependencies
python -m pip install -r requirements.txt

# 3. Week 2: run the full statistical analysis
python src/analysis.py

# 4. Week 3: build the dashboard and the annotated charts
python src/dashboard.py
python src/week3_charts.py

# 5. Open the notebook (optional)
jupyter notebook notebooks/week2_statistical_analysis.ipynb
```

**Just want to see the dashboard?** Open `outputs/hr_dashboard.html` in any browser. No installation needed (internet is needed once to load Chart.js).

| Script | Creates |
|---|---|
| `src/analysis.py` | `outputs/figures/*.png`, `outputs/hr_analysis_results.xlsx`, `outputs/results.json` |
| `src/dashboard.py` | `outputs/hr_dashboard.html` |
| `src/week3_charts.py` | `outputs/week3_figures/*.png` |

## 10. Publish the Dashboard Online (GitHub Pages)
Make the dashboard viewable by anyone through a link:

1. In the repository, open **Settings > Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
3. After a minute the dashboard is live at:
```
https://aabithataj06-bot.github.io/hr-data-analysis-and-visualization/outputs/hr_dashboard.html
```
Add that link to the repository **About** section (Website field) and to your resume or LinkedIn.

## 11. Use Your Own Data
Replace `data/hr_clean.csv` with your own cleaned file, keeping these column names:

`employee_id, age, gender, department, education, work_mode, years_at_company, total_experience, hire_date, monthly_salary, overtime_hours, training_hours, absenteeism_days, satisfaction_score, performance_rating, promotions_last5, attrition`

Then rerun the scripts in section 9. A custom path also works: `python src/analysis.py path/to/file.csv` and `python src/dashboard.py path/to/file.csv`. If your column names differ, rename them in the CSV or edit the load section of each script. The numbers quoted in this README and in the Word reports describe the included dataset and need updating if you change the data.

## 12. Reproducibility and Design Decisions
- **Fixed random seed (42)** in the dataset generator, so every run gives identical results.
- **No compiled ML dependencies**: logistic regression is implemented with NumPy (Newton-Raphson / IRLS) in `src/stats_helpers.py`. This avoids "Application Control policy has blocked this file" errors on managed laptops.
- **Welch t-tests** are used instead of Student's t-test because they do not assume equal variances.
- **Non-parametric cross-checks** (Mann-Whitney, Kruskal-Wallis, Spearman) confirm results on skewed variables.
- **Outliers are flagged, not removed**, because high salaries here are genuine senior or specialist pay.
- **Consistent band edges** (right-inclusive, for example overtime 10-20 means above 10 up to 20) are used in both the Python analysis and the dashboard, so numbers match everywhere.

## 13. Troubleshooting
| Problem | Fix |
|---|---|
| `can't open file ... src\analysis.py` | You are in the wrong folder. `cd` into the folder that directly contains `src/`. Zip files often create a folder inside a folder. |
| `pip` blocked or not recognised | Use `python -m pip install -r requirements.txt` |
| `DLL load failed ... Application Control policy has blocked this file` | The system blocks some compiled libraries. This project avoids scikit-learn and statsmodels for that reason. If another library is blocked, run in VS Code or Google Colab. |
| `jupyter` not recognised | Use `python -m notebook`, or open the notebook in VS Code |
| Dashboard charts are empty | Check your internet connection (Chart.js loads from a CDN) and reload |
| `git push` rejected | `git pull origin main --allow-unrelated-histories`, then push again |
| Folder shows as an empty arrow on GitHub | An inner `.git` folder exists. Delete it (hidden folder) and re-add the files. |

## 14. Limitations
- Results show **associations, not causation**.
- The dataset is **simulated and cleaned**; real-world effect sizes will differ.
- The gender pay comparison is **unadjusted** for role, experience and education.
- The hire-year chart counts **current employees only**, so older cohorts are understated (survivorship effect).
- Multiple tests were run **without p-value correction**; treat borderline results cautiously.
- Department-level attrition differences are suggestive but **not statistically significant** on their own.

## 15. Future Work
- Predictive attrition model with cross-validation and a risk score per employee.
- Time-series data (monthly snapshots) for true trend analysis and forecasting.
- Pay-equity regression controlling for role, level and experience.
- Survival analysis of time-to-exit.
- Streamlit or Power BI version of the dashboard with live data refresh.
- Automated tests and a CI check that regenerates all outputs.

## 16. Tech Stack
Python, pandas, NumPy, SciPy, Matplotlib, Seaborn, openpyxl, Jupyter Notebook, Chart.js (dashboard), docx (Word report generation).

## 17. Author
**Aabitha Taj L**
GitHub: [@aabithataj06-bot](https://github.com/aabithataj06-bot)

If this project helped you, consider giving the repository a star.
