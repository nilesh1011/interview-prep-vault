# Angular – Interview Notes

> Transcribed from handwritten notes. Question numbers follow your original numbering where legible (some numbers repeat across pages in the original, so they are grouped by part here). Parts marked **[unclear]** were hard to read in the photo.

---

## Part 1: Angular Basics (Q1–Q10)

### 1) What is Angular?
- **Component based**
- **Framework**
- **Single Page App (SPA)**
- **Client side**

### 2) Angular advantages
- SPA
- OOPs friendly
- Cross platform
- Open source
- Services – reusable
- Testability (`spec.ts`)

### 3) NPM
- **Node Package Manager**
- It is an **online repository**.
- Common for **Node & Angular**.

### 4) What is the CLI tool?
- **Command Line Interface** tool
- Run, create, build → project, components, etc.

### 5) What is TypeScript?
- **Strongly typed**
- OOPS
- Detects errors at **compile time**

### 6) Where to store static files?
- **`assets`** folder

### 7) `angular.json`
- All files are **registered here**.
- It is like an **index of all files**.

### 8) JIT and AOT
- Both are used to **compile TypeScript to JavaScript** (`.ts` → `.js`).

| | JIT (Just-in-Time) | AOT (Ahead-of-Time) |
|---|---|---|
| When it compiles | In the browser, at **runtime** | At **build time** |
| Default | Default **until Angular 8** | Default **from Angular 9** |

### 9) What is a component?
- **UI building block**
- Files: `css`, `html`, `ts`, `spec.ts`
- `component.ts` is the file which **links all other component files**.

### 10) What is selector & template?
- **Selector** – e.g. `<user></user>`; identifies each component **uniquely**.
- **templateUrl** – the HTML view.

---

## Part 2: Modules, Bootstrapping, Data Binding, Directives, Decorators, Pipes (Q11–Q17)

### 11) What is a Module in Angular?
- Here we **group** components, directives, pipes, services.

### 12) ★ How does an Angular app get loaded & started?

```
index.html  →  this is the SPA; it contains main.js
   ↓
main.ts     →  bootstraps app.module
   ↓
app.module.ts → bootstraps app.component
   ↓
app.component.ts → this is the final HTML
```

### 13) What is bootstrap module and bootstrap component?
- Application run झाल्यानंतर पहिला **`index.html`** hit होते. त्यामध्ये `main.js` असते आणि **`main.ts`** मध्ये **`bootstrapModule`** set केलेले असते. Generally इथे **`AppModule`** bootstrap केलेले असते, जे आपण change करू शकतो.
- `AppModule` मध्ये भरपूर components declare केलेले असतात आणि त्यातीलच एक bootstrap केलेले असते, ज्याला **bootstrap component** म्हणतात. जे **पहिला run** होते.
- यामध्ये आपण **multiple bootstrap components** करू शकतो. उदा. Dashboard component, Header component.

### 14) What is Data Binding?
- **Communication between `.ts` and `.html`.**

| # | Type | Syntax |
|---|---|---|
| 1 | **String interpolation** (only string) | `{{ }}` |
| 2 | **Property binding** | `[ ] = " "` |
| 3 | **Event binding** | `( event ) = "expression"` |
| 4 | **2-way binding** | `[(ngModel)] = "data"` |

### 15) ★ Directives
1. **Structural** – `*ngIf`, `*ngFor`, `ngSwitch`
2. **Attribute** – `[ngClass]`, `[ngStyle]`
3. **Component** – a component is also a directive

### 16) ★ Decorators (`@`)
- **Store metadata**
- e.g. `selector`, `templateUrl`, `styleUrl`

### 17) ★ Pipes
- Used to **transform a value**.
- **Inbuilt:** `currency`, `lowercase`, `decimal`, `uppercase`, `slice`, `date`, `json`, `percentage`
- Types:
  - A) **Pure pipe**
  - B) **Impure pipe**

---

## Part 3: Pipes (continued), Services, DI, Parent–Child, @Input/@Output (Q11–Q19)

### Parameterized Pipe
```html
{{ 122.33 | currency : 'INR' }}
```

### 11) Chaining Pipe
- Pipes on pipe.
```html
{{ birthdate | date | uppercase }}
```

### 12) Services
- It's **reusable code**.
- Implemented using **DI**.
- Ex. Error logging.

### 13) Generate a service
```bash
ng generate service <name>
```

### 14) ★ How to use DI?
*(no answer in notes)*

### 15) Hierarchical DI
- जर service स्वतःच्या **`@Injectable` provider मध्ये root** केली, तर ती **all over application** मध्ये available होते.
- जर **module च्या providers** मध्ये add केली, तर त्या module मध्ये declare केलेल्या **सर्व components** साठी ती available होते.
- जर **parent component च्या providers** मध्ये add केली, तर ती **all child components** साठी available होते.

### 16) `@Injectable` decorator in a service?

```typescript
@Injectable({
  providedIn: 'root'
})
```

- असे लिहिले की ही service **पूर्ण application मध्ये available** होते.
- ★ जर **service to service communication** करायचे असेल, तर **दोन्ही services मध्ये** हे add करावे लागते.

### 17) Parent–child component
- Using the **selector of the child component**:
```html
<app-child></app-child>
```

### 18) `@Input` decorator
- **Parent → child** data
```typescript
@Input() msgFromParent: string;
```

### 19) `@Output` decorator and EventEmitter
- Together used to **send data from child to parent**.
```typescript
@Output() msgEmitter = new EventEmitter();
```

---

## Part 4: Lifecycle Hooks (Q20)

### 20) ★ Lifecycle hooks in Angular
- A component goes through different stages from its **creation to destruction**; those stages are **lifecycle hooks**.

| # | Hook | When / Use |
|---|---|---|
| 1 | **`constructor()`** | हा lifecycle hook नाही, पण **सर्वात आधी run** होतो. **DI** साठी याचा वापर होतो. इथे `@Input` चा data मिळालेला नसतो, variables assign झालेले नसतात, त्यामुळे **API call / heavy logic टाळावे.** |
| 2 | **`ngOnChanges(changes: SimpleChanges)`** | जेव्हा **`@Input`** कडून येणारा data change होतो. **`ngOnInit` च्या आधी पहिल्यांदा** run होतो. Parent कडून आलेल्या data वर calculation / validation इथे करावे. `@Input` change झाल्यावर **बऱ्याचदा run** होतो. |
| 3 | **`ngOnInit()`** | Component आणि त्याची `@Input` properties पूर्णपणे set झाल्यावर **फक्त एकदाच** run होतो. **API call, form initialize** किंवा variable set करणे. |
| 4 | **`ngDoCheck()`** | Angular जेव्हा जेव्हा **change detection** करतो तेव्हा run होतो. Angular च्या default detection ला न सापडणारे बदल **manually track** करण्यासाठी (उदा. array / object च्या आतील बदल). |
| 5 | **`ngAfterContentInit()`** | Parent component ने पाठवलेला HTML code (`<ng-content>`) child component मध्ये **load झाल्यावर** call होतो. |
| 6 | **`ngAfterContentChecked()`** | Parent ने पाठवलेल्या HTML code मध्ये **जेव्हा जेव्हा change detect** होतो तेव्हा call होतो. |
| 7 | **`ngAfterViewInit()`** | Component चे HTML आणि child चे सर्व HTML **पूर्णपणे render** होतात. स्क्रीन वरील HTML element **पकडायचे असते** तेव्हा. `ngOnInit` मध्ये HTML पूर्ण load झालेले नसते. |
| 8 | **`ngAfterViewChecked()`** | Screen वर change detect होतो. |
| 9 | **`ngOnDestroy()`** | दुसऱ्या page वर गेलो की call होतो. **API unsubscribe, timer stop.** |

---

## Part 5: Routing (Q21)

### 21) What is Routing and how to set it up?
- एका page वरून दुसऱ्या page वर जाणे – **No reload / refresh**.

**Route Mapping**
- कोणत्या URL ला कोणता component दाखवायचा हे **routes array** मध्ये असते (`app.routes.ts`).

```typescript
export const routes: Routes = [
  { path: '', redirectTo: 'home', pathMatch: 'full' },
  { path: 'home', component: HomeComponent, canActivate: [authGuard] }
];
```

**`<router-outlet>`**
- Angular मधील एक **placeholder component** आहे.
- आपण click केलेला component **कुठे render करायचा** ते हा ठरवतो.

**`routerLink`**
- `href` च्या ऐवजी `routerLink` वापरतात; `href` ने **page reload** होते.
```html
<a routerLink="/home">Home</a>
```

**Navigate from TypeScript**
```typescript
this.router.navigate(['/dashboard']);
```

**Dynamic routes / Route parameter**
- URL म्हणून data पाठवणे.
```typescript
{ path: 'product/:id', component: ... }

id = this.route.snapshot.paramMap.get('id');
```

**Wildcard route**
```typescript
{ path: '**', ... }
```
- User ने चुकीचा URL type केला तर **404 Page Not Found** वर redirect करण्यासाठी.

**Route Guards**
- User login नसताना / user ला permission नसताना guards वापरतात.
- `CanActivate`
- `CanDeactivate`

**Lazy Loading**
- सर्व components हे app सुरू होताच एकदम load न करता, ज्यावेळी त्या route वर click करेल तेव्हाच तो component load करतो म्हणजे **Lazy Loading**.

```typescript
{
  path: 'admin',
  loadComponent: () => import('../admin.component').then(m => m.AdminComponent)
}
```

---

## Part 6: Async, RxJS, HTTP (Q22–Q26)

### 22) What are asynchronous operators? Difference between Promise & Observable?
- Both are used to **transfer data asynchronously**.

**Promise**
- Angular **wait करतो जोपर्यंत पूर्ण data receive होत नाही**. पूर्ण मिळाल्यावरच पुढे pass करतो.

**Observable**
- **Streaming** होते.
- **Operators in Observable:**

| Operator | Behavior |
|---|---|
| **`switchMap`** | पहिली request **cancel** होते आणि नवीन process होते |
| **`exhaustMap`** | पहिली request complete होईपर्यंत येणारी **प्रत्येक नवीन request cancel** होते |
| **`mergeMap`** | All requests **parallel** |
| **`concatMap`** | Requests **queue** होतात (one after another) |

### 23) RxJS
- For **asynchronous data streams**.

### 24) What is HttpClient?
- To **fetch data / API**.

### 25) HTTP error handling
- By using **`catchError`** and **`throwError`** from RxJS.

### 26) Difference between `map` & `filter` *(written as 18 in notes)*
- **`map`** → data **बदलण्यासाठी**
- **`filter`** → data **निवडण्यासाठी**
- ex. *(no example written)*

---

## Part 7: Forms, Guards (Q86)

### Angular Forms
- Used to handle **user input**.
- Types:
  1. **Template Driven Form (TDF)**
  2. **Reactive Form (RF)**
- Angular मध्ये forms हे user input data **मिळवणे, validate करणे** आणि server ला **पाठवणे** यासाठी use होतो.

| TDF | RF |
|---|---|
| Small application forms | Big / complex forms |
| Focus on **HTML** | Focus on **TS** |

### 86) What is Auth Guard?
- User ला **URL restrict** करण्यासाठी auth guard वापरतात.
- **Types:**
  1. **`CanActivate`** – User एखाद्या page वर जाऊ शकतो की नाही ते ठरवतो.
  2. **`CanActivateChild`** – Admin च्या under येणाऱ्या सर्व child routes ना guard लावायचा असेल, तर हा guard त्यांच्या **parent ला** लावला जातो.
  3. **`CanDeactivate`** – User ने page सोडून दुसऱ्या page वर जात असताना, तुमचा form unsaved आहे, तुम्हाला खरंच बाहेर पडायचे आहे का? असे विचारते.
  4. **`CanMatch`** *(no description in notes)*

**Steps to create a guard:**
1. पहिला **command** द्वारे guard तयार केला जातो. Command execute केल्यावर तो **type of guard** विचारतो, ते select करायचे.
2. नंतर guard मध्ये **code** लिहायचा.
3. नंतर तो **Route मध्ये add** करायचा.

---

## Part 8: TypeScript Basics, Polymorphism, Component Communication

### Difference between `var` & `let`
- `let` → **block scope**
- `var` → **out of scope** (function scope / hoisted)

### Data types in Angular (TypeScript)

**A) Built-in types / Primitive**
- `string`, `boolean`, `void`, `number`, `null`, `undefined`

**B) User-defined types / Non-primitive**
- `array`, `enum`, `classes`, `interfaces`

### 63) Type Assertion
```typescript
let myname;
myname = "Nilesh";
let isEndChar = (<string>myname).endsWith("Y");
```

### 64) Arrow function / Lambda function
- Short form of an **anonymous function**.

### Polymorphism
- **Overloading is not supported.**
- **Overriding** – child class method has the **same name**.
- ★ `extends` for inheriting a class
- ★ `implements` for an interface

### To implement multiple inheritance, use an interface
```typescript
export class SubClass extends BaseClass implements IOne, ITwo { }
```

### 93) Various ways to communicate between components?
1. `@Input`
2. `@Output`
3. `ng-content`
4. `@ViewChild`
5. `@ViewChildren`
6. `@ContentChild`
7. `@ContentChildren`

---

## Part 9: ng-content, ViewChild, ContentChild

### 93) `ng-content`
- Can use `select="[class-name]"`.
- **Parent कडून आलेले HTML content child मध्ये दाखवणे.**

```html
<!-- Parent -->
<app-child>
  <p>This is content</p>
</app-child>

<!-- Child -->
<div>
  <ng-content></ng-content>
</div>
```

### 94) `@ViewChild`
- `.html` मधील element **same `.ts` मध्ये access** करणे.

```html
<!-- .html -->
<input #myinput type="text" />
```
```typescript
// .ts
@ViewChild('myinput') inputR!: ElementRef;

ngAfterViewInit() {
  this.inputR.nativeElement.focus();
}
```

### 95) `@ViewChildren`
- हे same असते, फक्त **list** असते.

```html
<!-- .html -->
<p #item>ABC</p>
<p #item>XYZ</p>
```
```typescript
// .ts
@ViewChildren('item') items!: QueryList<ElementRef>;

ngAfterViewInit() {
  console.log(this.items.length);
}
```

### 96) `@ContentChild`
- Parent ने `ng-content` द्वारे project केलेल्या **एका element** चा access मिळवण्यासाठी (child मध्ये).

```typescript
// child.ts
@ContentChild('proj') headR!: ElementRef;

ngAfterContentInit() {
  console.log(this.headR.length);   // as written in notes
}
```
```html
<!-- parent -->
<app-child>
  <h2 #proj>XYZ</h2>
</app-child>
```

### 97) `@ContentChildren`
- Parent ने `ng-content` द्वारे project केलेल्या **multiple elements** चा access मिळवण्यासाठी.

```typescript
// child.ts
@ContentChildren('proj') items!: QueryList<ElementRef>;

ngAfterContentInit() {
  console.log(this.items.length);
}
```
```html
<!-- parent -->
<app-child>
  <p #proj>ABC</p>
  <p #proj>XYZ</p>
</app-child>
```

---

## View Encapsulation

- Component ची CSS style ची **boundary ठरवते**.

| Mode | Behavior |
|---|---|
| **`ViewEncapsulation.Emulated`** (default) | त्या component ची style **बाहेर apply होत नाही**, पण **global CSS** यावर apply होतात |
| **`ViewEncapsulation.None`** | त्या component मध्ये लिहिलेली CSS ही **global CSS** बनते; ती application मधील **कोणत्याही component** ला apply होते |
| **`ViewEncapsulation.ShadowDom`** | **पूर्णपणे isolated**; बाहेरची कोणतीही CSS आत येत नाही आणि आतील कोणतीही CSS बाहेर apply होत नाही |

```typescript
encapsulation: ViewEncapsulation.Emulated
```

---

## Lazy Loading

- Angular मध्ये Lazy Loading म्हणजे application चे सर्व modules / components हे **initial page load ला load न करता**, जेव्हा user त्या विशिष्ट **route** वर navigate करेल तेव्हाच तो code **on-demand download** करणे.

**Steps:**
- Lazy load करायचा component **`standalone: true`** ठेवणे.
- `app.routes.ts` मध्ये **`loadComponent`** use करणे.
- Component ऐवजी dynamic component साठी `loadComponent` वापरा.

```typescript
export const routes: Routes = [
  { path: '', redirectTo: 'home', pathMatch: 'full' },
  {
    path: 'admin',
    loadComponent: () => import('./admin.component').then(m => m.AdminComponent)
  }
];
```

---

## RxJS Subjects

| Type | Behavior |
|---|---|
| **1) `Subject`** | याला **initial value नसते**. हा जुनी value store करत नाही. `next()` वापरून data पाठवला की **फक्त त्यावेळी subscribe केलेल्यांना** तो data मिळतो. Data आधीच emit झाला आणि नंतर subscribe केले, तर फक्त **भविष्यात येणारा data** मिळेल. |
| **2) `BehaviorSubject`** | Define करताना **initial value देणे बंधनकारक** आहे. |
| **3) `ReplaySubject`** | **भूतकाळात घडलेले events / data लक्षात ठेवतो.** जेव्हा एखादा नवीन subscriber join होतो, तेव्हा तो मागील काही values access करू शकतो. |

---

## Change Detection

**Summary:**
- **Zone.js** before Angular 16
- **Signals** after 16+
- All components checking (default)

### 1) Zone.js
- जर application मध्ये कोणत्याही प्रकारचे **asynchronous changes** झाले (user clicks, timers, HTTP calls, etc.), तर **zone.js** हा Angular ला सांगतो.
- Angular ला तेव्हा समजते की change झाला आहे. त्यावेळी Angular **root component पासून start** करतो आणि **प्रत्येक component check** करत जातो.
- त्याच्या memory मध्ये old values असतात; त्यांच्याशी तो compare करतो. Change आढळला तर लगेच **UI update** करतो.
- Angular ला change detect झाला तरी तो आपली **change detection cycle पूर्ण** करतो (all components).
- त्यामुळे components वाढले की **performance कमी** होतो.

### OnPush
```typescript
@Component({
  changeDetection: ChangeDetectionStrategy.OnPush
})
```
- Default असताना **zone.js through** work होते; पण **OnPush** असताना zone.js work होत नाही (त्या component साठी).
- जो component OnPush असतो, तो खालील **4 cases** मध्ये check होतो, अन्यथा **skip** होतो:
  1. **`@Input` चा memory reference बदलल्यास** (object नवीन pass केला तरच; `object.Name = "..."` असा change झाला तर ग्राह्य धरला जात नाही).
  2. **DOM events:** click, mouseMove, etc.
  3. **`async` pipe:** async pipe use केला आणि त्याच्या observable मधून नवीन value आली तर.
  4. **Manually:** developer ने `ChangeDetectorRef` वापरून manually change detection run केला तर.
- Root component पासून त्या component च्या path वर येणारे सर्व components त्यांच्या strategy नुसार check होतात; बाकीचे सर्व components skip होतात.

### `ChangeDetectorRef` (manually, in OnPush)
- OnPush मध्ये manually change detection **4 different methods** वापरून केले जाते:

| Method | Behavior |
|---|---|
| **`cd.markForCheck()`** | त्या component च्या path वरील सर्व components ना **dirty flag** set करेल. त्यामुळे Angular च्या **next change detection cycle** मध्ये हा path check करण्यासाठी consider केला जातो |
| **`cd.detectChanges()`** | Next cycle ची **wait करत नाही**; लगेच **immediate** Angular ची cycle start करतो |
| **`cd.detach()`** | तो component **संपूर्ण change detection cycle मधून बाहेर** जातो |
| **`cd.reattach()`** | गरज संपल्यानंतर तो component **पुन्हा change detection cycle शी जोडण्यासाठी** हा method use होतो |

### Signals
- आपण जेव्हा **Signals** use करतो, तेव्हा **all application check करावे लागत नाही**.
- Signal हा **directly Angular ला सांगतो** की **change कुठे झाला आहे** आणि **dependency** सुद्धा.


# `computed` कसं काम करतं

- त्यात वापरलेल्या कोणत्याही signal ची value बदलली की तो "जुना (dirty)" होतो.
- त्यानंतर कोणी त्याला पहिल्यांदा वाचलं तेव्हाच तो पुन्हा calculate होतो.
- Signal बदलला नसेल तर cache मधली value मिळते.


## एका वाक्यात

`computed` म्हणजे **इतर signals वरून आपोआप बनणारी value**. Source signal बदलला की ती नवीन value देते, आणि तुम्ही ती स्वतः `.set()` करू शकत नाही (read-only).

**Excel उपमा:** `A1` आणि `A2` मध्ये numbers, `A3 = A1 + A2` हा formula. A1 बदललं की A3 आपोआप बदलतं. इथे A1, A2 म्हणजे `signal`, आणि A3 म्हणजे `computed`.

## आपल्या Cart उदाहरणात

```typescript
items = signal<CartItem[]>([...]);

itemCount = computed(() => this.items().reduce((sum, i) => sum + i.qty, 0));
total = computed(() => this.items().reduce((sum, i) => sum + i.price * i.qty, 0));
```

---

# `effect` कसं काम करतं

## एका वाक्यात

`effect` म्हणजे एक **function जो आतल्या signals बदलले की आपोआप पुन्हा चालतो**. तो value परत देत नाही, तो काहीतरी "करण्यासाठी" (side-effect) असतो.

**उपमा:** Signal म्हणजे नोटीस बोर्ड, effect म्हणजे त्यावर लक्ष ठेवणारा माणूस. नोटीस बदलली की त्याला निरोप जातो आणि तो आपलं काम करतो.

## आपल्या Cart उदाहरणात

```typescript
constructor() {
  effect(() => {
    localStorage.setItem('cart', JSON.stringify(this.items()));
  });
}
```

## मुख्य मुद्दे

1. **Dependency tracking:** effect च्या आत जे signals वाचले (`this.items()`), ते आपोआप dependency होतात.
2. **एकदा चालतो आणि मग बदलावर:** component बनल्यावर पहिल्यांदा चालतो, मग signal बदलला की पुन्हा.
3. **लगेच नाही, batch होऊन:** तुमचा चालू method संपल्यावर, पुढच्या change detection फेरीत चालतो. एका method मध्ये signal 3 वेळा बदलला तरी effect **एकदाच** (latest value सोबत) चालतो.
4. **Timer नाही:** `debounceTime` सारखा ठराविक वेळ थांबत नाही, फक्त चालू काम संपण्याची वाट पाहतो.
5. **Injection context मध्ये register करा:** constructor किंवा field initializer मध्ये. दुसरीकडे लिहायचा असेल तर `Injector` द्यावा लागतो.

## वापर कुठे करायचा

localStorage sync, logging, analytics, DOM/third-party library शी जोडणी.

**टाळा:** effect मध्ये दुसरा signal `set` करणं. ते `computed` चं काम आहे.

## `computed` vs `effect`

| | `computed` | `effect` |
|---|---|---|
| उद्देश | value derive करणं | side-effect करणं |
| value परत देतो? | हो | नाही |
| कधी चालतो | कोणी वाचलं तेव्हा (lazy) | signal बदलल्यावर schedule होऊन |

## Interview साठी एका वाक्यात

> "An effect is a function that automatically re-runs when the signals it reads change. It's used for side effects like syncing to localStorage, and it runs during the next change detection cycle, batching multiple changes into one run."
