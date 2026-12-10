# .NET Framework – Interview Notes

> Transcribed from handwritten notes. Question numbers follow your original numbering. "*(no answer in notes)*" marks questions where the page had no answer written.

---

## Part 1: .NET Framework Components, Assembly, Reflection, Serialization (Q103–Q107)

### 103) What are the important components of the .NET Framework?
- **CLR, CTS, CLS, FCL**

#### CLR – Common Language Runtime
- Manages **execution of programs**
- Memory management
- Security checks
- **Garbage collection**
- **JIT**
- It provides execution of **managed code only** (code written in any .NET-supported language).

#### CTS – Common Type System
- A **set of rules** that defines how types are declared, used and managed by the CLR.
- It defines all types that are supported by all .NET languages.

#### CLS – Common Language Specification
- A **set of rules that every language must follow**.
- Due to this, if you write the same program logic in different languages, the compiler will create the **same DLL**.

#### FCL – Framework Class Library
- A **ready-made library of reusable code**.
- Instead of writing code yourself, use pre-defined classes, collections, etc.

### 104) What is an Assembly & its types?
- **Unit of deployment**, like a DLL or EXE.
- Found in the `bin` folder.
- **3 types:**

1. **Private Assembly**
   - All projects in the same solution.
2. **Public / Shared Assembly**
   - Libraries of code which multiple applications can use.
   - Registered in the **GAC** (Global Assembly Cache).
3. **Satellite Assembly**
   - Assembly with **resource code only**, no executable code. **[wording unclear in photo]**
   - `.resx` files, e.g. for **multi-language** support.

### 105) What is GAC?
- **Global Assembly Cache**
- Storage of **public assemblies**.

### 106) What is Reflection?
- The ability of code to **access the metadata of an assembly during runtime**.
- e.g. Version of assembly, name.

### 107) What are Serialization & Deserialization? Types?

**Serialization**
- Conversion of an object to a format that can be **reconstructed, stored & transmitted later**.
- Types:
  1. Binary serialization
  2. XML
  3. JSON

**Deserialization**
- Process of **converting serialized data back to an object**.
- Used to send data from one application to another using serialization.

---

## Part 2: Globalisation, Garbage Collection, Threads & Tasks (Q108–Q118)

### 108) What is Globalisation & Localisation?
- **Globalisation:** multi-language support
- **Localisation:** local language

### 109) What is a Windows Service?
*(no answer in notes)*

### 110) What is Garbage Collection?
- Manages **allocation & release of memory**.
- Comes under the **CLR**.
- Executes **automatically**.

### 111) Generations in Garbage Collection?
- **0, 1, 2** and **LOH** (Large Object Heap)

### 112) Difference between Dispose & Finalize
- Both are used to **release unmanaged objects**.
- **Finalize** → called **automatically**
- **Dispose** → called **explicitly**

### 113) Difference between Finalize & Finally
*(no answer in notes)*

### 114) Can we force GC to run?
- **Yes**, by `GC.Collect();`
- **Not recommended**; use the **Dispose** method instead.

### 115) Difference between Process & Thread?
- **Process:** instance of a program
- **Thread:** smallest unit of a process

### 116) Explain Multithreading
- Ability to execute **multiple threads of code concurrently within a single process**.

### 117) Difference between Sync and Async programming? Or what is the role of Task?
- **Sync:** sequential execution
- **Async:** concurrent execution using `Task.Run` *(Task ≠ Thread)*

### 118) Difference between Threads and Tasks
- In .NET, threads and tasks are **2 different ways of doing multithreading**.
- **Thread** is a general programming concept. **Task** was created by Microsoft to **simplify the use of threads**.
- Tasks are a **wrapper over threads**.
- A Task **internally uses a thread**.

**Advantages of Task:**
- Simplified coding
- Exception handling is easy
- A Task **can return a result** (there is no proper way to return a result from a thread)
- Parent–child chaining is easy

---

## Part 3: Async/Await, Task.WhenAll, Task.WhenAny (Q119)
[Async / Await Details](./Points/async-await.md)
- Thread Block
- Unblock Thread
- Flow
- .Result and .Wait() -Deadlock,
- ThreadPool starvation
- Task.WhenAll and Task.WhenAny
- CancellationToken and CancellationTokenSource
- async Without await
- Task vs. ValueTask

To Do
- State Machine Internals (IAsyncStateMachine)
- SynchronizationContext and ConfigureAwait
- Task.Run()

### ★ Garbage collection & static variables – how does it work?
*(no answer in notes)*
