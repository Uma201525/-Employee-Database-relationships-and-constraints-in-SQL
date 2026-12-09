# Employee Database SQL Queries & Practice (`employee_db`)

A collection of MySQL practice queries covering schema design, filtering, sorting, aggregations, joins, and window functions on the `employee_db` dataset.

---

## Database Schema & Relationships

The database consists of three related tables: `departments`, `location`, and `employees`[cite: 1].

### Tables

* **`departments`**
  * `department_id` (`INT`, Primary Key)
  * `department_name` (`VARCHAR(100)`)
* **`location`**
  * `location_id` (`INT`, Primary Key, Auto Increment)
  * `location_name` (`VARCHAR(100)`)
* **`employees`**
  * `employee_id` (`INT`, Primary Key)
  * `employee_name` (`VARCHAR(100)`)
  * `gender` (`ENUM('male', 'female', 'others')`)
  * `age` (`INT`)
  * `hire_date` (`DATE`, Default `(CURRENT_DATE())`)
  * `designation` (`VARCHAR(100)`)
  * `salary` (`DECIMAL(10,2)`)
  * `department_id` (`INT`, Foreign Key -> `departments.department_id`)
  * `location_id` (`INT`, Foreign Key -> `location.location_id`)[cite: 1]

### Setup Script

```sql
CREATE DATABASE IF NOT EXISTS employee_db;
USE employee_db;

CREATE TABLE IF NOT EXISTS departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100)
);

CREATE TABLE IF NOT EXISTS location (
    location_id INT PRIMARY KEY AUTO_INCREMENT,
    location_name VARCHAR(100)
);

CREATE TABLE IF NOT EXISTS employees (
    employee_id INT PRIMARY KEY,
    employee_name VARCHAR(100),
    gender ENUM("male", "female", "others"),
    age INT,
    hire_date DATE DEFAULT (CURRENT_DATE()),
    designation VARCHAR(100),
    salary DECIMAL(10,2),
    department_id INT,
    location_id INT,
    FOREIGN KEY (department_id) REFERENCES departments(department_id),
    FOREIGN KEY (location_id) REFERENCES location(location_id)
);
```[cite: 1]

---

## SQL Queries Included

### 1. Distinct Values & Aliases
* Retrieve unique salary values (`DISTINCT`)[cite: 2].
* Rename output columns using column aliases (`AS`) such as `Employee_age` and `Employee_salary`[cite: 2].

### 2. Filtering (`WHERE` & Operators)
* Filter employees by salary and hire date (`salary > 50000 AND hire_date < '2016-01-01'`)[cite: 3].
* Check for missing values using `IS NULL` (`WHERE designation IS NULL`)[cite: 3].

### 3. Sorting & Limiting
* Sort records in ascending (`ASC`) and descending (`DESC`) order using `ORDER BY`[cite: 4].
* Limit returned rows with `LIMIT 5`[cite: 5].

### 4. Aggregations & Grouping (`GROUP BY` / `HAVING`)
* Calculate totals and minimums using `SUM(salary)` and `MIN(age)`[cite: 5, 6].
* Group records by `location_id` to find `MAX(salary)`[cite: 6].
* Filter designations (`WHERE designation = 'analyst'`) and compute `AVG(salary)`[cite: 7].
* Filter grouped departments using `HAVING COUNT(*) < 3`[cite: 7].
* Filter female employees by location and average age using `WHERE gender = 'female'` and `GROUP BY location_id HAVING AVG(age) < 30`[cite: 8].

### 5. Joins
* **`INNER JOIN`**: Match employees with their department names (`employees` and `departments`)[cite: 8].
* **`LEFT JOIN`**: Count employees per department, including departments with zero matching employees[cite: 9].
* **`RIGHT JOIN`**: List locations and assigned employees from `location`[cite: 9].
* **`CROSS JOIN`**: Generate combinations of department names and location names[cite: 10].
* **`SELF JOIN`**: Pair employees sharing the same `department_id` while excluding self-matches (`e1.employee_id <> e2.employee_id`)[cite: 10].

### 6. Window Functions
* **`RANK()`**: Rank employees overall by salary in descending order (`OVER (ORDER BY salary DESC)`)[cite: 11].
* **`DENSE_RANK()`**: Rank employees by salary within each department (`OVER (PARTITION BY department_id ORDER BY salary DESC)`)[cite: 11].
* **Running Total (`SUM() OVER`)**: Calculate cumulative salary per department ordered by salary descending[cite: 12].

```sql
-- Sample Window Function Queries
SELECT employee_name, salary,
       RANK() OVER (ORDER BY salary DESC) AS salary_rank
FROM employees;

SELECT employee_name, department_id, salary,
       DENSE_RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS department_salary_rank
FROM employees;

SELECT employee_name, department_id, salary,
       SUM(salary) OVER (PARTITION BY department_id ORDER BY salary DESC) AS running_total
FROM employees;
```[cite: 11, 12]

---

