# HR Analytics

HR Analytics is a human resources data project that uses a CSV employee dataset, MySQL queries, and a Power BI dashboard to explore workforce demographics, employment trends, departmental distribution, location patterns, and employee turnover.

## Project Files

| File | Description |
| --- | --- |
| `Human Resources.csv` | Source employee dataset containing demographic, employment, department, job title, location, and termination information. |
| `HR Data Cleaning.sql` | MySQL script for importing and cleaning the source data, standardizing date fields, correcting data types, and adding an age column. |
| `HR Final Quearies.sql` | SQL analysis queries for workforce demographics and employment metrics. |
| `HRdashboardfinal.pbix` | Power BI dashboard containing the final HR analytics visualizations. |

## Key Analysis Areas

The project answers questions such as:

- What is the gender and race/ethnicity breakdown of employees?
- What is the age distribution of the workforce?
- How many employees work remotely versus at headquarters?
- What is the average employment length of terminated employees?
- How does gender vary across departments and job titles?
- What is the distribution of job titles?
- Which departments have the highest termination rates?
- How are employees distributed across states?
- How has the employee count changed based on hiring and termination dates?
- What is the average tenure for each department?

## Tools and Technologies

- **MySQL** for data loading, cleaning, and analysis
- **SQL** for demographic and workforce queries
- **Microsoft Power BI** for interactive data visualization
- **CSV** for the source employee dataset

## Getting Started

### 1. Import the Dataset

Create a MySQL database/schema named `new_schema` and import `Human Resources.csv` into a table named `human_resource`.

```sql
CREATE DATABASE new_schema;
USE new_schema;
```

### 2. Run the Cleaning Script

Open `HR Data Cleaning.sql` in MySQL Workbench or another MySQL client and execute the script. It:

- Selects the employee table
- Renames the employee ID column
- Converts birth dates and hire dates into MySQL `DATE` values
- Cleans and converts termination dates
- Adds an age column
- Checks the minimum and maximum employee ages

### 3. Run the Analysis Queries

Open `HR Final Quearies.sql` and execute the queries against the cleaned `human_resource` table.

### 4. Explore the Dashboard

Download `HRdashboardfinal.pbix` and open it in Microsoft Power BI Desktop. Refresh or reconnect the data source if prompted.

## Data Notes

- The cleaning script assumes the source table is stored in a schema named `new_schema`.
- The source CSV has already been designed to work with the `human_resource` table structure.
- Some fields may contain different date formats; the cleaning script standardizes the major date fields.
- Termination dates are used to identify current versus terminated employees in the analysis.

## Example SQL Metrics

```sql
-- Employee count by gender
SELECT gender, COUNT(*) AS count
FROM human_resource
GROUP BY gender;

-- Headquarters versus remote employees
SELECT location, COUNT(*) AS count
FROM human_resource
GROUP BY location;

-- Termination rate by department
SELECT department,
       COUNT(*) AS total_count,
       SUM(CASE WHEN termdate <= CURDATE() THEN 1 ELSE 0 END) AS terminated_count
FROM human_resource
GROUP BY department
ORDER BY terminated_count / total_count DESC;
```

## Repository Structure

```text
HR-ANALYTICS/
├── Human Resources.csv
├── HR Data Cleaning.sql
├── HR Final Quearies.sql
├── HRdashboardfinal.pbix
└── README.md
```

## Author

[Ameeghai](https://github.com/Ameeghai)
