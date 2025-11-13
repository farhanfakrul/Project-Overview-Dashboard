# 🏢 Departmental Project Overview Dashboard

## 📊 Overview
A Power BI dashboard designed to help management identify which departments or projects are **over budget or underperforming**.  
This project combines data from multiple sources (employees, departments, and projects) to monitor financial performance and project health effectively.

## 🎯 Objectives
- Detect departments and projects **at financial risk** (over budget or underperforming).  
- Evaluate if each department’s **2-year budget** can sustain its expenses.  
- Organize and clean data from multiple CSV files for reporting and analysis.  
- Create an **interactive Power BI dashboard** for workforce and financial insights.

## 🧠 Key Insights
- Identifies high-risk departments where expenses exceed allocated budgets.  
- Reveals project performance and capital efficiency using calculated DAX measures.  
- Enables managers to make **data-driven budgeting decisions** for upcoming cycles.

## 🛠 Tools Used
- **SQL Server** – Querying and joining multiple datasets.  
- **Power BI** – Data cleaning (Power Query), DAX calculations, and visualization.  
- **Excel / CSV** – Source data preparation.  

## 🧩 Data Sources
- `employees.csv`  
- `departments.csv`  
- `projects.csv`  
- `project_assignments.csv`  
- `completed_projects.csv`  
- `upcoming_projects.csv`  
- `head_shots.csv`

## 🧮 SQL Query Example
```sql
WITH project_status AS  
(
  SELECT project_id, project_name, project_budget, 'Upcoming' AS status FROM upcoming_projects
  UNION ALL
  SELECT project_id, project_name, project_budget, 'Completed' AS status FROM completed_projects
)
SELECT 
  e.employee_id, e.first_name, e.last_name, e.job_title, e.salary,
  d.Department_Name,
  pa.project_id,
  ps.project_name, ps.status
FROM employees e
JOIN departments d ON e.department_id = d.Department_ID
JOIN project_assignments pa ON pa.employee_id = e.employee_id
JOIN project_status ps ON ps.project_id = pa.project_id;
