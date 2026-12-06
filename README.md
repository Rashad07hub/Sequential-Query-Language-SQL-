# SQL for Data Analysis (PostgreSQL)

SQL practice and a small case study, from basic `SELECT` queries to CTEs and
window functions. All scripts are written for **PostgreSQL** and most run on
other databases with small changes.

## What's inside

| Folder | What it covers |
| --- | --- |
| [`01-sql-fundamentals-school-db`](01-sql-fundamentals-school-db) | A 10-table school database (1,000 students, 23 staff, 51 classes) and 200+ queries: filtering, operators, `CASE`, joins (inner, left, right, full), `UNION`, `GROUP BY` / `HAVING`, subqueries, aggregate functions, `WITH` clauses and window functions |
| [`02-window-functions`](02-window-functions) | `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `LAG`, `LEAD` and aggregates used as window functions, on an employee salary table |
| [`03-case-study-food-aid-beneficiaries`](03-case-study-food-aid-beneficiaries) | A food-aid programme dataset (beneficiaries, distributions, nutrition status) across Bangladeshi districts, with basic to advanced business questions |

## Case study: food-aid beneficiaries

Four tables model a humanitarian food-aid programme: `beneficiaries`,
`distributions`, `wfp` (monthly assistance) and `nutrition`.

The raw data is deliberately messy (for example `Dhaka`, `dhaka` and `DHAKA`),
so the queries clean it as part of the analysis.

Questions answered include:

- Total beneficiaries and food ration per district (case-insensitive)
- Districts with more than a given number of beneficiaries (`HAVING`)
- Beneficiaries who never received aid (`LEFT JOIN ... IS NULL`)
- Duplicate beneficiary records
- Top N beneficiaries per district (window functions)
- Running totals, repeat beneficiaries and percentage contribution
- First and last distribution per beneficiary

```sql
-- Beneficiaries who have not received any distribution
SELECT b.Beneficiary_ID
FROM beneficiaries b
LEFT JOIN distributions d
  ON b.Beneficiary_ID = d.Beneficiary_ID
WHERE d.Beneficiary_ID IS NULL;
```

## Window functions example

```sql
-- Top 3 earners in each department
SELECT *
FROM (
  SELECT e.*,
         RANK() OVER (PARTITION BY dept_name ORDER BY salary DESC) AS rnk
  FROM employee e
) x
WHERE x.rnk < 4;
```

## How to run

1. Install [PostgreSQL](https://www.postgresql.org/download/) and open
   pgAdmin (or any SQL client).
2. Create an empty database.
3. Run the data script first (`school_data.sql` or `create_tables.sql`), then
   the query files.

## Skills shown

Filtering and sorting · Joins · Aggregation · Subqueries · CTEs ·
Window functions · `CASE` logic · Data cleaning in SQL

## About me

I'm Md Rashadul Islam, a data analyst who works with SQL, Python, Power BI and
Looker Studio. Open to freelance data analysis projects.
