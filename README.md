# Pizza Sales SQL Project

## Objective
Analyze pizza sales data (`pizza` schema) across **Basic**, **Intermediate**, and **Advanced** business questions using **MySQL** to uncover order volume, pricing, size/category demand, peak ordering hours, revenue leaders, and cumulative revenue trends.

## Database Tables
- `orders` (`order_id`, `order_date`, `order_time`)
- `order_details` (`order_details_id`, `order_id`, `pizza_id`, `quantity`)
- `pizzas` (`pizza_id`, `pizza_type_id`, `size`, `price`)
- `pizza_types` (`pizza_type_id`, `name`, `category`, `ingredients`)

> **Tip:** Run `USE pizza;` before executing the queries (or qualify every table with `pizza.`) so unqualified references like `pizzas` and `orders` resolve consistently.

## Basic Queries

### 1. Total Orders Placed
Retrieve the total number of orders placed.
```sql
SELECT 
    COUNT(order_id) AS total_orders
FROM
    pizza.orders;
