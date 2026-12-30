<details>
<summary><strong>What is async/await?</strong></summary>

### Definition
`async` आणि `await` हे C# मधील कीवर्ड्स/ऑपरेटर्स आहेत जे **thread block न करता** asynchronous code लिहिण्यासाठी वापरले जातात, ज्यामुळे application चा scalability आणि responsiveness चांगला राहतो.

### STAR
* **Situation:** जेव्हा Web API किंवा enterprise applications मध्ये database queries किंवा external HTTP/API calls सारखे I/O-bound operations चालतात, तेव्हा request thread वाट पाहण्यात block राहिल्यास high traffic मध्ये scalability आणि responsiveness कमी होतो.
* **Task:** Thread block न करता asynchronous operations हँडल करणं, जेणेकरून threads मोकळे राहतील आणि system जास्तीत जास्त concurrent requests पेलू शकेल.
* **Action:** त्यासाठी मी `async` आणि `await` वापरतो. Method execution चालू असताना `await` लागला आणि समोरचा `Task` अजून पूर्ण झाला नसेल, तर current ThreadPool thread तिथे block न होता **ThreadPool कडे release होतो** आणि इतर requests साठी वापरला जातो. Async operation पूर्ण झाल्यावर **continuation** तयार होते आणि **ThreadPool मधून उपलब्ध असलेला thread** घेऊन `await` नंतरचा राहिलेला code execute केला जातो. सोबतच मी `CancellationToken` पुढे pass करतो आणि `.Result` किंवा `.Wait()` सारखे blocking calls टाळतो.
* **Result:** यामुळे thread blocking आणि ThreadPool starvation टळतं, API latency व throughput सुधारतो, आणि request cancel झाली तरी resources स्वच्छपणे release होतात.

* **Note:** : In general, we avoid .Result and .Wait() in async/await code because they block the current thread while waiting for the task to finish—which can cause thread-pool starvation under load and deadlocks in synchronization-context environments. We use await end-to-end instead.


</details>

  
<details>
<summary><strong>ThreadPool Starvation</strong></summary>

### काय आहे?
**ThreadPool Starvation** म्हणजे जेव्हा उपलब्ध **ThreadPool threads** ब्लॉक होऊन किंवा कामात अडकून पडतात आणि नवीन requests किंवा `await` continuations चालवण्यासाठी मोकळे threads उपलब्ध राहत नाहीत—त्यामुळे latency वाढते, timeouts येतात आणि throughput कमी होतो.

### मुख्य कारणे
* **`.Result` / `.Wait()` किंवा Blocking Calls:** Threads वाट पाहण्यात ब्लॉक होतात.
* **Traffic Spike:** एकदम जास्त requests आल्यावर ThreadPool नवीन threads लगेच पूर्णपणे वाढवू शकत नाही.
* **अनावश्यक `Task.Run()`:** गरज नसताना background threads वापरल्याने pool लवकर भरतो.

### कसे टाळायचे?
* पूर्ण फ्लोमध्ये **`async/await`** वापरा; `.Result` / `.Wait()` टाळा.
* `Thread.Sleep()` ऐवजी `await Task.Delay()` आणि async I/O APIs वापरा.
* `CancellationToken` पुढे पास करा.

### 30-Second Spoken Answer
> "ThreadPool starvation happens when available ThreadPool threads are blocked or tied up—commonly from `.Result`/`.Wait()`, blocking I/O, or sudden traffic spikes—leaving no free threads for incoming requests or async continuations. It causes high latency and timeouts, which we avoid by using `async/await` end-to-end, avoiding blocking calls, and propagating `CancellationToken`."

</details>




<details>
<summary><strong>.Result and .Wait() </strong></summary>

### Definition
**`.Result`** (फक्त `Task<T>` वर) आणि **`.Wait()`** (`Task` वर) हे **blocking calls** आहेत—ते task पूर्ण होईपर्यंत चालू thread ब्लॉक करतात; `.Result` रिझल्ट परत देते, तर `.Wait()` फक्त पूर्ण होण्याची वाट पाहते.

### मुख्य इंटरव्ह्यू प्रश्न व उत्तरे
* **फरक काय?** `.Result` result value देते; `.Wait()` फक्त completion साठी थांबते. दोन्ही calling thread ब्लॉक करतात.
* **का टाळायचे?** Thread block झाल्याने **ThreadPool starvation** (विशेषतः high traffic वर) आणि काही contexts मध्ये **deadlock** होऊ शकतो; तसेच `AggregateException` येऊ शकतो.
* **केव्हा वापरता येते?** फक्त अपवादात्मक synchronous/legacy boundaries मध्ये जिथे `await` शक्य नाही; सामान्यतः `await` किंवा `Task.WhenAll` वापरतात.

### STAR (मराठीत)
* **Situation:** `async` method चा `Task` किंवा `Task<T>` हाताळताना त्यावर `.Result` किंवा `.Wait()` वापरण्याची वेळ येते.
* **Task:** Thread ब्लॉक न करता आणि starvation किंवा deadlock न होऊ देता काम पूर्ण करणं.
* **Action:** मी `.Result` / `.Wait()` टाळून **end-to-end `await`** वापरतो (आणि multiple tasks साठी `await Task.WhenAll`), जेणेकरून threads मोकळे राहतील.
* **Result:** Thread blocking आणि ThreadPool starvation टळून API चा scalability व performance टिकून राहतो.

</details>

<details>
<summary><strong>CancellationToken आणि CancellationTokenSource </strong></summary>

### Definition
**`CancellationTokenSource`** हे cancellation signal तयार व नियंत्रित करणारे class आहे, तर **`CancellationToken`** हे त्या signal चा read-only token आहे जो methods, EF Core आणि `HttpClient` पर्यंत पास करून काम वेळेवर आणि सुरक्षितपणे थांबवता येते.

### STAR
* **Situation:** जेव्हा user request cancel करतो किंवा timeout येतो, तेव्हा चालू राहिलेले DB/HTTP/background operations अनावश्यक resources वापरत राहतात.
* **Task:** Cancellation signal मिळाल्यावर चालू असलेले async काम cooperative पद्धतीने थांबवून resources मोकळे करणं.
* **Action:** मी **`CancellationTokenSource`** (किंवा controller मध्ये `HttpContext.RequestAborted`) मधून **`CancellationToken`** घेऊन तो service, EF Core (`ToListAsync(ct)`) आणि `HttpClient` पर्यंत pass करतो, आणि गरज तिथे `ct.ThrowIfCancellationRequested()` वापरून काम थांबवतो.
* **Result:** अनावश्यक DB/network load आणि resource waste कमी होऊन application चा scalability व responsiveness सुधारतो.

# CancellationToken Flow: Angular पासून EF Core पर्यंत

## थोडक्यात

UI कडून `CancellationToken` थेट जात नाही. UI फक्त HTTP request रद्द करतो (tab बंद करणे, navigate करणे, किंवा Angular मध्ये subscription `unsubscribe` करणे). ASP.NET Core ते connection बंद होणं ओळखतो आणि `HttpContext.RequestAborted` token ला cancel करतो. तेच token action method मध्ये parameter म्हणून inject होतं.

## पूर्ण Flow

### 1. UI (Angular)

User ने search करताना नवीन टाईप केलं, म्हणून आधीची request रद्द करायची आहे.

```typescript
this.search$.pipe(
  switchMap(term => this.http.get('/api/orders?term=' + term))
).subscribe(...);
```

`switchMap` आधीची HTTP request आपोआप `unsubscribe` करतो, आणि browser ते connection abort करतो.

### 2. Kestrel / ASP.NET Core

Connection तुटलेलं ओळखतो आणि `HttpContext.RequestAborted` token cancel करतो.

### 3. Model Binding

Action method मध्ये `CancellationToken` parameter असेल, तर framework `RequestAborted` token आपोआप त्यात भरतो.

```csharp
[HttpGet]
public async Task<IActionResult> GetOrders(string term, CancellationToken ct)
{
    var result = await _service.SearchAsync(term, ct);
    return Ok(result);
}
```

### 4. Service Layer

Token पुढे pass करा.

```csharp
public async Task<List<Order>> SearchAsync(string term, CancellationToken ct)
{
    return await _repo.GetOrdersAsync(term, ct);
}
```

### 5. Repository / EF Core

Token EF ला द्या.

```csharp
return await _context.Orders
    .Where(o => o.Name.Contains(term))
    .ToListAsync(ct);
```

### 6. Cancel झाल्यावर काय होतं

- EF Core चालू असलेली SQL query रद्द करतो.
- `OperationCanceledException` (किंवा `TaskCanceledException`) throw होतो.
- तो वर bubble होतो आणि request थांबते.
- ASP.NET Core हा exception शांतपणे हाताळतो. Client ला response जात नाही, कारण connection आधीच बंद आहे.

## Flow Diagram

```
Angular (unsubscribe / switchMap)
        |
        v
Browser aborts HTTP request
        |
        v
Kestrel detects disconnect -> HttpContext.RequestAborted cancelled
        |
        v
Model binding -> Controller action (CancellationToken ct)
        |
        v
Service (ct) -> Repository (ct) -> EF Core ToListAsync(ct)
        |
        v
SQL query cancelled -> OperationCanceledException -> request ends
```

## महत्त्वाचे मुद्दे

- Token **प्रत्येक layer मधून पुढे pass करा** (controller, service, repository, `HttpClient` calls). एका layer ने सोडला, तर तिथून पुढचं काम cancel होत नाही.
- CPU-bound loop मध्ये `ct.ThrowIfCancellationRequested()` मॅन्युअली टाका.
- `OperationCanceledException` catch करून error म्हणून log करू नका. हा सामान्य प्रकार आहे.
- **फायदा:** User ने request रद्द केल्यावर server वर उगाच DB/API काम चालू राहत नाही, म्हणून संसाधनं वाचतात.

## Interview मध्ये सांगण्यासाठी

> "Client ने request abort केली की ASP.NET Core `RequestAborted` token cancel करतो. Action method च्या `CancellationToken` parameter मध्ये तेच token bind होतं. मी ते service आणि EF Core `ToListAsync(ct)` पर्यंत पास करतो, म्हणजे अनावश्यक query आणि काम थांबतं."


</details>

<details>
<summary><strong>async Without await </strong></summary>

### Definition
An **`async` method without `await`** is a method marked `async` that has no `await` inside it—it runs synchronously until return, triggers compiler warning `CS1998`, and still incurs async state machine / `Task` overhead.

### Key Takeaways
* Triggers compiler warning `CS1998` ("This async method lacks 'await' operators...").
* Prefer returning `Task.FromResult(value)` or `Task.CompletedTask` without `async` when no `await` is needed.
* Only leave it temporarily if you plan to add `await` right away.

### STAR (मराठीत)
* **Situation:** `async` method मध्ये `await` नसताना `CS1998` warning येतो आणि अनावश्यक state machine व task allocation overhead निर्माण होतो.
* **Task:** अनावश्यक async overhead आणि warnings टाळून method स्वच्छ व कार्यक्षम ठेवणं.
* **Action:** गरज नसताना `async` काढून `Task.FromResult(...)` किंवा `Task.CompletedTask` रिटर्न करतो, किंवा खरोखर async call असेल तिथे `await` वापरतो.
* **Result:** Warning आणि अतिरिक्त allocation overhead टाळून कोड अधिक स्पष्ट राहतो.

</details>

<details>
<summary><strong>Task vs ValueTask </strong></summary>

**Task** किंवा **Task< T >** हा **reference type** आहे, तर **ValueTask** किंवा **ValueTask < T > ** हा **value type** आहे. **Task** किंवा **Task<T>** हा async operations साठी आपला **default** पर्याय आहे आणि त्यासाठी **heap allocation** करावे लागते. याउलट, **ValueTask** हा जेव्हा result आधीच तयार असतो किंवा **fast path** वरून मिळतो, तेव्हा **heap allocation** वाचवण्यासाठी वापरला जातो. तसेच, **Task** किंवा **Task<T>** आपण कितीही वेळा **await** करू शकतो, पण **ValueTask** हा **फक्त एकदाच await** करायचा असतो.
</details>

<details>
<summary> # .NET मधील Deadlock</summary>

## 1. Deadlock म्हणजे काय?
दोन किंवा अधिक threads **एकमेकांकडे असलेल्या resource ची वाट पाहतात**, त्यामुळे कोणीच पुढे जात नाही.
> Thread 1 कडे A आहे आणि B हवा. Thread 2 कडे B आहे आणि A हवा.

## 2. Code उदाहरण
```csharp
// Thread 1
lock (_a) { lock (_b) { } }
// Thread 2 (उलटा क्रम → धोका)
lock (_b) { lock (_a) { } }
```

## 3. कधी होतो? (चार अटी, एकत्र)
- **Mutual exclusion:** resource एका वेळी एकालाच.
- **Hold and wait:** एक धरून दुसऱ्याची वाट.
- **No preemption:** जबरदस्तीने काढून घेता येत नाही.
- **Circular wait:** वाट पाहण्याचे वर्तुळ.

यातली एक अट मोडली तर deadlock होत नाही.

## 4. Async मधील deadlock
- `.Result` / `.Wait()` thread block करतात.
- UI apps आणि जुन्या ASP.NET मध्ये `await` नंतरचा code त्याच thread वर यायचा प्रयत्न करतो, पण तो thread block असतो → deadlock.
- **ASP.NET Core** मध्ये SynchronizationContext नाही, म्हणून हा प्रकार होत नाही.
- Library code मध्ये `ConfigureAwait(false)` मदत करते.

## 5. उपाय
- सगळीकडे **एकाच क्रमाने lock** घ्या.
- Lock **लहान** ठेवा; आत API/DB call टाळा.
- **Timeout** वापरा: `Monitor.TryEnter`, `SemaphoreSlim.WaitAsync`.
- **Async all the way** (`await`).
- `lock` च्या आत `await` करता येत नाही; `SemaphoreSlim` वापरा.

```csharp
private readonly SemaphoreSlim _gate = new(1, 1);

if (await _gate.WaitAsync(TimeSpan.FromSeconds(5)))
{
    try { await SaveAsync(); }
    finally { _gate.Release(); }
}
```

## 6. Deadlock vs Thread Starvation
| Deadlock | Thread Pool Starvation |
|---|---|
| एकमेकांची वाट | मोकळा thread नाही |
| आपोआप सुटत नाही | हळू हळू सुटू शकते, app खूप slow |
| कारण: lock क्रम, blocking | कारण: blocking calls, sync I/O |

## Interview Answer (English)
> A deadlock happens when two or more threads wait for each other's resources, so none can proceed. I prevent it by acquiring locks in a consistent order, keeping locked sections small, using timeouts and using async/await instead of `.Result` or `.Wait()`. For async locking I use `SemaphoreSlim`. It is different from thread pool starvation, where there are no free threads because they are blocked.

## In my word

> A deadlock happens when **two or more threads wait on resources held by each other and neither can proceed** . To avoid it, we should **use async and await end-to-end instead of .Result or .Wait()**, **keep locked sections small**, **follow the same lock-acquisition order across the application**, and **use timeouts where needed**. **In modern** .NET and ASP.NET Core, classic SynchronizationContext deadlocks are much less common, so blocking calls mostly cause **thread-pool starvation** instead.


## लक्षात ठेवा
**क्रम एक, lock लहान, timeout ठेवा, `await` करा.**
</details>
