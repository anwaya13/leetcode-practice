# 175. Combine Two Tables

**Difficulty:** Easy  
**Language:** SQL  
**Query File:** [solution.sql](./solution.sql)

## Problem
Write a solution to report the first name, last name, city, and state of each person in the `Person` table. If the address of a `personId` is not present in the `Address` table, report `null` instead. Return the result table in any order.

**Tables:**
- `Person` (`personId`, `lastName`, `firstName`)
- `Address` (`addressId`, `personId`, `city`, `state`)

## How I Solved It
Think of it like having two separate lists on paper:
1. A main attendance sheet of people (`Person`).
2. A second sheet with addresses (`Address`)—except some people forgot to write their address down.

We want one combined table that shows **every single person** from the first sheet, along with their city and state if they have one.

- **`FROM Person p` and `LEFT JOIN Address a`**: Putting `Person` on the left and using `LEFT JOIN` means *"keep everyone from the Person list, no matter what."* If a person has a match in `Address`, pull in their city and state. If they don't, just leave those spots blank (`null`).
- **`ON p.personId = a.personId`**: Tells SQL how to match the two sheets together by lining up the same `personId` on both sides.
- **`p` and `a`**: Just quick nicknames (aliases) so we don't have to keep typing the full table names.
- **`SELECT ...`**: Picks only the four columns the question asked for: `firstName`, `lastName`, `city`, and `state`.

## Solution (SQL)

```sql
SELECT 
    p.firstName, 
    p.lastName, 
    a.city, 
    a.state
FROM Person p
LEFT JOIN Address a
    ON p.personId = a.personId;