

# 📁 **Employee Management System (SQL)**

A simple and structured SQL-based ** Employee Management System** that demonstrates real-world database operations such as creating tables, applying constraints, performing CRUD operations, joins, and aggregate queries.

---

## 🚀 ** Features**


* Creating database schema
* Implementing **Primary Key (PK)** and **Foreign Key (FK)** relationships
* Inserting sample data
* Updating and deleting records
* Performing analysis using **aggregate functions**
* Displaying combined data using **JOIN** operations

This is ideal for anyone learning SQL fundamentals and database handling.

---

## 📂 **Database Structure**

### **1. Department Table**

| Field     | Type        | Constraint       |
| --------- | ----------- | ---------------- |
| dept_id   | INT         | PRIMARY KEY      |
| dept_name | VARCHAR(50) | UNIQUE, NOT NULL |

### **2. Employee Table**

| Field   | Type          | Constraint                                  |
| ------- | ------------- | ------------------------------------------- |
| emp_id  | INT           | PRIMARY KEY                                 |
| name    | VARCHAR(100)  | NOT NULL                                    |
| salary  | DECIMAL(10,2) | CHECK (salary > 0)                          |
| doj     | DATE          | —                                           |
| dept_id | INT           | FOREIGN KEY (References Department.dept_id) |

---

## 🧩 **Features**

✔ Create and manage Departments
✔ Add new Employees
✔ Update employee details
✔ Delete employee records
✔ View all employees
✔ View high-salary employees
✔ JOIN to display employee + department
✔ Aggregate salary reports (SUM, AVG, GROUP BY, HAVING)

---

## 🛠 **SQL Operations Included**

### ➤ **Create Database**

```sql
CREATE DATABASE Company;
USE Company;
```

### ➤ **Create Tables with PK & FK**

```sql
CREATE TABLE Department(
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE Employee(
    emp_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    salary DECIMAL(10,2) CHECK (salary>0),
    doj DATE,
    dept_id INT,
    FOREIGN KEY (dept_id) REFERENCES Department(dept_id)
);
```

---

## 📝 **Insert Data**

```sql
INSERT INTO Department (dept_id, dept_name)
VALUES (1,'HR'), (2,'Engineering'), (3,'Sales');

INSERT INTO Employee (emp_id, name, salary, doj, dept_id)
VALUES
(101,'Aman',60000,'2020-01-10',2),
(102,'Amit',50000,'2021-03-10',1),
(103,'Priya',70000,'2019-04-10',2),
(104,'Rohit',40000,'2018-07-10',3),
(105,'Sumit',30000,'2020-03-10',1),
(106,'Dipak',40000,'2021-09-10',2),
(107,'Ankit',27000,'2021-09-10',3);
```

---

## 🔍 **Read Data (SELECT Queries)**

### ➤ View all departments

```sql
SELECT * FROM Department;
```

### ➤ View employees with salary filter

```sql
SELECT name, salary 
FROM Employee 
WHERE salary > 50000 
ORDER BY salary DESC;
```

---

## ✏ **Update Records**

```sql
UPDATE Employee
SET salary = 65000
WHERE emp_id = 104;
```

---

## ❌ **Delete Records**

```sql
DELETE FROM Employee WHERE emp_id = 107;
```

---

## 📊 **Aggregate Reports**

### ➤ Total salary per department

```sql
SELECT dept_id, SUM(salary) AS total_salary
FROM Employee
GROUP BY dept_id;
```

### ➤ Average salary (departments with avg > 50k)

```sql
SELECT dept_id, AVG(salary) AS avg_salary
FROM Employee
GROUP BY dept_id
HAVING AVG(salary) > 50000;
```

---

## 🔗 **JOIN Operation**

### ➤ Display Employees with Department Names

```sql
SELECT 
  e.emp_id,
  e.name AS employee_name,
  e.salary,
  d.dept_name AS department_name
FROM Employee AS e
JOIN Department d ON e.dept_id = d.dept_id;
```

---

## 📦 **File Included**

* `Employee Management System.sql`
  Contains all SQL queries (schema + operations + sample data)

---


