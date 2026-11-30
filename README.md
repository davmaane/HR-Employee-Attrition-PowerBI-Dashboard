
# 📊 HR Employee Attrition Analysis (Power BI)

🔗 **[Click Here to Interact with the Live Power BI Dashboard](https://app.powerbi.com/view?r=eyJrIjoiM2NlMWUyMjEtYjA5OC00NmU2LTk2M2QtZWVhNmU5YTIyYWFiIiwidCI6IjkyZWEwNmQyLTUzNGYtNDdhZS05ZjIwLTViMWYxYjdkOTI3NCJ9)**

Dashboard Preview:

<img width="1302" height="716" alt="image" src="https://github.com/user-attachments/assets/1fa20524-1936-4224-9967-2a9419c1d19f" />


## Table of Contents
- [Project Overview](#project-overview)
- [Business Problem & Key Questions](#business-problem--key-questions)
- [Dataset Description](#dataset-description)
- [Tools & Techniques Used](#tools--techniques-used)
- [Data Preparation & Modeling](#data-preparation--modeling)
- [Key DAX Measures](#key-dax-measures)
- [Key Insights & Findings](#key-insights--findings)
- [Recommendations](#recommendations)
  

---

## Project Overview
Attrition is a corporate setup is one of the complex challenges that the people managers and the HRs personnel have to deal with. In this project, I built an interactive **Power BI executive dashboard** analyzing **1,480 employee records** to identify the core drivers of employee attrition across departments, job roles, salary slabs, tenure, and truning HR metrics into actionable retention strategies.

---

## Business Problem & Key Questions
HR leadership needed clear visibility into where employee turnover was concentrated and which groups faced the highest retention risk. This dashboard answers four key question:
1. What is the company's overall attrition count, attrition rate, and baseline employee profile (age, salary, tenure)?
2. How strongly do monthly salary slabs affect employee exit rates?
3. Which departments and specific job roles experience the highest exits and attrition rates?
4. At what tenure milestones and age brackets are employees most likely to leave?

---

## Dataset Description
* **Source:** IBM HR Analytics Employee Attrition & Performance Dataset (Kaggle)
* **Size:** 1,480 rows and 38 columns
---

## Tools & Techniques Used
* **Power BI Desktop & Power BI Service:** Interactive report design, cross-filtering, custom KPI cards, slicers, and cloud publishing.
* **Power Query :** Data type standardization, conditional columns, and column cleanup.
* **DAX (Data Analysis Expressions)** using explicit measures.

---

## Data Preparation & Modeling
Before building visuals, the raw dataset was cleaned and structured in **Power Query**, These are some key steps taken:
* Standardized the 'BusinessTravel' and 'Gender' column
* Inorder to change data types to "whole number", i had to replace all 'none' values with '0' on the following columns ('StockOptionLevel','TotalWorkingYears','TrainingTimesLastYear','WorkLifeBalance','YearsAtCompany','YearsInCurrentRole','YearsSinceLastPromotion' and 'YearsWithCurrManager')
* Built custom conditional column in Power Query to get the 'Attrition Count' by changing the 'yes and no' in 'Attrition' column to '1 and 0'  
* Created a measure to calculate the Attrition rate
* Reviewed the Data Model and validated the one-to-many relationships in Power BI's Model View.

---

## Key DAX Measures
Here are the DAX formulas created:

```dax

// Attrition Count (Employees Who Left)
Attrition Count = 
SUMOF('Attrition Count (Conditional column)')

// Attrition Rate (%)
Attrition Rate = DIVIDE(
    SUM('HR_Data'[Attrition Count]),
    SUM('HR_Data'[EmployeeCount]), 0)

```

---

## Key Insights & Findings

1. Out of **1,480** total employees, **238** left the company—resulting in an overall **Attrition Rate of [16%]** and **1,242** active staff.
3. **Research & Development** department recorded the highest total volume of exits with **133 employees**, and a **14% attrition rate**, while **Sales** department experienced the highest exit risk at **21% attrition rate** with **93 exits**
4. There is **Early & Lower-Income Vulnerability** because exits is heavily concentrated among employees in their **first 1–2 years** with the company and particularly among lower monthly salary earners.
5. Exits is also heavily concentrated in the lowest pay bracket earning **Up to $5K/month** accounted for **163 exits** which is **68.5%** of all company attrition, compared to just **49 exits** in the **$5K–$10K** bracket and **26 combined exits** above **$10K**.

---
## Recommendations
1. Review Compensation for Entry-Level Employees Because **68%** of all turnover comes from employees earning 'under $5K', HR should introduce clear 12-month pay progressions.
2. With more attrition at the first year, HR should strengthen First-Year Onboarding leadership should implement structured mentorships, and early career-path reviews during an employee's first year.
---
