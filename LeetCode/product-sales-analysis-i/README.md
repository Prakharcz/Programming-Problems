# Product Sales Analysis I

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Easy |
| **Language** | mysql |
| **Solved On** | December 28, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/product-sales-analysis-i/) |
| **Runtime** | 1062 ms |
| **Memory** | 0B |

## Problem Description

<p>Table: <code>Sales</code></p>

<pre>+-------------+-------+
| Column Name | Type  |
+-------------+-------+
| sale_id     | int   |
| product_id  | int   |
| year        | int   |
| quantity    | int   |
| price       | int   |
+-------------+-------+
(sale_id, year) is the primary key (combination of columns with unique values) of this table.
product_id is a foreign key (reference column) to <code>Product</code> table.
Each row of this table shows a sale on the product product_id in a certain year.
Note that the price is per unit.
</pre>

<p>&nbsp;</p>

<p>Table: <code>Product</code></p>

<pre>+--------------+---------+
| Column Name  | Type    |
+--------------+---------+
| product_id   | int     |
| product_name | varchar |
+--------------+---------+
product_id is the primary key (column with unique values) of this table.
Each row of this table indicates the product name of each product.
</pre>

<p>&nbsp;</p>

<p>Write a solution to report the <code>product_name</code>, <code>year</code>, and <code>price</code> for each <code>sale_id</code> in the <code>Sales</code> table.</p>

<p>Return the resulting table in <strong>any order</strong>.</p>

<p>The result format is in the following example.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<pre><strong>Input:</strong> 
Sales table:
+---------+------------+------+----------+-------+
| sale_id | product_id | year | quantity | price |
+---------+------------+------+----------+-------+ 
| 1       | 100        | 2008 | 10       | 5000  |
| 2       | 100        | 2009 | 12       | 5000  |
| 7       | 200        | 2011 | 15       | 9000  |
+---------+------------+------+----------+-------+
Product table:
+------------+--------------+
| product_id | product_name |
+------------+--------------+
| 100        | Nokia        |
| 200        | Apple        |
| 300        | Samsung      |
+------------+--------------+
<strong>Output:</strong> 
+--------------+-------+-------+
| product_name | year  | price |
+--------------+-------+-------+
| Nokia        | 2008  | 5000  |
| Nokia        | 2009  | 5000  |
| Apple        | 2011  | 9000  |
+--------------+-------+-------+
<strong>Explanation:</strong> 
From sale_id = 1, we can conclude that Nokia was sold for 5000 in the year 2008.
From sale_id = 2, we can conclude that Nokia was sold for 5000 in the year 2009.
From sale_id = 7, we can conclude that Apple was sold for 9000 in the year 2011.
</pre>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: ✅Easiest Basic Sql Solution |4 Approaches| Beginner Level to Advance🏆
**Author**: [@dev_yash_](https://leetcode.com/dev_yash_/)
**Upvotes**: 83 👍
**Link**: [View Original Post](https://leetcode.com/problems/product-sales-analysis-i/solutions/5046579/)

---

# Product Sales Analysis \uD83D\uDCC8 
------------------------------------------------------------------------

## Approach 1: Join \uD83D\uDD17
```
SELECT 
    p.product_name, 
    s.year, 
    s.price
FROM 
    Sales s
JOIN 
    Product p ON s.product_id = p.product_id;
```
	
## Approach 2: Subquery \uD83D\uDCDC	
```

SELECT 
    sub.product_name,
    s.year,
    s.price
FROM 
    Sales s,
    (SELECT 
         p.product_id, 
         p.product_name 
     FROM 
         Product p) sub
WHERE 
    s.product_id = sub.product_id;

```

## Approach 3: CTE (Common Table Expression) \uD83D\uDCCA
```
WITH SaleDetails AS (
    SELECT 
        s.sale_id,
        p.product_name,
        s.year,
        s.price
    FROM 
        Sales s
    JOIN 
        Product p ON s.product_id = p.product_id
)
SELECT 
    product_name,
    year,
    price
FROM 
    SaleDetails;

```

## Approach 4: Using CASE Statement \uD83D\uDEE0\uFE0F
```
SELECT 
    CASE 
        WHEN s.product_id = p.product_id THEN p.product_name
        ELSE \'Unknown\'
    END AS product_name,
    s.year,
    s.price
FROM 
    Sales s
LEFT JOIN 
    Product p ON s.product_id = p.product_id;

```
### STAY COOL STAY DISCIPLINED
![image](https://assets.leetcode.com/users/images/9a474a6b-a87c-405a-b987-2732fcedf06e_1716400175.637965.gif)


</details>
