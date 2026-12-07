# Scenario-Based Interview Questions – Notes

> Transcribed from handwritten notes (Angular, .NET API, DB, microservices scenarios). Question numbers follow your original numbering. Parts marked **[unclear]** were hard to read in the photo.

---

## Part 1: Production, API & Angular Scenarios (Q1–Q7)

### 1) Locally working fine, but problem in production?

1. Deployment proper झाला की नाही ते check करणे.
2. Related changes from backend or frontend चे deploy झाले की नाही ते check करणे.
3. **Logs add** करणे.

### 2) Browser कडून API call केला की issue येतो आणि Postman वरून proper चालतो.

- **CORS issue**
- **Header missing**

### 3) Application मध्ये multiple calls, but same API केले?

- Backend ला **Rate limit** लावू.
- Frontend ला **RxJS `shareReplay`** वापरून cache करू. Same request चा data आलेला असेल तर API call न करता आपण cache मधून data घेऊ शकतो.
- **Create record** केल्यानंतर परत List GET API करण्यापेक्षा, नवीन create केलेला record **frontend वरच list मध्ये push** करायचा.
- **BehaviorSubject** मध्ये data store करायचा, म्हणजे latest data मिळेल. **[end of line cut off in photo]**

### 4) Refresh token mechanism कसे work होते?

- Client side ला आपण **timer set** करतो.
- Timer संपत आला की **popup** दाखवतो: *"Session is going to expire, do you want to extend the session?"*
- जर **Yes** press केले तर **refresh API call** करतो.

### 5) एका API चा response घेऊन दुसरा API call करायचा असेल तर?

- **`concatMap`** वापरून.

### 6) Angular application slow झाली कारण page वर 1000 data आहे?

1. **Pagination** use करणे.
2. **`@defer (on viewport)`**

### 7) Angular मध्ये `trackBy` का वापरतात?

- `*ngFor` बरोबर वापरले जाते.
- एक record update झाला असेल, तर **फक्त तोच re-render** होतो, instead of the whole table / all rows.

---

## Part 2: Performance, Scaling, Concurrency (Q7b–Q10)

### 7b) Angular चे page slow होत असेल तर काय?

**Problem:**
- असा अनुभव आला होता: एकाच page वर **50+ fields** होते.

**Solution:**
- Form ला **multiple steps** मध्ये convert केले.
- तरीही एखाद्या step मध्ये जास्त fields असतील तर **`@defer`** वापरले.
- **Facade design pattern** use केला.
- **Lazy loading.**

### 8) API suddenly 5–10 seconds घेतोय respond करायला?

**1st step:** Problem फक्त एका API साठी आहे, एका user साठी आहे, की सर्व APIs साठी आहे ते बघणे.

- **सर्व APIs** → database or infrastructure issue
- **1 API** → code issue
- Application logs in **CloudWatch**

**Then check:**
- **SQL query**
  - Analyze
  - N+1
  - Deadlock
- **External API issue**
  - Apply **circuit breaker**
- **Caching** is working fine or not

### 9) 10,000 requests / minute?

- **Auto scaling**
- **Caching**
- **RabbitMQ**
- **Circuit breaker**

### 10) Same row 2 users नी update केला?

1. **`SELECT ... FOR UPDATE`** किंवा EF मध्ये **transaction lock** वापरले जाते.
2. **RowVersion** किंवा **timestamp** fetch केला जातो आणि update करताना तोच `WHERE` clause मध्ये `id` बरोबर वापरला जातो. **Mismatch** झाला तर user ला error देतो. *(optimistic concurrency)*

---

## Part 3: Resilience, DB, Microservices (Q11–Q17)

### 11) External payment API is failing?

- **Retry with Polly** and apply **circuit breaker**
- **Idempotency key**
- Response मिळाला नाही तर **"payment pending"** असा status देतो, व **background job** ने status check करतो.

### 12) DB bottleneck, slow etc.?

- Analyze query
- Check & apply **indexes**
- **N+1 query**
- EF **`AsNoTracking`**
- **Caching (Redis)**

### 13) Convert monolithic DB / app to microservices?

- Break into **small independent services**
- Design **DB per service**
- **API Gateway** (+ **Polly**)
- **gRPC / REST**
- **RabbitMQ**
- **SAGA**
- **CQRS**

### 14) Angular मध्ये 1000 records with images मुळे slow?

- **Infinite scrolling**
- **Virtual scrolling**
- **Lazy loading** for images
- **Image thumbnails**

### 16) Refresh token (401 handling)

- **401 – Unauthorized** error आला की तो **HTTP interceptor** द्वारे handle होतो.
- इथे **refresh token चा API call** करून नवीन **access token / JWT** मिळवला जातो.
- पण इथे multiple API calls आले असतील तर **[unclear]**, म्हणून **BehaviorSubject** वापरला जातो.

### 17) Have you faced any difficult production issue you personally investigated & fixed?

- आधी REST API द्वारे microservices communicate करत होते. तिथे **RabbitMQ + Polly** use केले आणि **Socket Exhaustion** चा issue resolve केला.

---

## Angular: Page सोडताना autosave कसे करायचे?

- **`CanDeactivate`** route guard
- **`ngOnDestroy`** – हे surely execute होत नाही, कारण tab close केला तर API call जाण्याआधीच page close होतो.
- दुसऱ्या page वर गेलो तरीही save होण्याची guarantee नाही. **[unclear]**
