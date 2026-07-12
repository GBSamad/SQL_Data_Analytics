# Introduction

📊 As an aspiring data analyst, I created this project to gain hands-on experience with SQL while exploring trends in the data job market. My analysis focuses on identifying high-paying remote data analyst positions 💰, the most sought-after technical skills 🔥, and  the skills 📈 that combine strong demand with competitive salaries.

All SQL scripts used for this project can be found in: [project_sql](/project_sql/)

# Background

I started this project to better understand what employers are looking for in today's data analytics industry. Rather than simply learning SQL syntax, I wanted to apply it to a real-world dataset and answer practical questions that could help both my own career development and other aspiring data analysts.

The dataset, provided as part of my SQL learning journey, contains information about job postings, salaries, locations, companies, and the technical skills required for various data-related roles.

## Questions I Wanted to Answer

- Which remote data analyst positions offer the highest salaries?
- What technical skills do employers expect for these high-paying roles?
- Which skills appear most frequently in remote data analyst job postings?
- What skills are associated with better salary opportunities?
- Which skills provide the best balance between demand and earning potential?

# Tools Used

This project allowed me to strengthen my technical skills using the following tools:

- **SQL** – Used to retrieve, filter, and analyze data from the database.
- **PostgreSQL** – Served as the relational database management system for storing and querying the dataset.
- **Visual Studio Code** – Used to write, organize, and execute SQL queries.
- **Git & GitHub** – Used for version control, documenting my progress, and publishing the project as part of my portfolio.

# The Analysis

To better understand the data analyst job market, I divided the project into several analyses, with each SQL query answering a specific business question.

## 1. Identifying the Highest-Paying Remote Data Analyst Jobs

My first objective was to discover which remote data analyst positions offered the highest annual salaries. To do this, I filtered the dataset to include only remote data analyst roles with reported salary information and ranked them from highest to lowest based on average yearly salary.

```sql
SELECT
    job_id,
    job_title,
    job_location,
    job_schedule_type,
    salary_year_avg,
    job_posted_date,
    name AS company_name
FROM
    job_postings_fact
LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
WHERE
    job_title_short = 'Data Analyst' AND
    job_work_from_home = TRUE AND
    salary_year_avg IS NOT NULL
ORDER BY
    salary_year_avg DESC
LIMIT 10;
```

### Key Findings

- 💰 **Strong earning potential:** The top ten remote data analyst positions offered annual salaries ranging from approximately **$184,000** to **$650,000**, demonstrating the high earning potential available in the field.

- 🏢 **Opportunities across multiple industries:** Companies such as **SmartAsset**, **Meta**, and **AT&T** offered some of the highest-paying roles, showing that skilled data analysts are in demand across finance, technology, and telecommunications.

- 📈 **Diverse career paths:** The results included job titles ranging from **Data Analyst** to **Director of Analytics**, highlighting the wide variety of career progression opportunities within data analytics.

![Top Paying Jobs](/assests/Highest-Paying%20Data%20Analyst%20Roles.png)  
*Bar graph visualizing the salary for the top 10 salaries for data analysts*

## 2. Exploring the Skills Required for High-Paying Remote Data Analyst Roles

After identifying the highest-paying remote data analyst positions, I wanted to understand which technical skills employers expect from candidates in these roles. To answer this, I joined the job postings table with the skills tables, allowing me to examine the technologies most commonly associated with top-paying opportunities.

```sql
WITH top_paying_jobs AS (
    SELECT
        job_id,
        job_title,
        salary_year_avg,
        name AS company_name
    FROM
        job_postings_fact
    LEFT JOIN company_dim ON job_postings_fact.company_id = company_dim.company_id
    WHERE
        job_title_short = 'Data Analyst' AND
        job_work_from_home = TRUE AND
        salary_year_avg IS NOT NULL
    ORDER BY
        salary_year_avg DESC
    LIMIT 10
)

SELECT 
    top_paying_jobs.*,
    skills 
FROM
    top_paying_jobs
INNER JOIN skills_job_dim ON top_paying_jobs.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id;
```

### Key Findings

From analyzing the skills required for the **10 highest-paying remote Data Analyst jobs in 2023**, I discovered several interesting patterns:

- 🗄️ **SQL** appeared in **8** out of the 10 job postings, making it the most requested skill and reinforcing its importance for anyone pursuing a career in data analytics.

- 🐍 **Python** was required in **7** of the top-paying roles, demonstrating its value for data analysis, automation, and advanced data processing.

- 📊 **Tableau** appeared in **6** job postings, highlighting the growing demand for professionals who can communicate insights through effective data visualization.

- 🛠️ Other tools such as **R**, **Snowflake**, **Pandas**, and **Excel** also appeared multiple times, indicating that employers often look for candidates with a diverse technical toolkit.

![Top Paying Job Skills](/assests/Top%20Skills%20Required%20for%20High-Paying%20Data%20Analyst%20Jobs.png)  
*Bar graph visualizing the count of skills for the top 10 paying jobs for data analysts*

### What I Learned

This analysis taught me that while SQL remains the foundation of data analytics, combining it with programming, visualization, and cloud technologies significantly improves opportunities for securing higher-paying data analyst roles. As an aspiring data analyst, these insights help me prioritize the skills I continue to develop.

## 3. Identifying the Most In-Demand Skills for Remote Data Analysts

To better understand what employers are looking for, I analyzed remote data analyst job postings to identify the skills that appear most frequently. This analysis helped me determine which technologies are currently the most valuable for aspiring data analysts.

```sql
SELECT 
    skills,
    COUNT(skills_job_dim.job_id) AS job_demand
FROM
    job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' AND
    job_work_from_home = TRUE
GROUP BY
    skills
ORDER BY
    job_demand DESC
LIMIT 5;
```

### Top 5 Most In-Demand Skills

| Skill | Demand Count |
|:------|-------------:|
| SQL | 7,291 |
| Excel | 4,611 |
| Python | 4,330 |
| Tableau | 3,745 |
| Power BI | 2,609 |

### Key Insights

- 🗄️ **SQL** is the most requested skill, highlighting its importance as the foundation of data analytics.
- 📊 **Excel** continues to play a major role in data preparation, reporting, and business analysis.
- 🐍 **Python** is increasingly expected for data manipulation, automation, and advanced analytics.
- 📈 **Tableau** and **Power BI** demonstrate the growing demand for professionals who can create meaningful dashboards and visualizations.

---

## 4. Analyzing Skills Associated with Higher Salaries

To understand which technical skills command the highest salaries, I calculated the average salary for each skill across remote data analyst job postings with available salary information.

```sql
SELECT 
    skills,
    ROUND(AVG(salary_year_avg), 0) AS avg_salary
FROM
    job_postings_fact
INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
WHERE
    job_title_short = 'Data Analyst' AND
    job_work_from_home = TRUE AND
    salary_year_avg IS NOT NULL
GROUP BY
    skills
ORDER BY
    avg_salary DESC
LIMIT 50;
```

### Top 10 Highest-Paying Skills

| Skill | Average Salary ($) |
|:------|-------------------:|
| PySpark | 208,172 |
| Bitbucket | 189,155 |
| Couchbase | 160,515 |
| Watson | 160,515 |
| DataRobot | 155,486 |
| GitLab | 154,500 |
| Swift | 153,750 |
| Jupyter | 152,777 |
| Pandas | 151,821 |
| Elasticsearch | 145,000 |

### Key Insights

- 🤖 Skills related to **machine learning**, **big data**, and **Python libraries** are associated with the highest average salaries.
- ⚙️ Familiarity with development and automation tools such as **GitLab** and workflow technologies can increase earning potential.
- ☁️ Cloud platforms and modern data engineering technologies continue to be highly valued by employers.

---

## 5. Discovering the Most Valuable Skills to Learn

For the final analysis, I combined demand and salary information to identify skills that are both widely requested and well compensated. These skills provide the strongest return on investment for aspiring data analysts.

```sql
WITH skills_demand AS (
    SELECT 
        skills_dim.skill_id,
        skills_dim.skills,
        COUNT(skills_job_dim.job_id) AS job_demand
    FROM
        job_postings_fact
    INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
    INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
    WHERE
        job_title_short = 'Data Analyst' AND
        job_work_from_home = TRUE AND
        salary_year_avg IS NOT NULL
    GROUP BY
        skills_dim.skill_id
),
 average_salary AS (
    SELECT 
        skills_dim.skill_id,
        skills_dim.skills,
        ROUND(AVG(salary_year_avg), 0) AS avg_salary
    FROM
        job_postings_fact
    INNER JOIN skills_job_dim ON job_postings_fact.job_id = skills_job_dim.job_id
    INNER JOIN skills_dim ON skills_job_dim.skill_id = skills_dim.skill_id
    WHERE
        job_title_short = 'Data Analyst' AND
        job_work_from_home = TRUE AND
        salary_year_avg IS NOT NULL
    GROUP BY
        skills_dim.skill_id
)

SELECT
    skills_demand.skill_id,
    skills_demand.skills,
    job_demand,
    avg_salary
FROM
    skills_demand
INNER JOIN average_salary ON skills_demand.skill_id = average_salary.skill_id
ORDER BY
    job_demand DESC,
    avg_salary DESC
LIMIT 50;
```

### Top Skills Offering the Best Career Value

| Skill | Demand Count | Average Salary ($) |
|:------|-------------:|-------------------:|
| Go | 27 | 115,320 |
| Confluence | 11 | 114,210 |
| Hadoop | 22 | 113,193 |
| Snowflake | 37 | 112,948 |
| Azure | 34 | 111,225 |
| BigQuery | 13 | 109,654 |
| AWS | 32 | 108,317 |
| Java | 17 | 106,906 |
| SSIS | 12 | 106,683 |
| Jira | 20 | 104,918 |

### Key Insights

- 🐍 Programming languages like **Python** and **R** continue to be highly sought after across the industry.
- ☁️ Cloud technologies such as **Snowflake**, **Azure**, **AWS**, and **BigQuery** offer an excellent balance of demand and salary.
- 📊 Business Intelligence tools like **Tableau** and **Looker** remain valuable for transforming data into actionable insights.
- 🗃️ Database technologies continue to be essential, reinforcing the importance of strong SQL and database management skills.

---

# What I Learned

This project allowed me to strengthen both my technical and analytical skills by working with a real-world dataset.

Some of my biggest takeaways include:

- 🧩 Writing more efficient SQL queries using **JOINs**, **CTEs**, filtering, and aggregation.
- 📊 Using functions such as **COUNT()**, **AVG()**, and **GROUP BY** to summarize and analyze large datasets.
- 🔍 Developing a structured approach to solving business questions with SQL.
- 📈 Improving my ability to interpret results and communicate insights effectively.

---

# Conclusions

## Key Takeaways

From this project, I discovered that:

- 💰 Remote Data Analyst roles can offer highly competitive salaries, with top positions reaching **$650,000** annually.
- 🗄️ **SQL** remains the most valuable technical skill because it ranks highly in both demand and salary potential.
- 🐍 Complementing SQL with **Python**, **Tableau**, **Power BI**, and cloud technologies can significantly improve career opportunities.
- ☁️ Specialized knowledge in cloud computing, big data, and machine learning is associated with some of the highest-paying roles.
- 🎯 Building a balanced technical skill set is one of the best ways to become more competitive in today's data analytics job market.

---

# Final Thoughts

This project was an excellent opportunity to apply SQL concepts to a real-world dataset while gaining practical experience in data analysis. Beyond improving my SQL skills, it gave me a better understanding of the technologies employers value most and the skills that can help shape a successful career in data analytics.

As I continue learning, the insights from this analysis will guide the skills I prioritize and the projects I build. More importantly, this experience reinforced the importance of continuous learning, curiosity, and hands-on practice in becoming a successful data analyst.