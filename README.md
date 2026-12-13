# Credit Risk Power BI Dashboard

Interactive Power BI dashboard built on credit bureau data for 51,336 loan applicants.

## Dashboard
![Power BI Dashboard](powerbi-dashboard.png)

## Objective
Find which customer groups have higher or lower credit scores and delinquency.

## Data
Kaggle: External_Cibil_Dataset (credit bureau data, India). The dataset has no date column, so there is no trend analysis.

## What I Built
- KPI cards: total applicants, average credit score, delinquency rate (DAX measures)
- 8 charts: score by age group, income band, marital status, education, approved flag, utilization band, missed payment, and customers by score band
- Slicers for gender, age group and education

## Key Findings
- Married customers score higher than Single (682 vs 674)
- Score rises with age: 673 (18-25) to 690 (46+)
- Missed payments lower the score: 674 vs 682
- Higher card utilization lowers it: 685, 681, 675 (card holders only)

## Tools
Power BI, DAX, Power Query

## Related
Excel version of the same project: https://github.com/Disha2910/credit-risk-mis-dashboard
