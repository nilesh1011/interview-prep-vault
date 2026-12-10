# .NET Core – Interview Notes

> Transcribed from handwritten notes (.NET Core, DI, SOLID, microservices, gRPC, RabbitMQ). Question numbers follow your original numbering. "*(no answer in notes)*" marks questions where the page had no answer written. Parts marked **[unclear]** were hard to read in the photo.

---

## Part 1: .NET Core Basics (Q204–Q210)

### 204) What is .NET Core?
1. Completely a **new framework**
2. **Free & open source**
3. **Cross-platform**
4. Developed by **Microsoft**

### 205) What is .NET Standard?
- A **set of rules** that all .NET frameworks follow.

### 206) What are the advantages of .NET Core over .NET Framework?

| | A) .NET Framework | B) .NET Core |
|---|---|---|
| OS support | Can run **only on Windows** | **Cross-platform** – Windows, Linux, Mac |
| Cost | **Paid** for companies (Visual Studio is paid) | **Open source** – free to use |
| Hosting | Only supports **IIS** hosting | IIS, Apache, Nginx |
| Dependency Injection | **Not built-in** | **Built-in** |
| IDE | Supports **Visual Studio only** | VS, VS for Mac, VS Code, etc. |

### 207) `Program.cs` file / Startup
- **Automatically created.**
- Contains **application startup code**.
- **Entry point** of the application.
- From **.NET 6.0**, `Startup.cs` is **merged into `Program.cs`**.

### 208) Role of `ConfigureServices` method
- All services are **registered here**, but only the requested ones will be executed.
- Used to **add services** in the application.
- Always executes **before** the `Configure` method.
- It makes services **optional**.
- It handles what tools your application requires.

### 209) Role of `Configure` method
- Configures the **request pipeline**.
- Executes **after** `ConfigureServices`.
- Not optional – every request executes all methods inside it.
- Sets up the **middleware pipeline**.

> ★ **After 6.0**, both methods are merged into the single `Program.cs` file. All `ConfigureServices` code comes **before `builder.Build()`**, and the `Configure` method code comes **after `builder.Build()`**.

### 210) Request processing pipeline of ASP.NET Core MVC

```
User request → Middleware → Routing → Controllers → Code → Data / Result
```

---

## Part 2: Versions, Metapackage, Dependency Injection (Q211–Q218)

### 211) .NET versions?
- **.NET Framework** up to **4.8**
- **.NET Core** – 1.0 to 3.0
- **.NET 6** is what we used, which contains **Blazor**.
- From **6 onwards**, `Startup.cs` is removed (only `Program.cs`).

### 212) What is a Metapackage and its name?
- A **consolidated package of many dependencies**.
- Automatically added by the .NET Core framework.
- Name: **`Microsoft.AspNetCore.App`**

### 213) What is Dependency Injection?
- It is a **design pattern**.
- **Inject the object of a class in the constructor of another class.**

### 214) How to implement DI in .NET Core?
1. Define **abstraction** by creating an **interface** & its implementation.
2. **Register** this in services with their **lifetime** (`AddSingleton` / `AddTransient` / `AddScoped`).
3. **Inject** it in the constructor.

### 215) What are the advantages of DI?
1. Reusability
2. Flexibility
3. Easy testing
4. Independent (loose coupling)

### 216) How to use DI in Views in .NET Core?
- Follow all 3 steps to register the service, then use it in the View with `@inject`:

```razor
@inject WebApplication1.IStudent student
```

### 217) What are the types of service lifetimes of an object in ASP.NET Core?
1. `AddSingleton`
2. `AddScoped`
3. `AddTransient`

### 218) Explain all

| Lifetime | Behavior | Example |
|---|---|---|
| **AddSingleton** | **1 instance** created when the service is requested the 1st time; same instance used across all requests | Logger file |
| **AddScoped** | **1 instance per request** | Payment request |
| **AddTransient** | **New instance every time**, even multiple within a single HTTP request | Different DB connections |

---

## Part 3: Middleware, Hosting, Kestrel (Q219–Q224)

### 219) What is Middleware in ASP.NET Core and custom middleware?
- **Built-in** (framework) middleware and **custom** middleware.
- **Every request goes through this pipeline.**
- It comes in the code of the `Configure` method (before .NET 6); from .NET 6, after `builder.Build()`.

### 220) Difference between HttpModule & Middleware?
- **Same function.** HttpModule is **replaced** by middleware in .NET Core.

### 221) What is Request Delegate in .NET Core?
- An HTTP request goes through middleware, and how the request moves from one middleware to the next depends on the **request delegate**.
- Methods: `Run()`, `Map()`, `Use()`

### 222) What are Run, Map, Use?

| Method | Behavior |
|---|---|
| **`Use`** | Executes the middleware and **passes to the next** middleware |
| **`Run`** | Executes the middleware and **terminates** the execution (end of pipeline) |
| **`Map`** | Executes only for a **specific URL path** |

### 223) Types of hosting?
1. **In-process hosting**
2. **Out-of-process hosting**
3. ~~Docker containers~~ *(crossed out in notes)*

**i) In-process hosting**
- Runs **directly on IIS** in the `w3wp.exe` process.
- Gives **high performance**.
- Works **only on Windows**.

**ii) Out-of-process hosting**
- Application runs in **its own process** (`dotnet.exe`) using the **Kestrel** server.
- Supports **cross-platform**.

### 224) What is Kestrel? Difference between IIS and Kestrel?

| | Kestrel | IIS |
|---|---|---|
| Type | **Lightweight**, cross-platform web server used for hosting | **Complete** web server |
| Load balancing | Not available (NA) | Yes |
| Platform | **Cross-platform**; can be used with other servers | **Only Windows** |
| Open source | **Yes** | **No** |

---

## Part 4: Routing, Project Structure, Config, CORS, Caching (Q225–Q231)

### 225) What is Routing? Explain Attribute routing
- **Routing** maps the request URL to a **specific action method** in a controller.
- **Attribute routing:** used to manipulate the default behavior of routing.

```csharp
[Route("Users/about")]
public ActionResult GoToAbout()
{
    ...
}
```

### 226) Explain default project structure in ASP.NET Core MVC
- **`wwwroot`** – static files
- **`Properties/launchSettings.json`** – tells the CLI how to launch the app; port number, environment variables, etc.
- **`appsettings.json`** – DB connection, logging, third-party API keys
- **`Program.cs`** – entry point of the app; DI; middleware
- **Model, View, Controller**

### 227) How does ASP.NET Core serve static files?
- From the **`wwwroot`** folder.
- `app.UseStaticFiles();`

### 228) Role of `appsettings.json` & `launchSettings.json`
*(no answer in notes; see Q226 for their roles)*

### 229) What are the various techniques to save configuration?
- `appsettings.json`
- **Environment variables**
- **Azure Key Vault**

### 230) What is CORS?
- A request coming from a **different origin**, that is:
  - Other domain
  - `https` (different scheme)
  - Other port
  - Sub-domain

**To enable CORS:**
- Add NuGet package **`Microsoft.AspNetCore.Cors`**.
- Configure it in `Program.cs`. **Order:**
  1. `UseRouting()`
  2. `UseCors()`
  3. `UseAuthorization()`

### 231) Difference between in-memory caching & distributed cache?

| | In-memory caching | Distributed caching |
|---|---|---|
| Where data is cached | In the **same application** | **Outside** the application |
| Use when | App is small | Multiple instances / larger apps |
| Example | – | **Redis cache** |

---

## Part 5: Error Handling, SOLID, Design Patterns (Q232–Q242)

### 232) How to handle errors in ASP.NET Core? (Global)
- **Before .NET 8.0:** you have to write a **custom middleware class** for exceptions.
- **In .NET 8.0:** Microsoft introduced the **`IExceptionHandler`** interface.
  1. Create a custom class implementing `IExceptionHandler`.
  2. Register it in `Program.cs`.
- **Environment-based** error handling.

### 233) Razor Pages
*(crossed out / no answer in notes)*

### 234) What are SOLID principles and the difference from design patterns?
- **SOLID principles** → **must follow**.
- **Design pattern** → we have to **choose 1 pattern at a time** (as needed).

1. **S**ingle Responsibility Principle
2. **O**pen/Closed Principle
3. **L**iskov Substitution Principle
4. **I**nterface Segregation Principle
5. **D**ependency Inversion Principle

### 235) Single Responsibility Principle (SRP)
- A class should have **only one responsibility**.
- एका class बदलण्याचे **फक्त १ आणि १च कारण** असले पाहिजे.

**उदा.:**
- समजा तुम्ही `Invoice` नावाचा class बनवला. तोच class invoice ची रक्कम calculate करतोय, तोच DB मध्ये save करतोय आणि तोच Email पाठवतोय. जर उद्या email ची design बदलली तर तुम्हाला Invoice class मध्ये बदल करावा लागेल, जे **चुकीचे** आहे.
- **योग्य पद्धत:** आपण **3 separate classes** बनवू:
  1. `InvoiceCalculator`
  2. `InvoiceRepository`
  3. `EmailService`

### 236) Open/Closed Principle (OCP)
- **Open for extension, closed for modification.**

**उदा.:**
- जर `NotificationSender` class मध्ये तुम्ही type वरून SMS किंवा WhatsApp message send करत असाल आणि उद्या Email add करण्यासाठी existing class बदलावा लागला, तर ती **चुकीची** पद्धत आहे.
- त्याऐवजी **`INotification`** तयार करा:
  1. `WhatsApp : INotification`
  2. `SMS : INotification`
  3. `Email : INotification`

### 237) Liskov Substitution Principle (LSP)
- **Object of a child class must be able to replace an object of the parent class.**
- जर B हा A चा child असेल, तर A च्या जागी B ठेवल्यास प्रोग्राम **without error** run झाला पाहिजे.

### 238) Interface Segregation Principle (ISP)
- **Do not force a class to implement methods it does not use.** Keep interfaces **small & specific**.

**उदा.:**
- समजा `IMachine` नावाचा एक मोठा interface आहे, ज्यामध्ये `Print()`, `Scan()` आणि `Fax()` अशा 3 methods आहेत. आता तुमच्याकडे 1 साधा printer आहे जो फक्त print करू शकतो. तरीही interface मुळे त्याला बळजबरीने `Scan()` & `Fax()` च्या रिकाम्या methods लिहाव्या लागतील.

### 239) Dependency Inversion Principle (DIP)
- **High-level class must not depend on a low-level class.**

**उदा.:**
- समजा `Car` नावाचा class बनवला आणि त्याच्या आत direct `PetrolEngine` class चा object तयार केला, तर ते चुकीचे आहे.
- `IEngine` नावाचा interface तयार करा. **[rest of the example cut off in photo]**

### 240) What is the DRY principle?
- **Don't Repeat Yourself**

### 241) What is a design pattern?
- A **reusable solution for a common problem**.

### 242) Categories / types of design patterns

1. **Creational** design patterns – object **कसा तयार करायचा** (e.g. Singleton)
2. **Structural** design patterns – class & object **कसे जोडायचे**
3. **Behavioural** design patterns – objects **एकमेकांशी कसे बोलतात**

*(Listed below the three categories in your notes: i) Repository Pattern, ii) DI, iii) blank)*

---

## Captive Dependency

- जेव्हा **long lifetime** असलेली service आपल्यामध्ये **short life** असलेली service inject करते, तेव्हा **captive dependency** तयार होते.
- यामुळे **scoped service** ही request संपल्यानंतर सुद्धा **Singleton service** बरोबर live राहते, जोपर्यंत application बंद होत नाही.
- त्यामुळे **memory leak** होते.
- एकाच वेळी अनेक requests **एकाच `DbContext`** वर काम करतात.

### Solution
- समस्येचे मूळ कारण **टाळण्यासाठी** **[word unclear]**, Singleton मध्ये थेट `DbContext` inject न करता **on demand** नवीन `DbContext` तयार केला जातो.
  - **`IDbContextFactory`**
  - **`IServiceScopeFactory`**
- Singleton service मध्ये थेट scoped object न मागता, constructor मध्ये **`IServiceScopeFactory`** inject करायचा.
- जेव्हा जेव्हा method call होईल, तेव्हा **manually 1 नवीन scope** तयार करायचा आणि काम झाल्यावर तो **Dispose** करायचा.

---

## Microservice Communication

### Front End → .NET
- **API Gateway**
- **HttpClient**
- **JWT**

### Backend → Backend

**1) Synchronous**
- जेव्हा एका service ला दुसऱ्या service कडून **लगेचच data** हवा असतो.
- `HttpClient` / `IHttpClientFactory`
- **gRPC** (Google Remote Procedure Call)
- **Resilience & fault tolerance**

**2) Asynchronous**
- **RabbitMQ**
- **MassTransit**

### Microservice vs Monolithic
- सुरुवातीला requirements clear नसतात, मग विनाकारण microservice, DB, deployment नको.
- **Team लहान** असेल तर **monolith**.
- एक service down झाली तर **इतर OK** राहतात (microservice चा फायदा).

---

## REST API Call (Refit, HttpClient, IHttpClientFactory)

- REST API call करताना मी **Refit** ची library वापरणे **prefer** करतो, जी inbuilt **`HttpClient`** आणि **`IHttpClientFactory`** च्या वर काम करते.
- **मुख्य फायदा:** आपल्याला `HttpClient` चा code **manually लिहावा लागत नाही**. URL mapping किंवा JSON deserialization करावे लागत नाही. हे सर्व Refit **automatically** सांभाळते.
- तसेच Refit हे internally `IHttpClientFactory` वापरत असल्यामुळे **Socket Exhaustion** चा प्रश्न येत नाही.
- याच्या बरोबर आपण `Program.cs` मध्ये **Polly** use करून **circuit breaker** implement करू शकतो.

| Component | काम |
|---|---|
| **`HttpClient`** | Request पाठवणे व response वाचण्याचे काम करते |
| **`IHttpClientFactory`** | `HttpClient` चे `HttpMessageHandler` तयार करते, **pool** करते आणि त्याचा **lifetime manage** करते. Handlers pool केल्यामुळे **Socket Exhaustion टळते**; शिवाय कालांतराने ते **recycle** होतात त्यामुळे **DNS issue** पण resolve होतो |

---

## Socket Exhaustion

- **Socket** म्हणजे तुमचा server आणि समोरचा REST API server यांच्यामधील data transfer करण्यासाठी उघडलेला एक **communication मार्ग**.
- Operating System मध्ये एका वेळी वापरण्यासाठी **मर्यादित sockets किंवा ports** असतात. जेव्हा हे सर्व sockets संपतात आणि नवीन network connection उघडण्यासाठी एकही port शिल्लक राहत नाही, तेव्हा system ठप्प होते. या situation ला **Socket Exhaustion** म्हणतात.

### कारण
- जेव्हा आपण manually **`using`** वापरून connection करतो आणि ते connection `Dispose()` होते, त्यानंतरही port **4 minutes** साठी **wait state** मध्ये राहतो. आणि जास्त traffic असताना सर्व ports संपतात.

### Solution
- **Refit** हे internally **`IHttpClientFactory`** वापरते.
- ते काय करते: जेव्हा तुम्ही नवीन request पाठवता, तेव्हा ती नवीन socket/port open करण्याऐवजी **आधीपासून मोकळ्या असलेल्या socket चा reuse** करते. त्यामुळे नवीन port open करावा लागत नाही.

### DNS Handling
- हे दर **2 minutes** ने handler **recycle** करते, त्यामुळे Socket Exhaustion ही टळते आणि **DNS changes** पण manage होतात.

- ### Interview -
  In the logs I saw socket exhaustion errors. When I checked the code, the services were creating a new HttpClient for each REST call. After each request, the socket stays in TIME_WAIT for about four minutes, so under load we ran out of ports. We switched to IHttpClientFactory through Refit's typed clients, which pools and reuses connections instead of opening a new one each time. That removed the exhaustion, and it also handles DNS refresh by recycling handlers

---

## gRPC (Google Remote Procedure Call)

### काय?
- **Synchronous communication** साठी वापरली जाते.
- **REST पेक्षा 5 ते 10 पट फास्ट.**
- कारण data transfer हा **Protobuf (binary)** मध्ये होतो.

### `.proto` file
- या फाईल मध्ये सर्व **API methods** आणि **request/response चे objects** register केलेले असतात.
- या objects मधील प्रत्येक field ला **एका number** ने indicate केलेले असते. जेव्हा data transfer होतो तेव्हा field name ऐवजी तो **number आणि binary value** पाठवली जाते. यामुळे **payload size 40% ते 60% कमी** होते.

### HTTP/2 & multiplexing
- gRPC हे networking साठी **HTTP/2** protocol वापरते.
- **HPACK** मुळे HTTP headers **compress** होतात.
- **Multiplexing** मुळे **एकाच TCP connection** वरून एकाच वेळी अनेक calls पार पडतात.

### Browser limitation
- gRPC हा mainly **backend to backend** communication साठी वापरला जातो.
- Browsers ना HTTP/2 च्या **low-level frames** वर direct access नसल्यामुळे, browser वरून थेट gRPC API calls करता येत नाहीत.

### `.proto` file location
- `.proto` files साठी **एक वेगळी repo** बनवावी लागते, ज्यामध्ये all microservices च्या `.proto` files असतात.
- या repo चे एक **private NuGet package** बनवले जाते व **publish** केले जाते.
- ज्या microservice ला गरज आहे, ती ते **NuGet package install** करून use करू शकते.

---

## RabbitMQ

- **Producer** / microservice मध्ये producer चा code लिहिला जातो.
- **MassTransit** मुळे खूप कमी code लिहावा लागतो. यामध्ये खालील गोष्टींसाठी **in-built code** असतो:
  - JSON serialization
  - Retry
  - Queue & Exchange creation
  - TCP connection
- याच्या total **5 steps** आहेत:

### 1) Producer
- **Message देऊन call होतो.**

### 2) Exchange
- Message **सर्वात आधी इथे** येतो.
- खालील type वापरून request योग्य queue मध्ये जातो:
  - a) **Direct**
  - b) **Fanout**
  - c) **Topic**

### 3) Queue
- Exchange कडून आलेला message इथे **FIFO** ने save होतो.
- Consumer जोपर्यंत consume करत नाही, तोपर्यंत message इथे राहतो.
- Queue full झाला तर **consumer pods autoscale** होतात आणि consumer fast होतात.

### 4) Consumer
- हे **consumer microservice** मध्ये असते; ते queue मधून request **pick करून execute** करत असते.

### 5) DLQ – Dead Letter Queue
- Consumer retry करूनही fail झाला तर तो message/request **DLQ** मध्ये येऊन पडते, **with notification**.
- Error analyze केल्यानंतर, तो resolve करून तो message/request **परत queue मध्ये टाकता येतो**.

---

## Quick Flow: RabbitMQ with MassTransit

```
Producer → Exchange (Direct / Fanout / Topic) → Queue (FIFO) → Consumer
                                                      ↓ (retry fails)
                                                 Dead Letter Queue (DLQ) + notification
```
<details>
<summary><strong>Minimal API (मिनिमल एपीआय) — Definition + Comparison + STAR (मराठीत)</strong></summary>

### Definition
**Minimal API** म्हणजे ASP.NET Core मध्ये `Controller` classes टाळून `MapGet` / `MapPost` सारख्या methods द्वारे कमी boilerplate मध्ये HTTP endpoints तयार करण्याची हलकी व आधुनिक पद्धत.

### मुख्य मुद्दे
* कमी boilerplate आणि स्वच्छ endpoint mapping; DI, filters, auth आणि middleware सर्व सपोर्टेड.
* मोठे झाल्यास `MapGroup` आणि extension methods वापरून endpoints व्यवस्थित विभागता येतात.

### STAR
* **Situation:** Microservice किंवा focused API मध्ये अनावश्यक controller boilerplate न ठेवता endpoints पटकन व स्वच्छ करायचे असतात.
* **Task:** कमी code मध्ये maintainable, testable आणि production-ready endpoints तयार करणे.
* **Action:** Minimal API (`MapGet`/`MapPost`, `MapGroup`, DI, `CancellationToken` आणि filters) वापरून endpoints स्पष्ट व modular ठेवतो.
* **Result:** Boilerplate कमी होऊन development वेगवान आणि कोड अधिक वाचनीय राहतो.

</details>
