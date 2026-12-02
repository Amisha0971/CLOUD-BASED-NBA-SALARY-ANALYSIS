# 🏀 NBA Salary Analysis – Cloud Analytics Mini Project

A small project that analyzes NBA player salaries by player, team, and position using Google Cloud Platform (BigQuery) and Looker Studio.

---

## 📌 Project Overview

This mini project covers a basic cloud analytics workflow: loading a dataset into BigQuery, querying it with SQL, and building a dashboard in Looker Studio.

The analysis looks at:

- Highest-paid players
- Total salary by team
- Salary share by player position

---

## 💡 Why I Built This Project

I built this project to understand how a cloud analytics workflow works on Google Cloud Platform, from uploading a dataset to BigQuery, to querying it with SQL, to building a dashboard in Looker Studio. I chose the NBA salary dataset because it is simple and works well for practicing comparisons by player, team, and position.

---

## 🎯 Objective

- Compare salaries across players
- Compare total salary across teams
- See how salary is shared across positions
- Present the results in a dashboard

---

## 🛠️ Tools & Technologies

- Google Cloud Platform (GCP)
- Google BigQuery
- SQL
- Google Looker Studio

---

## 🔄 Project Workflow

1. Reviewed the NBA salary dataset (player, team, position, and salary) → [View Dataset](nba.csv)
2. Uploaded the dataset to BigQuery as a table
3. Wrote SQL queries to explore the data and filter out rows with missing player names
4. Created a BigQuery view from the query
5. Connected the view to Looker Studio as a data source
6. Built a dashboard → [View Dashboard PDF](NBA_ANALYSIS_DASHBOARD%20(1).pdf)

---

## 📊 Dashboard

![NBA Dashboard](https://github.com/Amisha0971/CLOUD-BASED-NBA-SALARY-ANALYSIS/blob/main/Screenshot%202026-12-02%20151028.png)

The dashboard includes:

- Salary by Position
- Salary by Player (Top 8)
- Average Age by Team (Top 5)
- Salary by Team (Top 8)

---

## 📈 Key Observations (From Dashboard)

- Kobe Bryant is the highest-paid player (about $25M), followed by LeBron James and Carmelo Anthony
- Cleveland Cavaliers have the highest total team salary (about $108M), followed by Los Angeles Clippers and Oklahoma City Thunder
- Each position's share of total salary is fairly even, between 18.4% and 21.5%

Figures are read from the dashboard and are based on the dataset provided, so they may not match current NBA salaries.

---

## 🧠 Skills Demonstrated

- Loading data into BigQuery
- Writing basic SQL queries and creating views
- Connecting BigQuery to Looker Studio
- Building dashboards in Looker Studio

---

## 📁 Project Files

| File | Description |
|------|-------------|
| [nba.csv](./nba.csv) | Raw NBA salary dataset |
| [NBA_ANALYSIS_DASHBOARD(1).pdf](NBA_ANALYSIS_DASHBOARD%20(1).pdf)| Looker Studio dashboard (PDF) |
| [NBA Dashboard](https://github.com/Amisha0971/CLOUD-BASED-NBA-SALARY-ANALYSIS/blob/main/Screenshot%202026-12-02%20151028.png |  Dashboard screenshot |
| [NBA_Salary_Analysis_Documentation.docx](./NBA_Salary_Analysis_Documentation.docx) | Step-by-step project documentation |

---

## 👩‍💻 Author

**Amisha Ninawe**
Data Analyst | SQL | Power BI | Python | Excel

⭐ Feel free to star this repository if you find it useful!
