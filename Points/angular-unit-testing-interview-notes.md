# Angular Unit Testing — Interview Prep Notes

> Quick-revision notes for Angular Unit Testing interviews (with `TSA-SignX-UI` Angular 19 project context).

---

## 1. प्रोजेक्टबद्दल विचारल्यास काय सांगावे? (`TSA-SignX-UI`)

**"तुमच्या प्रोजेक्टमध्ये कोणते Unit Testing framework वापरले आहे?"**
> *"We use Angular's default **Jasmine + Karma** setup (`ng test`). We have `.spec.ts` files for components and services—currently focused mainly on basic smoke/rendering tests (e.g., `should create`) and a few targeted component tests (like zoom/scale logic in the PDF editor). Full API and business-logic test coverage is still pending."*

**लक्षात ठेवा (Project Facts):**
- Framework: **Jasmine** (`jasmine-core` `~5.6.0`, `@types/jasmine`)
- Test Runner: **Karma** (`karma` `~6.4.0`, `karma-coverage`, `karma-chrome-launcher`)
- Builder (`angular.json`): `@angular-devkit/build-angular:karma` (Angular चा default built-in config; स्वतंत्र `karma.conf.js` नाही)
- Script: `npm test` / `ng test`
- Jest किंवा Vitest कॉन्फिगर केलेले **नाही**.
- CI (`buildspec.yml`) मध्ये सध्या `ng test` चालवले जात नाही.

---

## 2. Core Concepts (नक्की विचारले जातात)

### Jasmine vs Karma
| Tool | Role | कसे काम करते |
|---|---|---|
| **Jasmine** | Testing Framework | टेस्ट लिहिण्यासाठी वापरतो (`describe`, `it`, `expect`, spies) |
| **Karma** | Test Runner | ब्राउझरमध्ये (Chrome / HeadlessChrome) टेस्ट चालवतो व रिझल्ट/coverage दाखवतो |

### महत्त्वाचे Keywords
- `describe()` — टेस्ट suite (ग्रुप) तयार करण्यासाठी
- `it()` — एक सिंगल टेस्ट केस
- `beforeEach()` / `afterEach()` — प्रत्येक टेस्टपूर्वी setup आणि नंतर cleanup साठी
- `expect(...).toBe(...)` / `toEqual(...)` / `toBeTruthy()` / `toHaveBeenCalled()` — assertion साठी

### `TestBed` आणि `ComponentFixture`
- **`TestBed`**: टेस्टसाठी mini Angular module/environment तयार करून component किंवा service चे dependencies configure करतो.
- **`ComponentFixture<T>`**: Component चा wrapper:
  - `fixture.componentInstance` → TypeScript class instance
  - `fixture.nativeElement` / `fixture.debugElement` → DOM / HTML तपासण्यासाठी
  - `fixture.detectChanges()` → change detection trigger करून view update करण्यासाठी

### AAA Pattern (Best Practice)
1. **Arrange** — setup आणि mock डेटा तयार करणे
2. **Act** — method कॉल करणे किंवा UI event trigger करणे
3. **Assert** — अपेक्षित रिझल्ट verify करणे

### Code Coverage Command
```bash
# Local
ng test --code-coverage

# CI / Headless
ng test --watch=false --browsers=ChromeHeadless --code-coverage
```

---

## 3. Common Interview Questions & Short Answers

### Q1. Component च्या dependencies कशा mock करता?
> "`jasmine.createSpyObj()` ने mock service तयार करून `providers: [{ provide: MyService, useValue: mockService }]` द्वारे inject करतो. नंतर `expect(mockService.method).toHaveBeenCalled()` ने तपासतो."

### Q2. `spyOn` कधी वापरतो?
> "एखाद्या खऱ्या object मधील विशिष्ट method चे वर्तन mock करायचे असेल किंवा तो किती वेळा व कोणत्या arguments सह कॉल झाला हे पाहायचे असेल तर `spyOn(service, 'getData').and.returnValue(of(mockData))` वापरतो."

### Q3. HTTP Service (API call) कशी टेस्ट करता?
> "खऱ्या API ला कधीही कॉल करत नाही. `provideHttpClientTesting()` आणि `HttpTestingController` वापरून request intercept करतो, URL/HTTP method तपासतो, `req.flush(mockData)` ने mock response देतो, आणि शेवटी `httpMock.verify()` करून कोणतीही extra request नाही याची खात्री करतो."

### Q4. Async code (Observable / Promise / `setTimeout`) कसा टेस्ट करता?
> "`fakeAsync()` आणि `tick(ms)` वापरून वेळ पुढे ढकलून async कोड synchronously टेस्ट करतो. गरजेनुसार `async/await`, `done()`, किंवा `waitForAsync()` सुद्धा वापरतो."

### Q5. Karma vs Jest (आणि आधुनिक Angular)?
- **Karma**: खऱ्या ब्राउझरमध्ये चालतो, त्यामुळे थोडा संथ; सध्या **deprecated** आहे.
- **Jest**: Node.js (`jsdom`) मध्ये चालतो, खूप वेगवान, parallel execution, built-in mocking व snapshots.
- **बोनस पॉइंट**: नवीन Angular प्रोजेक्ट्समध्ये Karma ऐवजी **Jest** किंवा **Vitest** कडे कल आहे.

### Q6. चांगल्या Unit Test ची वैशिष्ट्ये काय?
- **Isolated** (इतर services/API वर अवलंबून नसते)
- **Fast** (milliseconds मध्ये चालते)
- **Deterministic** (प्रत्येक वेळी तोच रिझल्ट)
- **Readable & Focused** (एका टेस्टमध्ये एकच गोष्ट तपासणे)

---

## 4. काय बोलू नये vs काय बोलावे (Red Flag vs Green Flag)

- **असे म्हणू नका (Red Flag):**
  > ~~"We are not writing exact unit test cases for the API call as using existing API URL directly for the mocking is not a good idea at all."~~
  *(का नाही? कारण युनिट टेस्टमध्ये आपण खऱ्या API URL ला कॉल करतच नाही — आपण तो कॉल `HttpTestingController` ने mock करतो.)*

- **असे म्हणा (Green Flag — सविस्तर):**
  > *"In unit tests, we should never hit real API URLs — we mock HTTP calls using `HttpTestingController` (`provideHttpClientTesting()`). In our current project, we haven't covered all API service tests yet; we currently have basic Jasmine/Karma `.spec.ts` tests and some component-level tests. Whenever we write unit tests for services, we intercept the request, return mock data with `req.flush()`, and verify error handling and request parameters without touching the backend."*

- **असे म्हणा (Green Flag — 2 ओळींत):**
  > *"Calling the real API directly in unit tests isn't a good practice — we mock those calls using `HttpTestingController`. In our current project, full API test coverage is still pending, as we've focused mainly on basic component rendering and specific UI logic tests so far."*

---

## 5. Quick Revision Code Snippets

### A. Component Test (with Mock Service)
```ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { of } from 'rxjs';
import { MyComponent } from './my.component';
import { MyService } from './my.service';

describe('MyComponent', () => {
  let component: MyComponent;
  let fixture: ComponentFixture<MyComponent>;
  let mockService: jasmine.SpyObj<MyService>;

  beforeEach(async () => {
    mockService = jasmine.createSpyObj('MyService', ['getUsers']);
    mockService.getUsers.and.returnValue(of([{ id: 1, name: 'Amit' }]));

    await TestBed.configureTestingModule({
      imports: [MyComponent], // Standalone component
      providers: [{ provide: MyService, useValue: mockService }]
    }).compileComponents();

    fixture = TestBed.createComponent(MyComponent);
    component = fixture.componentInstance;
    fixture.detectChanges();
  });

  it('should create and load users', () => {
    expect(component).toBeTruthy();
    expect(mockService.getUsers).toHaveBeenCalled();
    expect(component.users.length).toBe(1);
  });
});
```

### B. HTTP Service Test (`HttpTestingController`)
```ts
import { TestBed } from '@angular/core/testing';
import { provideHttpClient } from '@angular/common/http';
import { HttpTestingController, provideHttpClientTesting } from '@angular/common/http/testing';
import { UserService } from './user.service';

describe('UserService', () => {
  let service: UserService;
  let httpMock: HttpTestingController;

  beforeEach(() => {
    TestBed.configureTestingModule({
      providers: [
        UserService,
        provideHttpClient(),
        provideHttpClientTesting()
      ]
    });

    service = TestBed.inject(UserService);
    httpMock = TestBed.inject(HttpTestingController);
  });

  afterEach(() => {
    httpMock.verify(); // कोणतीही unexpected request बाकी नाही याची खात्री
  });

  it('should fetch users via GET', () => {
    const mockUsers = [{ id: 1, name: 'Amit' }];

    service.getUsers().subscribe((users) => {
      expect(users).toEqual(mockUsers);
    });

    const req = httpMock.expectOne('/api/users');
    expect(req.request.method).toBe('GET');
    req.flush(mockUsers);
  });
});
```

---

## 6. Last-Minute Takeaway
> **"Never hit real APIs or external dependencies in unit tests — test only the component/service logic in isolation using mocks and spies."**
