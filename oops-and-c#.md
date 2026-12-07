# OOPS and C# – Interview Notes

> Transcribed from handwritten notes. Question numbers follow your original numbering. "*(no answer in notes)*" marks questions where the page had no answer written.

---

## Part 1: OOPS Basics (Q1–Q18)
<details>
<summary> <B> 1) What is C#? What is the difference between C# and .NET?</B></summary>
- **C#**
  → C# is a modern, object-oriented and strongly typed **programming language  developed by Microsoft** . It is widely used for building **enterprise applications, REST APIs, web applications and cloud-based solutions** using the .NET platform.
  
  → It supports features like generics, LINQ, async/await, and pattern matching, and it’s what I use to write application logic.
- **.NET** → 
.NET is a development platform developed by Microsoft that provides the runtime environment, libraries, SDK, and tools required to build and execute applications.

 → .NET includes several important components: CLR, CTS, CLS, FCL, BCL etc

 → **C#** is not the only language on .NET. **F#** and **VB.NET** also run on it

 → In my 10 years, I've moved from .NET Framework, which was Windows-only, to modern .NET, which is cross-platform, open source, faster, and has built-in dependency injection. I use it daily to build Web APIs and scalable backend services.
</details>


### 2) What is OOPS? What are the main concepts of OOPS?
1. **Class** – blueprint. Contains constructor, field, property, method.
2. **Object** – used to use the class.
3. **Concepts** – 4 (Inheritance, Polymorphism, Encapsulation, Abstraction)

### 3) What are the advantages of OOPS?
- **Inheritance** → Reuse
- **Polymorphism** → Flexibility
- **Encapsulation** → Secure

### 4) Disadvantages
- Not suitable for small apps

### 5) What are classes & objects?
*(no answer in notes)*

### 6) What are the types of class?
- Abstract
- Static
- Partial
- Sealed

### 7) Is it possible to create an object of the class?
- Not possible for: **Abstract, Private (constructor), Static**

### 8) What is a property?
- `get`, `set`

### 9) Difference between Property & Function
*(no answer in notes)*

### 10) Namespace
- Set of related classes

### 11) What is inheritance? When to use?
- Parent–child
- Good for **reusability & abstraction**
- e.g. Employee salary

### 12) What are the different types of inheritance?
- Single
- Multiple (via interface)
- Multilevel
- Hierarchical

### 13) Does C# support multiple inheritance?
- **No.**

### 14) How to prevent a class from being inherited?
- **Sealed** or **Static** class cannot be inherited.
- Sealed → can create object
- Static → cannot

### 15) Are private members inherited?
- No, only **public & protected**.

### 16) What is abstraction? How to implement?
- Showing only required things & hiding the background.
- e.g. Car, calculate salary.

### 17) What is encapsulation?
- Wrapping
- Fields are accessed through **properties**.

### 18) Difference between abstraction and encapsulation
*(no answer in notes)*

---

## Part 2: Polymorphism, Overriding, Abstract vs Interface (Q19–Q37)

### 19) What is polymorphism & its types?
- e.g. Running

### 20) What is method overloading?
Methods differ by:
- Number of parameters
- Types
- Order

### 21) When to use?
- e.g. `GetUser(int id)`, `GetUser(string email)`

### 22) If 2 methods are the same except return type, will the method overload, or what will happen?
- **Compile time error**

### 23) Difference between overloading and overriding

| | A) Overloading | B) Overriding |
|---|---|---|
| Where | Methods are in the **same class** | Methods are in **different classes** |
| Inheritance | Not required / optional | Inheritance is used |
| Signature | All methods have **different** signature | All methods have the **same** signature |
| Polymorphism | **Compile time** | **Runtime** |
| Keywords | No special keywords | `virtual` & `override` keywords |

### 24) What is the use of overriding?
- Modify or provide a new implementation.
- e.g. Send Notification → (Email, SMS)
- `virtual` → has default implementation
- `abstract` → does not

### 25) If a method is marked `virtual`, must we override it?
- **No.** When virtual, it has a default implementation.

### 26) Difference between method overriding & hiding
- Hiding uses the **`new`** keyword and gives a completely new implementation.

### 27) Difference between abstract class and interface

| | A) Abstract class | B) Interface |
|---|---|---|
| Contains | Declaration & definition | Only declaration |
| Keyword | `abstract` | `interface` |
| Multiple inheritance | Not supported | **Supported** |
| Constructor | Can have constructor | No constructor |

### 28) When to use interface & when to use abstract class?
*(no answer in notes)*

### 29) Why use interface in a real application?
- **Contract**
- Example: Salary, Project, Employee

### 30) Can we define a body in an interface?
- **No.**
- Yes → from **C# 8.0** (default interface methods)

### 31) Can we create an instance of an abstract class or interface?
- **No**, because some/all methods are not implemented.

### 32) Do interfaces have constructors?
- **No.**

### 33) Do abstract classes have constructors?
- **Yes.**

### 34) Difference between abstraction and abstract class
- **Abstraction** → design
- **Abstract class** → a way of implementing abstraction

### 35) Can an abstract class be sealed or static in C#?
- **No.**
- Abstract class is used to inherit.
- Sealed & static classes cannot be inherited.

### 36) Can you declare an abstract method as private?
- **No.**
- They are implemented in the child class, so they can't be private.

### 37) Does an abstract class support multiple inheritance?
- **No.**

---

## Part 3: Access Specifiers, Boxing/Unboxing, Strings (Q38–Q47)

### 38) What are access specifiers?
### 40) Public, Private, Internal, Protected, Protected Internal

| Specifier | Accessible from |
|---|---|
| **Public** | Same assembly and other assembly |
| **Private** | Same class |
| **Internal** | Same assembly |
| **Protected** | Same class and derived class |
| **Protected Internal** | Same assembly + derived class in other assembly |

### 41) What is boxing and unboxing?
- **Boxing:** converting value type to reference type
- **Unboxing:** reference type to value type

```csharp
int num = 100;
object obj1 = num;     // Boxing
int i = (int)obj1;     // Unboxing
```

### 42) Where is it used in a real application?
- It is used internally in **ArrayList**.

```csharp
arrayList.Add(i);            // Boxing
int k = (int)arrayList[0];   // Unboxing
```

### 43) Which one is explicit?
- **Unboxing**

### 43b) Are they good for performance?
- **No.**

### 44) What are basic string operations?
1. **Concatenate:** `str1 + str2`
2. **Replace:** `str1.Replace("A", "B");`
3. **Trim:** `str1.Trim();`
4. **Contains:** `str1.Contains(...)`

### 45) Difference between String and StringBuilder
*(no answer in notes)*

### 46) When to use String and StringBuilder
*(no answer in notes)*

### 47) What is string interpolation?
- Enables you to insert an expression value in a string.

```csharp
$"I am {name}"
```

---

## Part 4: Loops, Exceptions, Generics, Collections (Q48–Q58)

### 48) What are loops & types?
- `while`
- `do while`
- `for`
- `foreach`

### 49) What are `continue` & `break`?
*(no answer in notes)*

### 50) What are alternatives of if-else?
- `switch`
- Ternary
- if–else if–else

### 51) How to implement exception handling in C#?
- `try`, `catch`, `finally`

### 52) Can we execute multiple catch blocks?
- **No.** (only the first matching catch runs)

### 53) When to use `finally`?
*(no answer in notes)*

### 54) Can we have only a `try` block without `catch`?
- **Yes**, but `finally` must be there.

### 55) What is Finally & Finalize?
- **Finally** → used with try/catch
- **Finalize** → garbage collector

### 56) `throw ex` vs `throw`
- `throw ex;` → changes the stack trace
- `throw;` → preserves the stack trace

### 57) Explain Generics and its uses
- Generics allow us to make classes and methods **type independent**.
- `T` is any type.
- e.g. `AreEqual()` method which will accept string & int.
- **Problem (without generics):** involves boxing & impacts performance.

### 58) What are collections & types?
- Used to **store, manage and manipulate data**.
- When you get data from DB, like a list of employees, how will you manage it in your app (where to store, order, filter, etc.)?
- There are **3 types**:

**i) Non-Generic**
- Present under the `System.Collections` namespace.
- They store data as `object` type, meaning any type of data can be stored.
- Boxing, performance issue.
- Examples: `ArrayList`, `Hashtable`, `Stack`, `Queue`

**ii) Generic**
- `System.Collections.Generic`
- Store a specific data type.
- Faster.
- Examples: `Array`, `List<T>`, `Dictionary<K,V>`, `Stack<T>`, `Queue<T>`

**iii) Concurrent**
- `System.Collections.Concurrent`
- Used in **multithreading**, where multiple threads can access the same collection simultaneously.
- They are **thread safe**.
- Examples: `ConcurrentBag`, `ConcurrentStack`, `ConcurrentQueue`

---

## Part 5: Collections Comparison, IEnumerable, Constructors (Q59–Q65)

### 59) Difference between Array & ArrayList

| Feature | Array | ArrayList |
|---|---|---|
| Size | Fixed | Dynamic |
| Type | Specific | Object type |
| Boxing | N/A | Required |
| Performance | Fast | Slow |

### 60) ArrayList and Hashtable

| Feature | ArrayList | Hashtable |
|---|---|---|
| Storage | Value | Key–Value |
| Access | By index | By key |
| Type | Non-Generic | Non-Generic |
| Null key | N/A | Only one |
| Performance | Slower | Faster |

### 61) List and Dictionary
*(no answer in notes)*

### 62) What is IEnumerable?
- Interface that allows a collection to be iterated using `foreach`.
- Read-only access.
- All collections use IEnumerable.

### 63) Difference between IEnumerable & IEnumerator
- `IEnumerable` internally uses `IEnumerator` to iterate.

| Feature | IEnumerable | IEnumerator |
|---|---|---|
| Purpose | Makes collection iterable | It actually does the iteration |
| Example | TV set (has remote) | Remote |

### 64) Difference between IEnumerable & IQueryable

| | i) IEnumerable | ii) IQueryable |
|---|---|---|
| Namespace | `System.Collections` | `System.Linq` |
| Execution | In memory | On DB |
| Best for | In-memory collection | DB queries |
| LINQ | LINQ to Objects | LINQ to SQL |
| Performance | Slow for large DB | Faster |
| When to use | Small in-memory data | DB data |

### 65) What is a constructor?
- A method which gets called **automatically** when a class object is created.
- Same name as the class.
- Used to set default values of the class.

---

## Part 6: Constructors, Methods, Delegates (Q66–Q85)

### 66) What are the types of constructors?
- **5 types**

### 67) What is a default constructor?
- Automatically created.

### 68) Parameterized constructor
*(no answer in notes)*

### 69) Static constructor
- Called only once.

### 70) Can we have parameters or access specifier for a static constructor?
- **No.**

### 71) What is a copy constructor?
*(no answer in notes)*

### 72) What is a private constructor?
- Can't derive this class.
- Can't create an object of the class.

### 73) What is constructor overloading?
- Defining constructors with different sets of parameters.

### 74) What is a destructor?
- Called by the **garbage collector**.

### 75) Can you create an object of a private-constructor class?
- **No.**

### 76) Which constructor will be called first?
- **Base class**

### 77) What is a method?
- Series of statements.

### 78) Difference between pass by value and pass by reference parameter
*(no answer in notes)*

### 79) How to return more than one value from a method?
1. `ref` parameters
2. `out` parameter
3. Custom class
4. Tuple
5. ValueTuple

### 80) Difference between `out` & `ref`
*(no answer in notes)*

### 81) What is the `params` keyword?
- You can pass **N** number of parameters.

### 82) What are optional parameters?
*(no answer in notes)*

### 83) What are named parameters?
```csharp
emp.Add(a: 1, b: "A", c: 0.5);
```

### 84) What is an extension method?
- Add new methods to an existing class **without modifying** the existing class code.

### 85) What are delegates and their use?
- A variable that holds the **reference to a method**.
- It can refer to more than one method of the same return type.
- Used when we need to **pass a method as a parameter**.

---

## Part 7: Delegates, Keywords, Static, Enum (Q86–Q98)

### 86) What are multicast delegates?
- One delegate that holds references to more than one method.

### 87) What are anonymous delegates?
- Delegates pointing to methods without a name.

### 88) Difference between events & delegates
- Definition, relation.

### 89) What is the `this` keyword?
- Refers to the **current instance**.

### 90) What is the purpose of the `using` keyword?
- `using` **directive**
- `using` **statement** (e.g. DB connection)

### 91) Can we use `using` with other classes apart from DB connection?
- **Yes.**

### 92) Difference between `is` & `as`
*(no answer in notes)*

### 93) Difference between `readonly` & `const`

| | `const` | `readonly` |
|---|---|---|
| Value assigned | At declaration | At declaration **or later** (e.g. constructor) |
| Change | Cannot change | Cannot change after assigned |
| Keyword | `const` | `readonly` |
| Resolved at | **Compile time** | **Runtime** |

### 94) What is a static class?
- Cannot be inherited.
- Object cannot be created.
- Contains only static members.
- `static` keyword.
- `sealed` by default.
- Accessed using the class name directly.
- Extension methods must be defined in a static class.

### 95) Difference between `var` & `dynamic`
- `var` → compile time
- `dynamic` → runtime

### 96) What is an Enum?
- Group of constants.

### 97) Is it possible to inherit an Enum?
- **No**, it's sealed.

### 98) `yield` keyword
*(no answer in notes)*

---

## Part 8: LINQ, Lambda, String Immutability (Q99–Q102)

### 99) What is LINQ?
- Allows us to query any data source like DB, XML, collection, etc.

### 100) What are the advantages & disadvantages?

**Advantages**
- Easy to learn
- Improved code readability
- Improved performance
- Type safe

**Disadvantages**
- Difficult to maintain & debug
- Limited support for some data sources

### 101) What is a Lambda expression?
- Used to simplify the syntax of an anonymous method.

### 102) Difference between `First` & `FirstOrDefault` (and `Single` / `SingleOrDefault`)

| Method | Handles null (no match)? | Handles multiple matches? |
|---|---|---|
| `First()` | No | – |
| `FirstOrDefault()` | **Yes** | – |
| `Single()` | No | No |
| `SingleOrDefault()` | **Yes** | No |

### ★ Why are strings immutable?

- जेव्हा आपण string ची value बदलतो तेव्हा जुनी memory बदलत नाही, तर **नवीन memory address वर नवीन object** तयार होतो.
- **Intern Pool**
- उदा.:
  ```csharp
  string A = "Infosys";
  string B = "Infosys";
  ```
- वरील केस मध्ये "Infosys" string memory मध्ये एकदाच store होते, आणि A व B दोन्ही त्या एकाच memory address ला point करतात.
- जेव्हा आपण A ची value बदलतो, तेव्हा "Infosys" बदलत नाही; तर memory मध्ये "Capgemini" नावाचा दुसरा object तयार होतो.
- जेव्हा B ची value पण बदलतो, तेव्हा पण असेच होते. आणि GC द्वारे "Infosys" remove होते.
- String **immutable** केले कारण यामध्ये आपण **DB connection, password, username, environment variable** हे store करतो.

---

## Part 9: Quick Revision – Class Types & Related Concepts

### ★ Abstract class
- Base blueprint
- Keyword: `abstract`
- Constructor: **Yes**
- Object: **No**
- Inheritance: Multiple **No**
- Contains: concrete, virtual, abstract methods

### ★ Abstract method
- **No implementation**
- Keyword: `abstract`
- Location: **only in abstract class**
- Child: **mandatory** to implement

### ★ Sealed class
- Sealed class is a complete class.
- When no further implementation is required, we make the class sealed.
- **No inheritance**
- **Can create object**

### ★ Static class
- Cannot be inherited
- Can't create object using `new`
- Access using `ClassName.Name`
- Everything in this class should be static

### ★ Interface
- **Contract**
- Keyword: `interface`
- Multiple inheritance: **Yes**
- No object creation
- No constructor
- No implementation
- No variable declaration

### ★ Virtual method
- **Default implementation**
- Keyword: `virtual`
- Location: any class
- Child: **optional** to override

### ★ Partial class
- Allows single class implementation to be **split into multiple physical files**.
- Keyword: `partial`
- Multiple developers can work on the same class.
- It combines all parts as one class at **compile time**.

### ★ Extension method
- Add a new method to an existing class without disturbing it.
- Class & method: **static**
- `this` – the **first parameter must be `this`**
- Call – called like a normal built-in method
- **SOLID** – Open/Closed principle
- e.g.
  ```csharp
  string[] a = str.Split(',', StringSplitOptions.RemoveEmptyEntries);
  ```

---

## Quick Comparison: Abstract class vs Interface vs Virtual method

| | Abstract class | Interface | Virtual method |
|---|---|---|---|
| Purpose | Base blueprint | Contract | Default behavior |
| Keyword | `abstract` | `interface` | `virtual` |
| Constructor | Yes | No | – |
| Object creation | No | No | – |
| Multiple inheritance | No | Yes | – |
| Implementation | Concrete + abstract methods | None (default methods from C# 8.0) | Has default |
| Child must implement? | Abstract methods: yes | Yes | No (optional override) |
