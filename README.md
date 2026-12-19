# HR Attrition — People Analytics
*Personal portfolio project by Shashank Reddy Sunkireddy — Python, SQL, Excel, Power BI (DAX).*
![Dashboard](images/dashboard.png)
## Question
Who leaves, and which HR levers (overtime, tenure, pay, satisfaction) are linked to attrition?
## Data
IBM HR Analytics Employee Attrition public sample (1,470 employees, 35 fields). Fictional sample data created by IBM — findings describe patterns in this dataset only.
## Method
Attrition by department, role, overtime, tenure, income quartile and satisfaction; transparent points-based risk score (overtime, low satisfaction, early tenure, low income, work-life balance, no promotion).
## Key insights
- Overall attrition **16.1%** (237 leavers); Sales highest department at **20.6%**.
- Sales Representatives leave most: **39.8%**, vs 2.5% Research Directors, 4.9% Managers.
- Overtime: **30.5%** attrition vs **10.4%** without — the single biggest split.
- First year is critical: **34.9%** attrition at 0–1 years vs 8.1% after 10+ years.
- Lowest income quartile: **29.3%** vs ~10% in top half. Job satisfaction 1/4: 22.8% vs 11.3% at 4/4.
- High-risk band: 177 employees, **45.8%** attrition — a focused retention-review list.
## Recommendation
Cap/rotate overtime in Sales, structured first-year onboarding and check-ins, pay review for lowest-quartile roles.
## Files
`analysis.py`, `sql/queries.sql`, `powerbi-dax.md`, `hr_attrition_analysis.xlsx`, `data/*.csv`, `images/dashboard.png`
