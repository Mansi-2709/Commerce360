# Commerce360 Metric Definitions

## 1. Purpose and status

This document defines the initial business meaning of the KPIs planned for Commerce360. Definitions are provisional until the source schema, business rules, and data-quality profile have been inspected.

Every published metric must state its population, grain, time window, exclusions, currency, and numerator/denominator where applicable.

## 2. Conversion funnel

**Funnel stages:** Home → Department → Product → Cart → Purchase.

- **Primary unit:** distinct eligible website session.
- **Stage reach:** distinct eligible sessions that reached a defined stage.
- **Stage-to-stage conversion rate:** sessions reaching the next stage divided by sessions reaching the current stage.
- **Overall funnel conversion rate:** sessions with a qualifying purchase divided by eligible sessions entering the funnel.

The ordered funnel and open funnel are different definitions. The ordered funnel requires stages to occur in the specified sequence within the agreed session/time boundary. The open funnel measures whether a session reached each stage, regardless of sequence. The final implementation will document event mapping, sessionisation, attribution window, duplicate-event handling, and treatment of missing session IDs.

## 3. Revenue and order value

- **Eligible order revenue:** revenue from orders meeting the agreed status, cancellation, return, and refund rules.
- **AOV:** eligible order revenue divided by the number of eligible orders.
- **Average basket size:** eligible units sold divided by eligible orders.
- **Product/category revenue:** eligible order-item revenue grouped by product or category.

The revenue basis (gross sales, net sales, or another source-supported measure), currency, tax/shipping treatment, and return/refund handling must be documented after source inspection. Do not sum order-level amounts after joining to multiple order-item rows.

## 4. Customer purchase behaviour and RFM

RFM is calculated for a stated observation date and eligible transaction population.

- **Recency:** number of days between the observation date and the customer's most recent eligible purchase date.
- **Frequency:** number of eligible distinct orders in the observation window.
- **Monetary:** total eligible purchase value in the observation window.

RFM scoring thresholds and segment labels (for example Champions, Loyal, Potential Loyalists, New Customers, At Risk, and Hibernating) will be selected after examining the distribution and documented with reproducible rules. Segment names are business interpretations, not ground-truth labels.

## 5. Cohort and retention

- **Acquisition/purchase cohort:** customers grouped by the month of their first qualifying purchase, unless another cohort definition is explicitly selected.
- **Cohort retention rate for period n:** customers in the cohort who made at least one qualifying purchase in period n divided by the original number of customers in that cohort.
- **Repeat purchaser:** a customer with at least two qualifying orders in the defined observation window.

The cohort anchor, calendar/fiscal period, observation window, and handling of incomplete recent cohorts must be stated. Cohort sizes and repeat-customer counts must use distinct customer IDs.

## 6. Customer lifetime value (CLV)

- **Historical customer value:** observed cumulative eligible customer value over a specified period.
- **Predictive CLV:** model-estimated future customer value over a stated horizon, such as 90 or 180 days.

Predictive CLV is an estimate, not observed revenue. Modelling assumptions, customer eligibility, calibration period, holdout period, monetary basis, and discounting (if used) must be documented. BG/NBD and Gamma-Gamma will only be considered if their assumptions are suitable for the transaction data. Predictions must be evaluated on a time-based future holdout and compared with a baseline.

If reliable acquisition cost and margin data are unavailable, do not claim fully loaded net CLV or LTV:CAC. A cost-based or gross-profit-based value must be clearly labelled as a proxy.

## 7. Product performance

- **Units sold:** sum of eligible order-item quantities.
- **Product revenue:** sum of eligible order-item revenue under the selected revenue basis.
- **Product contribution:** product revenue divided by total eligible product revenue for the same population and period.

Product/category mapping, returns, discounts, and currency treatment must be validated before publication.

## 8. Cross-source comparison rules

TheLook eCommerce and UCI Online Retail II represent different source populations. Analyse them independently. Do not join customer IDs or imply that they describe the same retailer.

External PDF benchmarks must retain source, page, reporting period, geography, currency, and unit. They must be presented as external context, not as internal Commerce360 customer metrics.

## 9. Validation requirements

For each published KPI:

1. Define the source table(s) and row grain.
2. Record filters and exclusions.
3. Implement the metric in SQL.
4. Reconcile key totals and samples independently where appropriate.
5. Check distinct keys and join fan-out.
6. Record the reporting period and refresh timestamp.
7. Document known limitations.

No metric values are included in this initial definition document because source data has not yet been profiled and validated.
