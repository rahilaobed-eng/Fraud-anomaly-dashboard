#### Duplicate Handling – orders.csv

- Found 11 exact duplicate rows.
- Removed exact duplicates using drop_duplicates().
- Row count reduced from 4637 to 4626.
- No data aggregation applied at this stage.

#### Casing Standardization – orders.csv

- Standardized text columns: channel, device, payment_method, coupon_id, order_status.
- Converted to lowercase and removed leading/trailing spaces.
- Identifier columns (order_id, session_id, user_id, device_id, ip_hash) were not modified to preserve integrity.

#### Missing Value Handling – orders.csv

- coupon_id (80% missing): Interpreted as no coupon applied → filled with "no_coupon".
- user_id (14.6% missing): Treated as guest checkout → filled with "guest_user".
- city_tier: Filled with "unknown" where not available.
- shipping_pincode: Filled with "unknown" (<1% missing).
- device: Filled with "unknown" (<1% missing).
- No missing values found in critical financial fields.


### Item-Level Enrichment

- Aggregated `order_items` to derive:
  - item_count (unique products per order)
  - total_qty (total quantity purchased)
- Joined with `products` table to derive:
  - top_category (category with highest quantity per order)

All joins performed using LEFT JOIN to maintain 1 row per order.
Row count validated after merge (remained 4626).


### Payment Risk Signal

Derived:
- payment_fail_count_before_success

Logic:
Count of failed payment attempts before successful payment per order.

Rationale:
Multiple failed attempts may indicate card testing behavior.

### Device Reuse Signal

Derived:
- device_reuse_count

Logic:
Number of unique users per device_id.

Insight:
Devices linked to many accounts may indicate account farming or promo abuse.

### Pincode Reuse Signal

Derived:
- pincode_reuse_count
- high_pincode_reuse_flag

Threshold:
Top 5% (95th percentile) of pincode reuse distribution.

Rationale:
Fixed thresholds were avoided; distribution-based threshold used for robustness.
~6.6% of orders flagged as high reuse.

#### Order Value Anomaly Detection

To identify unusually high-value orders relative to normal category patterns, a statistical z-score approach was used.

Feature created:

* **order_value_zscore_by_category**

The z-score was calculated within each product category using:

Z = (order_value − category_mean) / category_standard_deviation

Orders with **z-score greater than 3** were considered extreme value outliers.

Additional feature:

* **high_value_outlier_flag**

This flag marks orders that significantly deviate from typical order values within the same category.


### Quantity-Based Anomaly Detection

Bulk purchase patterns can indicate potential resale abuse, inventory manipulation, or promotional exploitation.

Feature created:

* **qty_outlier_flag**

Orders in the **top 5% of the total quantity distribution** were flagged as quantity outliers.

A percentile-based threshold was used instead of a fixed rule to ensure the signal adapts to the data distribution.

### User Behavior Signals

User account characteristics were incorporated to detect risky behavioral patterns.

Feature created:

* **new_user_flag**

Orders placed within **3 days of account creation** were flagged as new-user activity.

Fraudulent activities such as promo abuse or refund scams are often associated with newly created accounts.

### Payment and Time-Based Risk Signals

Additional behavioral indicators were derived from payment methods and order timing.

Features created:

* **cod_flag**
  Identifies Cash-on-Delivery orders, which typically have higher Return-to-Origin (RTO) risk.

* **late_night_order_flag**
  Flags orders placed between **00:00 and 05:59**, a period commonly associated with automated or suspicious order activity.

These signals help identify potential fraudulent behavior when combined with other risk indicators.

## Risk Scoring Framework

A rule-based risk scoring framework was created to prioritize suspicious orders.

Each order receives a **risk_score** calculated by combining multiple fraud signals:

* high_pincode_reuse_flag
* qty_outlier_flag
* new_user_flag
* cod_flag
* late_night_order_flag

Each signal contributes **1 point** to the total score.

Example:

Risk Score = sum of triggered risk signals

Higher scores indicate a greater likelihood of fraudulent or suspicious activity.

Risk bands were defined as:

| Risk Score | Risk Band |
| ---------- | --------- |
| 4 or more  | High      |
| 2 – 3      | Medium    |
| 0 – 1      | Low       |

This scoring approach ensures the model remains **interpretable and easy for operations teams to act on**.

## Analytical Output Tables

The ETL pipeline generates three key analytical tables used for fraud monitoring and investigation.

### fact_orders_enriched.csv

This dataset contains **one row per order** enriched with fraud detection signals.

Key attributes include:

* order_id
* user_id
* session_id
* gross_amount
* discount_amount
* net_amount
* payment_method
* item_count
* total_qty
* top_category
* shipping_pincode
* city_tier

Fraud detection signals included:

* payment_fail_count_before_success
* device_reuse_count
* pincode_reuse_count
* high_pincode_reuse_flag
* order_value_zscore_by_category
* qty_outlier_flag
* new_user_flag
* cod_flag
* late_night_order_flag

This table serves as the **base dataset for fraud monitoring and analytics**.

### fact_user_risk_weekly.csv

This table aggregates fraud signals at the **user-week level** to track behavioral patterns over time.

Metrics included:

* orders_count
* net_revenue
* refunds_count
* refund_amount
* coupon_orders_count
* avg_discount_pct
* cod_orders_count
* rto_count
* payment_failures_count
* risk_score_avg

This dataset helps identify **users who consistently exhibit risky behavior patterns**.

### investigation_queue.csv

A ranked table designed for the Operations team to investigate suspicious orders.

Columns included:

* order_id
* risk_score
* risk_band
* top_3_risk_reasons
* recommended_action
* evidence_fields

Orders are sorted by **risk_score** so that the most suspicious transactions appear at the top of the investigation queue.

Recommended actions include:

* Hold order
* Manual review
* Call verification
* Auto cancel

This table helps fraud analysts **prioritize operational investigations efficiently**.


## part c
## Fraud Landscape Diagnosis (Weekly)

Weekly trends were analyzed to understand fraud patterns across key metrics.

The following indicators were monitored:

* Refund counts and refund rate
* Return-to-Origin (RTO) rate
* Coupon usage rate
* Payment failure attempts

The analysis helped identify weeks with abnormal spikes in fraudulent or suspicious activity.

Observed patterns:

* Refund spikes suggest potential refund abuse.
* High RTO weeks often correlate with increased COD orders.
* Coupon usage spikes indicate potential promotional abuse.
* Payment failure spikes may indicate card testing attempts.

Monitoring these trends enables early detection of fraud waves and helps operations teams respond proactively.

## Top Fraud / Anomaly Patterns

The analysis identified several recurring fraud patterns across the dataset.

### Pattern 1 — High Pincode Reuse

Orders from locations with unusually high pincode reuse were identified.
This pattern may indicate coordinated fraud activity or shared drop locations.

### Pattern 2 — New Users Using Coupons

A large number of coupon orders were placed by newly created accounts.
This suggests potential promotional abuse through multiple account creation.

### Pattern 3 — COD Orders with High RTO

Cash-on-Delivery orders from specific regions showed elevated Return-to-Origin rates, indicating fake delivery attempts.

### Pattern 4 — Late Night Orders from New Users

Orders placed during late night hours by newly created accounts may indicate automated scripts or bot activity.

### Pattern 5 — Multiple Payment Failures Before Success

Orders with several failed payment attempts followed by success suggest possible card testing activity.

### Channel × Device Fraud Analysis

Refund losses were analyzed across channel and device combinations.

The highest refund losses were observed in:

1. Organic mobile traffic
2. Search web traffic
3. Email web campaigns

Organic mobile traffic generated the highest refund losses (₹366k), likely due to high order volume and increased exposure to coupon abuse.

Referral traffic on mobile devices showed the **highest average risk score**, suggesting potential referral abuse or incentivized account creation.

Recommended controls include implementing device fingerprinting for mobile traffic, limiting coupon usage for promotional channels, and monitoring referral campaigns for abuse patterns.

### New vs Returning User Risk Analysis

Fraud patterns were analyzed by comparing new users with returning customers.

While returning users generated the majority of total refund losses due to higher order volume, new users exhibited significantly higher fraud risk scores.

New users had an average risk score of **1.67**, compared to **0.66 for returning users**, indicating a much higher likelihood of suspicious behavior.

This pattern suggests potential **promo abuse through newly created accounts**.

Recommended controls include restricting coupon usage for new accounts, implementing phone verification for first-time users, and applying stricter payment validation for initial transactions.

### City Tier Fraud Analysis

Fraud exposure was analyzed across different city tiers.

Tier-2 cities generated the highest refund losses (₹813k), largely driven by higher order volumes and promotional activity.

Tier-1 cities also showed elevated risk scores, indicating significant fraud exposure despite better infrastructure.

Tier-3 cities contributed lower volumes but still showed meaningful refund losses, potentially driven by Cash-on-Delivery risks and delivery failures.

Orders with unknown location data also contributed noticeable refund losses, highlighting the importance of improving address data quality.

Recommended controls include stricter coupon eligibility for high-risk regions, enhanced COD verification in lower-tier cities, and improved address validation mechanisms.

### Payment Method Risk Analysis

Fraud patterns were analyzed across different payment methods.

Card payments generated the highest refund losses (₹829k), followed by UPI payments (₹652k), primarily due to higher transaction volumes and refund processing.

Cash-on-Delivery (COD) orders showed the **highest average risk score (1.39)** despite having zero recorded refund losses. This indicates that COD-related fraud often manifests through **Return-to-Origin (RTO) events rather than refund transactions**.

These findings suggest that COD orders represent a high operational risk due to potential fake delivery attempts.

Recommended controls include introducing call verification for high-value COD orders, encouraging prepaid payment methods, and strengthening refund monitoring for digital payment channels.

## Segment Deep Dive Analysis

Fraud signals were analyzed across several key transaction segments to identify areas with the highest operational risk.

Segments analyzed included:

* Channel × Device
* New vs Returning Users
* City Tier
* Payment Method
* Product Category

### Top Segments by Refund Loss

The highest refund losses were observed in the following segments:

1. Electronics product category
2. Organic mobile traffic
3. Tier-2 cities

These segments contribute the largest financial impact due to higher transaction volumes and product return patterns.

### Top Segments by Risk Score

Segments with the highest fraud risk scores include:

1. Cash-on-Delivery (COD) payment method
2. Newly created user accounts
3. Referral traffic from mobile devices

These segments show a higher probability of suspicious behavior and should be prioritized for monitoring.

### Recommended Controls

To reduce fraud exposure, the following operational controls are recommended:

* Introduce call verification for high-value COD orders
* Restrict coupon usage for newly created accounts
* Monitor referral traffic for abuse patterns
* Implement stricter return policies for high-risk product categories
* Enhance address verification in high-risk regions

These measures can help reduce refund losses and improve fraud detection efficiency.

## Investigation Table

Two high-priority fraud patterns were selected for deeper investigation.

| Pattern                         | Volume (# Orders) | Loss Proxy (₹)         | Where it Concentrates             | Hypotheses                           | Follow-up Experiment              | Evidence                             |
| ------------------------------- | ----------------- | ---------------------- | --------------------------------- | ------------------------------------ | --------------------------------- | ------------------------------------ |
| COD Orders with High Risk Score | 1296              | RTO logistics loss     | COD payment method, Tier-2 cities | Fake COD orders, refusal at delivery | Call verification for COD orders  | Payment method analysis, risk scores |
| New Users Using Coupons         | 110               | ₹28K discount exposure | New users, mobile traffic         | Promo abuse via multiple accounts    | Restrict coupons for new accounts | User segmentation analysis           |

## Part D — Risk Scoring System

To prioritize suspicious orders for investigation, an explainable rule-based risk scoring system was designed.
Each order receives a **risk score between 0 and 100** based on behavioral and transactional risk signals.

The objective of this scoring system is to:

* identify potentially fraudulent orders early
* prioritize high-risk transactions for manual review
* provide explainable fraud indicators for operations teams

### Risk Signals

The following risk signals were used to detect anomalous or suspicious behavior:

| Risk Signal                       | Description                                                                                   |
| --------------------------------- | --------------------------------------------------------------------------------------------- |
| high_pincode_reuse_flag           | Indicates that the same pincode is used by many accounts, suggesting possible fraud clusters. |
| qty_outlier_flag                  | Flags orders with unusually high quantity compared to normal patterns.                        |
| new_user_flag                     | Orders placed by newly created accounts, which have higher fraud probability.                 |
| cod_flag                          | Cash-on-Delivery orders which may lead to Return-to-Origin (RTO) fraud.                       |
| late_night_order_flag             | Orders placed during late night hours (potential bot or suspicious activity).                 |
| payment_fail_count_before_success | Multiple payment failures before a successful payment may indicate card testing behavior.     |
| device_reuse_count                | Same device used by multiple accounts may indicate coordinated fraud.                         |
| coupon_used_flag                  | Coupon usage may indicate promotional abuse.                                                  |
| high_value_outlier_flag           | Orders with unusually high value compared to typical orders.                                  |
| order_value_zscore_by_category    | Statistical anomaly in order value within the same product category.                          |

These signals help capture different fraud behaviors such as **promo abuse, card testing, COD fraud, and coordinated account activity**.

### Weighting Logic

Each risk signal was assigned a weight based on its potential contribution to fraudulent behavior. Signals that indicate stronger fraud likelihood were assigned higher weights.

The scoring framework ensures that the final risk score ranges approximately between **0 and 100**.

| Risk Signal                           | Weight | Justification                                                                           |
| ------------------------------------- | ------ | --------------------------------------------------------------------------------------- |
| high_pincode_reuse_flag               | 15     | High pincode reuse may indicate coordinated fraud or shared drop locations.             |
| cod_flag                              | 15     | COD orders are prone to Return-to-Origin (RTO) fraud due to lack of upfront payment.    |
| payment_fail_count_before_success ≥ 2 | 15     | Multiple failed payment attempts may indicate card testing behavior.                    |
| qty_outlier_flag                      | 10     | Unusually high quantity orders may indicate resale abuse or fraudulent purchases.       |
| new_user_flag                         | 10     | Newly created accounts are more likely to be used for promotional abuse.                |
| device_reuse_count > 5                | 10     | Multiple accounts using the same device may indicate fraud rings or shared devices.     |
| high_value_outlier_flag               | 10     | Extremely high order values compared to normal patterns may signal abnormal activity.   |
| coupon_used_flag                      | 5      | Frequent coupon usage may indicate promotional abuse.                                   |
| late_night_order_flag                 | 5      | Orders placed during late night hours may indicate bot activity or suspicious behavior. |
| order_value_zscore_by_category > 3    | 5      | Statistical anomaly in order value within the same product category.                    |

The total score represents the combined fraud risk for an order.

### Risk Score Outputs

The risk scoring system generates three key outputs for every order:

| Output        | Description                                                                            |
| ------------- | -------------------------------------------------------------------------------------- |
| risk_score    | A numerical fraud risk score (0–100) calculated using weighted fraud signals.          |
| risk_band     | A categorical risk classification (High, Medium, Low) derived from the risk score.     |
| top_3_drivers | The top three fraud signals that contributed to the order's risk score (reason codes). |

### Risk Band Thresholds

Orders are classified into risk bands based on their risk score:

| Risk Score | Risk Band | Recommended Action                 |
| ---------- | --------- | ---------------------------------- |
| ≥ 50       | High      | Hold order or manual investigation |
| 25 – 49    | Medium    | Manual review or verification      |
| < 25       | Low       | Allow normal processing            |

### Reason Codes

To ensure explainability, the system identifies the **top three drivers of risk** for each order. These reason codes help operations teams quickly understand why an order was flagged.

Examples of reason codes include:

* COD order
* New user account
* High pincode reuse
* High quantity order
* Late night order
* Coupon usage
* Multiple payment failures
* Device reuse across accounts

These explainable outputs allow fraud analysts and operations teams to prioritize investigations efficiently while maintaining transparency in decision-making.

## Part E — Controls and Experiment Design

Based on the fraud patterns and risk scoring system, several interventions are proposed to reduce fraud losses while minimizing negative impact on legitimate customers.

### Intervention 1 — Hold High-Risk Orders for Manual Review

Orders with a **risk_score ≥ 50** will be temporarily held for manual verification before shipment.

Control vs Treatment:

* Control: current process where all orders are shipped automatically
* Treatment: orders with risk_score ≥ 50 are held for manual review

Primary Metric:

* Reduction in fraud loss (refunds + RTO losses)

Guardrail Metrics:

* Order conversion rate
* Customer support complaints
* Order processing time

Experiment Window:

* 4 weeks

Success Threshold:

* ≥15% reduction in fraud loss without more than 2% drop in conversion.

---

### Intervention 2 — OTP Verification for High Value COD Orders

COD orders above a certain value threshold will require OTP confirmation before shipment.

Control vs Treatment:

* Control: COD orders processed normally
* Treatment: COD orders above ₹2000 require OTP verification

Primary Metric:

* Reduction in RTO rate

Guardrail Metrics:

* COD order conversion rate
* Customer drop-off rate during checkout

Experiment Window:

* 3–4 weeks

Success Threshold:

* ≥20% reduction in RTO rate.

---

### Intervention 3 — Limit Coupon Usage by Device or Pincode

Restrict coupon usage if the same device or pincode has already used a coupon multiple times.

Control vs Treatment:

* Control: unlimited coupon usage
* Treatment: maximum coupon usage limit per device/pincode

Primary Metric:

* Reduction in discount abuse

Guardrail Metrics:

* Coupon redemption rate
* Overall sales revenue

Experiment Window:

* 4 weeks

Success Threshold:

* ≥10% reduction in coupon abuse without affecting sales significantly.

---

### Intervention 4 — Blocklist for Repeated Payment Failures

Accounts or devices with multiple failed payment attempts will be temporarily blocked.

Control vs Treatment:

* Control: unlimited payment attempts
* Treatment: block device or account after multiple failures

Primary Metric:

* Reduction in card testing attempts

Guardrail Metrics:

* Payment success rate
* Customer complaint rate

Experiment Window:

* 2–3 weeks

Success Threshold:

* ≥25% reduction in repeated payment failures.

## ### Expected Loss Prevented Using Investigation Queue

Using the risk scoring system and investigation queue, high-risk orders can be prioritized for manual review.

Based on conservative assumptions, the expected fraud loss reduction scenarios are:

| Scenario   | Fraud Reduction | Estimated Savings |
| ---------- | --------------- | ----------------- |
| Worst Case | 10%             | ₹382,468          |
| Base Case  | 20%             | ₹764,935          |
| Best Case  | 30%             | ₹1,147,403        |

These estimates assume that the fraud investigation team successfully identifies and prevents a portion of fraudulent transactions before fulfillment.
