# Cyclistic Bike-Share Analytics Project

## What's this project about?
This project focuses on analyzing historical trip data from Cyclistic, a bike-share company based in Chicago. The main goal here is to figure out how two different types of users—casual riders and annual members—actually use the bikes. By understanding these patterns, the marketing team can build better strategies to convert those casual riders into long-term annual members.

---

## 🛠️ Tech Stack & Tools I Used
* **Database Work:** SQL via **DBeaver** (used this to query, filter, and verify millions of rows of data before moving to visuals).
* **Data Visualization:** **Power BI Desktop** (handled all the data modeling, Power Query transformations, DAX formulas, and built the final interactive dashboard here).
* **Documentation:** GitHub Markdown (for putting together this clean project breakdown).

---

## 🖥️ A Quick Look at the Work

### 1. Cracking the Logic in SQL (DBeaver)
Before jumping straight into the charts, I used SQL to run aggregations, check trip durations, and make sure the backend numbers were absolutely spot on. 
![DBeaver SQL Query Verification](dbeaver_sql_query.png)

### 2. The Final Interactive Power BI Dashboard
This is the executive layout designed to give the marketing team clear, actionable insights at a single glance.
![Cyclistic Dashboard Preview](dashboard_preview.png)

---

## The Real-World Problems I Solved
* Spun through millions of rows of data to map out peak hours, popular days of the week, and seasonal trends.
* Broke down the exact behavioral differences between people who just buy single passes vs. those with annual subscriptions.
* Provided clear, data-backed recommendations to help the business boost its conversion rates.

---

## My Technical Workflow (What I Actually Did)
* **Data Cleaning:** Imported the raw trip data into Power Query to fix broken names, clean up null values, and get rid of any weird formatting anomalies.
* **UI/UX Optimization:** Cleaned up the dashboard layout by removing messy high-contrast borders and adding simple, easy-to-use button slicers for a smooth user experience.
* **DAX & Data Modeling:** Wrote custom DAX measures to dynamically calculate metrics like total trip counts, average ride times, and the percentage split between user types.

---

## Key Takeaways from the Data
* **Weekdays vs. Weekends:** Casual riders massive spike on weekends, meaning they mostly ride for fun or leisure. On the flip side, annual members are super consistent during the weekdays—clearly using the bikes for their daily office commutes.
* **The Summer Rush:** June through August brings in the heaviest traffic for both user segments. This is the absolute best window for any new marketing push or discount campaigns.
* **Bike Choices:** Tracking how people split between classic and electric bikes gives a clear view of user habits, which helps a lot with better fleet distribution.

---
*Built with 💻 and ☕ by Ashutosh Saini.*
