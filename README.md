<h1 align="center">🍕 Pizza Sales SQL Project</h1>

<p align="center">
</p>

![Pizza Sales Analysis](assets/pizza-sales-banner.png)

## Objective
Analyze pizza sales data (`pizza` schema) across **Basic**, **Intermediate**, and **Advanced** business questions using **MySQL** to uncover order volume, pricing, size/category demand, peak ordering hours, revenue leaders, and cumulative revenue trends.

## Database Tables
- `orders` (`order_id`, `order_date`, `order_time`)
- `order_details` (`order_details_id`, `order_id`, `pizza_id`, `quantity`)
- `pizzas` (`pizza_id`, `pizza_type_id`, `size`, `price`)
- `pizza_types` (`pizza_type_id`, `name`, `category`, `ingredients`)

> **Tip:** Run `USE pizza;` before executing the queries (or qualify every table with `pizza.`) so unqualified references like `pizzas` and `orders` resolve consistently.

## All SQL Queries

```sql
-- ==========================================
-- BASIC QUERIES
-- ==========================================

-- 1. Retrieve the total number of orders placed.
SELECT 
    COUNT(order_id) AS total_orders
FROM
    pizza.orders;

-- 2. Calculate the total revenue generated from pizza sales.
SELECT 
    ROUND(SUM(p.price * od.quantity), 2) AS total_revenue
FROM
    pizzas p
        LEFT JOIN
    order_details od ON od.pizza_id = p.pizza_id;

-- 3. Identify the highest-priced pizza.
SELECT 
    `name`, pt.ingredients, MAX(p.price) AS highest_priced_pizza
FROM
    pizza.pizzas p
        LEFT JOIN
    pizza.pizza_types pt ON p.pizza_type_id = pt.pizza_type_id
GROUP BY `name` , pt.ingredients
ORDER BY highest_priced_pizza DESC
LIMIT 1;

-- 4. Identify the most common pizza size ordered.
SELECT 
    p.size, COUNT(order_id) AS most_common_pizza
FROM
    pizza.pizzas p
        LEFT JOIN
    pizza.pizza_types pt ON p.pizza_type_id = pt.pizza_type_id
        LEFT JOIN
    order_details od ON od.pizza_id = p.pizza_id
GROUP BY p.size
ORDER BY most_common_pizza DESC
LIMIT 1;

-- 5. List the top 5 most ordered pizza types along with their quantities.
SELECT 
    `name`, SUM(quantity) AS quantities
FROM
    order_details od
        LEFT JOIN
    pizzas p ON p.pizza_id = od.pizza_id
        LEFT JOIN
    pizza_types pt ON p.pizza_type_id = pt.pizza_type_id
GROUP BY `name`
ORDER BY quantities DESC
LIMIT 5;

-- ==========================================
-- INTERMEDIATE QUERIES
-- ==========================================

-- 6. Join the necessary tables to find the total quantity of each pizza category ordered.
SELECT 
    pt.category, SUM(od.quantity) AS total_quantity
FROM
    pizza.order_details od
        LEFT JOIN
    pizza.pizzas p ON od.pizza_id = p.pizza_id
        LEFT JOIN
    pizza.pizza_types pt ON pt.pizza_type_id = p.pizza_type_id
GROUP BY pt.category
ORDER BY total_quantity DESC;

-- 7. Determine the distribution of orders by hour of the day.
SELECT 
    HOUR(o.order_time) AS hour_of_the_day,
    COUNT(od.order_id) AS total
FROM
    pizza.orders o
LEFT JOIN order_details od ON o.order_id = od.order_id
GROUP BY hour_of_the_day
ORDER BY total DESC;

-- 8. Join relevant tables to find the category-wise distribution of pizzas.
SELECT
    pt.category,
    SUM(od.quantity) AS total_quantity,
    SUM(SUM(od.quantity)) OVER () AS full_total,
    ROUND(
        SUM(od.quantity) * 100.0 / SUM(SUM(od.quantity)) OVER (),
        2
    ) AS pct_of_total
FROM pizza.order_details AS od
LEFT JOIN pizza.pizzas AS p
    ON od.pizza_id = p.pizza_id
LEFT JOIN pizza.pizza_types AS pt
    ON pt.pizza_type_id = p.pizza_type_id
GROUP BY pt.category
ORDER BY total_quantity DESC;

-- 9. Group the orders by date and calculate the average number of pizzas ordered per day.
SELECT 
    o.order_date,
    ROUND(AVG(od.quantity), 2) AS average_number_of_pizzas
FROM
    pizza.orders o
LEFT JOIN order_details od ON o.order_id = od.order_id
GROUP BY order_date
ORDER BY average_number_of_pizzas DESC;

-- 10. Determine the top 3 most ordered pizza types based on revenue.
SELECT 
    pt.name,
    ROUND(SUM(od.quantity * p.price), 1) AS revenue
FROM
    order_details od
        LEFT JOIN
    pizzas p ON p.pizza_id = od.pizza_id
        LEFT JOIN
    pizza_types pt ON p.pizza_type_id = pt.pizza_type_id
GROUP BY pt.name
ORDER BY revenue DESC
LIMIT 3;

-- ==========================================
-- ADVANCED QUERIES
-- ==========================================

-- 11. Calculate the percentage contribution of each pizza type.
-- (Note: currently calculates share of total quantity; use SUM(od.quantity * p.price) for revenue share.)
SELECT
    pt.name,
    SUM(od.quantity) AS total_quantity,
    SUM(SUM(od.quantity)) OVER () AS full_total,
    ROUND(
        SUM(od.quantity) * 100.0 / SUM(SUM(od.quantity)) OVER (),
        2
    ) AS pct_of_total
FROM pizza.order_details AS od
LEFT JOIN pizza.pizzas AS p
    ON od.pizza_id = p.pizza_id
LEFT JOIN pizza.pizza_types AS pt
    ON pt.pizza_type_id = p.pizza_type_id
GROUP BY pt.name
ORDER BY pct_of_total DESC;

-- 12. Analyze the cumulative revenue generated over time (by hour).
SELECT
    HOUR(o.order_time) AS hours,
    ROUND(SUM(od.quantity * p.price), 2) AS time_revenue,
    ROUND(
        SUM(SUM(od.quantity * p.price)) OVER (ORDER BY HOUR(o.order_time) ASC),
        2
    ) AS cumulative_revenue
FROM order_details AS od
LEFT JOIN orders AS o
    ON o.order_id = od.order_id
LEFT JOIN pizzas AS p
    ON p.pizza_id = od.pizza_id
LEFT JOIN pizza_types AS pt
    ON p.pizza_type_id = pt.pizza_type_id
GROUP BY hours
ORDER BY hours ASC;

-- 13. Determine the top 3 most ordered pizza types based on revenue for each pizza category.
WITH pizza_revenue AS (
    SELECT
        pt.category,
        pt.name,
        ROUND(SUM(od.quantity * p.price), 1) AS revenue
    FROM order_details AS od
    LEFT JOIN pizzas AS p
        ON p.pizza_id = od.pizza_id
    LEFT JOIN pizza_types AS pt
        ON p.pizza_type_id = pt.pizza_type_id
    GROUP BY pt.category, pt.name
),
ranked_pizzas AS (
    SELECT
        category,
        name,
        revenue,
        RANK() OVER (PARTITION BY category ORDER BY revenue DESC) AS rn
    FROM pizza_revenue
)
SELECT
    category,
    name,
    revenue,
    rn
FROM ranked_pizzas
WHERE rn <= 3
ORDER BY category ASC, rn ASC, revenue DESC;
