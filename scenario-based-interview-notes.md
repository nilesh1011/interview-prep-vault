# Scenario-Based Interview Questions – Notes

> Transcribed from handwritten notes (Angular, .NET API, DB, microservices scenarios). Question numbers follow your original numbering. Parts marked **[unclear]** were hard to read in the photo.

---

# दोन Technical Issues that I faced on production

<details>
<summary><b>१. Socket Exhaustion (TSA)</b> </summary>

#### कोणत्या services मध्ये?
**Event Registration service → Player service** (हे **उदाहरण** आहे. तुमच्या कोड किंवा logs मध्ये खात्री करा.)

#### फ्लो
प्लेयर रजिस्टर करतो → API Gateway → Event Registration service → Refit कॉल → Player service (प्लेयरची माहिती)

#### Problem
"Registration सुरू झाल्यावर production मध्ये Event Registration service कडून Player service ला होणारे कॉल्स अधूनमधून fail होत होते. Dev आणि QA मध्ये हे येत नव्हतं."

#### Investigation
"CloudWatch logs मध्ये `SocketException` दिसलं. EC2 server वर `netstat` ने पाहिल्यावर खूप connections `TIME_WAIT` मध्ये होते."

#### Root cause
"प्रत्येक request साठी नवीन `HttpClient` तयार करून Refit client बनवला जात होता."

```csharp
// चूक: प्रत्येक request ला नवीन HttpClient
var client = new HttpClient { BaseAddress = new Uri(playerUrl) };
var api = RestService.For<IPlayerApi>(client);
```

"HttpClient dispose केला तरी connection काही वेळ `TIME_WAIT` मध्ये राहतं. Traffic वाढला की उपलब्ध ports संपतात."

#### Solution
```csharp
// Program.cs
builder.Services
    .AddRefitClient<IPlayerApi>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri(playerUrl));
```

"आता `IPlayerApi` constructor मध्ये inject होतो. `IHttpClientFactory` आतला message handler पुन्हा वापरते, त्यामुळे connections reuse होतात."

#### Result
"Socket errors बंद झाले आणि connections ची संख्या स्थिर राहिली."

#### Follow-up प्रश्न
- **Static `HttpClient` का नाही?** चालतो, पण DNS बदलांसाठी `PooledConnectionLifetime` सेट करावा लागतो.
- **Factory handler किती वेळ ठेवते?** Default २ मिनिटं.
- **Dev मध्ये का आलं नाही?** तिथे traffic कमी होता.
- **Circuit breaker ने सुटलं असतं का?** नाही. तो connection reuse करत नाही.
- **Fix कसा तपासला?** Load test करून connections ची संख्या पाहता येते. तुम्ही काय केलं ते सांगा.

</details>

<details>
<summary><b>२. Screen Size Issue (SignX)</b></summary>

#### Problem
"Admin ने मोठ्या screen वर ठेवलेले textbox आणि signature fields, प्लेयरच्या laptop किंवा mobile वर वेगळ्या जागी दिसत होते."

#### Root cause
"Position आणि size screen च्या pixels मध्ये सेव्ह होत होते. Screen बदलली की PDF page ची दाखवलेली साईज बदलते, पण pixels तेच राहतात."

#### Solution
"x, y, width, height हे PDF page च्या टक्केवारीत सेव्ह केले. Render करताना चालू page साईजवरून pixels काढले."

```ts
// सेव्ह करताना
xPercent = (x / pageWidth) * 100;
yPercent = (y / pageHeight) * 100;

// दाखवताना
x = (xPercent / 100) * currentPageWidth;
y = (yPercent / 100) * currentPageHeight;
```

`width` आणि `height` साठीही हाच हिशोब. Screen resize झाली की controls पुन्हा render करायचे.

#### Result
"सगळ्या screen sizes वर controls एकाच जागी दिसू लागले आणि final PDF मध्येही बरोबर आले."

#### Follow-up प्रश्न
- **Multiple pages?** प्रत्येक control सोबत page number सेव्ह करायचा.
- **Final PDF मध्ये जागा कशी जुळवली?** PDF च्या coordinates मध्ये सहसा origin खाली डावीकडे असतो, तर browser मध्ये वर डावीकडे. तसं असेल तर y उलटा करावा लागतो. तुमच्या PDF API चा नियम तपासा.

</details>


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


# .NET Core मध्ये File Upload: S3 Pre-signed URL vs थेट API

या document मध्ये file upload करण्याच्या दोन्ही पद्धती, त्यांचा code, तुलना आणि interview साठी उत्तर दिलेलं आहे.

---

## Approach १: S3 Pre-signed URL (Direct upload)

### कसं काम करतं
1. Client आपल्या API ला सांगतो: "मला `photo.jpg` upload करायचा आहे".
2. API user ची तपासणी करते (authentication, file type, size) आणि short-lived pre-signed URL तयार करते.
3. API ते URL आणि object key client ला परत देते.
4. Client **थेट S3 ला** `PUT` request करून file upload करतो.
5. Upload झाल्यावर S3 event किंवा client चा "confirm" call यामुळे API database मध्ये metadata save करते.

### API Code (URL तयार करणं)

NuGet package: `AWSSDK.S3`

```csharp
using Amazon.S3;
using Amazon.S3.Model;
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api/[controller]")]
public class FilesController : ControllerBase
{
    private readonly IAmazonS3 _s3Client;

    public FilesController(IAmazonS3 s3Client) => _s3Client = s3Client;

    [HttpPost("upload-url")]
    public IActionResult GetUploadUrl(string fileName, string contentType)
    {
        var key = $"uploads/{Guid.NewGuid()}_{fileName}"; // unique key

        var request = new GetPreSignedUrlRequest
        {
            BucketName = "my-bucket",
            Key = key,
            Verb = HttpVerb.PUT,
            Expires = DateTime.UtcNow.AddMinutes(10), // कमी वेळ
            ContentType = contentType
        };

        var url = _s3Client.GetPreSignedURL(request);
        return Ok(new { url, key });
    }
}
```

### Client Code

```javascript
// 1. API कडून URL मागवा
const res = await fetch(
  `/api/files/upload-url?fileName=${file.name}&contentType=${file.type}`,
  { method: "POST" }
);
const { url, key } = await res.json();

// 2. थेट S3 ला upload करा
await fetch(url, {
  method: "PUT",
  headers: { "Content-Type": file.type },
  body: file
});
```

### फायदे
- File आपल्या server मधून जात नाही, त्यामुळे memory, CPU आणि bandwidth वाचतात.
- मोठ्या files आणि जास्त traffic साठी खूप चांगलं scale होतं.
- मोठ्या files साठी multipart upload वापरता येतो (parallel upload, failed part चा retry, 5 TB पर्यंत).

### तोटे
- Steps जास्त आहेत (URL मागवणं, upload, confirm).
- File save होण्याआधी server वर content validate करता येत नाही. ते upload नंतर S3 event + Lambda ने करावं लागतं.
- Pre-signed PUT मध्ये max size सक्तीने लागू करता येत नाही. त्यासाठी pre-signed **POST** आणि `content-length-range` condition वापरा.

### सुरक्षेसाठी काय करावं
- Short expiry ठेवा (5 ते 15 मिनिटं).
- Object key server वरच तयार करा, client च्या file name वर विश्वास ठेवू नका.
- URL देण्याआधी user authenticate करा.
- Bucket private ठेवा आणि CORS फक्त आपल्या domain साठी चालू करा.
- IAM role ला minimum permission द्या (फक्त त्या prefix वर `s3:PutObject`).

---

## Approach २: थेट API द्वारे Upload (`IFormFile`)

### कसं काम करतं
Client `multipart/form-data` म्हणून file आपल्या API ला पाठवतो. API ती file तपासते आणि S3 किंवा disk वर save करते.

### API Code

```csharp
[HttpPost("upload")]
[RequestSizeLimit(50_000_000)] // 50 MB max
public async Task<IActionResult> Upload(IFormFile file)
{
    if (file == null || file.Length == 0)
        return BadRequest("File निवडलेली नाही.");

    var allowed = new[] { ".jpg", ".png", ".pdf" };
    var ext = Path.GetExtension(file.FileName).ToLowerInvariant();
    if (!allowed.Contains(ext))
        return BadRequest("हा file type चालणार नाही.");

    var key = $"uploads/{Guid.NewGuid()}{ext}"; // client चं नाव वापरू नका

    using var stream = file.OpenReadStream();
    await _s3Client.PutObjectAsync(new PutObjectRequest
    {
        BucketName = "my-bucket",
        Key = key,
        InputStream = stream,
        ContentType = file.ContentType
    });

    return Ok(new { key });
}
```

Disk वर save करायचं असेल तर:

```csharp
var path = Path.Combine("wwwroot/uploads", $"{Guid.NewGuid()}{ext}");
using var fs = new FileStream(path, FileMode.Create);
await file.CopyToAsync(fs);
```

### Multiple files

```csharp
public async Task<IActionResult> Upload(List<IFormFile> files) { /* प्रत्येक file साठी loop */ }
```

### Client Code

```javascript
const formData = new FormData();
formData.append("file", file);
await fetch("/api/files/upload", { method: "POST", body: formData });
```

### मोठ्या files साठी Limits (`Program.cs`)

```csharp
builder.WebHost.ConfigureKestrel(o => o.Limits.MaxRequestBodySize = 100_000_000);
builder.Services.Configure<FormOptions>(o => o.MultipartBodyLengthLimit = 100_000_000);
```

`IFormFile` file ला memory किंवा temp file मध्ये buffer करते. खूप मोठ्या files साठी `MultipartReader` ने request body थेट stream करा, म्हणजे memory कमी वापरली जाते.

### फायदे
- सोपं आहे, फक्त एक call.
- Save करण्याआधीच server वर पूर्ण validation करता येतं (type, size, magic bytes, virus scan).

### तोटे
- File server मधून जाते, त्यामुळे memory आणि bandwidth जास्त लागतात.
- मोठ्या files किंवा जास्त users असतील तर scale होणं कठीण.
- मोठ्या files साठी streaming करावं लागतं, नाहीतर memory भरते.

### महत्त्वाचं
Extension सहज खोटी करता येते. म्हणून file चा खरा content (magic bytes) पण तपासा.

---

## तुलना

| मुद्दा | Pre-signed URL | थेट API |
|---|---|---|
| File server मधून जाते का | नाही | हो |
| Server वरचा load | खूप कमी | जास्त |
| Scalability | उत्तम | मर्यादित |
| Save आधी validation | नाही (नंतर event ने) | हो |
| सोपेपणा | थोडे जास्त steps | सोपं |
| कोणासाठी बेस्ट | मोठ्या files, जास्त traffic | लहान files, कडक validation |

---

## कोणतं Best?

**सर्वसाधारणपणे Pre-signed URL हा चांगला approach आहे**, विशेषतः production आणि scalable applications साठी, कारण तो server वरचा भार काढून टाकतो.

पण "सगळीकडे हाच best" असं नाही, परिस्थितीनुसार निवडा:

- **मोठ्या files (video, PDF), जास्त users, scalable system** → Pre-signed URL
- **लहान files (profile photo, छोटे documents), आणि save आधी कडक validation हवं** → थेट API

---

## Upload नंतरचे महत्त्वाचे मुद्दे (Pre-signed URL साठी)

- **Upload यशस्वी झाला हे कसं कळेल?** S3 event notification (SQS, SNS किंवा Lambda) वापरा, किंवा client कडून "confirm" API call घ्या.
- **Validation / virus scan:** S3 event ने Lambda trigger करा आणि file type तपासा, virus scan करा, thumbnail बनवा.
- **Download:** short expiry असलेला pre-signed **GET** URL द्या, किंवा CloudFront वापरा.

---

## Interview मध्ये सांगण्यासाठी उत्तर

> "File upload साठी मी दोन पद्धती वापरू शकतो. पहिली, थेट API द्वारे `IFormFile` वापरून. ती सोपी आहे आणि save आधी validation करता येतं, पण file server मधून जाते म्हणून लहान files साठी योग्य आहे. दुसरी, S3 pre-signed URL. यात API फक्त short-lived URL देते आणि client थेट S3 ला upload करतो, त्यामुळे server वर load येत नाही आणि application चांगलं scale होतं. म्हणून मोठ्या files आणि जास्त traffic साठी मी pre-signed URL निवडेन, आणि upload नंतर S3 event + Lambda ने validation आणि virus scan करेन. सुरक्षेसाठी short expiry, unique key, private bucket आणि minimum IAM permission ठेवेन."




# Monolith चं Microservices मध्ये रूपांतर (Interview उत्तर)


## टप्पा १: तयारी आणि धोरण

<details>
<summary><b>१. Big-bang rewrite नको, Strangler Fig Pattern वापरा</b></summary>

<br>

सगळं एकदम पुन्हा लिहिण्याऐवजी टप्प्याटप्प्याने migration करायचं.

- Monolith समोर **API Gateway** ठेवा.
- एकेक capability नवीन service मध्ये काढा.
- त्या capability चा traffic नवीन service कडे वळवा.
- असं करत करत monolith हळूहळू लहान होत जातं.

</details>

---

## टप्पा २: Service चे boundaries ठरवणं (प्राधान्यक्रमानुसार)

<details>
<summary><b>२. Business capability नुसार विभागणी (सर्वात महत्त्वाचा निकष)</b></summary>

<br>

Technical layer (UI, DB) नुसार नाही, तर system काय करते त्यानुसार विभागा: orders, payments, notifications. म्हणजे repos आणि services capability वर आधारित असतील. हा domain-driven design चा विचार आहे.

</details>

<details>
<summary><b>३. Coupling नुसार</b></summary>

<br>

जी functions एकमेकांवर खूप अवलंबून आहेत त्या एकाच service मध्ये ठेवा (high cohesion, low coupling). नाहीतर services मध्ये सतत network calls होतील आणि performance व complexity वाढेल.

</details>

<details>
<summary><b>४. Scalability नुसार</b></summary>

<br>

ज्या भागावर जास्त किंवा वेगळा load आहे, त्याची वेगळी service करा. म्हणजे फक्त तोच भाग scale करता येतो, पूर्ण application नाही.

</details>

<details>
<summary><b>५. Technology नुसार</b></summary>

<br>

एखादा भाग वेगळ्या technology मध्ये चांगला चालतो (उदा. ML साठी Python), तर त्याची वेगळी microservice बनवा.

</details>

<details>
<summary><b>६. Deployment frequency नुसार</b></summary>

<br>

ज्या भागात वारंवार बदल होतात, तो वेगळा करा. म्हणजे इतर code ला किंवा services ना त्रास न देता तो स्वतंत्रपणे deploy करता येतो.

</details>

<details>
<summary><b>७. Team ownership नुसार</b></summary>

<br>

एक team एका service ची मालक असते (Conway's Law). उदा. email/notifications team स्वतःची service स्वतः build, test आणि deploy करते.

**टीप:** वेगळा repo असायलाच हवा असं नाही. "वेगळा repo, किंवा किमान स्वतंत्रपणे deploy होणारी service" असं म्हणा. Mono-repo मध्ये स्वतंत्र pipelines ठेवूनही हे करता येतं.

</details>

---

## टप्पा ३: Migration ची सुरुवात

<details>
<summary><b>८. कमी धोक्याच्या module पासून सुरुवात</b></summary>

<br>

कमी coupled असलेली service आधी काढा, जसं notifications किंवा email. त्यातून शिकून पुढच्या services कडे जा.

</details>

---

## टप्पा ४: तांत्रिक रचना

<details>
<summary><b>९. Database per service</b></summary>

<br>

प्रत्येक service चा स्वतःचा data असावा. Code वेगळा आणि database एकच ठेवला तर coupling तसंच राहतं.

- Tables हळूहळू वेगळे करा.
- Services मधले joins API किंवा events ने बदला.
- Transition च्या काळात events द्वारे data sync ठेवा.

हा migration मधला सर्वात अवघड भाग आहे.

</details>

<details>
<summary><b>१०. Communication</b></summary>

<br>

- **Synchronous:** REST / gRPC
- **Asynchronous:** Message queue (SQS, Kafka, RabbitMQ)

शक्य तिथे async वापरा, म्हणजे runtime वर tight coupling येत नाही.

</details>

<details>
<summary><b>११. Data consistency</b></summary>

<br>

Services मध्ये एकत्र transaction होत नाही. म्हणून **Saga pattern** (choreography किंवा orchestration) आणि eventual consistency वापरा. काही चुकलं तर compensating action करा.

</details>

<details>
<summary><b>१२. Resilience</b></summary>

<br>

एखादी service बंद पडली तर:

- Retries आणि timeouts
- Circuit breaker (.NET मध्ये **Polly**)
- Fallback

</details>

---

## टप्पा ५: Supporting infrastructure

<details>
<summary><b>१३. Platform आणि tooling</b></summary>

<br>

- API Gateway
- Containers (Docker, Kubernetes / ECS)
- प्रत्येक service साठी वेगळा CI/CD
- Centralized logging
- Distributed tracing
- Monitoring

</details>

---



