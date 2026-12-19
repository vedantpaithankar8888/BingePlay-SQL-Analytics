# BingePlay Streaming Analytics (Advanced SQL Project)

End-to-end SQL analytics project analyzing **BingePlay**, a fictional Indian OTT platform (Jan–Jun 2024), covering 5 relational tables (`users`, `subscriptions`, `shows`, `watch_sessions`, `ratings`) with 100,000+ watch sessions.

Built as part of the Data Analytics & Data Science Minor Project using **MySQL**, **Python (`pandas`, `SQLAlchemy`, `pymysql`)**, and **Jupyter Notebook**.

## Key Business Insights
* **Active Revenue (as of 30 Jun 2024):** 2,340 active subscriptions generating **₹7,84,260 MRR** (properly handling `end_date IS NULL`).
* **Signup Momentum:** Grew from 350 (Jan) to a peak of **600 signups** in both May and June 2024 (3,000 total users).
* **Originals vs. Acquired:** BingePlay Originals outperform acquired titles by **+1.29 IMDb points** (7.92 vs. 6.63).
* **The SQL `NULL` Trap (Q7):** Identified **226 out of 1,250** Q1 signups who never watched a session using `LEFT JOIN ... IS NULL` to avoid silent failures caused by `NULL` `user_id` values in `watch_sessions`.
* **Gaps-and-Islands Engagement (Q11):** Found **1,675 users** with a 4+ consecutive-week watch streak (longest streak: **26 weeks**).
* **Churn Signal Detection (Q12):** Flagged **521 users** with a ≥50% drop in watch minutes from May to June 2024 using a CTE-then-filter pattern.

## Tech Stack
* **Database:** MySQL (CTEs, Window Functions, Self-Joins, Gaps-and-Islands, `NOT EXISTS`, `CAST`)
* **Python:** `pandas`, `SQLAlchemy`, `pymysql`
* **Notebook:** `bingeplay_vedant.ipynb`

