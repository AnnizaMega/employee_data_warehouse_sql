# 📁 Employee Data Warehouse and Data Mart

![Postgres](https://img.shields.io/badge/Postgres-SQL-blue)
![ETL](https://img.shields.io/badge/ETL-Analysis-brightgreen)
![Business-Intelligence](https://img.shields.io/badge/Business-Intelligence-orange)

##  Table of Contents
- [Introduction](#introduction)
- [Business Background](#business-background)
- [Tech Stack and Tools](#tech-stack-and-tools)
- [Objectives and Requirements](#objectives-and-requirements)
- [ERD and Schema](#erd-and-schema)
- [Facts and Dimensions](#facts-and-dimensions)
- [Data Mart Analysis and Queries](#data-mart-analysis-and-queries)
- [Recommendations](#Recommendations)

---

##  Introduction

This project focuses on designing and developing a **Employee Data Warehouse and Data Mart**.  
Using **Postgres** and **ETL techniques**, we transformed raw data into actionable information for analyzing **Employee Performance**.

---

##  Business Background

This data warehouse aims to help companies:
- Monitor and evaluate the performance of their employees.
- Provide actionable insight to HR and department heads.
- Support informed decisions for promotions, training, and incentives.

---

##  Tech Stack and Tools

- **Postgres:** Database for designing and executing the data warehouse.
- **ETL:** Processes to extract, transform, and load raw data into a unified schema.
- **DrawSQL:** ERD design tool.
- **Canva:** Visual representation and presentations.

---

##  Objectives and Requirements

✅ **Primary Goal:**  
Design a **snowflake schema** for a **Employee Data Warehouse**.

✅ **Requirements:**  
➥ Clearly illustrate relationships in the ERD.  
➥ Provide explanations for each table.  
➥ Develop 3 Data Marts to perform specialized analysis (bad, good, and excellent performers).

---

##  ERD and Schema

➥ The schema comprises:
- **1 Fact table:**  
  - **Employee Performance (performance_id, employee_id, performance_score, performance_date)**
  
- **3 Dimension tables:**  
  - **Employee (employee_id, first_name, last_name, birthdate, hiredate, department_id, education_id)**  
  - **Department (department_id, department_name)**  
  - **Education (education_id, education_level)**  

➥ The **Employee** table references **Education** and **Department**.

---

##  Facts and Dimensions

✅ **Dimension:**  
Provides context — department, education, and employees.

✅ **Fact:**  
Captures measurable events — performance scores for each employee.

---

##  Data Mart Analysis and Queries

➥ **Bad Performers:**  
```sql
SELECT * FROM fact_employee_performance WHERE performance_score < 75;
➥ **Good Performers:**
```sql
SELECT * FROM fact_employee_performance WHERE performance_score BETWEEN 75 AND 81;
➥ **Excellent Performers:**
```sql
SELECT * FROM fact_employee_performance WHERE performance_score > 81;

---

## **Recommendations**
✅ Implement Performance Improvement Plans (PIPs) for poor performers.
✅ Provide Training and Development Sessions to help employees upskill.
✅ Establish Regular Performance Review Sessions to track progress.
✅ Develop a Recognition and Reward System to motivate employees who perform well.

 If you'd like more details or a walkthrough, please feel free to contact me.
