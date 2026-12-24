# OOPS and C# – Interview Notes

> Transcribed from handwritten notes. Question numbers follow your original numbering. "*(no answer in notes)*" marks questions where the page had no answer written.

---

## Part 1: OOPS Basics (Q1–Q18)
<details>
<summary><b>1) What is C#? What is the difference between C# and .NET?</b></summary>

- **C#**
  → C# is a modern, object-oriented and strongly typed **programming language  developed by Microsoft** . It is widely used for building **enterprise applications, REST APIs, web applications and cloud-based solutions** using the .NET platform.
  
  → It supports features like generics, LINQ, async/await, and pattern matching, and it’s what I use to write application logic.
- **.NET** → 
.NET is a development platform developed by Microsoft that provides the runtime environment, libraries, SDK, and tools required to build and execute applications.

 → .NET includes several important components: CLR, CTS, CLS, FCL, BCL etc

 → **C#** is not the only language on .NET. **F#** and **VB.NET** also run on it

 → In my 10 years, I've moved from .NET Framework, which was Windows-only, to modern .NET, which is cross-platform, open source, faster, and has built-in dependency injection. I use it daily to build Web APIs and scalable backend services.

</details>

<details>
<summary><strong>C# कोडपासून CPU पर्यंत Execution Flow (Compilation to Runtime)</strong></summary>

When we write C# code, it goes through a two-step compilation process. First, the C# compiler (Roslyn) compiles the source code into IL (Intermediate Language) along with metadata, packaged inside a .dll or .exe assembly. Second, at runtime, the .NET CLR (Common Language Runtime) loads this assembly and uses the JIT (Just-In-Time) compiler to convert the IL into native machine code specific to that OS and CPU—while also handling memory management via Garbage Collection, type safety, and exception handling.


* **Source Code (`.cs`):** तुम्ही C# कोड लिहिता.
* **Roslyn Compiler (`csc`):** हा कोड तपासून त्याचे **IL (Intermediate Language / MSIL)** आणि **Metadata** तयार करतो आणि **Assembly (`.dll` / `.exe`)** बनवतो. *(इथपर्यंत कोड प्लॅटफॉर्म-इंडिपेंडंट असतो).*
* **CLR (Common Language Runtime):** रनटाइममध्ये CLR ही असेंब्ली लोड करते.
* **JIT Compiler (Just-In-Time):** CLR मधला JIT कंपायलर ज्या मेथड्स कॉल होतात त्यांनाच त्या OS/CPU च्या **Native Machine Code** मध्ये रूपांतरित करतो आणि पुढच्या कॉल्ससाठी कॅश करून ठेवतो.
* **Runtime Services:** सोबतच CLR **Garbage Collector (GC)** द्वारे मेमरी क्लिनिंग, Security आणि Exception Handling सांभाळते.

</details>

<details>
<summary><b>2) What is OOPS? What are the main concepts of OOPS?</b></summary>

1. **Class** – blueprint. Contains constructor, field, property, method.
2. **Object** – used to use the class.
3. **Concepts** – 4 (Inheritance, Polymorphism, Encapsulation, Abstraction)
4. **SOLID** - on top of 4 pillers I followed the SOLID design principle to apply OOP properly
</details>

- **Encapsulation** → private fields, public properties.
- **Abstraction** → show *what*, hide *how* (वेगळे payment types → common ammount validation for all types → वेगळा Pay for each type → to add नवीन type सोपा).
- **Inheritance** → `CardPayment : Payment`
- **Polymorphism** → same `Pay()` in base class, different behavior
<details>
<summary><b>3) What are the advantages of OOPS?</b></summary>

- **Inheritance** → Reuse
- **Polymorphism** → Flexibility
- **Encapsulation** → Secure
-  **Abstraction** → Hides complexity, expose only whats needed

</details>

<details>
<summary><b>4) Disadvantages</b></summary>

- Not suitable for small apps

</details>

<details>
<summary><b>5) What are classes & objects?</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>6) What are the types of class?</b></summary>

  - Abstract: वारसा देण्यासाठी
  - Sealed: वारसा बंद
  - Static: object नाही
  - Partial: अनेक files

</details>

<details>
<summary><b>7) Is it possible to create an object of the class?</b></summary>

- Not possible for: **Abstract, Private (constructor), Static**

- **Static** → never
- **Abstract** → not directly; `Payment p = new CardPayment();`
- **Private constructor** → not from outside, only inside the class (Singleton pattern)
</details>

<details>
<summary><b>8) What is a property?</b></summary>

- `get`, `set`

</details>

<details>
<summary><b>9) Difference between Property & Function</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>10) Namespace</b></summary>

- Set of related classes

</details>

<details>
<summary><b>11) What is inheritance? When to use?</b></summary>

- Parent–child
- Good for **reusability & abstraction**
- e.g. Employee salary

</details>

<details>
<summary><b>12) What are the different types of inheritance?</b></summary>

- Single
- Multiple (via interface)
- Multilevel
- Hierarchical

</details>

<details>
<summary><b>13) Does C# support multiple inheritance?</b></summary>

- **No.**

</details>

<details>
<summary><b>14) How to prevent a class from being inherited?</b></summary>

- **Sealed** or **Static** class cannot be inherited.
- Sealed → can create object
- Static → cannot

</details>

<details>
<summary><b>15) Are private members inherited?</b></summary>

- No, only **public & protected**.

</details>

<details>
<summary><b>16) What is abstraction? How to implement?</b></summary>

- Showing only required things & hiding the background.
- e.g. Car, calculate salary.

</details>

<details>
<summary><b>17) What is encapsulation?</b></summary>

- Wrapping
- Fields are accessed through **properties**.

</details>

<details>
<summary><b>18) Difference between abstraction and encapsulation</b></summary>

*(no answer in notes)*

</details>

---

## Part 2: Polymorphism, Overriding, Abstract vs Interface (Q19–Q37)

<details>
<summary><b>19) What is polymorphism & its types?</b></summary>

- e.g. Running

</details>

<details>
<summary><b>20) What is method overloading?</b></summary>

Methods differ by:
- Number of parameters
- Types
- Order

</details>

<details>
<summary><b>21) When to use?</b></summary>

- e.g. `GetUser(int id)`, `GetUser(string email)`

</details>

<details>
<summary><b>22) If 2 methods are the same except return type, will the method overload, or what will happen?</b></summary>

- **Compile time error**

</details>

<details>
<summary><b>23) Difference between overloading and overriding</b></summary>

| | A) Overloading | B) Overriding |
|---|---|---|
| Where | Methods are in the **same class** | Methods are in **different classes** |
| Inheritance | Not required / optional | Inheritance is used |
| Signature | All methods have **different** signature | All methods have the **same** signature |
| Polymorphism | **Compile time** | **Runtime** |
| Keywords | No special keywords | `virtual` & `override` keywords |

</details>

<details>
<summary><b>24) What is the use of overriding?</b></summary>

- Modify or provide a new implementation.
- e.g. Send Notification → (Email, SMS)
- `virtual` → has default implementation
- `abstract` → does not

</details>

<details>
<summary><b>25) If a method is marked <code>virtual</code>, must we override it?</b></summary>

- **No.** When virtual, it has a default implementation.

</details>

<details>
<summary><b>26) Difference between method overriding & hiding</b></summary>

- Hiding uses the **`new`** keyword and gives a completely new implementation.
# Method Overriding vs Method Hiding (सोप्या मराठीत)

## 1. हे कुठे बसते?

**Polymorphism** = एक नाव, अनेक रूपे

- **Compile time** → Method **Overloading** (नाव तेच, parameters वेगळे)
- **Runtime** → Method **Overriding** (नाव आणि parameters तेच, काम वेगळे)

**Method Hiding** overriding सारखे दिसते, पण ते runtime polymorphism **नाही**.

## 2. आधी Reference आणि Object

```csharp
Parent p = new Child();
//  ↑    ↑       ↑
// प्रकार reference खरा object
```

- `=` च्या **डावीकडे** → reference चा प्रकार (remote)
- `new` च्या **पुढे** → खरा object (TV)

## 3. Code

```csharp
class Parent
{
    public virtual void A() => Console.WriteLine("Parent A");
    public void B() => Console.WriteLine("Parent B");
}

class Child : Parent
{
    public override void A() => Console.WriteLine("Child A");   // Overriding
    public new void B() => Console.WriteLine("Child B");        // Hiding
}
```

## 4. Output

| Code | `c.A()` (override) | `c.B()` (new) |
|---|---|---|
| `Child c = new Child();` | Child A | Child B |
| `Parent c = new Parent();` | Parent A | Parent B |
| `Parent c = new Child();` | **Child A** | **Parent B** |
| `Child c = new Parent();` | ❌ compile error | ❌ compile error |

`Child c = new Parent();` चालत नाही, कारण प्रत्येक Child हा Parent असतो, पण प्रत्येक Parent हा Child नसतो.

## 5. फरक

| | Overriding | Hiding |
|---|---|---|
| Keyword | `override` | `new` |
| Parent method | `virtual` / `abstract` / `override` हवी | कोणतीही चालते |
| काय होते | Parent ची method **बदलते** | त्याच नावाची **वेगळी** method बनते |
| काय पाहतो | **Object** | **Reference** |
| कधी ठरते | Runtime | Compile time |

## 6. लक्षात ठेवा

> **Override = बदलणे → object कोणाचा?**
> **Hiding (`new`) = झाकणे → reference कोणाचा?**

## 7. Interview Answer (English)

> A parent reference can hold a child object, but a child reference cannot hold a parent object. Overriding replaces the parent's virtual or abstract method using `override`, and the call depends on the object type. Hiding creates a separate method with the same signature using `new`, and the call depends on the reference type.
</details>

<details>
<summary><b>27) Difference between abstract class and interface</b></summary>

| | A) Abstract class | B) Interface |
|---|---|---|
| Contains | Declaration & definition | Only declaration |
| Keyword | `abstract` | `interface` |
| Multiple inheritance | Not supported | **Supported** |
| Constructor | Can have constructor | No constructor |

</details>

<details>
<summary><b>28) When to use interface & when to use abstract class?</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>29) Why use interface in a real application?</b></summary>

- **Contract**
- Example: Salary, Project, Employee

</details>

<details>
<summary><b>30) Can we define a body in an interface?</b></summary>

- **No.**
- Yes → from **C# 8.0** (default interface methods)

</details>

<details>
<summary><b>31) Can we create an instance of an abstract class or interface?</b></summary>

- **No**, because some/all methods are not implemented.

</details>

<details>
<summary><b>32) Do interfaces have constructors?</b></summary>

- **No.**

</details>

<details>
<summary><b>33) Do abstract classes have constructors?</b></summary>

- **Yes.**

</details>

<details>
<summary><b>34) Difference between abstraction and abstract class</b></summary>

- **Abstraction** → design
- **Abstract class** → a way of implementing abstraction

</details>

<details>
<summary><b>35) Can an abstract class be sealed or static in C#?</b></summary>

- **No.**
- Abstract class is used to inherit.
- Sealed & static classes cannot be inherited.

</details>

<details>
<summary><b>36) Can you declare an abstract method as private?</b></summary>

- **No.**
- They are implemented in the child class, so they can't be private.

</details>

<details>
<summary><b>37) Does an abstract class support multiple inheritance?</b></summary>

- **No.**

</details>

---

## Part 3: Access Specifiers, Boxing/Unboxing, Strings (Q38–Q47)

<details>
<summary><b>38) What are access specifiers? / 40) Public, Private, Internal, Protected, Protected Internal</b></summary>

| Specifier | Accessible from |
|---|---|
| **Public** | Same assembly and other assembly |
| **Private** | Same class |
| **Internal** | Same assembly |
| **Protected** | Same class and derived class |
| **Protected Internal** | Same assembly + derived class in other assembly |

</details>

<details>
<summary><b>41) What is boxing and unboxing?</b></summary>

- **Boxing:** converting value type to reference type
- **Unboxing:** reference type to value type

```csharp
int num = 100;
object obj1 = num;     // Boxing
int i = (int)obj1;     // Unboxing
```

</details>

<details>
<summary><b>42) Where is it used in a real application?</b></summary>

- It is used internally in **ArrayList**.

```csharp
arrayList.Add(i);            // Boxing
int k = (int)arrayList[0];   // Unboxing
```

</details>

<details>
<summary><b>43) Which one is explicit?</b></summary>

- **Unboxing**

</details>

<details>
<summary><b>43b) Are they good for performance?</b></summary>

- **No.**

</details>

<details>
<summary><b>44) What are basic string operations?</b></summary>

1. **Concatenate:** `str1 + str2`
2. **Replace:** `str1.Replace("A", "B");`
3. **Trim:** `str1.Trim();`
4. **Contains:** `str1.Contains(...)`

</details>

<details>
<summary><b>45) Difference between String and StringBuilder</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>46) When to use String and StringBuilder</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>47) What is string interpolation?</b></summary>

- Enables you to insert an expression value in a string.

```csharp
$"I am {name}"
```

</details>

---

## Part 4: Loops, Exceptions, Generics, Collections (Q48–Q58)

<details>
<summary><b>48) What are loops & types?</b></summary>

- `while`
- `do while`
- `for`
- `foreach`

</details>

<details>
<summary><b>49) What are <code>continue</code> & <code>break</code>?</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>50) What are alternatives of if-else?</b></summary>

- `switch`
- Ternary
- if–else if–else

</details>

<details>
<summary><b>51) How to implement exception handling in C#?</b></summary>

- `try`, `catch`, `finally`

</details>

<details>
<summary><b>52) Can we execute multiple catch blocks?</b></summary>

- **No.** (only the first matching catch runs)

</details>

<details>
<summary><b>53) When to use <code>finally</code>?</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>54) Can we have only a <code>try</code> block without <code>catch</code>?</b></summary>

- **Yes**, but `finally` must be there.

</details>

<details>
<summary><b>55) What is Finally & Finalize?</b></summary>

- **Finally** → used with try/catch
- **Finalize** → garbage collector

</details>

<details>
<summary><b>56) <code>throw ex</code> vs <code>throw</code></b></summary>

- `throw ex;` → changes the stack trace
- `throw;` → preserves the stack trace

</details>

<details>
<summary><b>57) Explain Generics and its uses</b></summary>

- Generics allow us to make classes and methods **type independent**.
- `T` is any type.
- e.g. `AreEqual()` method which will accept string & int.
- **Problem (without generics):** involves boxing & impacts performance.

</details>

<details>
<summary><b>58) What are collections & types?</b></summary>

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

</details>

---

## Part 5: Collections Comparison, IEnumerable, Constructors (Q59–Q65)

<details>
<summary><b>59) Difference between Array & ArrayList</b></summary>

| Feature | Array | ArrayList |
|---|---|---|
| Size | Fixed | Dynamic |
| Type | Specific | Object type |
| Boxing | N/A | Required |
| Performance | Fast | Slow |

</details>

<details>
<summary><b>60) ArrayList and Hashtable</b></summary>

| Feature | ArrayList | Hashtable |
|---|---|---|
| Storage | Value | Key–Value |
| Access | By index | By key |
| Type | Non-Generic | Non-Generic |
| Null key | N/A | Only one |
| Performance | Slower | Faster |

</details>

<details>
<summary><b>61) List and Dictionary</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>62) What is IEnumerable?</b></summary>

- Interface that allows a collection to be iterated using `foreach`.
- Read-only access.
- All collections use IEnumerable.

</details>

<details>
<summary><b>63) Difference between IEnumerable & IEnumerator</b></summary>

- `IEnumerable` internally uses `IEnumerator` to iterate.

| Feature | IEnumerable | IEnumerator |
|---|---|---|
| Purpose | Makes collection iterable | It actually does the iteration |
| Example | TV set (has remote) | Remote |

</details>

<details>
<summary><b>64) Difference between IEnumerable & IQueryable</b></summary>

| | i) IEnumerable | ii) IQueryable |
|---|---|---|
| Namespace | `System.Collections` | `System.Linq` |
| Execution | In memory | On DB |
| Best for | In-memory collection | DB queries |
| LINQ | LINQ to Objects | LINQ to SQL |
| Performance | Slow for large DB | Faster |
| When to use | Small in-memory data | DB data |

</details>

<details>
<summary><b>65) What is a constructor?</b></summary>

- A method which gets called **automatically** when a class object is created.
- Same name as the class.
- Used to set default values of the class.

</details>

---

## Part 6: Constructors, Methods, Delegates (Q66–Q85)

<details>
<summary><b>66) What are the types of constructors?</b></summary>

- **5 types**

</details>

<details>
<summary><b>67) What is a default constructor?</b></summary>

- Automatically created.

</details>

<details>
<summary><b>68) Parameterized constructor</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>69) Static constructor</b></summary>

- Called only once.

</details>

<details>
<summary><b>70) Can we have parameters or access specifier for a static constructor?</b></summary>

- **No.**

</details>

<details>
<summary><b>71) What is a copy constructor?</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>72) What is a private constructor?</b></summary>

- Can't derive this class.
- Can't create an object of the class.

</details>

<details>
<summary><b>73) What is constructor overloading?</b></summary>

- Defining constructors with different sets of parameters.

</details>

<details>
<summary><b>74) What is a destructor?</b></summary>

- Called by the **garbage collector**.

</details>

<details>
<summary><b>75) Can you create an object of a private-constructor class?</b></summary>

- **No.**

</details>

<details>
<summary><b>76) Which constructor will be called first?</b></summary>

- **Base class**

</details>

<details>
<summary><b>77) What is a method?</b></summary>

- Series of statements.

</details>

<details>
<summary><b>78) Difference between pass by value and pass by reference parameter</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>79) How to return more than one value from a method?</b></summary>

1. `ref` parameters
2. `out` parameter
3. Custom class
4. Tuple
5. ValueTuple

</details>

<details>
<summary><b>80) Difference between <code>out</code> & <code>ref</code></b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>81) What is the <code>params</code> keyword?</b></summary>

- You can pass **N** number of parameters.

</details>

<details>
<summary><b>82) What are optional parameters?</b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>83) What are named parameters?</b></summary>

```csharp
emp.Add(a: 1, b: "A", c: 0.5);
```

</details>

<details>
<summary><b>84) What is an extension method?</b></summary>

- Add new methods to an existing class **without modifying** the existing class code.

</details>

<details>
<summary><b>85) What are delegates and their use?</b></summary>

- A variable that holds the **reference to a method**.
- It can refer to more than one method of the same return type.
- Used when we need to **pass a method as a parameter**.

</details>

---

## Part 7: Delegates, Keywords, Static, Enum (Q86–Q98)

<details>
<summary><b>86) What are multicast delegates?</b></summary>

- One delegate that holds references to more than one method.

</details>

<details>
<summary><b>87) What are anonymous delegates?</b></summary>

- Delegates pointing to methods without a name.

</details>

<details>
<summary><b>88) Difference between events & delegates</b></summary>

- Definition, relation.

</details>

<details>
<summary><b>89) What is the <code>this</code> keyword?</b></summary>

- Refers to the **current instance**.

</details>

<details>
<summary><b>90) What is the purpose of the <code>using</code> keyword?</b></summary>

- `using` **directive**
- `using` **statement** (e.g. DB connection)

</details>

<details>
<summary><b>91) Can we use <code>using</code> with other classes apart from DB connection?</b></summary>

- **Yes.**

</details>

<details>
<summary><b>92) Difference between <code>is</code> & <code>as</code></b></summary>

*(no answer in notes)*

</details>

<details>
<summary><b>93) Difference between <code>readonly</code> & <code>const</code></b></summary>

| | `const` | `readonly` |
|---|---|---|
| Value assigned | At declaration | At declaration **or later** (e.g. constructor) |
| Change | Cannot change | Cannot change after assigned |
| Keyword | `const` | `readonly` |
| Resolved at | **Compile time** | **Runtime** |

</details>

<details>
<summary><b>94) What is a static class?</b></summary>

- Cannot be inherited.
- Object cannot be created.
- Contains only static members.
- `static` keyword.
- `sealed` by default.
- Accessed using the class name directly.
- Extension methods must be defined in a static class.

</details>

<details>
<summary><b>95) Difference between <code>var</code> & <code>dynamic</code></b></summary>

- `var` → compile time
- `dynamic` → runtime

</details>

<details>
<summary><b>96) What is an Enum?</b></summary>

- Group of constants.

</details>

<details>
<summary><b>97) Is it possible to inherit an Enum?</b></summary>

- **No**, it's sealed.

</details>

<details>
<summary><b>98) <code>yield</code> keyword</b></summary>

*(no answer in notes)*

</details>

---

## Part 8: LINQ, Lambda, String Immutability (Q99–Q102)

<details>
<summary><b>99) What is LINQ?</b></summary>

- Allows us to query any data source like DB, XML, collection, etc.

</details>

<details>
<summary><b>100) What are the advantages & disadvantages?</b></summary>

**Advantages**
- Easy to learn
- Improved code readability
- Improved performance
- Type safe

**Disadvantages**
- Difficult to maintain & debug
- Limited support for some data sources

</details>

<details>
<summary><b>101) What is a Lambda expression?</b></summary>

- Used to simplify the syntax of an anonymous method.

</details>

<details>
<summary><b>102) Difference between <code>First</code> & <code>FirstOrDefault</code> (and <code>Single</code> / <code>SingleOrDefault</code>)</b></summary>

| Method | Handles null (no match)? | Handles multiple matches? |
|---|---|---|
| `First()` | No | – |
| `FirstOrDefault()` | **Yes** | – |
| `Single()` | No | No |
| `SingleOrDefault()` | **Yes** | No |

</details>

<details>
<summary><b>★ Why are strings immutable?</b></summary>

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

</details>

---

## Part 9: Quick Revision – Class Types & Related Concepts

<details>
<summary><b>★ Abstract class</b></summary>

- Base blueprint
- Keyword: `abstract`
- Constructor: **Yes**
- Object: **No**
- Inheritance: Multiple **No**
- Contains: concrete, virtual, abstract methods

</details>

<details>
<summary><b>★ Abstract method</b></summary>

- **No implementation**
- Keyword: `abstract`
- Location: **only in abstract class**
- Child: **mandatory** to implement

</details>

<details>
<summary><b>★ Sealed class</b></summary>

- Sealed class is a complete class.
- When no further implementation is required, we make the class sealed.
- **No inheritance**
- **Can create object**

</details>

<details>
<summary><b>★ Static class</b></summary>

- Cannot be inherited
- Can't create object using `new`
- Access using `ClassName.Name`
- Everything in this class should be static

</details>

<details>
<summary><b>★ Interface</b></summary>

- **Contract**
- Keyword: `interface`
- Multiple inheritance: **Yes**
- No object creation
- No constructor
- No implementation
- No variable declaration

</details>

<details>
<summary><b>★ Virtual method</b></summary>

- **Default implementation**
- Keyword: `virtual`
- Location: any class
- Child: **optional** to override

</details>

<details>
<summary><b>★ Partial class</b></summary>

- Allows single class implementation to be **split into multiple physical files**.
- Keyword: `partial`
- Multiple developers can work on the same class.
- It combines all parts as one class at **compile time**.

</details>

<details>
<summary><b>★ Extension method</b></summary>

- Add a new method to an existing class without disturbing it.
- Class & method: **static**
- `this` – the **first parameter must be `this`**
- Call – called like a normal built-in method
- **SOLID** – Open/Closed principle
- e.g.
  ```csharp
  string[] a = str.Split(',', StringSplitOptions.RemoveEmptyEntries);
  ```

</details>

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
