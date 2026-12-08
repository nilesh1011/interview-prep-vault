<details>
<summary><strong>What is async/await? (Definition + STAR in Marathi)</strong></summary>

### Definition
`async` आणि `await` हे C# मधील कीवर्ड्स/ऑपरेटर्स आहेत जे **thread block न करता** asynchronous code लिहिण्यासाठी वापरले जातात, ज्यामुळे application चा scalability आणि responsiveness चांगला राहतो.

### STAR
* **Situation:** जेव्हा Web API किंवा enterprise applications मध्ये database queries किंवा external HTTP/API calls सारखे I/O-bound operations चालतात, तेव्हा request thread वाट पाहण्यात block राहिल्यास high traffic मध्ये scalability आणि responsiveness कमी होतो.
* **Task:** Thread block न करता asynchronous operations हँडल करणं, जेणेकरून threads मोकळे राहतील आणि system जास्तीत जास्त concurrent requests पेलू शकेल.
* **Action:** त्यासाठी मी `async` आणि `await` वापरतो. Method execution चालू असताना `await` लागला आणि समोरचा `Task` अजून पूर्ण झाला नसेल, तर current ThreadPool thread तिथे block न होता **ThreadPool कडे release होतो** आणि इतर requests साठी वापरला जातो. Async operation पूर्ण झाल्यावर **continuation** तयार होते आणि **ThreadPool मधून उपलब्ध असलेला thread** घेऊन `await` नंतरचा राहिलेला code execute केला जातो. सोबतच मी `CancellationToken` पुढे pass करतो आणि `.Result` किंवा `.Wait()` सारखे blocking calls टाळतो.
* **Result:** यामुळे thread blocking आणि ThreadPool starvation टळतं, API latency व throughput सुधारतो, आणि request cancel झाली तरी resources स्वच्छपणे release होतात.

* **Note:** : In general, we avoid .Result and .Wait() in async/await code because they block the current thread while waiting for the task to finish—which can cause thread-pool starvation under load and deadlocks in synchronization-context environments. We use await end-to-end instead.


</details>

- Thread Block
- Unblock Thread
- Flow
- avoid .Result and .Wait() -Deadlock, ThreadPool starvation
  
<details>
<summary><strong>ThreadPool Starvation म्हणजे काय? (Definition, Causes & Prevention)</strong></summary>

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
<summary><strong>CancellationToken आणि CancellationTokenSource (Definition + STAR in Marathi)</strong></summary>

### Definition
**`CancellationTokenSource`** हे cancellation signal तयार व नियंत्रित करणारे class आहे, तर **`CancellationToken`** हे त्या signal चा read-only token आहे जो methods, EF Core आणि `HttpClient` पर्यंत पास करून काम वेळेवर आणि सुरक्षितपणे थांबवता येते.

### STAR
* **Situation:** जेव्हा user request cancel करतो किंवा timeout येतो, तेव्हा चालू राहिलेले DB/HTTP/background operations अनावश्यक resources वापरत राहतात.
* **Task:** Cancellation signal मिळाल्यावर चालू असलेले async काम cooperative पद्धतीने थांबवून resources मोकळे करणं.
* **Action:** मी **`CancellationTokenSource`** (किंवा controller मध्ये `HttpContext.RequestAborted`) मधून **`CancellationToken`** घेऊन तो service, EF Core (`ToListAsync(ct)`) आणि `HttpClient` पर्यंत pass करतो, आणि गरज तिथे `ct.ThrowIfCancellationRequested()` वापरून काम थांबवतो.
* **Result:** अनावश्यक DB/network load आणि resource waste कमी होऊन application चा scalability व responsiveness सुधारतो.

</details>
