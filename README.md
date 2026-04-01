# SQL-pizza-sales-project
SQL sales analysis on Pizza Hut dataset —  revenue trends, top sellers &amp; category performance.
# 🍕 Pizza Hut Sales Analysis | SQL Project

## About This Project

I worked on this project to get better at writing real SQL queries — 
not just SELECT * kind of stuff, but actual business questions that 
a restaurant or retail company would care about.

The dataset had 4 tables — orders, order_details, pizzas, and 
pizza_types — and I used MySQL to query across all of them to find 
out what's selling, what's making the most money, and how revenue 
builds up day by day.

Total dataset size: 21,350 orders | $594,946 in revenue analyzed.

---

## What I Was Trying to Find Out

These are the actual questions I wrote queries for:

- How many total orders were placed?
- What was the total revenue generated?
- Which pizza on the menu costs the most?
- What size do customers order the most?
- Which 5 pizzas got ordered the most overall?
- Which category — Classic, Chicken, Supreme, Veggie — 
  sold the highest quantity?
- What are the top 3 pizzas by revenue inside each category?
- How much does each category contribute to total revenue in %?
- How did revenue accumulate day by day over time?
- Which 3 pizzas generated the highest revenue overall?

---

## What I Found

Some results that actually surprised me:

- Large size dominated with 13,475 orders. I expected Medium to 
  be closer but Large was almost 20% ahead.
  
- The Thai Chicken Pizza was the highest revenue generator at 
  $32,805 — even though Pepperoni was the most ordered by quantity.
  This gap between volume and revenue is something I found 
  genuinely interesting.

- Revenue across all 4 categories was surprisingly balanced. 
  Classic led at 27% but Veggie was still at 23%. No single 
  category is carrying the business alone.

- The Greek Pizza is the priciest at $35.95 but it doesn't show 
  up in top sellers — price doesn't always mean popularity.

---

## SQL Concepts I Used

I tried to go beyond basic queries in this one:

- Multi-table JOINs — most queries needed 3 tables joined together
- GROUP BY + ORDER BY for category and size breakdowns
- Subqueries inside SELECT to calculate revenue percentages 
  without a second query
- RANK() OVER(PARTITION BY) to find top 3 per category — 
  this was the trickiest one to get right
- SUM() OVER(ORDER BY date) for cumulative revenue by day
- ROUND(), COUNT(), SUM() throughout

---

## Tools Used

- **MySQL + MySQL Workbench** — all queries written and tested here
- **Canva** — used to build the project presentation/report 
  with the query outputs and results in a clean visual format

---

## Database Structure

Four tables, all linked by IDs:

orders → order_details → pizzas → pizza_types

- orders: order ID, date, time
- order_details: which pizza, how many
- pizzas: size and price
- pizza_types: name, category, ingredients

---

## Honest Note

This was a learning project. The dataset is publicly available 
and commonly used for SQL practice. What I focused on was making 
sure every query had a real business reason behind it — not just 
writing syntax for the sake of it.

If you run these queries on your end and spot something I could 
have done better or more efficiently, feel free to open an issue. 
Always open to feedback.

🙏 Acknowledgments
This project uses Airbnb data sourced from Kaggle.

📸 Screenshots

<img width="1290" height="732" alt="Screenshot 2026-04-02 043809" src="https://github.com/user-attachments/assets/2480a71f-12d7-4cf5-9784-200e86951892" />
<img width="1292" height="731" alt="Screenshot 2026-04-02 043828" src="https://github.com/user-attachments/assets/3493912c-19c4-4d63-83c0-c4551355efef" />
<img width="1295" height="726" alt="Screenshot 2026-04-02 043841" src="https://github.com/user-attachments/assets/6bc749d6-8352-4764-811e-0d3767905946" />




