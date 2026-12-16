# L2 Interview Preparation Plan (Capgemini - .NET Fullstack + Angular)

सुरुवात Priority 1 पासून करा. क्रम priority नुसार आहे.

---

## Priority 1: Project आणि Introduction (सर्वात आधी)

- [x] 1.5 मिनिटांची self-introduction लिहून पाठ करा
- [x] Signetix साठी STAR तयार करा (Problem, भूमिका, काय बनवलं, Result)
- [x] TSA साठी STAR तयार करा
- [x] DC-AI साठी STAR तयार करा
- [x] प्रत्येक project चा architecture diagram कागदावर काढा
- [x] प्रत्येक project 3-4 मिनिटांत समजावण्याचा सराव करा
- [x] "सर्वात कठीण problem" ची 1 खरी गोष्ट तयार करा
- [x] "Production मधला issue" ची 1 खरी गोष्ट तयार करा
- [ ] 20% infra cost कशी कमी झाली त्याचं कारण स्पष्ट सांगता येईल
- [x] DocuSign replace करण्याचं कारण आणि फायदा सांगता येईल
- [ ] Resume दुरुस्त करा: Ampity च्या तारखा (April 2021 - June 2026)
- [ ] Resume दुरुस्त करा: React साठी "Architected" ऐवजी "Developed and maintained"
- [x] Gap (June 2026 नंतर) साठी खरं उत्तर तयार ठेवा

---

## Priority 2: .NET Core, Web API आणि EF Core (अंदाजे 40%)

प्रत्येक topic साठी: व्याख्या -> उदाहरण -> project मध्ये कुठे वापरलं

### .NET Core / Web API
- [x] Middleware pipeline आणि त्याचा order
- [x] DI lifetimes (Singleton / Scoped / Transient) आणि captive dependency
- [x] Filters आणि global exception handling
- [x] async/await, Task, deadlock, ConfigureAwait
- [x] JWT flow: token कुठे साठवला, refresh token, expiry, logout
- [x] Clean Architecture चे layers आणि dependency direction
- [x] REST best practices: status codes, versioning, pagination
- [x] Model validation

### EF Core
- [x] N+1 problem
- [x] Include, AsNoTracking, projection
- [x] Migrations
- [x] Transactions
- [x] Concurrency (RowVersion)
- [x] EF slow पडलं तर काय करता (Dapper / stored procedure)

### Design Patterns
- [x] SOLID principles
- [x] Repository
- [x] Factory
- [x] Singleton
- [x] Unit of Work
- [x] SAGA
- [x] DI
- [x] Circuit Breaker
- [x] CQRS
- [x] API Composition
- [x] Option Pattern   
---

## Priority 3: Angular + RxJS (अंदाजे 25%)

- [x] Change detection: Default vs OnPush
- [x] Lifecycle hooks
- [x] RxJS: switchMap vs mergeMap
- [ ] RxJS: debounceTime
- [x] Subject vs BehaviorSubject
- [ ] Unsubscribe पद्धती (async pipe, takeUntil)
- [x] Interceptors (token लावणं, error handling)
- [x] Guards आणि resolvers
- [x] Lazy loading
- [x] Reactive forms आणि custom validators
- [ ] State management
- [ ] Performance: trackBy, OnPush, bundle size
- [ ] वापरलेली Angular version आणि नवीन बदल (standalone, signals)

---

## Priority 4: SQL Server (अंदाजे 10%)

- [x] Index प्रकार (clustered / non-clustered)
- [x] Execution plan 
- [x] Stored procedure vs query
- [x] Transactions आणि deadlock
- [x] Query slow असेल तर काय कराल
- [x] 2nd highest salary query
- [ ] Duplicates काढणारी query
- [x] ROW_NUMBER / RANK
- [x] Joins
- [x] PatIndex
- [ ] Covering Index
- [ ] Parameter Sniffing.
---

## Priority 5: Microservices, AWS, Docker, CI/CD, Design (अंदाजे 15%)

- [ ] Microservices: services कशा विभागल्या
- [x] Services मधला communication (REST / message queue)
- [ ] Data consistency
- [ ] GitHub Actions pipeline step by step
- [ ] Docker: image vs container, Dockerfile चे मुख्य भाग
- [ ] EC2 वर deployment
- [ ] S3 pre-signed URL upload flow (CORS, expiry, SignatureDoesNotMatch, POST policy)
- [ ] Security: SQL injection
- [ ] Security: XSS
- [ ] Security: CSRF
- [ ] Security: CORS
- [x] Scenario: "API slow झाली तर काय तपासाल?"
- [x] Scenario: "1 लाख records कसे हाताळाल?"

---

## Priority 6: React (फक्त 30-45 मिनिटं)

- [ ] Angular vs React फरक
- [ ] Hooks (useEffect, useMemo, useCallback)
- [ ] Redux Toolkit (slices, thunks)
- [ ] Module Federation एका वाक्यात
- [ ] DC-AI मध्ये काय बनवलं
- [ ] अनुभव प्रामाणिकपणे सांगण्याची तयारी (सुमारे 6 महिने)

---

## Priority 7: Mock Interview (अत्यंत महत्त्वाचं)

- [ ] मोठ्याने बोलून उत्तरांचा सराव
- [ ] स्वतःचं recording करा आणि ऐका
- [ ] Mock interview (Claude किंवा मित्रासोबत)
- [ ] चुकलेल्या topics पुन्हा करा
