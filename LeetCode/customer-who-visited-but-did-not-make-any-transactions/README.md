# Customer Who Visited but Did Not Make Any Transactions

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Easy |
| **Language** | mysql |
| **Solved On** | December 28, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/) |
| **Runtime** | 2095 ms |
| **Memory** | 0B |

## Approach

my solution's runtime is high 

## Problem Description

<p>Table: <code>Visits</code></p>

<pre>+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| visit_id    | int     |
| customer_id | int     |
+-------------+---------+
visit_id is the column with unique values for this table.
This table contains information about the customers who visited the mall.
</pre>

<p>&nbsp;</p>

<p>Table: <code>Transactions</code></p>

<pre>+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| transaction_id | int     |
| visit_id       | int     |
| amount         | int     |
+----------------+---------+
transaction_id is column with unique values for this table.
This table contains information about the transactions made during the visit_id.
</pre>

<p>&nbsp;</p>

<p>Write a&nbsp;solution to find the IDs of the users who visited without making any transactions and the number of times they made these types of visits.</p>

<p>Return the result table sorted in <strong>any order</strong>.</p>

<p>The&nbsp;result format is in the following example.</p>

<p>&nbsp;</p>
<p><strong class="example">Example 1:</strong></p>

<pre><strong>Input:</strong> 
Visits
+----------+-------------+
| visit_id | customer_id |
+----------+-------------+
| 1        | 23          |
| 2        | 9           |
| 4        | 30          |
| 5        | 54          |
| 6        | 96          |
| 7        | 54          |
| 8        | 54          |
+----------+-------------+
Transactions
+----------------+----------+--------+
| transaction_id | visit_id | amount |
+----------------+----------+--------+
| 2              | 5        | 310    |
| 3              | 5        | 300    |
| 9              | 5        | 200    |
| 12             | 1        | 910    |
| 13             | 2        | 970    |
+----------------+----------+--------+
<strong>Output:</strong> 
+-------------+----------------+
| customer_id | count_no_trans |
+-------------+----------------+
| 54          | 2              |
| 30          | 1              |
| 96          | 1              |
+-------------+----------------+
<strong>Explanation:</strong> 
Customer with id = 23 visited the mall once and made one transaction during the visit with id = 12.
Customer with id = 9 visited the mall once and made one transaction during the visit with id = 13.
Customer with id = 30 visited the mall once and did not make any transactions.
Customer with id = 54 visited the mall three times. During 2 visits they did not make any transactions, and during one visit they made 3 transactions.
Customer with id = 96 visited the mall once and did not make any transactions.
As we can see, users with IDs 30 and 96 visited the mall one time without making any transactions. Also, user 54 visited the mall twice and did not make any transactions.
</pre>


##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: Full Explanation unlike any others where they only provide the solution
**Author**: [@Sarah-2002](https://leetcode.com/Sarah-2002/)
**Upvotes**: 1725 👍
**Link**: [View Original Post](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/solutions/3500258/)

---

# Intuition
As a beginner  with Relational SQL --> I\'ll try my best explaning it in simple terms so that other new beginners would benefit and understand as well.

# ** What do we need to find? **
Customers that visited the Mall but didn\'t do any transactions and how many times have they  did that .
Let\'s Break it down:
- We have 2 Tables : rapidly think of joins
- Transactions is NULL : that\'s a condition ! So we need a "WHERE"
- We\'ll also be using a count function which I\'ll be going to  explain in detail

# Approach
1- Select the customer id from the visits table : Because we need to retrive the customers 

2- Use the Count function  and give it a name / name the variable whatever term works with you ... BUT what is the COUNT function though and why do we use it?

# COUNT Function
 - It helps us in counting the number of rows . **In our case we need to count the number of visits as the question clearly states.**
 
 - We **start at the top** because we want all the rows that meet our condition , the condition is that in the where statment 
 
 - We then  **group in the end** , we\'ll get into that later just keep reading .

3- We then **use Left Join** to Join our 2 tables , but on what do we join?
  In our case ,  we\'re joining  on the visit id which is common  !
4- Now after we have  joined our table , we can put the condition in a WHERE clause. 
*PS: The condition always comes at the end after we join and write our query*

5-Finally , we have a **group by **clause . You might be wondering why do we need that?

Let\'s explore why : 
# GROUP BY
- We usually use group by with an aggregate function like :COUNT, SUM, AVG, MAX or MIN etc..
-  What it basically does is that it groups rows sharing the same values in a somehow specified column or columns. 
- In our case , we\'re **using GROUP BY** to group the results by the customer_id, which means that we will get one row for each unique customer_id in the Visits table. We are then using the COUNT function to count the number of visits made by each customer who did not make any transactions.

# A Question you might be asking yourself , after you have just finished reading my explanation :

> I have understood the join and the conditon clause (where) 
 But I don\'t see the significance of using **count** and also **group** ?

**Let me answer that :**

By grouping the results by customer_id, we are telling the database to group all the rows that have the same customer_id together. This way, we can apply the COUNT function to each group separately, which gives us the number of visits made by each customer.

If we didn\'t group the results, the COUNT function would simply count the number of rows in the entire table that match the condition in the WHERE clause, without distinguishing between different customers.




Now that\'s it :) , hope my explanation was clear enough !

# Code
```
# Write your MySQL query statement below

SELECT v.customer_id, COUNT(v.visit_id) AS count_no_trans 
from Visits v 
LEFT JOIN Transactions t 
ON v.visit_id = t.visit_id  
WHERE t.transaction_id IS NULL 
GROUP BY v.customer_id; 


#UPDATE DEC 1ST : we take the t.amount as null
SELECT v.customer_id, COUNT(v.visit_id) AS count_no_trans 
from Visits v 
LEFT JOIN Transactions t 
ON v.visit_id = t.visit_id  
WHERE t.amount IS NULL 
GROUP BY v.customer_id; 
```

</details>
