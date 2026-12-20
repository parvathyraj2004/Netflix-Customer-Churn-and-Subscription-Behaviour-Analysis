# Netflix Customer Churn and Subscription Behaviour Analysis

A customer analytics and interactive dashboard project built using **Microsoft Power BI** to explore subscription patterns, viewing behaviour, payment method preferences, device usage, and customer churn across a sample Netflix-style dataset.

> **Disclaimer:** This project uses a sample dataset created for educational and analytical purposes. It does not contain actual or confidential customer records from Netflix.

## Project Overview

Subscription-based streaming platforms benefit from understanding why customers cancel or renew plans. This project builds a single-dataset Power BI report to examine:

- Overall customer counts, active vs. churned status, and churn rate
- Subscription tiers (`Basic`, `Standard`, `Premium`) and gender breakdown
- Genre popularity and viewing engagement (`watch_hours`, `avg_watch_time_per_day`)
- Payment method churn proportions
- Device distribution
- Regional churn comparisons across subscription plans

## Tools Used

- **Microsoft Power BI Desktop:** Dashboard design, KPI cards, slicers, and interactive visuals
- **Power Query:** Data import, missing/duplicate checks, data type validation, and `Trim`/`Clean` transformations
- **DAX (Data Analysis Expressions):** Measures and calculated columns (such as `Customer Status`)
- **CSV Dataset:** Source customer records (5,000 rows × 14 columns)
- **Presentation / PDF Export:** Project deck (`NETFLIX-CUSTOMER-CHURN-AND-SUBSCRIPTION-BEHAVIOUR-ANALYSIS.pdf`) for documentation and review

## Key KPIs (Dashboard Snapshot)

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Customers** | 5,000 | Single sample dataset (14 columns) |
| **Active Customers** | 2,485 | Retained accounts |
| **Churned Customers** | 2,515 | Slightly higher than active customers in this sample |
| **Churn Rate** | 50.30% | Balanced churn signal in the sample data |
| **Average Monthly Fee** | 13.68 | Calculated across the dataset |

## Dataset Summary

- **Records:** 5,000 rows
- **Columns:** 14 attributes
- **Fields:** `customer_id`, `age`, `gender`, `subscription_type`, `watch_hours`, `last_login_days`, `region`, `device`, `monthly_fee`, `churned`, `payment_method`, `number_of_profiles`, `avg_watch_time_per_day`, `favorite_genre`

## Methodology & Data Modeling

1. **Data Collection:** Imported the CSV dataset into Microsoft Power BI.
2. **Data Cleaning (Power Query):** Checked for missing values and duplicates, validated data types and column quality, and applied `Trim` and `Clean` transformations.
3. **Data Transformation & Modeling:** Kept a single customer dataset without an unnecessary relational schema; added DAX measures and a `Customer Status` calculated column (`Active` / `Churned`) where applicable.
4. **Visualization & Styling:** Built with a Netflix-inspired red and black theme featuring KPI cards, interactive slicers (**Region** and **Subscription Type**), and six core visuals:
   - **Subscription Type:** Clustered column chart comparing `Basic`, `Standard`, and `Premium` tiers by gender (with monthly fee context).
   - **Favorite Genre:** Donut chart showing genre share (e.g., Drama, Documentary, Romance, Sci-Fi, Horror, Action, Comedy) alongside viewing context.
   - **Watch Behaviour:** Bubble scatter plot comparing average watch hours, average daily watch time, customer volume, region, and subscription type.
   - **Payment Method:** 100% stacked bar chart comparing active vs. churned proportions across payment methods (including Debit Card, PayPal, Credit Card, Gift Card, and Crypto).
   - **Device Distribution:** Treemap across `Tablet`, `Laptop`, `Mobile`, `TV`, and `Desktop` (with `Tablet` leading in the snapshot at 1,048).
   - **Regional & Plan Churn:** Clustered bar chart comparing churned customers by region and subscription tier.

## Key Insights

- Churn is nearly balanced with retention in this sample (**50.30%** churn rate vs. **2,485** active users).
- **Premium** is the largest subscription category in the summary notes, **Tablet** is the highest-represented device category, and **Debit Card** and **PayPal** appear most frequently among payment methods.
- Regional and plan-level breakdowns highlight segments (such as South America, Europe, and Asia in the visual) that warrant closer retention review.

## Proposed Recommendations (Future Consideration)

- Run targeted retention campaigns for higher-churn regions and tiers.
- Tailor content recommendations and plan reviews to viewing habits.
- Audit payment-method-specific churn drivers and test engagement offers.
- Move toward predictive churn scoring once historical/time-series data is available.

## Conclusion

This project demonstrates how Microsoft Power BI can turn raw customer data into practical retention and engagement visuals through Power Query cleaning, DAX measures, and interactive filtering. While the sample data shows an almost even split between active and churned accounts, combining demographic, device, and payment signals gives teams a clear starting point for deeper churn investigation.

## Future Scope

- Incorporate time-based/cohort data to track churn trends over time.
- Build customer segmentation and predictive churn models.
- Combine additional streaming-platform or support datasets for deeper retention analysis.

## Dashboard Preview

![Netflix Customer Churn Dashboard](Screenshot%202026-11-09%20205628.png)
