
# Employee Attendance & Payroll Analysis Using Excel

## Project Overview

This project focuses on analyzing employee attendance, working hours, absenteeism, overtime, late arrivals, and payroll expenses using Microsoft Excel.

The project demonstrates an end-to-end data analytics workflow, including data cleaning, data transformation, data merging, advanced Excel calculations, data validation, and interactive dashboard development.

## Project Objectives

- Analyze employee attendance performance.
- Identify employees with frequent absences.
- Calculate employee working hours and overtime.
- Monitor department-wise attendance performance.
- Analyze late arrivals.
- Calculate attendance-based salary deductions.
- Generate monthly payroll summaries.
- Develop interactive dashboards for HR and payroll analysis.

## Tools and Technologies

- Microsoft Excel
- Power Query
- Excel Formulas and Functions
- Pivot Tables
- Pivot Charts
- Slicers
- Conditional Formatting
- Data Validation

## Dataset Overview

The project uses four related synthetic datasets representing a fictional organization.

| Dataset | Records |
|---|---:|
| Employees | 200 |
| Attendance (Raw) | 49,685 |
| Attendance (Cleaned) | 49,600 |
| Shifts | 3 |
| Calendar | 365 |
| Monthly Payroll Summary | 2,400 |

- Analysis Period: January – December 2025
- Total Departments: 8
- Total Working Days: 248
- Currency: Indian Rupees (INR)
- Dataset Type: Synthetic Data

## Business Requirements

1. Calculate employee attendance percentages.
2. Identify employees with frequent absences.
3. Calculate employee overtime hours.
4. Analyze department-wise attendance.
5. Identify employees with late arrivals.
6. Calculate salary deductions based on attendance rules.
7. Generate monthly payroll summaries.

All seven business requirements were completed.

## Project Workflow

### 1. Data Cleaning

- Imported datasets using Power Query.
- Removed duplicate attendance records.
- Standardized text formatting and department names.
- Corrected data types.
- Validated employee IDs and attendance timings.
- Identified and flagged invalid punch records.

### 2. Data Transformation and Merging

- Merged employee and attendance datasets.
- Integrated shift information using Shift_ID.
- Integrated calendar information using Date.
- Created a consolidated Master_Data table.

### 3. Feature Engineering

Created calculated columns for:

- Working Hours
- Standard Hours
- Overtime Hours
- Late Minutes
- Late Arrival Status
- Attendance Days
- Absent Days
- Paid Leave Days
- Deduction Days

### 4. Excel Calculations

Used Excel functions to perform employee-level, department-level, and monthly payroll analysis.

Functions used:

- XLOOKUP
- INDEX
- UNIQUE
- SORT
- IF
- IFERROR
- COUNTIF
- COUNTIFS
- SUMIF
- SUMIFS
- AVERAGE
- RANK.EQ
- ROUND
- DATE
- MONTH
- MOD

### 5. Payroll Calculation

Calculated the following payroll components:

- Monthly Salary
- Daily Salary
- Deduction Days
- Salary Deduction
- Hourly Rate
- Overtime Pay
- Gross Salary
- Net Salary

### 6. Data Validation

Performed validation checks to ensure calculation accuracy and data consistency.

| Validation | Result |
|---|---|
| Payroll Records | Passed |
| Scheduled Days | Passed |
| Absent Days | Passed |
| Unpaid Leave Days | Passed |
| Half Days | Passed |
| Deduction Days | Passed |
| Standard Hours | Passed |
| Payroll Reconciliation | Passed |

All eight validation checks passed.

## HR Attendance Dashboard

The dashboard provides interactive insights into employee attendance, absenteeism, late arrivals, and overtime performance.

![HR Attendance Dashboard](Dashboards/Attendance_Dashboard.png)

### Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Employees | 200 |
| Attendance Rate | 91.74% |
| Total Absent Days | 1,470 |
| Average Working Hours | 8.13 |
| Total Overtime Hours | 13,192.56 |

### Key Findings

- The overall attendance rate was 91.74%, below the assumed attendance target of 95%.
- August recorded the highest attendance rate of 93.11%.
- February recorded the lowest attendance rate of 90.24%.
- Marketing achieved the highest department attendance rate of 93.06%.
- IT recorded the lowest department attendance rate of 90.96%.
- December recorded the highest number of absent days, with 156 absences.
- A total of 5,392 late arrivals were recorded.
- Operations recorded the highest overtime hours and late arrivals.
- Average working hours per valid attendance day were 8.13 hours.

### Dashboard Filters

- Month
- Department
- Shift

## Payroll Analysis Dashboard

The dashboard provides interactive insights into monthly payroll expenses, salary deductions, overtime payments, and department-wise salary distribution.

![Payroll Analysis Dashboard](Dashboards/Payroll_Dashboard.png)

### Key Performance Indicators

| KPI | Value |
|---|---:|
| Total Gross Salary | ₹10,42,13,642.74 |
| Total Net Salary | ₹10,05,67,825.26 |
| Total Salary Deductions | ₹36,45,817.48 |
| Total Overtime Pay | ₹50,45,642.74 |
| Average Monthly Net Salary | ₹41,903.26 |

### Key Findings

- Total annual gross payroll exceeded ₹10.42 crore.
- Total annual net payroll was approximately ₹10.06 crore.
- Attendance-based salary deductions amounted to approximately ₹36.46 lakh.
- Total overtime payments amounted to approximately ₹50.46 lakh.
- August recorded the highest monthly net payroll.
- December recorded the lowest monthly net payroll.
- Operations recorded the highest gross payroll expenses, salary deductions, and overtime payments.

### Dashboard Filters

- Month
- Department

## Business Recommendations

- Monitor attendance performance against the defined benchmark.
- Investigate recurring employee absences and late arrivals.
- Review workload distribution in departments with high overtime hours.
- Improve employee scheduling and workforce planning.
- Monitor payroll deductions and overtime expenses regularly.
- Use interactive dashboards to support informed HR and payroll decisions.

## Project Structure

```text
Employee_Attendance_Payroll_Analysis/
│
├── Datasets/
│   ├── Employees.csv
│   ├── Attendance.csv
│   ├── Shifts.csv
│   └── Calendar.csv
│
├── Dashboards/
│   ├── Attendance_Dashboard.png
│   └── Payroll_Dashboard.png
│
├── Employee_Attendance_Payroll_Analysis.xlsx
└── README.md
```

## How to Use

1. Download or clone this repository.
2. Open Employee_Attendance_Payroll_Analysis.xlsx using Microsoft Excel.
3. Navigate to the Attendance Dashboard or Payroll Analysis Dashboard.
4. Use slicers to explore the data.
5. Review the detailed analysis, payroll summary, and key findings.
6. Unhide supporting worksheets if required.

To refresh the Power Query datasets on another computer, update the CSV source paths using Data Source Settings and select Refresh All.

## Project Limitations

- The datasets are synthetic and do not represent actual employees or organizations.
- Payroll calculations follow fictional company policies.
- Net salary represents attendance-adjusted salary and excludes statutory deductions such as PF, ESI, and income tax.
- Invalid attendance timings are flagged and excluded from working-hour and overtime calculations.
- Static attendance findings may require updating when the source data changes.

## Skills Demonstrated

- Data Cleaning and Transformation
- Data Integration
- Advanced Excel Formulas
- Feature Engineering
- HR Analytics
- Payroll Analysis
- Data Validation and Reconciliation
- Pivot Table Analysis
- Interactive Dashboard Development
- Business Intelligence and Reporting

## Conclusion

This project demonstrates the use of Microsoft Excel as an end-to-end data analytics tool for employee attendance and payroll management.

By combining Power Query, advanced Excel functions, Pivot Tables, data validation, and interactive dashboards, the project transforms raw employee records into meaningful business insights that support HR decision-making and payroll monitoring.
