# ADO.NET and Entity Framework (EF) – Interview Notes

> Transcribed from handwritten notes. Question numbers follow your original numbering. "*(no answer in notes)*" marks questions where the page had no answer written.

---

## Part 1: ADO.NET and ORM Basics (Q171–Q178)

### 171) What are the main components of ADO.NET?

1. **DataSet**
   - Gets data from the database.
   - **Disconnected** architecture.
2. **DataAdapter**
   - Bridge between the disconnected DataSet & the actual DB.
3. **DataReader**
   - Allows you to read data returned by a `SELECT` command.
   - **Read-only**
   - **Connected** architecture.

### 172) What is connected & disconnected architecture?
- **DataAdapter** *(DataReader = connected, DataSet = disconnected)*

### 174) What authentication techniques are used to connect to SQL Server?
1. **Windows authentication**
2. **SQL Server authentication**
3. **Azure AD authentication**

### 175) What is ORM? Types?
- **Object-Relational Mapper**
- Mapping objects in your application with DB tables.
- Similar to ADO.NET (purpose).

**Types:**
1. **Entity Framework**
2. **NHibernate**
3. **Dapper**

### 176) What is EF?
- Open-source **ORM** from Microsoft.
- It's a wrapper on .NET *(internally uses ADO.NET)*.
- It **minimizes the coding effort**.

### 177) How will you differentiate ADO.NET from EF?

| | A) Entity Framework | B) ADO.NET |
|---|---|---|
| Code | Simple & short | Bigger |
| SQL | Generates SQL statements **automatically** using LINQ | Have to **write SQL statements** manually |
| Database support | Same code works with different DBs (SQL Server, Oracle, etc.) | Tightly coupled with SQL Server |
| Speed | **Slower**, as it internally uses ADO.NET | **Faster** |

### 178) How does EF work? How to set up?

1. Install the **EF package**.
2. Create a **data model (class)** for the student entity.
3. Create a **database context** (`SchoolContext`) which must **inherit from the `DbContext`** class.
4. Add data to the Student table.

---

## Part 2: DbContext, DbSet, Approaches, Loading (Q179–Q181)

### 179) What is DbContext & DbSet?

```
┌──────────────────┐
│    DbContext     │
│  DbSet<T>        │  ⇄   DB
│  DbSet<T>        │
│  DbSet<T>        │
└──────────────────┘
```

**DbContext**
- A class in EF that helps in creating the **communication between DB & entity class**.

**DbSet**
- Represents an **entity set** that can be used for **create, read, update and delete** operations.

### 180) Application development approaches in EF?

1. **Database First**
   - First create the DB, then you can automatically create entities.
2. **Code First**
   - Write code + **migration**.
3. **Model First**
   - Create a data model using visual tools, then the DB schema from the model.

### 181) Difference between LINQ to SQL and EF?

| LINQ to SQL | Entity Framework |
|---|---|
| Lightweight ORM | Full-featured ORM |
| Supports **only SQL Server** | Supports **multiple DBs** |
| Suitable for **small to medium** size applications | Suitable for **large / complex** applications |

*(Both are ORMs.)*

---

## Data Loading Strategies

### 1) Eager Loading
- Main entity सोबत related entities **एकाच query मध्ये** आणली जातात.
- `.Include()` or `.ThenInclude()`
- **फायदा:** 1 SQL query
- **तोटा:** query slow होऊ शकते.

### 2) Lazy Loading
- Main entity **पहिला load** होते.
- Related data for loop मध्ये आणला जातो *(तेव्हा लागतो तेव्हा)*.
- Entity model मधील properties **`virtual`** करावी लागतात.
- `UseLazyLoadingProxies()` ने enable करावे लागते.

```csharp
public class Employee
{
    public int Id { get; set; }
    public virtual Department Dept { get; set; }
}
```

- **तोटा:** **N+1 query problem**

### 3) Explicit Loading
- Related entity **कधी आणि कशी load करायची** हे developer **manually** ठरवतो.

```csharp
var emp = await _context.Employee...;   // fetch employee

if (needDepartmentData)
{
    await _context.Entry(emp)
        .Reference(e => e.Department)
        .LoadAsync();
}
```

### Quick Comparison

| | Eager | Lazy | Explicit |
|---|---|---|---|
| When related data loads | Together with main entity | When accessed | When developer calls `Load` |
| SQL queries | 1 (can be slow) | Many (N+1 risk) | As needed |
| Key syntax | `Include()` / `ThenInclude()` | `virtual` + `UseLazyLoadingProxies()` | `Entry().Reference().LoadAsync()` |

---

## What happens if a DB table has no primary key in EF?

- जेव्हा DB मध्ये primary key नसते, तेव्हा **EF Core change tracking करू शकत नाही**.
- त्या table ला **`[Keyless]`** किंवा **`HasNoKey()`** द्वारे configure केले जाते.
- असे केल्यावर ती entity **फक्त SELECT (read) साठी** वापरली जाते.
- हे configure न करता आपण जर `Add-Migration` run केले तर **DbContext error** येतो.

## What is the difference between **Func**, **Action** and **Predicate** in C#?
 
## Answer
 
All three are **built-in generic delegates**, used to pass methods around as parameters (commonly as lambdas).
 
- **Func** is used when the method **returns a value**. It takes 0 to 16 input parameters, and the **last generic type is the return type**.
- **Action** is used when the method **returns nothing** (`void`). It also takes 0 to 16 input parameters.
- **Predicate** takes **exactly one** input parameter and **always returns `bool`**, so it's used for checking a condition. It's essentially the same as `Func<T, bool>`.
 
## Example
 
```csharp
Func<int, int, int> add = (a, b) => a + b;           // returns int
Action<string> log = msg => Console.WriteLine(msg);  // returns void
Predicate<int> isEven = n => n % 2 == 0;             // returns bool
 
Console.WriteLine(add(2, 3));   // 5
log("Hello");                   // Hello
Console.WriteLine(isEven(4));   // True
```
 
## Quick Comparison
 
| Delegate       | Inputs    | Returns          | Typical use                    |
|----------------|-----------|------------------|--------------------------------|
| `Func<T, TResult>` | 0 to 16 | a value        | calculations, transformations  |
| `Action<T>`    | 0 to 16   | nothing (`void`) | logging, side effects          |
| `Predicate<T>` | exactly 1 | `bool`           | checking a condition           |
 
## Where They're Used
 
- LINQ methods like `Where` and `Select` take a **Func** (`Where` takes `Func<T, bool>`).
- Older methods like `List<T>.FindAll` and `Array.Find` take a **Predicate**.
 
```csharp
var numbers = new List<int> { 1, 2, 3, 4 };
 
numbers.FindAll(n => n % 2 == 0);   // Predicate<int>
numbers.Where(n => n % 2 == 0);     // Func<int, bool>
```
