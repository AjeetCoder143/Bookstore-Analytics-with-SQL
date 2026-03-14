# 📚 Bookstore Analytics — SQL Project

> A end-to-end SQL analytics project built on a relational bookstore database. Covers schema design, data insertion, and 9 real-world business intelligence queries using SQLite.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Database Schema](#-database-schema)
- [Project Structure](#-project-structure)
- [Setup & Run](#-setup--run)
- [Queries & Business Insights](#-queries--business-insights)
- [Sample Results](#-sample-results)
- [Key SQL Concepts Used](#-key-sql-concepts-used)
- [Dashboard Preview](#-dashboard-preview)
- [What I Learned](#-what-i-learned)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🎯 Project Overview

This project simulates a real-world bookstore business and uses SQL to answer key business questions:

- Which books generate the most revenue?
- Who are our most valuable customers?
- What is our average order value?
- Which customers are at risk of churning?
- How effective is our marketing spend?

**Tech Stack:** `SQLite` · `SQL` · `DBeaver / DB Browser for SQLite`

**Dataset:** 5 books · 5 customers · 8 orders · 5 marketing spend records

---

## 🗃️ Database Schema

```
┌─────────────────┐       ┌─────────────────┐
│     Books        │       │    Customers     │
├─────────────────┤       ├─────────────────┤
│ book_id (PK)    │       │ customer_id (PK) │
│ title           │       │ name             │
│ genre           │       │ city             │
│ price           │       │ signup_date      │
│ stock           │       └────────┬────────┘
└────────┬────────┘                │
         │                         │
         │      ┌──────────────────┴──────┐
         │      │         Orders           │
         │      ├─────────────────────────┤
         └──────┤ order_id (PK)           │
                │ customer_id (FK)        │
                │ book_id (FK)            │
                │ quantity                │
                │ order_date              │
                └─────────────────────────┘

┌──────────────────────┐
│    MarketingSpend     │
├──────────────────────┤
│ spend_id (PK)        │
│ customer_id (FK)     │
│ spend_amount         │
└──────────────────────┘
```

### Table Definitions

| Table | Columns | Description |
|---|---|---|
| `Books` | book_id, title, genre, price, stock | Book catalog with pricing and inventory |
| `Customers` | customer_id, name, city, signup_date | Registered customer profiles |
| `Orders` | order_id, customer_id, book_id, quantity, order_date | Purchase transactions |
| `MarketingSpend` | spend_id, customer_id, spend_amount | Marketing investment per customer |

---

## 📁 Project Structure

```
bookstore-analytics-sql/
│
├── 📄 README.md                  ← You are here
│
├── sql/
│   ├── 1_create_tables.sql       ← Schema: CREATE TABLE statements
│   ├── 2_insert_sample_data.sql  ← Sample data: INSERT statements
│   └── 3_analysis_queries.sql    ← 9 business intelligence queries
│
└── outputs/
    ├── bookstore_dashboard.html  ← Interactive HTML dashboard
    └── Bookstore_Analytics_Dashboard.xlsx  ← Excel report (3 sheets)
```

---

## ⚙️ Setup & Run

### Option 1 — DB Browser for SQLite (Recommended for beginners)

1. Download [DB Browser for SQLite](https://sqlitebrowser.org/dl/) — free & open source
2. Click **New Database** → name it `bookstore.db`
3. Go to **Execute SQL** tab
4. Open and run `sql/1_create_tables.sql`
5. Open and run `sql/2_insert_sample_data.sql`
6. Open and run `sql/3_analysis_queries.sql` — run queries one by one

### Option 2 — SQLite CLI

```bash
# Clone the repo
git clone https://github.com/AjeetCoder143/bookstore-analytics-sql.git
cd bookstore-analytics-sql

# Create database and run all scripts
sqlite3 bookstore.db < sql/1_create_tables.sql
sqlite3 bookstore.db < sql/2_insert_sample_data.sql
sqlite3 bookstore.db < sql/3_analysis_queries.sql
```

### Option 3 — DBeaver

1. Open DBeaver → **New Database Connection** → choose SQLite
2. Create or point to `bookstore.db`
3. Open each `.sql` file and execute in order

---

## 🔍 Queries & Business Insights

### 1. 💰 Total Revenue per Book

**Business Question:** Which books are generating the most money?

```sql
SELECT 
    b.title,
    SUM(o.quantity) AS total_units_sold,
    SUM(o.quantity * b.price) AS total_revenue
FROM Orders o
JOIN Books b ON o.book_id = b.book_id
GROUP BY b.title
ORDER BY total_revenue DESC;
```

**Concepts:** `JOIN`, `GROUP BY`, `SUM()`, `ORDER BY DESC`

---

### 2. ⚠️ Low Stock Alerts

**Business Question:** Which books need to be restocked?

```sql
SELECT 
    title, stock
FROM Books
WHERE stock < 15;
```

**Concepts:** `WHERE` filter, threshold condition

---

### 3. 🧠 Customer RFM Segmentation

**Business Question:** Who are our most valuable customers based on Recency, Frequency, and Monetary value?

```sql
WITH customer_metrics AS (
    SELECT
        c.customer_id,
        c.name,
        MAX(order_date) AS last_order,
        COUNT(o.order_id) AS frequency,
        SUM(o.quantity * b.price) AS monetary
    FROM Customers c
    JOIN Orders o ON c.customer_id = o.customer_id
    JOIN Books b ON o.book_id = b.book_id
    GROUP BY c.customer_id
)
SELECT *,
       julianday('2024-07-01') - julianday(last_order) AS recency_days
FROM customer_metrics;
```

**Concepts:** `CTE (WITH)`, `MAX()`, `COUNT()`, `julianday()`, multi-table `JOIN`

---

### 4. 💸 Marketing ROI per Customer

**Business Question:** Are we making a profit on marketing spend per customer?

```sql
WITH customer_spend AS (
    SELECT 
        o.customer_id,
        SUM(o.quantity * b.price) AS total_revenue
    FROM Orders o
    JOIN Books b ON o.book_id = b.book_id
    GROUP BY o.customer_id
)
SELECT 
    c.name,
    ms.spend_amount,
    cs.total_revenue,
    (cs.total_revenue - ms.spend_amount) AS profit
FROM Customers c
JOIN MarketingSpend ms ON c.customer_id = ms.customer_id
JOIN customer_spend cs ON c.customer_id = cs.customer_id;
```

**Concepts:** `CTE`, 3-table `JOIN`, arithmetic in `SELECT`

---

### 5. 📅 Monthly Sales Trend

**Business Question:** How is revenue trending month over month?

```sql
SELECT 
    STRFTIME('%Y-%m', order_date) AS month,
    SUM(quantity * b.price) AS total_revenue
FROM Orders o
JOIN Books b ON o.book_id = b.book_id
GROUP BY month
ORDER BY month;
```

**Concepts:** `STRFTIME()` date formatting, `GROUP BY` on derived column

---

### 6. 🔁 Returning Customers

**Business Question:** Which customers have placed more than one order?

```sql
SELECT 
    c.customer_id,
    c.name,
    COUNT(DISTINCT o.order_id) AS total_orders
FROM Customers c
JOIN Orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id
HAVING total_orders > 1;
```

**Concepts:** `HAVING`, `COUNT(DISTINCT ...)`, difference between `WHERE` and `HAVING`

---

### 7. 🛒 Average Order Value (AOV)

**Business Question:** What is the average amount spent per transaction?

```sql
SELECT 
    ROUND(SUM(quantity * b.price) * 1.0 / COUNT(DISTINCT o.order_id), 2) AS avg_order_value
FROM Orders o
JOIN Books b ON o.book_id = b.book_id;
```

**Concepts:** `ROUND()`, `COUNT(DISTINCT ...)`, aggregate math

---

### 8. 🤝 Books Frequently Bought Together

**Business Question:** Which book pairs are most often purchased by the same customer?

```sql
SELECT 
    o1.book_id AS book_1,
    o2.book_id AS book_2,
    COUNT(*) AS times_bought_together
FROM Orders o1
JOIN Orders o2 
  ON o1.customer_id = o2.customer_id 
  AND o1.order_id != o2.order_id
WHERE o1.book_id < o2.book_id
GROUP BY book_1, book_2
ORDER BY times_bought_together DESC
LIMIT 10;
```

**Concepts:** Self-`JOIN`, pair deduplication with `<`, `LIMIT`

---

### 9. 😴 Churned Customers

**Business Question:** Which customers haven't purchased in over a year?

```sql
SELECT 
    c.name,
    MAX(o.order_date) AS last_purchase,
    ROUND(julianday('2025-07-01') - julianday(MAX(o.order_date))) AS days_since_last_purchase
FROM Customers c
JOIN Orders o ON c.customer_id = o.customer_id
GROUP BY c.customer_id
HAVING days_since_last_purchase > 365;
```

**Concepts:** `julianday()`, `HAVING` with aggregate, churn detection logic

---

## 📊 Sample Results

### Revenue by Book (June 2024)

| Title | Units Sold | Revenue |
|---|---|---|
| Data Science 101 | 6 | $179.94 |
| The Art of SQL | 3 | $103.50 |
| Fantasy World Chronicles | 2 | $45.00 |
| Learn Python the Hard Way | 1 | $40.00 |
| Mystery at the Bookstore | 1 | $15.00 |
| **TOTAL** | **13** | **$383.44** |

### Customer RFM Snapshot

| Customer | Last Order | Orders | Spend | Recency | Segment |
|---|---|---|---|---|---|
| Alice | 2024-06-06 | 3 | $104.97 | 25 days | 🏆 Champion |
| Bob | 2024-06-05 | 2 | $74.50 | 26 days | ⭐ Loyal |
| Charlie | 2024-06-04 | 1 | $89.97 | 27 days | 🌱 Potential |
| Diana | 2024-06-04 | 1 | $45.00 | 27 days | 🌱 Potential |
| Evan | 2024-06-05 | 1 | $69.00 | 26 days | 🌱 Potential |

### Key Metrics

| Metric | Value |
|---|---|
| Total Revenue | $383.44 |
| Average Order Value | $54.78 |
| Returning Customers | 2 (Alice, Bob) |
| Low Stock Books | 1 (Fantasy World Chronicles) |
| Monthly Revenue (Jun 2024) | $383.44 |

---

## 🧠 Key SQL Concepts Used

| Concept | Query Used In |
|---|---|
| `JOIN` (INNER) | Revenue, RFM, AOV, Trend |
| `GROUP BY` + Aggregates | All analysis queries |
| `CTE` (`WITH` clause) | RFM Segmentation, Marketing ROI |
| `HAVING` | Returning Customers, Churn Detection |
| `STRFTIME()` | Monthly Sales Trend |
| `julianday()` | RFM recency, Churn days |
| Self-`JOIN` | Books Bought Together |
| `COUNT(DISTINCT ...)` | AOV, Returning Customers |
| `ROUND()` | AOV, Churn days |
| Foreign Keys | Schema design across all 4 tables |

---

## 📈 Dashboard Preview

An interactive HTML dashboard and Excel report are included in the `outputs/` folder.

**HTML Dashboard** — open `file:///C:/Users/AjeetKumar/Downloads/bookstore_dashboard.html` in any browser:
- KPI cards: Revenue, Units Sold, AOV, Returning Customers
- Revenue bar chart by title
- Units sold donut chart
- RFM customer table with segments
- Stock alert table
- SQL techniques reference panel

**Excel Report** (`Bookstore_Analytics_Dashboard.xlsx`) — open in Excel / LibreOffice / Google Sheets:
- Sheet 1: Dashboard with live SUM formulas
- Sheet 2: Raw data tables (Books, Customers, Orders)
- Sheet 3: All 9 SQL queries with descriptions

---

## 💡 What I Learned

- Designing a normalized relational schema with proper foreign key constraints
- Writing multi-table JOINs to combine data across 3–4 tables
- Using CTEs to break complex queries into readable, reusable steps
- Implementing RFM analysis — a real marketing segmentation framework used in industry
- Using SQLite date functions (`julianday`, `STRFTIME`) for time-based analytics
- The difference between `WHERE` (filters rows before grouping) and `HAVING` (filters after grouping)
- Building a self-JOIN to find product affinity / association patterns
- Translating business questions into structured SQL queries

---

## 🚀 Future Improvements

- [ ] Add a `Reviews` table and query average ratings per book
- [ ] Build a `CASE WHEN` based RFM scoring system (score each customer 1–5)
- [ ] Add `window functions` — `RANK()`, `ROW_NUMBER()`, running totals
- [ ] Create views (`CREATE VIEW`) for commonly used query results
- [ ] Migrate to PostgreSQL and add more advanced analytics
- [ ] Connect to Python (pandas + sqlite3) for automated reporting
- [ ] Build a Streamlit dashboard from the SQL data

---

## 👤 Author

**Ajeet Kumar**
- 🔗 LinkedIn: [linkedin.com/in/ajeet-kumar-212792245](https://www.linkedin.com/in/ajeet-kumar-212792245/)
- 💻 GitHub: [github.com/AjeetCoder143](https://github.com/AjeetCoder143)


