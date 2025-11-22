---
tags:
  - sql
  - cheat-sheet
  - basics
---
# 🗂️ SQL Cheat Sheet

## 📌 1. Database Basics

```sql
-- Show all databases (schemas in Oracle)
SELECT username FROM all_users;

-- Switch database (Oracle uses schemas)
ALTER SESSION SET CURRENT_SCHEMA = my_schema;
```

---

## 📌 2. Table Operations

```sql
-- Create Table
CREATE TABLE employees (
    id NUMBER PRIMARY KEY,
    name VARCHAR2(100),
    hire_date DATE,
    salary NUMBER(10,2)
);

-- Drop Table
DROP TABLE employees;

-- Alter Table (add a column)
ALTER TABLE employees ADD department VARCHAR2(50);

-- Rename Table
ALTER TABLE employees RENAME TO staff;
```

---

## 📌 3. Insert, Update, Delete

```sql
-- Insert single row
INSERT INTO employees (id, name, hire_date, salary)
VALUES (1, 'Ali', SYSDATE, 5000);

-- Insert multiple rows
INSERT ALL
  INTO employees (id, name, hire_date, salary) VALUES (2, 'Sara', SYSDATE, 6000)
  INTO employees (id, name, hire_date, salary) VALUES (3, 'Omar', SYSDATE, 7000)
SELECT * FROM dual;

-- Update row
UPDATE employees
SET salary = salary * 1.1
WHERE id = 1;

-- Delete row
DELETE FROM employees WHERE id = 3;
```

---

## 📌 4. Select Queries

```sql
-- Basic
SELECT * FROM employees;

-- Select specific columns
SELECT name, salary FROM employees;

-- Filtering
SELECT * FROM employees WHERE salary > 5000;

-- Sorting
SELECT * FROM employees ORDER BY salary DESC;

-- Aliases
SELECT name AS employee_name, salary AS monthly_income FROM employees;

-- DISTINCT
SELECT DISTINCT department FROM employees;
```

---

## 📌 5. Joins

```sql
-- INNER JOIN
SELECT e.name, d.department_name
FROM employees e
JOIN departments d ON e.department_id = d.id;

-- LEFT JOIN
SELECT e.name, d.department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;

-- RIGHT JOIN
SELECT e.name, d.department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;

-- FULL OUTER JOIN
SELECT e.name, d.department_name
FROM employees e
FULL OUTER JOIN departments d ON e.department_id = d.id;
```

---

## 📌 6. Aggregation & Grouping

```sql
-- Aggregate functions
SELECT COUNT(*), AVG(salary), MAX(salary), MIN(salary), SUM(salary)
FROM employees;

-- GROUP BY
SELECT department, AVG(salary)
FROM employees
GROUP BY department;

-- HAVING (filters groups, not rows)
SELECT department, COUNT(*)
FROM employees
GROUP BY department
HAVING COUNT(*) > 5;
```

---

## 📌 7. Subqueries

```sql
-- Simple Subquery
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- IN Subquery
SELECT name
FROM employees
WHERE department_id IN (SELECT id FROM departments WHERE location = 'Algiers');
```

---

## 📌 8. Set Operators

```sql
SELECT name FROM employees
UNION
SELECT name FROM managers;

SELECT name FROM employees
INTERSECT
SELECT name FROM managers;

SELECT name FROM employees
MINUS
SELECT name FROM managers;
```

---

## 📌 9. Constraints

```sql
CREATE TABLE employees (
    id NUMBER PRIMARY KEY,
    email VARCHAR2(100) UNIQUE,
    salary NUMBER CHECK (salary > 0),
    department_id NUMBER NOT NULL,
    CONSTRAINT fk_department FOREIGN KEY (department_id) REFERENCES departments(id)
);
```

---

## 📌 10. Indexes & Views

```sql
-- Index
CREATE INDEX idx_salary ON employees(salary);

-- View
CREATE VIEW high_salary_employees AS
SELECT name, salary FROM employees WHERE salary > 5000;

-- Drop View
DROP VIEW high_salary_employees;
```

---

## 📌 11. Transactions

```sql
-- Start transaction (implicit in Oracle)
UPDATE employees SET salary = salary * 1.05 WHERE department = 'IT';

-- Commit changes
COMMIT;

-- Rollback changes
ROLLBACK;

-- Savepoint
SAVEPOINT before_raise;
UPDATE employees SET salary = salary + 1000 WHERE department = 'HR';
ROLLBACK TO before_raise;
```

---

## 📌 12. Oracle-Specific Goodies

```sql
-- Get current date/time
SELECT SYSDATE FROM dual;

-- Get username
SELECT USER FROM dual;

-- ROWNUM (for limiting)
SELECT * FROM employees WHERE ROWNUM <= 10;

-- Fetch first N rows (newer syntax)
SELECT * FROM employees FETCH FIRST 10 ROWS ONLY;

-- NVL (null handling)
SELECT NVL(commission, 0) FROM employees;

-- String concat
SELECT first_name || ' ' || last_name FROM employees;
```

---
