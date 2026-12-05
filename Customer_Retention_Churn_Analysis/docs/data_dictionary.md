# Data Dictionary — RavenStack Customer Retention & Churn Analysis

Covers the five raw files, observed from Jan 2023 to Dec 2024. Descriptions come from inspecting the actual data. Where a meaning is inferred rather than documented, the note says so (for example, the currency of `mrr_amount`).

**Key links:** `account_id` joins accounts, subscriptions, churn events and tickets. `subscription_id` joins subscriptions to feature usage.

**Churn definition:** churn events are the source of truth. `churn_flag` in accounts and subscriptions is kept for reconciliation only.


## accounts (ravenstack_accounts.csv) — 500 rows, one row per customer account

| Column | Type | Meaning | Analysis notes |
|---|---|---|---|
| `account_id` | Text (ID) | Unique customer identifier. Primary key; links to subscriptions, churn events and tickets. | None |
| `account_name` | Text | Anonymised company name (Company_0 … Company_499). | None. Not useful for analysis. |
| `industry` | Category | Customer's industry: DevTools, FinTech, Cybersecurity, HealthTech, EdTech. | Segmentation dimension. |
| `country` | Category | Customer's country code: US, UK, IN, AU, DE, CA, FR. | Only geography available. Group into regions later if needed. |
| `signup_date` | Date | Date the account signed up (2023-01-02 to 2024-12-31). | Candidate for the cohort month. Rarely equals the first subscription start, so confirm the choice in Phase 2. |
| `referral_source` | Category | How the customer was acquired: organic, ads, event, partner, other. | Acquisition-channel segment. |
| `plan_tier` | Category | Account-level plan: Basic, Pro, Enterprise. | Can differ from the plan on individual subscriptions. Decide which one to use for segmentation. |
| `seats` | Integer | Number of user seats on the account (1–163). | Account size. Can differ from seats on subscriptions. |
| `is_trial` | Boolean | True if the account is flagged as a trial (97 accounts). | Check how trial accounts behave before including them in retention. |
| `churn_flag` | Boolean | True if the account is flagged churned (110 accounts). | NOT the source of truth. Conflicts with churn events. Use churn_events instead. |

## subscriptions (ravenstack_subscriptions.csv) — 5,000 rows, one row per subscription record (about 10 per account)

| Column | Type | Meaning | Analysis notes |
|---|---|---|---|
| `subscription_id` | Text (ID) | Unique subscription identifier. Primary key; links to feature usage. | None |
| `account_id` | Text (ID) | The account that owns the subscription. | Foreign key to accounts. |
| `start_date` | Date | Subscription start date (2023-01-09 to 2024-12-31). | Start of the lifetime calculation and of MRR. |
| `end_date` | Date | Subscription end date. Empty for active subscriptions (4,514 rows). | Empty is expected, not an error. Active customers are 'censored' at 2024-12-31. |
| `plan_tier` | Category | Plan on this subscription: Basic, Pro, Enterprise. | Revenue differs sharply by plan (average MRR about 475 / 1,257 / 4,918). |
| `seats` | Integer | Seats on this subscription (1–189). | Used for revenue-per-seat analysis. |
| `mrr_amount` | Integer | Monthly recurring revenue for this subscription (assumed USD; the file does not state the currency). | Basis of MRR. Zero for all trials, so exclude trials from revenue metrics. |
| `arr_amount` | Integer | Annual recurring revenue (always 12 × MRR). | Redundant with mrr_amount. Do not add both. |
| `is_trial` | Boolean | True if this is a trial subscription (778 rows, all with MRR = 0). | Exclude from MRR and ARPA. |
| `upgrade_flag` | Boolean | True if the subscription was upgraded (529 rows). | The flag only says an upgrade happened, not the size of the change. |
| `downgrade_flag` | Boolean | True if the subscription was downgraded (218 rows). | Same limitation as upgrade_flag. |
| `churn_flag` | Boolean | True if this subscription ended in churn (486 rows). Matches end_date being filled. | Subscription-level churn, used for revenue churn. Not the account-level source of truth. |
| `billing_frequency` | Category | Monthly or annual billing. | Segment. Annual billing may behave differently on retention. |
| `auto_renew_flag` | Boolean | True if auto-renew is on (about 80% of rows). | Renewal-behaviour signal. Not a true renewal record. |

## churn_events (ravenstack_churn_events.csv) — 600 rows, one row per churn event. SOURCE OF TRUTH for churn

| Column | Type | Meaning | Analysis notes |
|---|---|---|---|
| `churn_event_id` | Text (ID) | Unique churn event identifier. Primary key. | None |
| `account_id` | Text (ID) | The account that churned. 352 distinct accounts appear, and 175 of them churn more than once. | Foreign key to accounts. |
| `churn_date` | Date | Date of the churn event (2023-01-25 to 2024-12-31). | Used for churn timing. Rarely matches a subscription end_date (6 of 600). |
| `reason_code` | Category | Recorded churn reason: features, support, budget, unknown, competitor, pricing. | Main churn-reason field. 'unknown' appears 95 times. |
| `refund_amount_usd` | Decimal | Refund paid at churn, in USD. Zero for most events (142 events have a refund). | Refund cost analysis. Highly skewed, so handle with care. |
| `preceding_upgrade_flag` | Boolean | True if an upgrade happened before this churn (123 events). | Possible driver: did upgrading lead to churn? |
| `preceding_downgrade_flag` | Boolean | True if a downgrade happened before this churn (53 events). | Possible warning-sign signal. |
| `is_reactivation` | Boolean | True if the event is linked to a customer returning after churn (61 events). | Decide how to count repeat churn and returns in Phase 2. |
| `feedback_text` | Category (text) | Free-text feedback: too expensive, missing features, switched to competitor. Empty for 148 events (25%). | Does not line up with reason_code. For example, reason 'pricing' appears alongside feedback 'missing features'. Treat the two as separate, unreliable signals. |

## feature_usage (ravenstack_feature_usage.csv) — 25,000 rows, one row per usage log entry

| Column | Type | Meaning | Analysis notes |
|---|---|---|---|
| `usage_id` | Text (ID) | Usage record identifier. | 21 values are repeated. Inspect and remove true duplicates in Phase 2. |
| `subscription_id` | Text (ID) | The subscription the usage belongs to. | Foreign key to subscriptions. Join to accounts through subscriptions. |
| `usage_date` | Date | Date of usage (2023-01-01 to 2024-12-31). | Used for engagement trends before churn. |
| `feature_name` | Category | Which feature was used (feature_1 … feature_40). | Feature adoption and breadth of use. |
| `usage_count` | Integer | Number of uses on that date (0–26). | Engagement volume. |
| `usage_duration_secs` | Integer | Time spent in seconds (0–12,696). | Engagement depth. |
| `error_count` | Integer | Errors the user hit (0–8). | Product-quality friction signal. |
| `is_beta_feature` | Boolean | True if the feature is a beta feature (about 10% of rows). | Beta adoption signal. |

## support_tickets (ravenstack_support_tickets.csv) — 2,000 rows, one row per ticket

| Column | Type | Meaning | Analysis notes |
|---|---|---|---|
| `ticket_id` | Text (ID) | Unique ticket identifier. Primary key. | None |
| `account_id` | Text (ID) | The account that raised the ticket (492 accounts have tickets). | Foreign key to accounts. |
| `submitted_at` | Date | Date the ticket was opened (2023-01-02 to 2024-12-31). | Ticket timing relative to churn. |
| `closed_at` | Date-time | When the ticket was closed. | Used with submitted_at. |
| `resolution_time_hours` | Decimal | Hours to resolve (1–72). | Service-quality driver. |
| `priority` | Category | low, medium, high, urgent. | Ticket severity. |
| `first_response_time_minutes` | Integer | Minutes until the first reply (1–180). | Service-quality driver. |
| `satisfaction_score` | Decimal | Customer rating. Only 3, 4 and 5 occur. Empty for 825 tickets (41%). | Many gaps and no scores below 3, so interpret with caution. |
| `escalation_flag` | Boolean | True if the ticket was escalated (95 tickets). | Possible churn-risk signal. |
