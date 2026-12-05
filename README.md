# Customer Retention & Churn Analysis (SaaS)

An end-to-end analysis of customer churn and retention for a subscription (SaaS) business: data assessment, cleaning, cohort and survival analysis, driver testing, an interactive dashboard and business recommendations.

**Interactive dashboard:** open `docs/index.html` in a browser, or use the GitHub Pages link: `https://<your-username>.github.io/<repo-name>/`

![Monthly customer churn rate](reports/figures/14_monthly_customer_churn.png)

## The business question
Is customer churn getting worse, which customers are leaving, how long do they stay, and what could the business do about it?

## Key findings
| Finding | Evidence |
|---|---|
| Churn is rising fast | Average monthly churn rose from 4.5% (2023 H1) to 15.5% (2024 H2). Last 12 months: 12.0% |
| Newer customers leave much sooner | Median lifetime fell from 14.4 months (2023 H1 signups) to 1.5 months (2024 H2 signups) |
| The damage happens early | 90-day retention fell from 81.8% (2023 Q1 signups) to 40.3% (2024 Q3 signups) |
| Signup timing is the only driver found | Significant in survival tests (p < 0.0001). Plan, region, industry and referral source were not significant |
| No behavioural driver found | 20 usage, support and subscription measures tested, none significant; extra measures did not improve prediction |
| Customer value is shrinking | Indicative revenue CLV falls about 71% when moving from early-2023 to late-2024 churn levels |

![Cohort retention heatmap](reports/figures/25_monthly_cohort_heatmap.png)
![Survival curves](reports/figures/30_survival_by_signup_half.png)

## Recommendations (summary)
1. Find out what changed in acquisition, onboarding or the product during 2024.
2. Pilot an early-life (first 90 days) retention program, with a control group.
3. Fix churn measurement and data quality (one churn definition, reliable timestamps, structured reasons).
4. Publish a monthly cohort retention report as an early-warning system.
5. Clarify and manage repeat churn.

The data proves the cohort pattern but cannot explain it, so the recommendations are framed as hypotheses to test.

## Tools
Python (pandas, NumPy, SciPy, scikit-learn, lifelines, Matplotlib, Seaborn), Jupyter, HTML/Chart.js dashboard, GitHub.

## Methods demonstrated
Data quality assessment, cohort analysis, Kaplan-Meier survival analysis with censoring, log-rank and chi-square tests with multiple-testing awareness, landmark analysis, cross-validated logistic regression, gross and net revenue retention, revenue-based CLV with scenarios.

## Project structure
```
notebooks/   01 dataset understanding -> 08 churn drivers (run in order)
docs/        methodology.md, findings_log.md, data_dictionary.md, index.html (dashboard)
reports/     figures/ (charts produced by the notebooks)
data/        raw/ (add the CSVs), clean/ (generated)
```

## How to run
```bash
pip install -r requirements.txt
# put the 5 CSV files in data/raw/ (see data/README.md)
jupyter notebook   # run notebooks/01 ... 08 in order
```

| Notebook | Purpose |
|---|---|
| 01_dataset_understanding | Structure, quality checks, how tables connect |
| 02_data_cleaning | Cleaning decisions and the account-level base table |
| 03_eda | Exploratory analysis |
| 04_churn_analysis | Monthly churn, revenue churn, segment tests |
| 05_retention_analysis | Retention trends, GRR/NRR, subscription retention |
| 06_cohort_analysis | Cohort heatmaps and curves |
| 07_customer_lifetime | Survival curves, lifetime, CLV |
| 08_churn_drivers | Driver tests, reason checks, prediction check |

## Limitations (stated openly)
- Churn is defined from the churn events file. Subscription records disagree, so revenue churn is far lower than customer churn.
- Usage and support-ticket dates are unreliable (over half precede account signup), so they cannot be used to study what happens before churn.
- Churn reasons did not match support or revenue data.
- CLV is revenue-based: there is no cost or margin data, and the currency is not stated.
- The dataset appears synthetic. The methods transfer to real data; the specific numbers are not a real company's performance.

See `docs/methodology.md` and `docs/findings_log.md` for full detail.

## Author
[Your name] | [LinkedIn] | [Email]
