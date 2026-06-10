# Business Memo — Customer Churn Investigation

**To:** Product, Marketing & Customer Support Leadership  
**From:** Data Analytics Team  
**Date:** [25th May 2026]  
**Re:** Key Findings & Recommended Investigations Before Launching Retention Campaign

---

## Executive Summary

Our preliminary analysis of 2,400 customers (snapshot: September 30, 2025) reveals a churn rate of approximately **[27.62]%** over the following 60 days. While a blanket discount campaign could reduce churn in the short term, the data suggests that customers are churning for distinct and separable reasons. Applying a one-size-fits-all approach risks wasting budget on customers who would have returned anyway and may even signal desperation to loyal customers.

Before any retention campaign is launched, we recommend the business investigates the following five areas:

---

## 1. Loyalty Programme Enrollment Gap

**Finding:** Approximately 58% of customers have no loyalty tier (`loyalty_tier` is null), meaning they are not enrolled in the programme. These non-enrolled customers appear to churn at a disproportionately higher rate than enrolled customers.

**What to Investigate:**
- Why are so many customers not enrolling after signup?
- Is the loyalty programme sufficiently visible and incentivised at the onboarding stage?
- Would a targeted enrolment push (e.g., "Join our loyalty programme and get X") reduce churn among this segment?

**Recommended Action Before Campaign:** Audit the onboarding funnel to identify the drop-off point in loyalty programme sign-up.

---

## 2. Support Experience and Dissatisfaction

**Finding:** Customers who raised multiple support tickets — especially those with negative sentiment scores — show significantly higher churn rates. Issue types like `damaged_item`, `wrong_item`, and `refund_delay` are associated with the highest churn rates.

**What to Investigate:**
- What is the average resolution time for high-priority issues (damaged items, wrong orders)?
- Are there operational breakdowns in specific geographies or product categories causing repeated complaints?
- Are reopened tickets (escalations) being tracked and prioritised?

**Recommended Action Before Campaign:** Do not send a discount to a customer who has an unresolved complaint. Resolve the issue first — a discount on top of a bad experience may feel patronising.

---

## 3. Web and App Disengagement

**Finding:** Churned customers show significantly fewer sessions, product views, and email opens in the 30 days before the snapshot. A large share of churned customers had not visited the app or website for several days prior to the snapshot (`last_visit_days_ago` is high).

**What to Investigate:**
- Are email campaigns reaching these customers? (Check bounce rates and spam filtering)
- Is the app experience causing drop-off (slow load times, poor UX)?
- Are push notification or re-engagement flows working for dormant-but-not-yet-churned users?

**Recommended Action Before Campaign:** Investigate whether email open rates are suppressed by deliverability issues before spending on outreach that may never be seen.

---

## 4. Discount Dependency and Price Sensitivity

**Finding:** A segment of customers consistently orders only when a discount is applied (`avg_discount_pct_180d` is high). These customers may be churning because a recent promotion ended, rather than from genuine dissatisfaction.

**What to Investigate:**
- What is the margin impact of continued discounting for this group?
- Is there a way to transition discount-dependent customers to value-based retention (free shipping, loyalty points) rather than price cuts?
- Are we training customers to wait for sales?

**Recommended Action Before Campaign:** Set a discount cap policy. Customers above a certain discount usage threshold should receive non-monetary retention offers.

---

## 5. High-Recency Customers (Long Gap Since Last Order)

**Finding:** The single strongest signal of impending churn is `recency_days` — the number of days since the customer's last order. Customers who have not ordered in 60+ days before the snapshot have significantly higher churn risk.

**What to Investigate:**
- What triggered the gap in ordering? Was it a bad experience, a competitor, a lifecycle event, or just reduced need?
- For customers who previously ordered frequently but recently went silent — is there a common category drop-off?
- Can cohort analysis reveal when in the customer lifecycle drop-off is most common?

**Recommended Action Before Campaign:** Prioritise win-back outreach for high-recency customers who previously had high frequency — they are the highest-value recovery opportunity.

---

## 6. Return and Refund Impact

**Finding:** There is a correlation between customers who frequently return items or open refund-related support tickets and those who churn. A higher return rate or refund ticket count serves as an early warning signal of customer dissatisfaction.

**What to Investigate:**
- Are returns driven by product quality issues, sizing problems, or misleading descriptions?
- How seamless is the refund process? A difficult refund experience often guarantees churn.

**Recommended Action Before Campaign:** Monitor return rates by product category. Customers with pending refunds or recent high-friction returns should be excluded from standard promotional campaigns and instead targeted with service-recovery outreach.

---

## 7. Campaign Intervention Effectiveness

**Finding:** Historical retention campaigns (`last_campaign_received`) have varying impacts on churn. Furthermore, the manual priority assigned to customers (`manual_priority_bucket`) strongly correlates with churn risk.

**What to Investigate:**
- Which specific past campaigns had the lowest subsequent churn rate, and which had the highest?
- Are high-priority customers receiving sufficient or effective outreach?

**Recommended Action Before Campaign:** Audit the performance of past campaigns. Allocate the new retention budget towards the campaign types that have historically proven most effective for the customer's specific priority bucket.

---

## Conclusion

We recommend a **targeted, segmented retention approach** rather than a mass campaign. The data clearly shows that different customers are at risk for different reasons. A one-size-fits-all coupon blast may:
- Reduce short-term churn but train customers to expect discounts
- Waste budget on customers who are not actually at risk
- Miss the dissatisfied customers who need operational resolution, not a voucher

**Next Step:** Review the RFM segmentation and churn prediction model outputs (Parts 2 and 3) to identify which customers to prioritise, at what cost, and with which retention action.

---

## Appendix: Supporting Charts

![Customer Churn Distribution](charts/chart_03_churn_distribution.png)
![Order Behavior](charts/chart_05_order_behavior.png)
![Support Sentiment](charts/chart_06_support_analysis.png)
![Recency vs Churn](charts/chart_08_hypotheses.png)

---


