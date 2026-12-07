## Duplicate values

### SQL
```sql

Select Department,count(*) from employees
Group by Department
Having count(*)>1
```

### LINQ
```linq
        int[] numbers = { 500, 500, 400, 300, 200, 100, 100 };

        var duplicates = numbers
            .GroupBy(x => x)
            .Where(y => y.Count() > 1)
            .Select(z => z.Key);

        foreach (var item in duplicates)
        {
            Console.WriteLine(item);
        }
