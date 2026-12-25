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

       //OR

       
int[] numbers = { 1, 2, 3, 4, 5, 3, 3, 4, 2 };
int[] uniqueNumbers = numbers.Distinct().ToArray();
// Result: [1, 2, 3, 4, 5]
```

### C#
```c#

int[] numbers = { 1, 2, 3, 4, 5, 3, 3, 4, 2 };
HashSet<int> uniqueSet = new HashSet<int>(numbers);
int[] uniqueNumbers = uniqueSet.ToArray();
// Result: [1, 2, 3, 4, 5]
