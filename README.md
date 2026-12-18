# Coffee Sales Analytics & Visualization: Project Pitch

**Course:** Data Analytic and Virtualization  
**Author:** [Keo Sreyheng]  
**Dataset Source:** Coffee Sales Dataset on Kaggle (`Coffe_sales.csv`, ~3,530 transaction records)  
**Timeline:** December 2026  

---

## 1. Topic & Dataset

This project examines cafe transaction data to understand customer ordering habits, revenue drivers, and peak operating periods in coffee retail. Analyzing sales records helps cafe operators plan staffing, manage inventory, and time promotions around periods of higher demand. The dataset is a public CSV file on Kaggle ([Coffee Sales Dataset](https://www.kaggle.com/datasets/navjotkaushal/coffee-sales-dataset)) containing roughly 3,530 purchase records with timestamps, drink names, payment types, and transaction amounts.

- **Dataset Title & Source:** Coffee Sales Dataset (`Coffe_sales.csv`) — [Kaggle Dataset Link](https://www.kaggle.com/datasets/navjotkaushal/coffee-sales-dataset)
- **Coverage & Granularity:** Transaction-level cafe sales records (one row per purchase) across dates, hours of the day, weekdays, and months.
- **Data Access & Notes:** Public CSV dataset; planned checks include missing values, duplicate rows, date/time parsing, and currency/amount validation.

---

## 2. Three Measurable Analytical Questions

1. **Drink Revenue & Volume Comparison:** Which coffee items (`coffee_name`) generate the highest total revenue (`money`) and transaction count, and how much does revenue differ between the top three drinks and the remaining menu items?
2. **Time-of-Day & Weekly Demand Trend:** How do average transaction amount (`money`) and order volume change across times of day (`Time_of_Day` / `hour_of_day`) and days of the week (`Weekday`)?
3. **Payment Method & Monthly Pattern:** Does average spend per transaction (`money`) differ between payment modes (`cash_type`), and how do monthly sales totals (`Month_name`) shift across the recorded period?

---

## 3. Data Dictionary (Five Key Columns)

| Column Name | Data Type | Role in Analysis | Description & Expected Values |
| :--- | :--- | :--- | :--- |
| `Date` | `date` | Time / Trend | Date of the coffee purchase transaction (`YYYY-MM-DD`). |
| `Time_of_Day` | `string` | Group / Time | Categorized period of purchase (e.g., `Morning`, `Afternoon`, `Night`). |
| `coffee_name` | `string` | Group / Category | Name of the beverage purchased (e.g., `Latte`, `Americano`, `Hot Chocolate`). |
| `cash_type` | `string` | Group / Segment | Payment method used for the order (e.g., `cash` or `card`). |
| `money` | `float` | Metric / Target | Amount spent per transaction in the dataset's recorded currency units. |

---

## 4. Planned Analysis & Visualization

- **Cleaning & Validation:** Check for missing or null values, remove exact duplicate transactions, verify non-negative `money` values, and ensure chronological ordering using date/time fields.
- **Planned Visualizations:** Build a horizontal bar chart of total revenue and order count by `coffee_name` (Question 1), a time-of-day/weekday summary chart of average spend and volume (Question 2), and a monthly revenue trend chart segmented by `cash_type` (Question 3).
- **Originality & Academic Integrity:** All text, analysis steps, and visualizations in this repository are written originally for this course assignment.
