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
<details>
<summary><strong>What is async/await? (Definition + STAR in Marathi)</strong></summary>

### Definition
`async` आणि `await` हे C# मधील कीवर्ड्स/ऑपरेटर्स आहेत जे **thread block न करता** asynchronous code लिहिण्यासाठी वापरले जातात, ज्यामुळे application चा scalability आणि responsiveness चांगला राहतो.

### STAR
* **Situation:** जेव्हा Web API किंवा enterprise applications मध्ये database queries किंवा external HTTP/API calls सारखे I/O-bound operations चालतात, तेव्हा request thread वाट पाहण्यात block राहिल्यास high traffic मध्ये scalability आणि responsiveness कमी होतो.
* **Task:** Thread block न करता asynchronous operations हँडल करणं, जेणेकरून threads मोकळे राहतील आणि system जास्तीत जास्त concurrent requests पेलू शकेल.
* **Action:** त्यासाठी मी `async` आणि `await` वापरतो. Method execution चालू असताना `await` लागला आणि समोरचा `Task` अजून पूर्ण झाला नसेल, तर current ThreadPool thread तिथे block न होता **ThreadPool कडे release होतो** आणि इतर requests साठी वापरला जातो. Async operation पूर्ण झाल्यावर **continuation** तयार होते आणि **ThreadPool मधून उपलब्ध असलेला thread** घेऊन `await` नंतरचा राहिलेला code execute केला जातो. सोबतच मी `CancellationToken` पुढे pass करतो आणि `.Result` किंवा `.Wait()` सारखे blocking calls टाळतो.
* **Result:** यामुळे thread blocking आणि ThreadPool starvation टळतं, API latency व throughput सुधारतो, आणि request cancel झाली तरी resources स्वच्छपणे release होतात.

</details>

### ★ `Task.WhenAll`

- हे .NET मधील एक **asynchronous method** आहे, जिचा वापर **एकाच वेळी अनेक tasks concurrently / parallelly** पार पाडण्यासाठी केला जातो.
- जेव्हा **multiple methods independent** असतात तेव्हा हे use होते.
  - उदा. multiple microservices किंवा 3rd-party APIs कडून data fetch करायचा आहे.
- **Exception:**
  - आपल्याला जर **सर्व tasks execution mandatory** असेल, तर `try-catch` हे main method मध्ये वापरावे.
  - जर एखाद्या task मध्ये error आला तरी पुढे जायचे असेल, तर **Circuit Breaker (Polly)** वापरावे.
  - **Flatten** – for combining all errors (`AggregateException`).

### ★ `Task.WhenAny`

- यामध्ये **कोणतीही task पहिला execute झाली की** हे पुढे जाते, सगळ्यांसाठी wait करत नाही.
- **Scenario:**
  - समजा Task 1 हे third-party API ला call करतो, पण त्याचा response **3 seconds च्या आत** आला नाही तर आपल्याला पुढे जायचे आहे.
  - त्यासाठी Task 2 हे **timeout** साठी use केले जाते, जेणेकरून Task 1 चा response 3 sec च्या आत आला नाही तर Task 2 complete होते आणि पुढे जाता येते.
- **उदा.:**
  - **Task 1** → Payment API
  - **Task 2** → 3 sec delay
  - ज्यावेळी Task 2 execute होईल, त्यावेळी **"payment pending"** दाखवतो आणि background ला payment complete होईल.

```csharp
var paymentTask = CallPaymentApiAsync();
var timeoutTask = Task.Delay(TimeSpan.FromSeconds(3));

var finished = await Task.WhenAny(paymentTask, timeoutTask);

if (finished == paymentTask)
{
    var result = await paymentTask;      // response came in time
}
else
{
    // timeout → show "payment pending", let it complete in background
}
```

### ★ Garbage collection & static variables – how does it work?
*(no answer in notes)*
