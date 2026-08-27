# IBM SkillsBuild Batch Management System

## 📌 Project Overview

The **IBM SkillsBuild Batch Management System** is a MySQL-based database project designed to manage and analyze learner information across different training batches.

The project demonstrates how SQL can be used to store learner data, retrieve specific information, analyze performance, compare batches, and generate useful insights from a student database.

The project mainly works with two batches:

* **LITE Batch** – the main learner dataset
* **DEEP Batch** – a smaller subset of learners from the LITE batch

The database contains learner details such as names, email IDs, regions, marks, courses, beneficiary information, and other batch-related information.

---

## 🎯 Objectives

The main objectives of this project are to:

* Manage learner information using MySQL
* Retrieve specific learner records
* Filter learners based on different conditions
* Analyze learner performance using marks
* Compare LITE and DEEP batch information
* Perform calculations using aggregate functions
* Group and analyze learners by region
* Handle missing/NULL values
* Rank learners based on their marks
* Demonstrate SQL joins and subqueries
* Safely perform `UPDATE` and `DELETE` operations
* Apply SQL concepts to a practical batch-management scenario

---

## 🗂️ Database Structure

The project uses learner tables representing the IBM SkillsBuild training batches.

### LITE Batch

The LITE batch contains the main learner dataset.

It includes information such as:

* Learner ID
* First Name
* Last Name
* Email ID
* Region
* Marks
* Course information
* Beneficiary information
* Other learner details

### DEEP Batch

The DEEP batch represents a smaller subset of learners from the LITE batch.

This allows the project to demonstrate relationships between the two datasets using SQL joins.

---

# 🛠️ SQL Concepts Demonstrated

## 1. SELECT

Used to retrieve required columns from the learner table.

Example:

```sql
SELECT learner_id,
       first_name,
       last_name,
       email_id,
       region,
       marks
FROM lite_batch;
```

**In simple words:**
This tells MySQL which information we want to see.

---

## 2. WHERE

Used to filter records based on a condition.

Example:

```sql
SELECT *
FROM lite_batch
WHERE marks > 75;
```

**In simple words:**
Show only learners whose marks are above 75.

---

## 3. AND / OR

Used when multiple conditions need to be applied.

```sql
WHERE marks > 75
AND region = 'South';
```

`AND` means both conditions must be satisfied.

```sql
WHERE region = 'South'
OR region = 'East';
```

`OR` means either condition can be satisfied.

---

## 4. BETWEEN

Used to find values within a particular range.

```sql
SELECT *
FROM lite_batch
WHERE marks BETWEEN 70 AND 85;
```

**In simple words:**
Find learners whose marks fall between 70 and 85.

---

## 5. IN

Used when we want to match a column against multiple possible values.

```sql
WHERE beneficiary_state IN ('West Bengal', 'Bihar', 'Odisha', 'Jharkhand');
```

**In simple words:**
Instead of writing several `OR` conditions, we can provide a list of acceptable values.

---

## 6. LIKE

Used for searching text patterns.

Examples:

```sql
WHERE first_name LIKE 'A%';
```

Finds names beginning with **A**.

```sql
WHERE first_name LIKE '%a';
```

Finds names ending with **a**.

```sql
WHERE first_name LIKE '%an%';
```

Finds names containing **"an"**.

---

## 7. ORDER BY

Used to sort results.

```sql
SELECT *
FROM lite_batch
ORDER BY marks DESC;
```

**In simple words:**
Show learners from highest marks to lowest marks.

The project also demonstrates sorting by **region first and marks second**.

---

## 8. LIMIT

Used to restrict the number of rows returned.

```sql
SELECT *
FROM lite_batch
ORDER BY marks DESC
LIMIT 3;
```

**In simple words:**
Show only the top 3 learners based on marks.

---

## 9. DISTINCT

Used to remove duplicate values.

```sql
SELECT DISTINCT region
FROM lite_batch;
```

**In simple words:**
Show each region only once.

---

# 🔄 Data Modification

## 10. UPDATE

The project demonstrates how learner information can be modified.

A transaction is used so that the change can safely be tested and reversed.

```sql
START TRANSACTION;

UPDATE lite_batch
SET remarks = 'Temporary SQL Update Test'
WHERE learner_id = '...';

ROLLBACK;
```

**Why use ROLLBACK?**

It allows us to test the update without permanently changing the original data.

---

## 11. DELETE

The project also demonstrates the `DELETE` operation safely using a non-existent test learner ID.

```sql
DELETE FROM lite_batch
WHERE learner_id = 'TEST-DELETE-000';
```

Since the test ID does not represent a real learner, no actual learner is removed.

---

# 🔗 SQL JOINS

## 12. INNER JOIN

Used to find learners that exist in both datasets.

```sql
SELECT ...
FROM lite_batch l
INNER JOIN lite_deep_batch d
ON l.learner_id = d.learner_id;
```

**In simple words:**
Show learners who are present in both LITE and DEEP.

---

## 13. LEFT JOIN

Used to keep all learners from the LITE batch, even if they do not appear in the DEEP batch.

```sql
SELECT ...
FROM lite_batch l
LEFT JOIN lite_deep_batch d
ON l.learner_id = d.learner_id;
```

**In simple words:**
Start with everyone in LITE and show their DEEP information when it exists.

---

# 📊 Aggregate Functions

The project demonstrates several SQL functions used for numerical analysis.

### COUNT

Counts records.

```sql
SELECT COUNT(*)
FROM lite_batch;
```

The project output shows **100 LITE learners** and **20 DEEP learners**.

### SUM

Calculates the total.

```sql
SELECT SUM(marks)
FROM lite_batch;
```

Total marks in the LITE batch: **7,163**.

### AVG

Calculates the average.

```sql
SELECT AVG(marks)
FROM lite_batch;
```

Average LITE batch marks: **71.63**.

### MIN / MAX

Finds the lowest and highest values.

The project output shows:

* Minimum marks: **50**
* Maximum marks: **99**

---

# 📈 GROUP BY

Used to divide learners into groups and perform calculations for each group.

Example:

```sql
SELECT region,
       AVG(marks) AS average_marks
FROM lite_batch
GROUP BY region
ORDER BY average_marks DESC;
```

**In simple words:**
Calculate the average marks separately for every region.

This makes it possible to compare learner performance across regions.

---

# 🔍 HAVING

`HAVING` is used to filter groups after `GROUP BY`.

Example:

```sql
SELECT region,
       COUNT(*) AS learner_count,
       AVG(marks) AS average_marks
FROM lite_batch
GROUP BY region
HAVING COUNT(*) > 20;
```

**In simple words:**
First create groups by region, then keep only regions having more than 20 learners.

---

# 🧠 CASE Expression

The project uses `CASE` to classify learners according to their marks.

For example, marks can be converted into performance categories such as:

* Excellent
* Good
* Average
* Needs Improvement

**In simple words:**
Instead of looking at a number like `91`, SQL can tell us that the learner belongs to a particular performance category.

---

# ⚠️ NULL Handling

The project demonstrates how SQL handles missing information.

For example, **Course 3 is intentionally blank for the DEEP subset**, which provides a practical example of dealing with `NULL` values.

The project also checks for learners without an EWS document.

**In simple words:**
`NULL` means information is missing or not available. SQL provides special operators and functions to work with such data.

---

# 🔎 Subquery

The project uses a subquery to identify learners whose marks are above the overall average.

Conceptually:

```sql
SELECT ...
FROM lite_batch
WHERE marks >
      (
          SELECT AVG(marks)
          FROM lite_batch
          WHERE marks IS NOT NULL
      );
```

**In simple words:**
First calculate the overall average, then find learners who scored higher than that average.

---

# 🥈 Second-Highest Marks

The project also demonstrates how to find the second-highest marks.

This is useful when creating rankings or identifying the next-highest performer after the top scorer.

---

# 🏆 DENSE_RANK()

The project uses the `DENSE_RANK()` window function to rank learners.

Example:

```sql
DENSE_RANK() OVER (
    ORDER BY marks DESC
)
```

The query can then be used to identify the top 3 learners.

**In simple words:**
Instead of manually sorting learners, SQL automatically assigns a rank based on their marks.

---

# 🌍 PARTITION BY

`PARTITION BY` is used to rank learners **within each region**.

Conceptually:

```sql
DENSE_RANK() OVER (
    PARTITION BY region
    ORDER BY marks DESC
)
```

**In simple words:**
Rather than ranking everyone together, SQL starts a separate ranking for every region.

This is useful for comparing the best-performing learners within individual regions.

---

# 📌 Key Results

Some important results obtained from the project include:

| Analysis            | Result |
| ------------------- | -----: |
| LITE learners       |    100 |
| DEEP learners       |     20 |
| Learners with marks |    100 |
| Total LITE marks    |  7,163 |
| Average LITE marks  |  71.63 |
| Minimum marks       |     50 |
| Maximum marks       |     99 |

---

# 💡 Business / Real-World Use

Although this is an academic SQL project, the same concepts can be applied to real-world student or employee management systems.

For example, an organization could use SQL to:

* Track learner enrollment
* Monitor performance
* Compare different batches
* Identify high-performing learners
* Find learners requiring additional support
* Compare regional performance
* Track course participation
* Identify missing documentation
* Generate management reports
* Create dashboards using SQL-generated data

---

# 📁 Project Files

```text
IBM-SkillsBuild-Batch-Management-System/
│
├── IBM_GIZ_LITE_DEEP_COMPLETE_WITH_MARKS_FULL_PROJECT2.sql
│
├── IBM_SkillsBuild_Batch_Management_System_Presentation.pptx
│
└── README.md
```

### SQL File

Contains the complete MySQL project and queries demonstrating the different SQL operations.

### Presentation

Contains a simplified explanation of the project, SQL operations, results, and practical applications.

---

# 🧰 Tools Used

* **MySQL**
* **MySQL Workbench**
* **SQL**
* **Microsoft PowerPoint / Canva** for project presentation

---

# 📚 SQL Skills Covered

`SELECT` · `WHERE` · `AND` · `OR` · `BETWEEN` · `IN` · `LIKE` · `ORDER BY` · `LIMIT` · `DISTINCT` · `UPDATE` · `DELETE` · `TRANSACTION` · `ROLLBACK` · `INNER JOIN` · `LEFT JOIN` · `COUNT` · `SUM` · `AVG` · `MIN` · `MAX` · `GROUP BY` · `HAVING` · `CASE` · `NULL Handling` · `Subqueries` · `DENSE_RANK()` · `PARTITION BY`

---

# 👩‍💻 Authors

**Sadia Uzma Ashrafi**
**Tuhin Roy**
**Saniya Mumtaz**

---

## ⭐ Project Highlights

This project demonstrates the progression from **basic SQL queries to advanced analytical SQL techniques**.

It combines:

**Data Retrieval → Filtering → Sorting → Data Modification → Joins → Aggregation → Grouping → Conditional Logic → Subqueries → Window Functions**

making it a practical demonstration of SQL skills for a **Data Analyst / Junior Data Analyst** portfolio.

---

## 📄 Project Presentation

The accompanying PowerPoint presentation explains the SQL operations in simple, presentation-friendly language and can be used to demonstrate the project during an interview, viva, or academic presentation.

