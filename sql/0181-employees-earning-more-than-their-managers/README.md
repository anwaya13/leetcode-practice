# 181. Employees Earning More Than Their Managers
## Problem
Write a solution to find the employees who earn more than their managers. Return the result table in any order.

**Table:** `Employee` (`id`, `name`, `salary`, `managerId`)

## How I Solved It
Because both employees and their managers live inside the same `Employee` table, I used a **self-join**—basically treating the table like two copies of the same list:

- **`e`** represents the **employee** list.
- **`m`** represents the **manager** list.

Then:
- **`INNER JOIN Employee m ON e.managerId = m.id`**: Lines up each employee with their manager by matching the employee's `managerId` to the manager's `id`. Anyone without a manager (`NULL`) is automatically skipped.
- **`WHERE e.salary > m.salary`**: Keeps only the rows where the employee earns more than their manager.
- **`SELECT e.name AS Employee`**: Returns just the employee's name under the column heading `Employee`.

## Solution (SQL)

```sql
SELECT e.name AS Employee
FROM Employee e
INNER JOIN Employee m
    ON e.managerId = m.id
WHERE e.salary > m.salary;