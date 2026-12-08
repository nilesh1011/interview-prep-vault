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
  
