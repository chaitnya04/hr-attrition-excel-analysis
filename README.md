# HR Attrition Analysis (Excel)

## Business question
Which employees leave, when do they leave, and what can HR do to keep them?

## Dataset
IBM HR Analytics Employee Attrition and Performance (Kaggle): 1,470 employees, 237 leavers (16.1%).

## Dashboard
![Dashboard](dashboard.png)

## Workbook structure
Notes | Raw_Data | Clean_Data | Pivots | Dashboard

## What I did
- Removed constant columns and replaced coded values with labels
- Added helper columns: Attrition_Flag, Age_Group, Tenure_Band, Income_Band
- Built 9 pivot tables and connected 4 slicers
- Designed an interactive dashboard

## Key findings
- Overtime: 30.5% attrition vs 10.4% without overtime
- First 2 years: 29.8% attrition, 43% of all leavers
- Sales Representatives: 39.8%, about 2.5x the average
- Under 25: 39.2%, income under 3K: 28.6%

## Limits
These patterns show association, not proven cause. The groups likely overlap, and this is a public sample dataset.

## Tools
Excel: Tables, Pivot Tables, Slicers, Formulas
