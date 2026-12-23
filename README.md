<div align="center">

# 👥 Workforce Overview & HR Analytics Dashboard

### Power BI Main Project

**Workforce Analytics · Attrition & Retention · Compensation · Performance · Executive Insights**

Created by **✨ Krisha Kukadiya ✨**

![Power BI](https://img.shields.io/badge/Power_BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![Dashboard](https://img.shields.io/badge/Dashboard-5_Pages-5B0EA6?style=for-the-badge)
![Analysis](https://img.shields.io/badge/Analysis-HR_Analytics_%7C_KPIs_%7C_Interactive-7C3AED?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Completed-16A34A?style=flat-square)
![Made in](https://img.shields.io/badge/Made_in-India-F97316?style=flat-square)
![Author](https://img.shields.io/badge/Author-Krisha_Kukadiya-0F172A?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-EAB308?style=flat-square)

*📊 Turning workforce data into clear insights about people, performance, retention, and compensation.*


https://drive.google.com/file/d/1IjlP-oxNAsf59xryNH7BsqoHQ-8G86tV/view?usp=drive_link

</div>

---

## 📌 Project Snapshot

| 👥 | 📄 | 💰 | 📈 | 🧭 |
|:-:|:-:|:-:|:-:|:-:|
| **50,000** | **5** | **₹31.4 LPA** | **0.44%** | **5** |
| Employees covered* | Report pages | Average salary | Gender pay gap* | Main analysis areas |

<sub>*Values are displayed in the supplied Power BI report. The report includes several page-level filters and calculated measures, so figures can change with selections.</sub>

## ⚡ At a Glance

| Area | Dashboard highlights |
|---|---|
| Workforce | Total employees, active employees, average tenure, gender ratio, employee distribution |
| Attrition & Retention | Attrition rate, retention rate, attrition count, exit tenure, age group, department and location analysis |
| Compensation | Average and median salary, salary bands, salary by department and gender, bonus and variable pay |
| Performance & Promotion | Performance ratings, high performers, promotion trend, promotion rate and training completion |
| Executive Summary | Combined view of workforce size, attrition, salary, promotion, high performers and workforce cost |

---

## 📚 Table of Contents

1. [Overview](#-overview)
2. [Problem Statement](#-problem-statement)
3. [Key Features](#-key-features)
4. [Project Structure](#-project-structure)
5. [Dashboard Pages](#-dashboard-pages)
6. [Data Model](#-data-model)
7. [Technology Stack](#-technology-stack)
8. [Key Insights](#-key-insights)
9. [Project Workflow](#-project-workflow)
10. [Advantages](#-advantages)
11. [How to Open the Project](#-how-to-open-the-project)
12. [Future Scope](#-future-scope)
13. [License](#-license)
14. [Author](#-author)
15. [Acknowledgements](#-acknowledgements)

---

## 🔍 Overview

**Workforce Overview & HR Analytics Dashboard** is a multi-page **Microsoft Power BI** project built to explore workforce information and HR performance. The report is designed around an Accenture India workforce scenario and brings employee, department, location, attrition, compensation, performance, promotion and training information into one interactive report.

The supplied `.pbix` file contains **five report pages**:

- Workforce Overview
- Attrition & Retention
- Compensation Analytics
- Performance & Promotion
- Executive Summary

The dashboard uses KPI cards, charts, maps, tables, slicers, drill-down views and page navigation to help users explore HR data from an overall business view to more detailed analysis.

## 🎯 Problem Statement

Organizations need a clear way to understand their workforce and identify patterns in employee retention, compensation, performance and career growth.

**Objective:** Build an interactive Power BI report that organizes HR data into meaningful KPIs and visual reports, allowing users to analyze workforce distribution, attrition, salary, performance, promotions and training.

## ✨ Key Features

| Feature | Description |
|---|---|
| 📑 Five Report Pages | Separate pages for workforce, attrition, compensation, performance and executive summary |
| 🔢 KPI Cards | Employee count, active employees, attrition, retention, salary, tenure and other HR measures |
| 🎚️ Interactive Slicers | Filters such as department, business unit, job level, fiscal year and fiscal quarter |
| 📊 HR Visualizations | Bar charts, column charts, line charts, donut charts, treemaps, funnel, scatter plots and tables |
| 🌍 Location Analysis | Map visuals for workforce and attrition by location |
| 🔎 Drill-Down Analysis | Time-based and hierarchy-based exploration in selected visuals |
| 🧭 Page Navigation | Navigation buttons connect all five report pages |
| 🧹 Clear Filters | Clear-filter controls are included in the report |
| 🎨 Custom Theme | Purple-themed design with consistent report styling |

## 🗂️ Project Structure

```text
Workforce-Overview-Dashboard/
│
├── wrokforce overview dashboard.pbix
│   └── Main Power BI report
│
├── README.md
│   └── Project documentation
│
└── Dashboard Preview
    └── Add dashboard screenshots here (optional)
```

## 📊 Dashboard Pages

### 1. Workforce Overview

Provides a high-level view of the workforce.

**Includes:**
- Total employees and active employees
- Average tenure
- Attrition rate
- Gender ratio and workforce composition
- Employee distribution by department and business unit
- Hiring trend over time
- Workforce distribution by location
- Department and time-based filters

### 2. Attrition & Retention

Focuses on employee exits and retention patterns.

**Includes:**
- Attrition rate and retention rate
- Total attritions
- Average exit tenure
- Attrition trend by year, quarter and month
- Attrition by age group and gender
- Attrition by department and location
- High-risk employee segment analysis
- Department and fiscal-year filters

### 3. Compensation Analytics

Explores salary and compensation patterns.

**Includes:**
- Average salary in LPA
- Median, minimum and maximum salary
- Salary distribution by department
- Salary bands
- Salary by gender
- Salary versus experience analysis
- Bonus and variable-pay information
- Compensation details by department and job level

### 4. Performance & Promotion

Shows employee performance, promotion and training information.

**Includes:**
- Average performance rating
- Employees reviewed
- High performers
- Promotion rate and promoted employee count
- Promotion trend
- Promotions by department
- Training records and training completion
- Performance rating distribution
- Department and job-level filters

### 5. Executive Summary

Combines key HR indicators into one management-level view.

**Includes:**
- Total workforce
- Attrition rate
- Average salary
- Promotion rate
- High performers
- Workforce cost
- Candidate funnel
- Salary and attrition comparison
- High-level location and workforce insights

## 🧩 Data Model

The Power BI model contains multiple dimension and fact tables to organize the HR data.

### Dimension Tables

| Table | Purpose |
|---|---|
| `DimDate` | Date, fiscal year, quarter and month analysis |
| `DimDepartment` | Department and business unit information |
| `DimEmployee` | Employee attributes such as gender |
| `DimJobLevel` | Job-level information |
| `DimLocation` | City and location information |
| `DimEmployeeExtra` | Additional employee attributes |
| `DimTeam` | Team-related information |

### Fact Tables

| Table | Purpose |
|---|---|
| `FactWorkforce` | Workforce and employee information |
| `FactAttrition` | Employee attrition information |
| `FactCompensation` | Salary, bonus and variable-pay information |
| `FactPerformance` | Employee performance information |
| `FactRecruitment` | Recruitment information |
| `FactTraining` | Training information |
| `FactPromotion` | Employee promotion information |
| `ScatterData` | Data used for salary and experience scatter analysis |

### Measures and Calculations

The report uses Power BI measures and calculations for HR indicators such as:

- Total Employees
- Active Employees
- Attrition Count
- Attrition Rate %
- Average Salary (LPA)
- Average Tenure
- Gender Ratio
- New Hires
- Promoted Employees
- Promotion Rate
- High Performers
- Training Completion

The report also includes formatted KPI values and prior-year comparison measures for selected indicators.

## 🛠️ Technology Stack

| Tool / Technology | Purpose |
|---|---|
| **Microsoft Power BI Desktop** | Creating the interactive dashboard and report |
| **Power Query** | Data import and preparation |
| **DAX (Data Analysis Expressions)** | Measures, KPIs and calculations |
| **Data Modeling** | Organizing dimension and fact tables |
| **Power BI Visuals** | KPI cards, charts, maps, tables, slicers and funnel |
| **Custom Theme** | Purple-themed dashboard design |

## 💡 Key Insights

The following are insights explicitly displayed in the supplied dashboard:

- 👥 The compensation page reports an average salary of **₹31.4 LPA across 50,000 employees**.
- 💰 The dashboard highlights **Kolkata** as having the highest average salary at **₹31.9 LPA**.
- 🏢 The compensation page also identifies **Strategy** as a department with the highest average salary at **₹31.9 LPA**.
- ⚖️ The dashboard displays a **0.44% gender pay gap** (Male vs Female).
- 🌍 The workforce and attrition pages provide location-level comparisons, including city-wise employee and attrition information.
- 📈 Hiring, attrition and promotion trends can be explored across available fiscal-year, quarter and month views.

<sub>Note: Dashboard values are taken from visible report labels and may respond to filters. No additional totals or conclusions have been assumed.</sub>

## 🔄 Project Workflow

```mermaid
flowchart TD
    A[HR Workforce Data] --> B[Power Query: Data Preparation]
    B --> C[Dimension and Fact Tables]
    C --> D[Data Model]
    D --> E[DAX Measures and KPIs]
    E --> F[Workforce Overview]
    E --> G[Attrition and Retention]
    E --> H[Compensation Analytics]
    E --> I[Performance and Promotion]
    F --> J[Executive Summary]
    G --> J
    H --> J
    I --> J
    J --> K[Interactive HR Insights]
```

## 🚀 Advantages

| Advantage | Description |
|---|---|
| **Complete HR View** | Brings multiple HR analysis areas into one report |
| **Interactive Analysis** | Slicers help users explore selected departments, periods and job levels |
| **Better Decision Support** | Makes workforce patterns easier to understand |
| **Multiple Perspectives** | Covers retention, compensation, performance, promotion and recruitment |
| **Visual Reporting** | Presents information through clear charts, KPI cards, maps and tables |
| **Drill-Down Ready** | Selected visuals support deeper exploration |
| **Reusable Measures** | DAX measures support consistent KPI calculations |
| **Expandable** | Additional HR metrics and report pages can be added later |

## ▶️ How to Open the Project

1. Download or copy the `.pbix` Power BI project file.
2. Install **Microsoft Power BI Desktop** on your computer.
3. Open Power BI Desktop.
4. Select **File → Open report**.
5. Choose `wrokforce overview dashboard.pbix`.
6. Wait for the report to load.
7. Use the page navigation buttons and slicers to explore the dashboard.

> **Note:** If Power BI displays a data-source or refresh warning on another computer, check the original data-source settings. The report file may open while refresh still depends on access to its source data.

## 🌱 Future Scope

- Add more detailed employee engagement analysis.
- Include additional recruitment funnel KPIs.
- Add more year-over-year comparisons.
- Improve tooltip pages for detailed KPI explanations.
- Add further drill-through pages for department-level analysis.
- Connect the report to a regularly updated HR data source.

## 📜 License

This project is shared for educational and portfolio purposes. If you choose to reuse or modify it, please provide appropriate credit to the original author.

A formal open-source license has not been verified from the supplied Power BI file. Add an MIT License only if you intend to release the project under those terms.

## 👩‍💻 Author

**Krisha Kukadiya**  
BCA Student · Data Analytics & Power BI Learner · India

**Skills demonstrated:** Power BI · Power Query · DAX · Data Modeling · KPI Development · Data Visualization · HR Analytics

## 🙏 Acknowledgements

- **Microsoft Power BI** — Dashboard development and reporting platform.
- **Microsoft Learn** — Power BI and DAX learning resources.
- **Power Query** — Data preparation and transformation.
- **DAX Guide** — DAX function reference.
- **HR analytics learning resources** — Concepts related to workforce, attrition, compensation and performance analysis.

---

<div align="center">

## ⭐ Thank You for Visiting! ⭐

*Thank you for taking the time to explore my Workforce Overview & HR Analytics Dashboard.*

**Made with ❤️ by Krisha Kukadiya**

*If you find this project useful, feel free to ⭐ the repository!*

</div>
