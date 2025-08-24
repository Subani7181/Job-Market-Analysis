# Job Market Analysis
## Overview

This project provides a comprehensive analysis of the job market using a large-scale, synthetically generated dataset. The entire workflow, from data creation to analysis and visualization, is detailed. The primary goal was to leverage Generative AI for dataset creation, use Google BigQuery for powerful SQL-based analysis, and perform in-depth Exploratory Data Analysis (EDA) with Python to uncover key trends and insights in the job market.

---

## Table of Contents
* [Key Features](#key-features)
* [Technology Stack](#technology-stack)
* [Dataset](#dataset)
  * [Creation Process](#creation-process)
  * [Schema](#schema)
* [Analysis and Insights](#analysis-and-insights)
  * [SQL Analysis in BigQuery](#sql-analysis-in-bigquery)
  * [Exploratory Data Analysis (EDA) in Python](#exploratory-data-analysis-eda-in-python)
* [Setup and Usage](#setup-and-usage)
* [Key Insights](#key-insights)

---

## Key Features

* **Dataset Creation with GenAI**: A robust dataset of over 300,000 job postings was synthetically generated using a combination of Perplexity AI (for identifying key data columns) and Gemini AI (for generating the Python code to create the CSV).
* **BigQuery Data Analysis**: The dataset was uploaded to Google BigQuery, where complex SQL queries were executed to clean the data and answer 15 critical business questions about the job market.
* **Exploratory Data Analysis (EDA)**: A comprehensive EDA was conducted in a Python environment (Google Colab) using libraries like Pandas, Matplotlib, and Seaborn. The data was loaded directly from BigQuery for this analysis.

---

## Technology Stack

* **AI & Machine Learning**: Perplexity AI, Gemini AI
* **Cloud & Database**: Google Cloud Platform (GCP), Google BigQuery
* **Programming & Data Analysis**: Python, SQL
* **Python Libraries**: Pandas, Matplotlib, Seaborn, `google-cloud-bigquery`
* **Environment**: Google Colab

---

## Dataset

The dataset contains over 300,000 fictional job postings.

Dataset Link: [Click Here to view Dataset](https://docs.google.com/spreadsheets/d/1sVmmo9SHqkkQXLb6UeSRV_lOiZ6H2qg5P9ZV2G8SaAs/edit?usp=sharing)

### Creation Process

1.  **Column Identification**: I used **Perplexity AI** to identify the most relevant and important columns for a comprehensive job market analysis project.
2.  **Code Generation**: I provided the column names to **Gemini AI** and tasked it with generating a Python script to create a dataset with over 300,000 rows.
3.  **Refinement**: The initial dataset underwent several modifications and clarifications to ensure data quality and relevance before finalization.

### Schema

The dataset includes the following columns:

| Column Name | Data Type | Description |
| :--- | :--- | :--- |
| `job_id` | INTEGER | Unique identifier for each job posting. |
| `job_title` | STRING | The title of the job. |
| `salary` | FLOAT | The salary for the position. |
| `experience_level` | STRING | Required experience level (e.g., Entry, Senior). |
| `employment_type` | STRING | Type of employment (e.g., Full-time, Contract). |
| `job_category` | STRING | The field or category of the job (e.g., Sales, IT). |
| `company_name` | STRING | Name of the hiring company. |
| `company_size` | STRING | Size of the company (e.g., Small, Large). |
| `company_location` | STRING | Location of the company's office. |
| `employee_residence` | STRING | Location where the employee resides. |
| `remote_ratio` | INTEGER | Percentage of work done remotely (0, 50, 100). |
| `required_skills` | STRING | Skills required for the job. |
| `education_required` | STRING | Minimum education level required. |
| `years_experience` | INTEGER | Minimum years of experience required. |
| `posting_date` | DATE | The date the job was posted. |
| `application_deadline` | DATE | The deadline for job applications. |
| `benefits_score` | INTEGER | A score representing the quality of benefits. |
| `total_applicants` | INTEGER | The total number of applicants for the job. |
| `salary_type` | STRING | The frequency of salary payment (e.g., Annually). |

---

## Analysis and Insights

### SQL Analysis in BigQuery

Fifteen key business questions were answered using SQL queries in Google BigQuery.

**1. What is the average salary for each experience level?**
```sql
SELECT 
experience_level,ROUND(AVG(salary)) AS average_salary
FROM
`jobs.jm_data`
WHERE salary_type="Annually"
GROUP BY experience_level
ORDER BY average_salary DESC
;
```
**Answer:** Lead roles earn the highest average salary($179K), followed by Senior ($130K), Mid-level ($90K), and Entry-level ($60K).

![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/1.png)

**2. Which companies post the most jobs overall?**
```sql
SELECT company_name,COUNT(job_id) AS number_of_jobs
FROM `jobs.jm_data`
GROUP BY company_name
ORDER BY number_of_jobs DESC
LIMIT 10
;
```
**Answer:** Netflix, BCG, and Apple post the most jobs overall.

![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/2.png)

**3. What are the top 10 most in-demand job categories?**
```sql
SELECT job_category, COUNT(job_category) AS demand_categories 
FROM `jobs.jm_data`
GROUP BY 1
ORDER BY 2 DESC
LIMIT 10;
```
**Answer:** IT, Customer Service, and Sales are the top job categories by demand.

![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/3.png)

**4. What is the distribution of remote, hybrid, and on-site jobs?**
```sql
SELECT 
CASE
WHEN remote_ratio = 100 THEN 'Fully Remote'
WHEN remote_ratio = 50 THEN 'Hybrid'
ELSE 'On-Site'
END AS work,
COUNT(job_id) AS number_of_postings
FROM `jobs.jm_data`
GROUP BY 1
ORDER BY 2 DESC;
```
**Answer:** Hybrid roles slightly lead in postings, followed closely by Fully Remote and On-Site jobs.

![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/4.png)

**5. Which locations have the most job opportunities?**
```sql
SELECT company_location,COUNT(job_id) AS loc_most_job
FROM `jobs.jm_data`
GROUP BY 1
ORDER BY 2 DESC
LIMIT 10;
```
**Answer:** Congo, Korea, and Grenada show the highest number of job postings.

![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/5.png)

**6. How does the required education level impact the average salary?**
```sql
SELECT education_required, ROUND(AVG(salary)) AS avg_salary
FROM `jobs.jm_data`
WHERE salary_type='Annually'
GROUP BY 1
ORDER BY 2 DESC
;
```
**Answer:** Salaries remain fairly consistent across education levels, with High School Diploma slightly leading.

![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/6.png)

**7. Which specific job titles are the highest paying for "Senior" level roles?**
```sql
SELECT job_title, ROUND(AVG(salary)) AS avg_salary
FROM `jobs.jm_data`
WHERE experience_level='Senior' AND salary_type='Annually'
GROUP BY 1
ORDER BY 2 DESC
LIMIT 10;
```
**Answer:** DevOps Engineer, Financial Analyst, and Business Analyst top the list of highest-paid senior positions (~$131K each).

![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/7.png)

**8. Do remote jobs pay differently than on-site jobs for the same title?**
```sql
SELECT 
CASE
WHEN remote_ratio = 100 THEN 'Fully Remote'
WHEN remote_ratio = 50 THEN 'Hybrid'
ELSE 'On-Site'
END AS work,
ROUND(AVG(salary)) AS avg_salary
FROM `jobs.jm_data`
WHERE job_title LIKE '%Data Scientist%' AND salary_type='Annually'
GROUP BY 1
ORDER BY 2 DESC
;
```
**Answer:** On-Site jobs pay the most ($117K), followed by Hybrid ($116K), and Fully Remote (~$114K).

![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/8.png)

**9. Which companies hire for the most diverse range of job categories?**
```sql
SELECT company_name, COUNT(DISTINCT job_category) AS number_of_categories
FROM `jobs.jm_data`
GROUP BY 1
ORDER BY 2 DESC
LIMIT 10;
```
**Answer:** Tesla, Apple, and Amazon hire across the widest range of job categories (10 each).

![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/9.png)

**10. Which companies offer the highest average salaries overall?**
```sql
SELECT company_name, ROUND(AVG(salary)) AS high_avg_salary
FROM `jobs.jm_data`
WHERE salary_type='Annually'
GROUP BY 1
ORDER BY 2 DESC;
```
**Answer:** Meta, EY, and Morgan Stanley offer the highest overall average salaries (~$115K).

![output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/10.png)

**11. What are the highest-paying skills mentioned in job postings?**
```sql
SELECT 'Python' AS skill, ROUND(AVG(salary)) AS avg_salary FROM `jobs.jm_data` WHERE required_skills LIKE '%Python%' AND salary_type = 'Annually'
UNION ALL
SELECT 'Tableau' AS skill, ROUND(AVG(salary)) AS avg_salary FROM `jobs.jm_data` WHERE required_skills LIKE '%Tableau%' AND salary_type = 'Annually'
UNION ALL
SELECT 'SQL' AS skill, ROUND(AVG(salary)) AS avg_salary FROM `jobs.jm_data` WHERE required_skills LIKE '%SQL%' AND salary_type = 'Annually'
UNION ALL
SELECT 'Machine Learning' AS skill, ROUND(AVG(salary)) AS avg_salary FROM `jobs.jm_data` WHERE required_skills LIKE '%Machine Learning%' AND salary_type = 'Annually'
UNION ALL
SELECT 'AWS' AS skill, ROUND(AVG(salary)) AS avg_salary FROM `jobs.jm_data` WHERE required_skills LIKE '%AWS%' AND salary_type = 'Annually'
ORDER BY avg_salary DESC;
```
**Answer:** SQL is the highest-paying skill with an average annual salary of approximately $115,164.

![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/11.png)


**12. What skills are most commonly required alongside 'Python'?**
```sql
SELECT
SUM(CASE WHEN required_skills LIKE '%SQL%' THEN 1 ELSE 0 END) AS with_sql,
SUM(CASE WHEN required_skills LIKE '%AWS%' THEN 1 ELSE 0 END) AS with_aws,
SUM(CASE WHEN required_skills LIKE '%Tableau%' THEN 1 ELSE 0 END) AS with_tableau,
SUM(CASE WHEN required_skills LIKE '%Machine Learning%' THEN 1 ELSE 0 END) AS with_ml
FROM `jobs.jm_data`
WHERE required_skills LIKE '%Python%';
```
**Answer:** SQL is the most common skill required alongside Python, appearing together in 1,264 job postings.

![output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/12.png)

**13.	How many jobs are posted each month, showing hiring trends over time?**
```sql
SELECT
EXTRACT(YEAR FROM posting_date) AS job_year,
EXTRACT(MONTH FROM posting_date) AS job_month,
COUNT(job_id) AS number_of_postings
FROM `jobs.jm_data`
GROUP BY 1,2
ORDER BY 3 DESC;
```
**Answer:** Job postings peaked in early 2025, with March having the highest number of listings at 12,773, before showing a decline mid-year.

![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/13.png)

**14.	What is the average time companies give to apply for a job (duration between posting and deadline)?**
```sql
SELECT 
ROUND(AVG(DATE_DIFF(application_deadline,posting_date,DAY))) AS application_average_time
FROM `jobs.jm_data`
```
**Answer:** On average, companies provide a 37-day window for candidates to apply for a job.

![output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/14.png)

**15.	How do companies rank within each job category by the number of job postings?**

```sql
WITH CompanyPostCounts AS (
  SELECT job_category, company_name, COUNT(job_id) AS post_count
  FROM `jobs.jm_data`
  GROUP BY job_category, company_name
)
SELECT 
job_category, company_name, post_count,
RANK() OVER (PARTITION BY job_category ORDER BY post_count DESC) AS company_rank
FROM CompanyPostcounts
ORDER BY 1,2;
```
**Answer:** This query ranks companies by their volume of job postings within specific categories, showing top hirers like Boston Consulting Group and Goldman Sachs in the Customer Service sector.

![output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/SQL%20Answers/15.png)

### Exploratory Data Analysis (EDA) in Python

The EDA phase involved loading the dataset from BigQuery, cleaning and preprocessing it, and generating visualizations to uncover patterns.

**Key Visualizations & Findings:**
- **Salary Distribution:** A histogram revealed the distribution of salaries, showing common salary ranges across the job market.

  ![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/EDA%20Visuals/1.png)
  
- **Jobs by Experience Level:** A count plot showed that mid-level and senior roles are the most frequently posted positions.

  ![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/EDA%20Visuals/2.png)
  
- **Top 10 Job Categories:** A bar plot highlighted the most in-demand fields, with technology and sales leading the way.

  ![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/EDA%20Visuals/3.png)
  
- **Salary vs. Experience:** A boxplot clearly illustrated that salaries increase significantly with experience level, with "Lead" roles commanding the highest pay.

  ![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/EDA%20Visuals/4.png)
  
- **Work Type Distribution:** A pie chart showed the breakdown of jobs by remote ratio, indicating the prevalence of on-site, hybrid, and fully remote opportunities.

  ![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/EDA%20Visuals/5.png)
  
- **Correlation Analysis:** A heatmap of numerical features identified relationships between variables like salary, years of experience, and benefits score.

  ![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/EDA%20Visuals/6.png)
  
- **Hiring Trends:** A time-series line plot visualized the number of job postings per month, revealing seasonal hiring trends.

  ![Output](https://github.com/Subani7181/Job-Market-Analysis/blob/main/EDA%20Visuals/7.png)

---

## Setup and Usage
To replicate this analysis:
1. **Set up Google Cloud:**
   - Create a new project on the [Google Cloud Console](https://console.cloud.google.com/).
   - Enable the BigQuery API.
   - Convert excel file to CSV file.
   - Create a new BigQuery dataset named ```jobs```.
   - Upload the dataset to a table named ```jm_data``` within this dataset.
2. **Run the EDA Notebook:**
   - Open the [```EDA_for_Jobs_Market_Analysis_Project.ipynb```](https://github.com/Subani7181/Job-Market-Analysis/blob/main/EDA_for_Jobs_Market_Analysis_Project.ipynb) file in Google Colab.
   - Update the ```project_id``` variable with your GCP project ID.
   - Authenticate your Google account when prompted.
   - Run the cells sequentially to perform the data loading, cleaning, and exploratory analysis.

---

## Key Insights

- **Salary and Experience Strongly Correlate:** The analysis confirms a strong, positive correlation between years of experience and salary. "Lead" and "Senior" level roles command significantly higher average salaries than "Mid-level" and "Entry-level" positions.
- **Tech and Sales Dominate:** The most in-demand job categories are consistently in fields like Technology, Sales, Finance, and Marketing, indicating robust hiring in these sectors.
- **Remote Work is Competitive:** Fully remote roles, particularly in high-demand fields like Data Science, offer competitive and sometimes even higher average salaries compared to on-site positions. The overall job market shows a balanced distribution between on-site, hybrid, and fully remote opportunities.
- **High-Value Skills:** Specialized technical skills such as Machine Learning and AWS are associated with the highest average salaries, commanding a premium over foundational skills like Python and SQL.
- **Education Pays Off:** Higher levels of education directly translate to higher average annual salaries, with individuals holding a PhD or Master's degree earning the most.
- **Hiring is Seasonal:** The number of job postings fluctuates throughout the year, showing clear seasonal trends in hiring activity.

---

## Acknowledgements

This project is a personal initiative to practice and showcase skills in **Data Analytics** and **business intelligence** using a real-world transportation dataset.

---
For queries or collaborations:

- **Email**: [syedmahaboobjani772@gmail.com](mailto:syedmahaboobjani772@gmail.com)
- **LinkedIn**: [Connect with me professionally](https://www.linkedin.com/in/syed-mahabub-jani/)

Thank you!
