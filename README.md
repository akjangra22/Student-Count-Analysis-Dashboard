# Student-Depression-Analysis-Dashboard

# 📊 Student Depression Analysis — SQL & Tableau

## 📌 Project Overview

This project analyzes student data using **SQL** for data querying and analysis and **Tableau** for data visualization.

The objective of this project is to understand the distribution of students across different factors such as **sleep duration, study hours, study satisfaction, academic pressure, and financial stress**.

The SQL queries were used to extract and prepare the required data, which was then visualized in Tableau through an interactive dashboard.

---

## 🎯 Objectives

* Analyze student counts across different categories.
* Understand the relationship between study habits and student distribution.
* Analyze study satisfaction levels.
* Examine academic pressure among students.
* Analyze financial stress levels.
* Create clear and interactive visualizations using Tableau.

---

## 🛠️ Tools & Technologies

* **SQL Server** — Data querying and analysis
* **SQL** — Data extraction, aggregation, and preparation
* **Tableau** — Data visualization and dashboard creation
* **CSV** — Data transfer between SQL and Tableau
* **GitHub** — Project documentation and portfolio

---

## 📊 Dashboard

The Tableau dashboard provides an overview of student counts across several dimensions:

### 1. Sleep Duration

Shows the number of students based on their sleep duration:

* 5–6 hours
* 7–8 hours
* Less than 5 hours
* More than 8 hours

### 2. Study Hours

Visualizes the number of students across different study-hour levels.

### 3. Study Satisfaction

Shows student counts across different study satisfaction levels.

### 4. Academic Pressure

Displays the distribution of students across different academic pressure levels.

### 5. Financial Stress

Shows the number of students experiencing different levels of financial stress.

---

## 🔍 Key Analysis Areas

The dashboard focuses on the following fields:

| Category           | Analysis                            |
| ------------------ | ----------------------------------- |
| Sleep Duration     | Student count by sleeping hours     |
| Study Hours        | Student count by study hours        |
| Study Satisfaction | Distribution of satisfaction levels |
| Academic Pressure  | Distribution of academic pressure   |
| Financial Stress   | Distribution of financial stress    |

---

## 🧮 SQL Analysis

SQL was used to extract and aggregate the required information from the student dataset.

Example:

```sql
SELECT
    Sleep_Duration,
    COUNT(*) AS Student_Count
FROM Student
GROUP BY Sleep_Duration
ORDER BY Student_Count DESC;
```

Similar SQL queries were used to calculate student counts for study hours, study satisfaction, academic pressure, and financial stress.

---

## 📈 Tableau Dashboard

The processed data was imported into Tableau and used to create multiple visualizations.

The dashboard combines these visualizations into a single view to make the analysis easier to understand.

### Dashboard Components

* Sleep Duration vs Student Count
* Study Hours vs Student Count
* Study Satisfaction vs Student Count
* Academic Pressure vs Student Count
* Financial Stress vs Student Count

---

## 🔄 Project Workflow

```text
Raw Student Data
       ↓
    SQL Server
       ↓
SQL Queries & Aggregation
       ↓
      Tableau
       ↓
Dashboard Creation
       ↓
Student Count Analysis
```

---

## 💡 Insights

The dashboard can be used to identify:

* Which sleep-duration category contains the most students.
* How student counts vary with study hours.
* Which study satisfaction levels are most common.
* The distribution of academic pressure among students.
* The distribution of financial stress among students.

These insights can help provide a better understanding of different factors affecting students' academic experience and well-being.

---

## 📁 Project Structure

```text
├── sql/
│   ├── 01_staging_load.sql
│   ├── 02_data_cleaning.sql
│   └── 03_analysis_queries.sql
├── dashboard/
│   └── student_count_analysis.twbx
├── images/
│   └── student_count_analysis.png
└── README.md
```
🔗 Live Dashboard

[View on Tableau Public](https://public.tableau.com/app/profile/ashwani.kumar7683/viz/StudentCountAnalysisDashboard_17871281718520/StudentCountAnalysis?publish=yes)
---
## Image
<img width="1828" height="770" alt="Student Count Analysis" src="https://github.com/user-attachments/assets/234ec1cf-ad5f-4c1d-80d3-4eb78a7483e6" />

---

## 🚀 Skills Demonstrated

* SQL querying
* `SELECT` statements
* `GROUP BY`
* Aggregate functions
* `COUNT()`
* Data extraction
* Data preparation
* CSV data handling
* Tableau visualization
* Dashboard design
* Data analysis
* Data storytelling

---

## 📌 Conclusion

This project demonstrates an end-to-end data analysis workflow, starting from **SQL-based data extraction and aggregation** and ending with an interactive **Tableau dashboard**.

The project helped analyze multiple student-related factors and present the results in an easy-to-understand visual format.

---

## 👤 Author

**Ashwani Kumar**

Aspiring Data Analyst

**Skills:** SQL | Excel | Power BI | Tableau | Python | Data Analysis
