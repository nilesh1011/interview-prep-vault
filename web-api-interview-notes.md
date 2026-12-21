# Web API – Interview Notes

> Transcribed from handwritten notes. Question numbers follow your original numbering. "*(no answer in notes)*" marks questions where the page had no answer written.

---

## Part 1: Web API Basics, REST, Authentication (Q182–Q196)

### 182) What is Web API & its purpose?
- Access from **multiple apps**.

```
DB ⇄ Web API ⇄ Android app / Web app
```

### 184) What are HTTP verbs or HTTP methods?
- `OPTIONS`, `GET`, `POST`, `PUT`, `DELETE`, `PATCH`


<details>
<summary><b> OPTIONS म्हणजे काय?</b></summary>

OPTIONS ही एक HTTP मेथड आहे. तिच्याद्वारे क्लायंट सर्व्हरला विचारतो, "या URL वर मला कोणत्या मेथड्स आणि हेडर्स वापरायची परवानगी आहे?" ती डेटा वाचत किंवा बदलत नाही, फक्त माहिती देते.

```http
OPTIONS /api/users HTTP/1.1
Host: example.com
```

```http
HTTP/1.1 204 No Content
Allow: GET, POST, PUT, PATCH, DELETE, OPTIONS
```

<b>२. CORS preflight (सर्वात महत्त्वाचा उपयोग)</b>

समजा फ्रंटएंड `app.com` वर आहे आणि API `api.com` वर आहे. `PUT`, `PATCH`, `DELETE` रिक्वेस्ट, किंवा `Authorization` सारखे हेडर असलेली रिक्वेस्ट पाठवण्यापूर्वी ब्राउझर **आपोआप** एक OPTIONS रिक्वेस्ट पाठवतो.

ब्राउझरची रिक्वेस्ट:

```http
OPTIONS /users/1 HTTP/1.1
Host: api.com
Origin: https://app.com
Access-Control-Request-Method: PUT
Access-Control-Request-Headers: Authorization
```

सर्व्हरचे उत्तर:

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.com
Access-Control-Allow-Methods: GET, PUT, DELETE
Access-Control-Allow-Headers: Authorization
```

परवानगी असेल तरच ब्राउझर खरी `PUT` रिक्वेस्ट पाठवतो, नाहीतर CORS error येतो.

३. Safe आणि Idempotent म्हणजे काय?</b>

- **Safe:** सर्व्हरवरील डेटा बदलत नाही.
- **Idempotent:** तीच रिक्वेस्ट कितीही वेळा पाठवली तरी परिणाम तोच राहतो.

OPTIONS ही दोन्ही आहे.


<b>४. इंटरव्ह्यूसाठी छोटं उत्तर</b>

> "OPTIONS ही HTTP मेथड एखाद्या resource साठी कोणत्या मेथड्स आणि हेडर्स allowed आहेत हे सांगते. ती safe आणि idempotent आहे. ब्राउझर CORS मध्ये preflight रिक्वेस्टसाठी तिचा वापर करतो."

</details>

### 185) Difference between REST API and Web API
- **REST** is a set of rules / guidelines.

### 186) What are REST guidelines? Difference between REST & RESTful?
- See **REST Guidelines** below (revised version from a later page).

<details>
<summary>Original list (crossed out in the notes)</summary>

1. Separation of client and server
2. **Stateless:** every request will be treated as new
3. **Uniform interface:** identify resources by URL (e.g. order list)
4. **Cacheable:** API response should be cacheable
5. **Layered system:** system should follow a layered pattern, e.g. MVC

</details>

### 187) Is it possible to use WCF as a RESTful service?
- **Yes.**

### 189) What is the difference between API controller & MVC controller?
*(no answer in notes)*

### 190) Types of authentication techniques in Web API
1. **Basic authentication** – username, password
2. **API key authentication**
3. **Token-based authentication** – JWT, Refresh token
4. **Certificate-based authentication**
5. **Windows authentication**
6. **Multi-factor authentication**

### 193) What is token-based authentication?
- Username/password → **JWT token**, **refresh token**.

### 194) What is JWT token authentication?
*(no answer in notes)*

### 195) Parts of a JWT token
- **Header**
- **Payload**
- **Signature**

### 196) Where does the JWT token reside?
- In the **request header**.
- Key → `Authorization`
- Value → `Bearer <token>`

---

## Part 2: Testing, Return Types, Content Negotiation (Q197–Q203)

### 197) How to test an API? What are the tools?
- **Swagger**, **Postman**

### 198) What are the main return types supported in Web API?

| # | Return type | Purpose |
|---|---|---|
| 1 | `HttpResponseMessage` | Allows developers to customize the HTTP response with custom status code, header and content |
| 2 | `IHttpActionResult` | Wrapper over `HttpResponseMessage`; does everything it does with fewer lines of code |
| 3 | `JsonResult` | Serialize object to JSON |
| 4 | `XmlResult` | Serialize object to XML |
| 5 | `FileStreamResult` | Return a file |
| 6 | `EmptyResult` | Empty result with specified status code |
| 7 | `StatusCodeResult` | Response message with status code and **no content** |
| 8 | `RedirectResult` | Redirect client to a URL |

### 199) Difference between `HttpResponseMessage` and `IHttpActionResult`
- Both are the same, but `IHttpActionResult` is **more readable, flexible and easily testable**.

### 200) Difference between `IActionResult` & `IHttpActionResult`
- `IHttpActionResult` → **ASP.NET Web API**
- `IActionResult` → **ASP.NET Core**

### 201) What is content negotiation?
- Client is requesting data in a **specific format**.
- Implemented with the help of the **`MediaTypeFormatter`** class.

### 202) What is `MediaTypeFormatter`?
- It handles the **conversion of objects into serialized formats**.

### 203) What are status codes?

*(See the detailed breakdown below.)*

---

## HTTP Status Codes

### 2xx – Success

| Code | Name | Notes |
|---|---|---|
| **200** | OK | Success for GET, PUT, PATCH |
| **201** | Created | POST |
| **202** | Accepted | Asynchronous / background operation |
| **204** | No Content | Returned after a successful operation that doesn't need to return data (DELETE) |

### 4xx – Client Errors

| Code | Name | Notes |
|---|---|---|
| **400** | Bad Request | Payload problem: syntax, data type, empty |
| **401** | Unauthorized | Username, password |
| **403** | Forbidden | Role |
| **404** | Not Found | URL wrong |
| **405** | Method Not Allowed | Method is not registered |
| **409** | Conflict | Trying to register a user with an existing email |
| **415** | Unsupported Media Type | API is expecting XML but client sends JSON |
| **422** | Unprocessable Entity | Payload is correct but validation failed |
| **429** | Too Many Requests | Rate limiting |

### 5xx – Server Errors

| Code | Name | Notes |
|---|---|---|
| **500** | Internal Server Error | Request is OK, error on the server side |
| **502** | Bad Gateway | Gateway received an invalid response from the backend server |
| **503** | Service Unavailable | Server is temporarily unable to process the request because it is busy, overloaded or under maintenance. Try again later. |
| **504** | Gateway Timeout | Server failed to respond to the gateway within the timeout period |

---

## Idempotency Key

- कुठे तयार होते → **client-side**
- Key `Idempotency-Key` नावाच्या **HTTP header** मधून server वर पाठवली जाते.
- एका transaction attempt साठी, किंवा app ने auto-retry केले तरीही, **same key व same payload** पाठवला जातो.
- **नवीन key फक्त नवीन payment attempt साठी** generate होते.

---

## REST Guidelines

1. **Statelessness**
   - Server हा user ची कोणतीही info session मध्ये save करून ठेवत नाही. प्रत्येक request स्वतंत्र असते.
2. **URL naming**
   - URL मध्ये `get` / `create` / `delete` असे **verbs वापरू नयेत**.
   - ज्या त्या operation साठी योग्य **HTTP method** वापरावी.
3. **Proper status code**
   - Response मध्ये योग्य status code वापरावा.
4. **API versioning**
   - URL मधून
   - Header मधून
5. **Pagination, Filtering, Sorting**
6. **Caching**
7. **Client/UI – Server separation**
8. *(blank in notes)*

### What is CORS and how to resolve it?
*(no answer in notes)*

---

## Filters

- Total **5 types** → memory trick: **A-R-A-E-R**

1. **A**uthorization
2. **R**esource
3. **A**ction
4. **E**xception
5. **R**esult

### 1) Authorization Filter
- Is the user valid?
- Is the role valid?
- Example: `[Authorize(Roles = "Admin")]`

### 2) Resource Filter
- Response caching, audit log
- Gives data from cache
- **Short circuit** होतो आणि cache मधून response देतो.
- Name can be anything, e.g. `[QuickCacheResourceFilter]`
- Implements the `IAsyncResourceFilter` interface

### 3) Action Filter
- **Model state validation** – validation happens here.
- Returns **400** on invalid model.
- Implement from interface `IAsyncActionFilter`

### 4) Exception Filter
- **Global exception handling**
- Can be written in `Program.cs`

### 5) Result Filter
- **Standard API response format**
