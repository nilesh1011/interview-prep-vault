## Nth Highest Salary & Department-Wise Top Salary (SQL & LINQ)

### 1. Nth Highest Salary (SQL - `DENSE_RANK`)

```sql
SELECT DISTINCT salary
FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM Employee
) AS ranked_employees
WHERE rnk = 2;
```
### per department
```sql
	
Select Name,Department,Salary from
  (Select Name,Department,Salary, DENSE_RANK() over
    (PARTITION BY Department Order by Salary DESC) as rnk from Employees
  )as a where rnk =1
```



### LINQ : Hint Sachin Dewakar Or Sachins Father

```linq
	int n = 2; // Nth position
        var nthHighestSalary = employees
            .Select(e => e.Salary)
            .Distinct()
            .OrderByDescending(s => s)
            .Skip(n - 1)
            .FirstOrDefault();
	

