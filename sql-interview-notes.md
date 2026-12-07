# SQL – Interview Notes

> Transcribed from handwritten notes. Question numbers follow your original numbering. "*(no answer in notes)*" marks questions where the page had no answer written.

---

## Part 1: Basics, Constraints, Keys, Triggers, Views (Q120–Q131)

### 120) Difference between DBMS and RDBMS
*(no answer in notes)*

### 121) What are constraints & their types?
- Used to specify the **rules of the data** on a table.

1. Primary key
2. Not NULL
3. Foreign key
4. CHECK
5. Default
6. Unique key

### 122) Difference between Primary Key & Unique Key

| | A) Primary Key | B) Unique Key |
|---|---|---|
| NULL values | Can't accept null | Accepts **only one** null value |
| Index | Automatically creates a **clustered index** | Creates a **non-clustered index** |
| Count per table | **One** key per table | **More than one** unique key allowed |

### 123) What are triggers & their types?
- Execute on an **event**.
- Types: **DML**, **DDL**, **LogON**
- DML triggers can be:
  - A) **Instead of**
  - B) **After**

### 124) What is a View?
- Virtual table
- Improves performance
- Hides original table data
- Read operation only

### 125) Difference between `HAVING` & `WHERE` clause

| | WHERE | HAVING |
|---|---|---|
| Position | **Before** `GROUP BY` | **After** `GROUP BY` |
| Aggregate functions | Can **not** contain | Can contain |

### 126) Sub-query / Nested / Inner query?
- Query within another query (e.g. used inside `IN`).

### 127) Auto-increment / Identity column in SQL
- A **unique number** is generated automatically when a new record is inserted.
- Mostly auto-increment is set on the **primary key**.

### 128) What are JOINS in SQL?
- Definition *(no answer in notes)*

### 129) Types of joins
1. Left join / Left outer join
2. Right join
3. Full join
4. Inner join

### 130) Self join
*(no answer in notes)*

### 131) What are indexes?
- Used to **retrieve data fast**.
1. Clustered index
2. Non-clustered index

---

## Part 2: Indexes, SP vs Function, Optimization, Cursor (Q132–Q144)

### 132) What is a Clustered Index?
- Index is present in the table itself.
- **Primary key automatically creates it.**
- **Only one** per table.
- Faster.

### 133) What is a Non-Clustered Index?
- Index is stored in a **different storage**.
- Can have **multiple** indexes.
- Slower.

### 134) Difference
*(unclear / no answer in notes)*

### 135) ✗
*(no content in notes)*

### 136) In which column will you apply indexing to optimize a query?
- The column which is used **mostly in the `WHERE` clause**.

### 137) Difference between Stored Procedure (SP) & Function

| | Stored Procedure | Function |
|---|---|---|
| Return value | May or may not return a value | **Must** return a value |
| Parameters | Can have input/output parameters | Only input parameters |
| Usage | Can't be used inside a query/function | Can be used in SQL queries; can be called inside an SP |
| Try–catch | Can use try–catch | No try–catch |
| Transactions | Transactions can be used | Can't use transactions |

### 138) How to optimize an SP?
- Use `SET NOCOUNT ON`
- Use column names instead of `*`
- Use `EXISTS()` instead of `COUNT()`
- Use schema name before table name

### 139) What is a Cursor?
- It iterates over **each row (one by one)**.
- Example: if we want to process a table and each row depends on the previous one, then a cursor is used.

### 140) Difference between `SCOPE_IDENTITY` and `@@IDENTITY`
- Both are used to get the **last value generated in an identity column**.
- `@@IDENTITY` → current session
- `SCOPE_IDENTITY` → same session, same scope

> **Tip (added):** `@@IDENTITY` can return an identity value created by a trigger (a different scope), so `SCOPE_IDENTITY()` is the safer choice.

### 141) What is CTE?
- See the **CTE** section below.

### 142) Difference between `DELETE`, `TRUNCATE` & `DROP`
*(no answer in notes)*

### 143) Nth highest salary
- See the **Nth Highest Salary** section below.

### 144) ACID properties
- Used when you are handling **transactions** in SQL.

---

## Part 3: ACID, Magic Tables, Deadlock (Q144–Q145)

### ACID details

| Property | Meaning |
|---|---|
| **Atomicity** | Each transaction is **"all or nothing"** |
| **Consistency** | Data should be valid according to all defined rules; data should fit in columns (data type, null, etc.) |
| **Isolation** | Transactions do **not affect each other** |
| **Durability** | Inserted or committed data must **not be lost**, even after power failure |

### 145) What are Magic Tables?
- Created by SQL.
- Used in **triggers**.
- Types: **INSERTED**, **DELETED**

### Deadlock

- ही एक अशी स्थिती आहे, जिथे दोन किंवा अधिक transactions एकमेकांवर अडकून पडतात, कारण प्रत्येक transaction कडे अशा resource वर lock असतो, जो दुसऱ्या transaction ला हवा असतो.
- दोन्ही transactions एकमेकांचे lock release होण्याची वाट पाहतात, पण कोणीही माघार घेत नाही.

**उदा.:**

1. Transaction A ने **Row 1** वर update करून lock मिळवला.
2. Transaction B ने **Row 2** वर update करून lock मिळवला.
3. आता Transaction A ला Row 2 update करायचा आहे, पण B ने तो lock केल्यामुळे A थांबतो.
4. त्याचवेळी Transaction B ला Row 1 update करायचा असतो, पण A ने तो lock केल्यामुळे B थांबतो.
5. आणि **deadlock** तयार होतो.

**Solution:**
- SQL मध्ये background ला **Deadlock Monitor** असतो, जो **1 transaction rollback** करतो आणि deadlock resolve होतो.

**Prevention:**
- Keep transactions **small**
- सर्व transactions साठी **table access sequence same** हवा.

---

## CTE (Common Table Expression)

- View सारखे असते, पण **store नसते**.
- **Temp table** संपूर्ण scope मध्ये जिवंत राहते, तर **CTE फक्त लगेचच्या एकाच statement** पुरते मर्यादित असते.
- **छोट्या किंवा मध्यम आकाराच्या** query साठी → **CTE**
- **मोठ्या complex** query साठी → **Temp table**

---

## Nth Highest Salary

```sql
SELECT salary
FROM (
    SELECT salary,
           DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk
    FROM employee
) AS t
WHERE rnk = 2;   -- replace 2 with N
```

### If I use `RANK()` instead of `DENSE_RANK()`

| Salary | RANK | DENSE_RANK | ROW_NUMBER |
|---|---|---|---|
| 1000 | 1 | 1 | 1 |
| 900 | 2 | 2 | 2 |
| 900 | 2 | 2 | 3 |
| 800 | 4 | 3 | 4 |

- Just replace `DENSE_RANK()` with `RANK()` or `ROW_NUMBER()` in the query.
