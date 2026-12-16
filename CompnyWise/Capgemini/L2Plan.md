# L2 Interview Preparation Plan (Capgemini - .NET Fullstack + Angular)

सुरुवात Priority 1 पासून करा. क्रम priority नुसार आहे.

---

## Priority 1: Project आणि Introduction (सर्वात आधी)

- [x] 1.5 मिनिटांची self-introduction लिहून पाठ करा
- [ ] Signetix साठी STAR तयार करा (Problem, भूमिका, काय बनवलं, Result)
- [ ] TSA साठी STAR तयार करा
- [ ] DC-AI साठी STAR तयार करा
- [ ] प्रत्येक project चा architecture diagram कागदावर काढा
- [ ] प्रत्येक project 3-4 मिनिटांत समजावण्याचा सराव करा
- [ ] "सर्वात कठीण problem" ची 1 खरी गोष्ट तयार करा
- [ ] "Production मधला issue" ची 1 खरी गोष्ट तयार करा
- [ ] 20% infra cost कशी कमी झाली त्याचं कारण स्पष्ट सांगता येईल
- [ ] DocuSign replace करण्याचं कारण आणि फायदा सांगता येईल
- [ ] Resume दुरुस्त करा: Ampity च्या तारखा (April 2021 - June 2026)
- [ ] Resume दुरुस्त करा: React साठी "Architected" ऐवजी "Developed and maintained"
- [ ] Gap (June 2026 नंतर) साठी खरं उत्तर तयार ठेवा

---

## Priority 2: .NET Core, Web API आणि EF Core (अंदाजे 40%)

प्रत्येक topic साठी: व्याख्या -> उदाहरण -> project मध्ये कुठे वापरलं

### .NET Core / Web API
- [ ] Middleware pipeline आणि त्याचा order
- [ ] DI lifetimes (Singleton / Scoped / Transient) आणि captive dependency
- [ ] Filters आणि global exception handling
- [ ] async/await, Task, deadlock, ConfigureAwait
- [ ] JWT flow: token कुठे साठवला, refresh token, expiry, logout
- [ ] Clean Architecture चे layers आणि dependency direction
- [ ] REST best practices: status codes, versioning, pagination
- [ ] Model validation

### EF Core
- [ ] N+1 problem
- [ ] Include, AsNoTracking, projection
- [ ] Migrations
- [ ] Transactions
- [ ] Concurrency (RowVersion)
- [ ] EF slow पडलं तर काय करता (Dapper / stored procedure)

### Design Patterns
- [ ] SOLID principles
- [ ] Repository
- [ ] Factory
- [ ] Singleton
- [ ] Unit of Work

---

## Priority 3: Angular + RxJS (अंदाजे 25%)

- [ ] Change detection: Default vs OnPush
- [ ] Lifecycle hooks
- [ ] RxJS: switchMap vs mergeMap
- [ ] RxJS: debounceTime
- [ ] Subject vs BehaviorSubject
- [ ] Unsubscribe पद्धती (async pipe, takeUntil)
- [ ] Interceptors (token लावणं, error handling)
- [ ] Guards आणि resolvers
- [ ] Lazy loading
- [ ] Reactive forms आणि custom validators
- [ ] State management
- [ ] Performance: trackBy, OnPush, bundle size
- [ ] वापरलेली Angular version आणि नवीन बदल (standalone, signals)

---

## Priority 4: SQL Server (अंदाजे 10%)

- [ ] Index प्रकार (clustered / non-clustered)
- [ ] Execution plan
- [ ] Stored procedure vs query
- [ ] Transactions आणि deadlock
- [ ] Query slow असेल तर काय कराल
- [ ] 2nd highest salary query
- [ ] Duplicates काढणारी query
- [ ] ROW_NUMBER / RANK
- [ ] Joins

---

## Priority 5: Microservices, AWS, Docker, CI/CD, Design (अंदाजे 15%)

- [ ] Microservices: services कशा विभागल्या
- [ ] Services मधला communication (REST / message queue)
- [ ] Data consistency
- [ ] GitHub Actions pipeline step by step
- [ ] Docker: image vs container, Dockerfile चे मुख्य भाग
- [ ] EC2 वर deployment
- [ ] S3 pre-signed URL upload flow (CORS, expiry, SignatureDoesNotMatch, POST policy)
- [ ] Security: SQL injection
- [ ] Security: XSS
- [ ] Security: CSRF
- [ ] Security: CORS
- [ ] Scenario: "API slow झाली तर काय तपासाल?"
- [ ] Scenario: "1 लाख records कसे हाताळाल?"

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

---

## 3 दिवसांचं वेळापत्रक

### दिवस 1
- [ ] सकाळ: Intro, resume दुरुस्ती, 3 projects चे STAR
- [ ] दुपार: Architecture diagrams आणि कठीण problem ची उदाहरणं
- [ ] संध्याकाळ: .NET Core (middleware, DI, async, JWT)

### दिवस 2
- [ ] सकाळ: EF Core, Web API best practices, design patterns
- [ ] दुपार: Angular + RxJS
- [ ] संध्याकाळ: SQL queries

### दिवस 3
- [ ] सकाळ: Microservices, AWS, Docker, CI/CD, scenario प्रश्न
- [ ] दुपार: React (हलकं) + सगळ्याची उजळणी
- [ ] संध्याकाळ: Mock interview + चुकलेल्या topics

---

## फक्त 1 दिवस असेल तर

- [ ] Intro आणि 3 projects (3 तास)
- [ ] .NET Core आणि EF Core (3 तास)
- [ ] Angular आणि RxJS (2 तास)
- [ ] SQL आणि scenario प्रश्न (1 तास)
- [ ] Mock interview (1 तास)

React, Docker आणि AWS ला फक्त वरवरचा आढावा.

---

## मुलाखतीच्या आदल्या दिवशी

- [ ] Teams, camera, mic तपासा
- [ ] Internet आणि बॅटरी तपासा, लॅपटॉप charging ला लावा
- [ ] शांत जागा निश्चित करा
- [ ] Resume आणि कागद-पेन जवळ ठेवा
- [ ] चांगली झोप घ्या (रात्र जागू नका)

## मुलाखतीच्या दिवशी

- [ ] 10-15 मिनिटं आधी Teams मध्ये join व्हा
- [ ] प्रश्न नीट ऐका, घाई करू नका
- [ ] उत्तर माहीत नसेल तर: "थेट अनुभव नाही, पण माझ्या समजुतीनुसार..."
- [ ] उत्तर देताना: व्याख्या -> उदाहरण -> project मध्ये वापर
