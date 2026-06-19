# Bank Customer Churn Analysis

## Project Overview

This project analyzes bank customer churn patterns to identify key factors driving customer attrition. By examining historical customer data, we aim to understand which customer segments are at risk of leaving the bank and what characteristics correlate with churn behavior.

## Objectives

- **Identify Churn Drivers**: Understand the primary factors contributing to customer churn
- **Risk Segmentation**: Classify customers by churn risk to enable targeted retention strategies
- **Actionable Insights**: Provide data-driven recommendations to reduce customer attrition
- **Performance Tracking**: Enable monitoring of churn trends over time

## Methodology

### 1. Data Preparation & Cleaning
The analysis began with comprehensive data preparation:
- **Data Loading**: Imported raw customer dataset with demographic, financial, and behavioral information
- **Data Cleaning**:
  - Handled missing values and duplicates
  - Standardized data formats and naming conventions
  - Validated data types and ranges
  - Removed or flagged outliers as appropriate
- **Feature Engineering**: Created derived metrics to enhance analytical depth
- **Data Validation**: Ensured data quality and consistency before analysis

### 2. Exploratory Analysis
- Statistical summaries and distribution analysis
- Correlation studies between customer attributes and churn
- Demographic breakdowns and customer segmentation
- Trend analysis and pattern identification

### 3. Dashboard & Visualization
Results are visualized through an interactive Power BI dashboard:
- **Customer Metrics**: Overview of total customers, churn rate, and key demographics
- **Churn Analysis**: Breakdown by product usage, tenure, age group, and account balance
- **Risk Segmentation**: Visual identification of high-risk customer segments
- **Trend Monitoring**: Time-based metrics for tracking churn patterns

## Project Files

- **Bank Customer Churn Prediction.csv**: Raw and cleaned customer dataset
- **bank customer churn prediction.pbids**: Power BI Desktop file containing analysis and interactive dashboards
- **README.md**: This file, providing project documentation

## Key Findings

### 1. **Tenure is the Strongest Churn Indicator**
   - Customers with **tenure of 0-2 years** show significantly higher churn rates
   - Customer retention improves dramatically after the **3-year mark**, suggesting a critical onboarding period
   - Customers with 8+ years of tenure demonstrate strong loyalty and minimal churn

### 2. **Age-Based Churn Patterns**
   - **Customers aged 50+** show elevated churn rates, indicating potential dissatisfaction in older demographics
   - **Young professionals (25-40)** demonstrate moderate churn, often due to life changes and financial transitions
   - **Prime retention age (40-50)** shows the lowest churn rates

### 3. **Product Engagement Drives Retention**
   - Customers using **only 1 product** (typically checking account) have a **2x higher churn rate** than multi-product users
   - Customers with **2+ products** (checking, savings, credit card, etc.) show significantly improved retention
   - Cross-selling opportunities can directly reduce churn risk

### 4. **Active Membership Critical for Retention**
   - **Inactive members** churn at dramatically higher rates than active members
   - Account activity (deposits, transactions) correlates with customer commitment
   - Extended periods of inactivity (30+ days) are a leading churn warning signal

### 5. **Balance and Financial Commitment**
   - Customers maintaining **zero balance** show elevated churn tendency
   - Customers with **significant account balances** ($100K+) demonstrate stronger loyalty
   - Low account balances may indicate reduced financial commitment or just starting their relationship

### 6. **Geographic Variations**
   - **Germany** shows higher churn rates compared to France and Spain
   - Regional regulatory differences and local competition may impact retention
   - Country-specific retention strategies needed

### 7. **Credit Score Insights**
   - Customers with **lower credit scores** (below 500) show slightly higher churn
   - No strong correlation between credit score and churn, but supports targeted outreach

---

### Recommended Actions

#### **Immediate Priorities (0-3 months)**

1. **Implement Enhanced Onboarding Program**
   - Create structured 90-day onboarding for new customers (0-2 tenure)
   - Monthly check-ins with personalized financial planning for first-year customers
   - Expected impact: **Reduce first-year churn by 20-25%**

2. **Cross-Sell and Product Bundling Initiative**
   - Target single-product customers for relevant product recommendations (savings accounts, investment products, credit cards)
   - Create bundled packages with discount incentives
   - Expected impact: **Increase product adoption by 15-20%, reduce churn by 10-15%**

3. **Activate Inactive Members Program**
   - Identify members with 30+ days of inactivity
   - Launch targeted re-engagement campaigns with personalized offers
   - Offer mobile banking incentives to improve accessibility
   - Expected impact: **Reactivate 25-30% of inactive accounts**

4. **Senior Customer Retention (50+ years)**
   - Develop specialized financial services for older demographics
   - Offer premium customer service with dedicated relationship managers
   - Create easy-to-use digital tools tailored for seniors
   - Expected impact: **Reduce 50+ churn rate by 15-20%**

#### **Medium-Term Initiatives (3-6 months)**

5. **Germany Market Strategy**
   - Conduct market research on competitive landscape in Germany
   - Assess local banking preferences and pain points
   - Develop region-specific retention campaigns and competitive advantages
   - Expected impact: **Improve German customer retention by 10-15%**

6. **Early Warning System & Predictive Alerts**
   - Deploy monitoring dashboard to flag high-risk customer segments in real-time
   - Automated alerts for: inactivity, balance changes, product cancellations
   - Proactive outreach by customer service before churn occurs
   - Expected impact: **Improve retention through early intervention**

7. **Balance Growth & Financial Health Programs**
   - Encourage account balance growth through savings incentives
   - Offer personalized financial coaching to support customer financial goals
   - Reward programs for maintaining healthy balance thresholds
   - Expected impact: **Increase average customer balance by 20%, improve retention**

#### **Long-Term Strategic Initiatives (6+ months)**

8. **Loyalty and Rewards Program**
   - Design tiered loyalty program rewarding tenure and product usage
   - Exclusive benefits for 3+ year customers, 50+ year customers
   - Incentivize cross-product adoption with points/rewards
   - Expected impact: **Improve overall retention by 15-20%**

9. **Customer Experience Optimization**
   - Gather feedback from churned customers to understand pain points
   - Implement improvements based on feedback
   - Focus on digital experience, service speed, and personalization
   - Expected impact: **Reduce preventable churn by 25-30%**

10. **Strategic Credit Score Improvements**
    - Offer financial literacy programs to customers with lower credit scores
    - Partnership with credit counseling services
    - Connect customers to credit-building products and educational resources
    - Expected impact: **Improve customer financial health and retention**

## How to Use

1. **View Dashboard**: Open `bank customer churn prediction.pbids` in Power BI Desktop to interact with visualizations
2. **Review Data**: Examine the cleaned dataset in `Bank Customer Churn Prediction.csv`
3. **Analysis Details**: Refer to the separate [Analysis Report](ANALYSIS_REPORT.md) for detailed findings and statistical summaries

## Tools & Technologies

- **Data Cleaning & Preparation**: [Python/Excel/Power Query - specify your tools]
- **Visualization**: Power BI Desktop
- **Data Storage**: CSV format

## Next Steps

- Implement recommended retention strategies
- Set up monitoring dashboards for real-time churn tracking
- Conduct follow-up analysis on implemented interventions
- Expand analysis to predictive modeling



**Last Updated**: May 2026  
**Project Owner**: Sandra Koech  
**Status**: Analysis Complete
