# HR-Employee-Attrition-Analysis
Advanced HR Analytics Dashboard using Power BI and Python.
# HR Employee Attrition Analysis Dashboard

## Project Overview
This project focuses on analyzing employee attrition using the IBM HR Analytics Employee Attrition dataset. The objective is to identify employee turnover patterns and understand the factors associated with attrition.

## Tools & Technologies
- Power BI
- Python
- Pandas
- Jupyter Notebook
- Microsoft Excel / CSV

## Project Features
- Total Employees KPI
- Attrition Count
- Attrition Rate
- Average Employee Age
- Average Monthly Income
- Department-wise Attrition Analysis
- Gender-wise Attrition Analysis
- Overtime-based Attrition Analysis
- Interactive slicers for Department, Gender and Job Role

## Dataset Information
- Total Records: 1,470
- Original Columns: 35
- Cleaned Columns: 32
- Attrition Cases: 237

## Data Preprocessing
- Checked missing values
- Checked duplicate records
- Identified constant columns
- Removed EmployeeCount, Over18 and StandardHours
- Exported the cleaned dataset

## Key Findings
- Total employees: 1,470
- Employees who left: 237
- Overall attrition rate: 16.12%
- Average employee age: 39.62 years
- Average monthly income: approximately 6.50K

## Repository Structure
```text
HR-Employee-Attrition-Analysis/
├── Data_Preprocessing/
│   └── data_cleaning.ipynb
├── Dataset/
│   ├── HR_Analytics_Cleaned.csv
│   └── WA_Fn-UseC_-HR-Employee-Attrition.csv
├── HR Employee Attrition Analysis.pbix
└── README.md
```
![HR Dashboard](HR_Dashboard.png)

## Objective
To transform raw HR data into meaningful insights through data cleaning, analysis and interactive visualization.

---
**Project developed as part of the ShadowFox Internship.**
