# Short Response: SQL Basics

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a database? Why do we use one instead of storing data in a JavaScript array on your server?

**Your answer:**
A database is a collection of structured data that is stored persistently so it can be retrieved and managed. On the other hand, a JavaScript array is stored in memory and is lost when the server stops running. Databases keep data saved long-term on disk, allowing multiple users to safely access and modify it without losing information.
---

## Question 2

What is a primary key? Why does every table need one?

**Your answer:**
A primary key is a column that uniquely identifies each row in a table. Every table needs one so that rows can be told apart. Without it, there's no way to reference or update a specific record. For example, using age as a primary key in a students table would not be correct since multiple students can share the same age. A better choice would be a student_id because it is unique for each student and does not change.
---

## Question 3

In one sentence, describe what this query does in plain English:

```sql
SELECT * FROM books WHERE genre = 'fiction' ORDER BY year DESC LIMIT 5;
```

Aim for something like: *"It returns the 5 most recently published fiction books."*

**Your answer:**
It returns the 5 most recently published fiction books.
---

## Question 4

Why is it dangerous to run `DELETE FROM books` without a `WHERE` clause? What does it actually do?

**Your answer:**
It is dangerous because there is no way to filter or limit how many rows are deleted. This can result in all your data being removed. Without a `WHERE` clause, `DELETE FROM` books deletes every single row in the table, resulting in an empty table.
---

## Question 5

What is the difference between `ORDER BY` and `LIMIT`? Could you use one without the other? Give an example to support your answer.

**Your answer:**
`ORDER BY` is used to sort the result set by one or more columns in ascending or descending order, while `LIMIT` restricts the number of rows returned in the result.

Yes, you can use one without the other, but it’s useful to use both together if you want to sort by a certain column and return a specific number of rows. If you use `LIMIT` without `ORDER BY`, the result will not be in any guaranteed order.
Here is an example below:
```sql
SELECT * FROM movies
WHERE year > 2000
LIMIT 5;
```
The query will return 5 rows with no guaranteed order.

```sql
SELECT * FROM movies
WHERE year > 2000
ORDER BY year DESC;
```
This query returns all rows sorted by year in descending order, showing that `ORDER BY` can be used without `LIMIT`.
