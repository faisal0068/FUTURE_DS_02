# Findings Log

| # | Finding | Phase | Handling |
|---|---|---|---|
| 1 | Churn is defined differently in accounts, subscriptions and churn events (110 vs 352 vs about 312 accounts) | 1 | Churn events used as source of truth |
| 2 | Churn dates match subscription end dates in only 6 of 600 events | 1 | Revenue churn reported separately, with caveat |
| 3 | Signup date rarely equals the first subscription start | 1 | Signup date used for cohorts |
| 4 | Accounts churn multiple times (175 accounts with 2+ events); reactivation flag unclear | 1, 4 | First churn defines lifetime; repeat churn analysed separately |
| 5 | 21 repeated `usage_id` values | 1, 2 | Found to be ID collisions, kept and flagged (corrected an initial plan to delete) |
| 6 | Trial subscriptions have MRR of zero; account and subscription trial flags disagree | 1, 2 | Subscription flag used for revenue |
| 7 | Missing feedback text (25%) and satisfaction scores (41%) | 1, 2 | Not imputed; flagged |
| 8 | `reason_code` and `feedback_text` do not match | 2 | Treated as separate weak signals |
| 9 | Usage and ticket dates unreliable (over half before signup) | 8 | Used as undated profiles only; not used for timing claims |
| 10 | Accounts hold about 9 concurrent subscriptions | 2 | Churn events, not subscriptions, define customer churn |
| 11 | Customer churn far above revenue churn (12.0% vs 1.55% monthly) | 4 | Customer churn is the headline; revenue churn secondary |
| 12 | NRR inflated by accounts adding subscriptions while old ones stay open | 5 | Not compared with SaaS benchmarks |
| 13 | Stated churn reasons do not match support or revenue data | 8 | Reason mix reported; no causal claims |
| 14 | No cost or margin data; currency not stated | 7 | CLV labelled revenue-based and indicative |
| 15 | About 70% of accounts churn at least once; near-uniform segments | 3 to 8 | Dataset treated as likely synthetic |
| 16 | Ads-referral and EdTech gaps did not survive correction | 4, 6, 7 | Monitor only |
