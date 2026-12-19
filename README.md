# BingePlay Streaming Analytics — Advanced SQL & Python Project

![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-pandas%20%7C%20SQLAlchemy-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Notebook-Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

An end-to-end **SQL Analytics** case study on **BingePlay**, a fictional Indian OTT streaming platform (Jan–Jun 2024). Using **MySQL** connected to **Python (`pandas`, `SQLAlchemy`, `pymysql`)** inside a Jupyter Notebook, this project solves **12 real-world product, revenue, and retention questions** across **5 relational tables** and **100,000+ watch sessions**.

---

## Database Architecture & Schema

The relational database (`bingeplay`) is initialized via `bingeplay_setup.sql` and consists of 5 interconnected tables:

| Table | Purpose & Key Columns |
| :--- | :--- |
| **`users`** | Registered user profiles (`user_id`, signup dates, demographics) — **3,000 total users** |
| **`subscriptions`** | Plan history & active billing (`sub_id`, `user_id`, `plan`, `start_date`, `end_date`) |
| **`shows`** | Content catalog (`show_id`, `title`, `type`: Original/Acquired, `imdb_rating`) |
| **`watch_sessions`** | Granular playback logs (`session_id`, `user_id`, `show_id`, `watch_minutes`, `device`) — **100,000+ rows** |
| **`ratings`** | User review scores (`rating_id`, `user_id`, `show_id`, `rating`) |

---

## Key Business Insights

| Metric | Result | Analytical Significance |
| :--- | :--- | :--- |
| **Active MRR (as of 30 Jun 2024)** | **₹7,84,260** | Computed across **2,340 active subscriptions**, properly handling open-ended `end_date IS NULL` records. |
| **Monthly Signup Momentum** | **350 → 600 / mo** | Steady acquisition growth peaking at 600 signups in both May and June 2024. |
| **Originals vs. Acquired** | **7.92 vs. 6.63 IMDb** | BingePlay Originals outperform acquired titles by **+1.29 points** on average. |
| **Q1 Zero-Engagement Users (Q7)** | **226 / 1,250 users** | Caught using `LEFT JOIN ... IS NULL` to bypass `NULL` `user_id` values in `watch_sessions`. |
| **Consecutive-Week Streaks (Q11)** | **1,675 power users** | Users with a **4+ consecutive-week** watch streak; longest streak reached **26 weeks**. |
| **Churn Signal Detection (Q12)** | **521 at-risk users** | Flagged users with a **≥50% drop** in watch minutes from May to June 2024. |

---

## Advanced SQL Engineering Highlights

This project goes beyond basic `SELECT` / `GROUP BY` statements to handle real production-grade SQL pitfalls:

### 1. Avoiding the Classic `NOT IN` + `NULL` Trap (Q7)
In `watch_sessions`, unauthenticated or corrupted playback logs can contain `NULL` values in `user_id`. Using `NOT IN (SELECT user_id FROM watch_sessions)` silently returns **0 rows** in SQL three-valued logic.
* **Solution:** Used an anti-join pattern (`LEFT JOIN ... WHERE ws.user_id IS NULL`) to reliably surface all **226 Q1 signups** who never watched a session.

### 2. Gaps-and-Islands Engagement Streaks (Q11)
Identifying consecutive weekly activity requires grouping contiguous time intervals without missing weeks.
* **Solution:** Assigned weekly buckets per user, ranked them with `ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY week_date)`, and subtracted the rank from the week index to create constant "island" identifiers.

```sql
WITH weekly_activity AS (
    SELECT DISTINCT
        user_id,
        YEARWEEK(session_date, 1) AS yw
    FROM watch_sessions
    WHERE user_id IS NOT NULL
),
islands AS (
    SELECT
        user_id,
        yw,
        ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY yw) AS rn
    FROM weekly_activity
)
-- Group by (user_id, week_index - rn) to isolate consecutive streaks
