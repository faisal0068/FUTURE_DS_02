# Methodology

## 1. Data
Five CSV files, January 2023 to December 2024: accounts (500), subscriptions (5,000), churn events (600), feature usage (25,000), support tickets (2,000). Tables connect on `account_id`; usage connects to subscriptions on `subscription_id`. See `data_dictionary.md`.

## 2. Key decisions
| # | Decision | Reason |
|---|---|---|
| 1 | Churn events file is the source of truth for churn | The account and subscription churn flags disagree with it and with each other |
| 2 | Cohort month is based on `signup_date` | Customer-level date, matches the brief; median gap to first subscription is 16 days |
| 3 | Repeated `usage_id` values are kept and flagged | They belong to different subscriptions and dates (ID collisions, not duplicates) |
| 4 | Trials are kept but never counted as revenue | Trial subscriptions all have MRR of zero |
| 5 | All churn events kept; first churn per account defines lifetime | Return dates are unreliable, so first churn gives one clean exit per account |
| 6 | `is_reactivation` is not used to infer status | It appears on first churn events, so its meaning is unclear |
| 7 | Missing satisfaction scores are not imputed | Inventing ratings would bias results |
| 8 | Countries grouped into three regions | Data has countries only; grouping is ours |

## 3. Definitions
- **At-risk accounts (month):** signed up by month end and not churned before the month began.
- **Customer churn rate:** accounts with their first churn in the month divided by at-risk accounts.
- **Retention rate:** 100% minus churn rate.
- **N-day retention by cohort:** share of accounts with no churn event within N days of signup, counting only accounts observed for at least N days.
- **Revenue churn:** MRR of paid subscriptions that ended in the month divided by MRR active at the start of the month.
- **GRR / NRR:** MRR kept from last month's customers (GRR ignores growth; NRR includes new subscriptions and upgrades).
- **Censoring:** accounts without a churn event by 2024-12-31 are treated as still active; their final lifetime is unknown.
- **Kaplan-Meier lifetime:** survival curve that handles censored accounts correctly; median and restricted mean lifetime.
- **CLV (revenue-based):** ARPA multiplied by average lifetime in months.

## 4. Statistical approach
- Chi-square and Fisher exact tests for churn differences between segments.
- Log-rank tests for survival differences.
- Mann-Whitney tests and Cohen's d for usage, support and subscription measures.
- Bonferroni correction when many tests are run, and explicit caution when a group was chosen after looking at the data.
- Landmark analysis at day 30 for onboarding measures (only information available by day 30 predicts churn in days 31 to 120).
- Logistic regression with 5-fold cross-validated AUC to check whether extra measures add predictive value.

## 5. Reproducibility
Raw data is never modified. Run notebooks 01 to 08 in order; each reads from `data/` and writes tables to `data/clean/` and charts to `reports/figures/`.
