# HR Attrition Analysis Dashboard (Power BI)

An interactive 4-page Power BI dashboard that analyzes employee attrition (employees leaving the company) and the factors behind it, such as overtime, age, department, job role, travel, job satisfaction and work-life balance.

**LinkedIn post:** [Read the project write-up](https://lnkd.in/p/da8ymDY9)

## Dashboard Pages

### 1. Overview
![Overview](Images/Overview.png)

### 2. Factors
![Factors](Images/Factors.png)

### 3. Analysis
![Analysis](Images/Analysis.png)

### 4. Insights
![Insights](Images/Insights.png)

## Business Questions Answered
- How many employees are there, how many left, and what is the attrition rate?
- Which departments, job roles, age groups and salary slabs have the highest attrition?
- Does overtime, frequent business travel, tenure or time since last promotion affect attrition?
- Which combination of factors (age group, department, job role, overtime) leads to the highest attrition?
- Do job satisfaction, work-life balance, salary hike and experience differ between employees who stay and who leave?

## Dashboard Features
- **Overview page:** KPI cards (Total Employees, Attrition Count, Attrition Rate, Avg Monthly Income), attrition donut chart, attrition rate by department, job role, salary slab and age group
- **Factors page:** Overtime attrition rate, attrition by overtime, tenure band, business travel and promotion band, average years at company and years since promotion
- **Analysis page:** decomposition tree (drill down from attrition to age group, department, job role and overtime), age group by department matrix, distance band by marital status matrix, highest attrition age group and department
- **Insights page:** average income by experience band for leavers vs. stayers, attrition by job satisfaction and work-life balance, average salary hike by job role, average job satisfaction, work-life balance, salary hike and performance rating
- **Slicers (filters):** Gender, Age Group, Department, Job Role
- **Navigation buttons** to move between pages
- 2560 x 1440 canvas with a navy and red theme

## Data
- **Records:** 1,480 employee records with 37 columns (age, department, job role, income, overtime, satisfaction scores, years at company, attrition and more)
- **Employee ID:** coded IDs only, there are no employee names in the data
- **Attrition:** 241 of 1,480 records are marked as "Yes"
- **Data cleaning done in the dashboard:** business travel labels were inconsistent (for example `Travel_Rarely` and `TravelRarely`), so a cleaned business travel column was created. Age groups, tenure bands, promotion bands, distance bands and experience bands were created for analysis.

## Tools Used
Power BI Desktop, DAX, Power Query, Excel

## Data Model
A single table (`HR`) with calculated measures such as Total Employees, Attrition Count, Attrition Rate, Overtime Attrition Rate, Avg Monthly Income, Avg Years at Company, Avg Years Since Promotion, Avg Job Satisfaction, Avg Work Life Balance, Avg Salary Hike and Avg Performance Rating.

## Key Insights
- **Overall attrition is 16.3%:** 241 of 1,480 employee records are marked as attrition.
- **Overtime is the biggest factor:** employees who work overtime leave at 31.2%, compared to 10.4% for those who do not.
- **Young employees leave the most:** the 18-25 age group has 36.6% attrition, while the 36-45 group has the lowest at 9.1%.
- **Sales roles are at risk:** Sales Representatives have 40.5% attrition (34 of 84), and the Sales department is at 25.2%. Human Resources is at 26.8% but it is a small team (41 records). Operations has the lowest rate at 8.3%.
- **Frequent travel increases attrition:** frequent travelers leave at 25.8% compared to 7.9% for employees who never travel.
- **Single employees leave more:** 21.7% attrition for single vs. 11.5% for married employees.
- **Low satisfaction and poor work-life balance matter:** employees with the lowest work-life balance rating leave at 30.9%, and those with job satisfaction 1 leave at 23.1% compared to 11.2% at the highest rating.
- **Leavers have shorter tenure:** employees who left stayed 5.1 years on average, compared to 7.4 years for those who stayed.
- **Pay alone does not explain attrition:** average monthly income (about 50,300 vs. 49,400) and salary hike (about 15% for both) are almost the same for leavers and stayers.

## Files
- `Dashboard/HR_Dashboard.pbix`: the Power BI file (open with the free Power BI Desktop app)
- `Data/HR_Analytics_Data.xlsx`: the dataset used in the dashboard

## Repository Structure
```
HR-Attrition-Analysis-PowerBI/
├── README.md
├── Dashboard/
│   └── HR_Dashboard.pbix
├── Data/
│   └── HR_Analytics_Data.xlsx
└── Images/
    ├── Overview.png
    ├── Factors.png
    ├── Analysis.png
    └── Insights.png
```

## Author
Mukesh Kumar | Aspiring Data Analyst | [LinkedIn](https://www.linkedin.com/in/mukesh-kumar-a56023362) | [GitHub](https://github.com/mukeshkumar056)
