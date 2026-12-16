# Insurance Claims & Policyholder Risk Analysis Dashboard 

## Overview
An interactive Power BI dashboard that analyzes claims, premiums, and  policyholder characteristics for 10,000 insurance customers. It helps an insurer understand where claims come from, how severe they are, and which customer segments carry the most risk.

![Dashboard](https://github.com/Tayyar-git/Insurance-Claims-Policyholder-Risk-Analysis-Dashboard-Power-BI-/blob/main/Insurance%20dashboard.png?raw=true)

## Business Questions

**1. How many claims were filed, and how are policyholders split by risk severity?**

4,972 claims. By severity, 70% of policyholders are Low, 20% Medium and 10% High.

**2. Does claim frequency differ by region, age group, policy type or marital status?**

Only slightly, staying between 0.47 and 0.51 claims per policyholder.

**3. Is there a relationship between premium amount and claim frequency?**

Yes. Average premium rises from 2,183 with no claims to 2,420 with three claims.

**4. What is the average claim-related premium adjustment per claim?**

73.97 (367,800 across 4,972 claims).

**5. Which lead sources bring in the most records, and how well do they convert?**

Online: 6,035 records (58.3% conversion). Agent: 3,004 (56.2%). Referral: 961 (58.6%).

## Dataset 
- <a href="https://github.com/Tayyar-git/Insurance-Claims-Policyholder-Risk-Analysis-Dashboard-Power-BI-/blob/main/Insurance%20dataset.csv">Dataset</a>

## Tools Used
 * Power BI Desktop
 * Power Query (data cleaning and preparation)
 * DAX (KPI measures)
 * CSV dataset
## Dashboard Features
- **KPI cards:** Total Claims (4,972), Average Claims per policyholder (0.50),
  Total Claims Adjustment (368K), Average Claim Adjustment (73.97), Record Count (10,000)
- **Claims by Severity:** bar chart (Low / Medium / High)
- **Records by Region:** donut chart
- **Records by Age Group:** stacked column chart split by severity
- **Premium vs Claim Frequency:** scatter plot with trend line
- **Claims by Region and Severity:** ribbon chart
- **Slicers:** Policy Type, Region, Source of Lead, Marital Status

  ## Key Insights
* By risk severity, 70% of policyholders are Low (7,003), 20% Medium (2,038) and 10% High (959).
* Urban policyholders make up about 49% of records, Suburban 30% and Rural 21%.
* The average claim-related premium adjustment is about 74 per claim (368K over 4,972 claims).
* Premium and claim frequency are positively related (correlation about 0.36): policyholders with more claims tend to pay higher premiums.
* Claim frequency is very similar across regions, policy types and age groups (about 0.5 per policyholder), so these do not strongly separate risk.
* Online is the largest lead source (60%), followed by Agent (30%) and Referral (10%).

## Dashboard Preview
<a href="https://github.com/Tayyar-git/Insurance-Claims-Policyholder-Risk-Analysis-Dashboard-Power-BI-/blob/main/Insurance%20dashboard.png?raw=true">View Dashboard</a>

## Conclusion
The dashboard shows that where policyholders live, how old they are and which policy they hold make little difference to how often they claim. Urban areas stand out in total claims only because more policyholders live there. Claim history matters more for pricing, as premiums are higher for those who have claimed more. For the insurer, the key next question is whether these premiums are enough to cover actual claim costs, which would require claim payment data.



