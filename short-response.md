# Short Response: SQL Basics

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

What is a database? Why do we use one instead of storing data in a JavaScript array on your server?

**Your answer:**
A database is a collection of structured data that is stored persistently so it can be retrieved and managed. In a JavaScript array, all data is lost when the server stops running. Databases can also query and manage data that an array cannot.
---

## Question 2

What is a primary key? Why does every table need one?

**Your answer:**
A primary key is a column that uniquely identifies each row in a table. Every table needs one so that rows can be told apart. Without it, there's no way to reference or update a specific record. For example, having as age primary key for a students table would no be correct since multiple students can share the same age, making this not unique. A better choice would be a student_id.
---

## Question 3

In one sentence, describe what this query does in plain English:

```sql
SELECT * FROM books WHERE genre = 'fiction' ORDER BY year DESC LIMIT 5;
```

Aim for something like: *"It returns the 5 most recently published fiction books."*

**Your answer:**
It returns the top 5 most recently published fiction books.
---

## Question 4

Why is it dangerous to run `DELETE FROM books` without a `WHERE` clause? What does it actually do?

**Your answer:**
It is dangerous because there is no way to filter or limit how many rows are deleted. This can result in all your data being removed. Without a `WHERE` clause, `DELETE FROM` books deletes every single row in the table, resulting in an empty table.
---

## Question 5

What is the difference between `ORDER BY` and `LIMIT`? Could you use one without the other? Give an example to support your answer.

**Your answer:**
`ORDER BY` sorts by a one or more column
`LIMIT` shows how many rows 