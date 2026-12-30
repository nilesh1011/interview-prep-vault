# Angular Material & CDK — Interview Prep Notes (`TSA-SignX-UI`)

> Ready to copy-paste into your personal notes Git repo. Based strictly on what is **actually used** in `TSA-SignX-UI` (Angular `19.2`, Material & CDK `19.2.10`, theme: `azure-blue.css`, plus Bootstrap `5.3.5` CSS & custom SCSS).

---

## 1. Quick Overview (Opening Answer)

**"तुमच्या प्रोजेक्टमध्ये Angular Material कसे वापरले आहे?"**
> *"We use **Angular Material v19 with Angular CDK** bundled via a shared module (`MatSharedModule`). We actively use **MatTable** (with custom pagination and `SelectionModel` for multi-select), **MatDialog** (`MatDialogRef`, `MAT_DIALOG_DATA`), **MatFormField / MatInput / MatSelect / MatDatepicker**, **MatTabs**, **MatExpansionPanel**, **MatMenu**, **MatTooltip**, **MatChips**, **MatProgressSpinner**, and **`MatIconRegistry`** for custom SVG icons. On the CDK side, we use **`DragDropModule`** (`CdkDragDrop`, `moveItemInArray`), **`Overlay` + `ComponentPortal`** (for our custom snackbar notification service), **`SelectionModel`**, and **`cdkFocusInitial`**."*

> **महत्त्वाची टीप:** `MatPaginator`, `MatSort`, `MatStepper`, `MatAutocomplete`, `MatSlideToggle`, `MatBadge`, आणि `MatList` हे फक्त `MatSharedModule` मध्ये import केलेले आहेत — प्रोजेक्टमध्ये प्रत्यक्षात **0 usages** आहेत. त्यामुळे इंटरव्यूमध्ये चुकूनही "आम्ही MatPaginator/MatSort वापरले आहे" असे म्हणू नका.

---

## 2. Project Setup & Architecture

- **Theme:** `@angular/material/prebuilt-themes/azure-blue.css` (`angular.json`)
- **Shared Module:** `src/app/core/mat/mat.module.ts` (`MatSharedModule`) — सर्व Material modules आणि `A11yModule` एकत्र export करते.
- **Styling Combo:** Angular Material + Bootstrap 5 **CSS only** (grid/utilities साठी; Bootstrap JS नाही) + modular SCSS (`@use` partials: `colors`, `variables`, `base`, `utilities`, `components`).
- **Fonts & Icons:** Google Fonts (`Roboto`, `Inter`), `Material Icons`, आणि custom SVG icons (`src/assets/icons/*.svg`).

### Cross-Question: सर्व Material modules एकाच `MatSharedModule` मध्ये ठेवण्याचा फायदा आणि तोटा काय?
- **फायदा:** वारंवार प्रत्येक module मध्ये import करायची गरज नाही; maintainability सोपी.
- **तोटा:** Unused modules मुळे bundle size वाढू शकतो (विशेषतः `NgModule`-based अ‍ॅपमध्ये).
- **Best Practice (improvement म्हणून सांगा):** Standalone components मध्ये फक्त गरजेचेच Material modules (उदा. `MatButtonModule`, `MatDialogModule`) import करणे — त्याने **tree-shaking** चांगले होते आणि bundle छोटा राहतो.

---

## 3. Components Actually Used + Real Project Context + Cross-Questions

### A. `MatTable` (`mat-table`, `matColumnDef`, `matHeaderCellDef`, `matCellDef`, `matHeaderRowDef`, `matRowDef`)
- **कुठे वापरले:** `CompletedDocumentsComponent`, `AllTemplatesComponent` इ.
- **Project Implementation:** `displayedColumns` array (`['select', 'player', 'signer', 'document', 'dateSubmitted', 'status', 'actions']`). Pagination साठी `MatPaginator` ऐवजी custom pagination (`currentPage`, `itemsPerPage`, `totalItems`) आणि server-side API calls वापरले आहेत.

**Cross-Questions:**
1. **`MatTable` vs साधा HTML `<table>`?**
   - `MatTable` data-driven, accessible, CDK-powered आहे. `displayedColumns` बदलून columns dynamically show/hide किंवा reorder करता येतात, sticky headers/columns आणि virtual scrolling सहज मिळतात.
2. **जर `MatPaginator` वापरले नाही तर pagination कसे केले?**
   - Server-side pagination — `currentPage`, `itemsPerPage`, आणि `totalItems` राज्ये ठेवून API ला query params पाठवतो; फक्त एका वेळी त्या page चा डेटा लोड होतो (मोठ्या डेटासेटसाठी हे performance साठी चांगले आहे).
3. **Pagination मध्ये page बदलल्यावर selected rows कसे टिकवले?**
   - `SelectionModel<any>(true, [])` सोबत **`selectedItemsMap = new Map<string, any>()`** वापरून निवडलेले rows unique ID नुसार cross-page track करतो.

---

### B. `MatDialog` (`MatDialog`, `MatDialogRef`, `MAT_DIALOG_DATA`)
- **कुठे वापरले:** `ConfirmDialogComponent`, `ConsentDialogComponent`, `DocumentDownloadDialogComponent`, `DocSignedInfoDialogComponent`, `FormControlDialogComponent`, इ. (अनेक ठिकाणी `ConfirmDialogService` मधून).
- **Directives:** `mat-dialog-content`, `mat-dialog-actions`, `mat-dialog-close`, `cdkFocusInitial`.

**Cross-Questions:**
1. **Dialog मध्ये data कसा पाठवता आणि परत कसा घेता?**
   - **पाठवणे:** `this.dialog.open(MyDialogComponent, { data: { title: 'Delete?' } })`
   - **वाचणे (dialog आत):** `@Inject(MAT_DIALOG_DATA) public data: ConfirmDialogData`
   - **बंद करून परत पाठवणे:** `this.dialogRef.close(true)`
   - **Caller मध्ये मिळवणे:** `dialogRef.afterClosed().subscribe(result => { ... })`
2. **`MatDialogRef` आणि `MAT_DIALOG_DATA` मध्ये फरक काय?**
   - `MatDialogRef` → उघडलेल्या dialog चा **control handle** (बंद करण्यासाठी `close()`, backdrop click, इ.).
   - `MAT_DIALOG_DATA` → Injection token ज्यातून caller ने पाठवलेला **input data** मिळतो.
3. **`MatDialog` ची accessibility कशी सांभाळता?**
   - Angular Material `A11yModule` द्वारे **focus trap**, **Escape key close**, आणि ARIA roles आपोआप देते; प्राथमिक action button वर `cdkFocusInitial` लावता येतो.

---

### C. `MatSnackBar` + CDK `Overlay` & `ComponentPortal`
- **कुठे वापरले:** `src/app/core/services/snackbar/snackbar.service.ts` आणि `SnackbarComponent`.
- **Interesting Project Fact (खूप चांगला इंटरव्यू पॉइंट!):**
  - साध्या text toast साठी `MatSnackBar` ऐवजी custom styled notifications दाखवायला आम्ही **CDK `Overlay` + `ComponentPortal` + `Injector.create()`** वापरले आहे.
  - `overlay.position().global()` ने horizontal/vertical position ठरवतो.
  - Custom `Injector` मधून `SNACKBAR_DATA` (`message`, `subheading`, `type`, `action`) पाठवतो.
  - `overlayRef.attach(portal)` ने `SnackbarComponent` attach करून `setTimeout` नंतर `overlayRef.detach()` करतो व `detachments()` वर reference साफ करतो.

**Cross-Questions:**
1. **`MatSnackBar` असताना CDK `Overlay` का वापरला?**
   - `MatSnackBar` ला layout/positioning/multiple sub-messages बाबतीत काही मर्यादा येतात. `Overlay` + `ComponentPortal` मुळे custom design, dynamic positioning, scroll strategy (`scrollStrategies.noop()`), आणि custom panel styling वर पूर्ण नियंत्रण मिळते.
2. **CDK `Overlay` आणि `ComponentPortal` म्हणजे काय?**
   - **`Overlay`:** DOM च्या बाहेर (`cdk-overlay-container` मध्ये) floating pane तयार करण्याची CDK सेवा (Dialog, Menu, Tooltip, Select हे सगळे आत `Overlay` च वापरतात).
   - **`ComponentPortal`:** एखादा Angular component एका `Overlay` मध्ये dynamically mount/render करण्यासाठीचा wrapper.
3. **Memory leak कसे टाळता?**
   - `overlayRef.detach()` / `dispose()` कॉल करून आणि `overlayRef.detachments()` subscribe करून जुने references `null` करतो.

---

### D. `MatIcon` & `MatIconRegistry` (Custom SVG Icons)
- **कुठे वापरले:** `src/app/core/services/icons/icon.service.ts`.
- **Implementation:**
  ```ts
  this.matIconRegistry.addSvgIcon(
    iconName,
    this.domSanitizer.bypassSecurityTrustResourceUrl(`${this.iconsPath}/${iconName}.svg`)
  );
  ```

**Cross-Questions:**
1. **`DomSanitizer.bypassSecurityTrustResourceUrl()` का गरजेचे आहे?**
   - XSS (Cross-Site Scripting) पासून बचावासाठी Angular dynamic URLs ला untrusted मानतो. स्वतःच्या trusted local assets (`src/assets/icons/*.svg`) साठी ते safe असल्याचे सांगायला `bypassSecurityTrustResourceUrl()` वापरतो.
   - *(Follow-up warning: user input मधून आलेला कोणताही external URL कधीही bypass करू नये!)*
2. **`<img>` टॅगपेक्षा `mat-icon` + `svgIcon` वापरण्याचा फायदा?**
   - CSS `color` / `fill` (`currentColor`) ने रंग बदलणे, size scale करणे, hover states देणे आणि accessibility खूप सोपी होते.

---

### E. Forms & Inputs (`MatFormField`, `MatInput`, `MatSelect`, `MatCheckbox`, `MatRadio`, `MatDatepicker`)
- **वापरलेले Tags/Directives:**
  - `mat-form-field`, `mat-label`, `mat-error`, `matInput`
  - `mat-select`, `mat-option`
  - `mat-checkbox`, `mat-radio-group`, `mat-radio-button`
  - `mat-datepicker`, `mat-datepicker-toggle`, `mat-date-range-input`, `mat-calendar`

**Cross-Questions:**
1. **`<input matInput>` मधले `matInput` का गरजेचे आहे?**
   - `mat-form-field` फक्त अशाच controls सोबत काम करू शकते जे `MatFormFieldControl` interface implement करतात. `matInput` directive ने native `<input>` ला floating label, error state, underline/outline styling आणि validation integration मिळते.
2. **`mat-error` कधी दिसतो?**
   - Control **invalid** असेल आणि (**touched** झालेला असेल किंवा form **submitted** असेल) तेव्हाच `mat-error` दिसतो (यासाठी `ErrorStateMatcher` जबाबदार असते).
3. **Datepicker मध्ये `MatNativeDateModule` ऐवजी काय वापरू शकतो?**
   - Timezone/format च्या चांगल्या नियंत्रणासाठी `MatMomentDateModule` किंवा `date-fns`/`luxon` adapter वापरता येतो.
4. **Native `<select>` vs `mat-select`?**
   - `mat-select` ला consistent Material UI, custom option templates, multi-select, keyboard navigation, आणि `Overlay`-based positioning मिळते.

---

### F. Angular CDK Drag & Drop (`@angular/cdk/drag-drop`)
- **कुठे वापरले:** `PdfeditComponent` (`onDocumentDrop`) आणि `PdfMultiFileService`.
- **Implementation:** `cdkDropList`, `cdkDrag`, `cdkDragHandle`, `CdkDragDrop<PdfFileMapItem[]>`, आणि `moveItemInArray(array, event.previousIndex, event.currentIndex)`.

**Cross-Questions:**
1. **या प्रोजेक्टमध्ये CDK Drag & Drop आणि `interactjs` दोन्ही का आहेत?**
   - **CDK Drag & Drop:** structured list मध्ये PDF documents **reorder** करण्यासाठी (index swap — `moveItemInArray`).
   - **`interactjs`:** PDF canvas वर signature/form fields ची **free-form positioning (x, y) आणि resize** करण्यासाठी.
2. **`moveItemInArray` काय करते?**
   - एकाच list मध्ये drag केलेल्या आयटमची position `previousIndex` वरून `currentIndex` ला हलवते (दोन वेगळ्या lists साठी `transferArrayItem()` वापरतो).
3. **`cdkDragHandle` का वापरतो?**
   - संपूर्ण card ऐवजी फक्त विशिष्ट grip/drag icon वरूनच drag सुरू व्हावा म्हणून (त्यामुळे आतील buttons/text वर नेहमीप्रमाणे click करता येतो).

---

### G. `SelectionModel` (`@angular/cdk/collections`)
- **कुठे वापरले:** `CompletedDocumentsComponent` — `selection = new SelectionModel<any>(true, [])`.

**Cross-Questions:**
1. **`new SelectionModel<any>(true, [])` मधला पहिला `true` काय करतो?**
   - `multiple = true` → एकापेक्षा जास्त rows निवडता येतात (multi-select checkboxes). `false` दिल्यास single-select (radio behavior) होते. दुसरा parameter म्हणजे initial selected items array.
2. **साध्या array ऐवजी `SelectionModel` का?**
   - `select()`, `deselect()`, `toggle()`, `isSelected()`, `clear()`, `selected`, आणि `changed` Observable हे सर्व built-in मिळते — boilerplate कमी आणि bug-free राहते.

---

### H. इतर वापरलेले Material Components (Quick List)
- **Buttons:** `mat-button`, `mat-raised-button`, `mat-flat-button`, `mat-stroked-button`, `mat-icon-button`
  - *(Cross-Q: `mat-raised-button` = elevation/shadow असलेले; `mat-flat-button` = solid background पण shadow नाही; `mat-stroked-button` = border/outline असलेले.)*
- **Navigation / Grouping:** `mat-toolbar`, `mat-divider`, `mat-card`, `mat-tab-group` / `mat-tab`, `mat-expansion-panel`
- **Menus & Feedback:** `mat-menu` (`matMenuTriggerFor`), `matTooltip`, `mat-chip` / `mat-chip-list`
- **Loaders:** `mat-spinner` (`MatProgressSpinner`), `mat-progress-bar` (`MatProgressBar`)

---

## 4. Unused in Project (चुकूनही "वापरले" म्हणू नका!)
हे `MatSharedModule` मध्ये आहेत पण सध्या `src/` मध्ये **0 usages** आहेत:
- `MatPaginator`
- `MatSort`
- `MatStepper`
- `MatAutocomplete`
- `MatSlideToggle`
- `MatBadge`
- `MatList`

*(इंटरव्यूमध्ये विचारल्यास तुम्ही म्हणू शकता: "ते `MatSharedModule` मध्ये आहे, पण या प्रोजेक्टमध्ये आम्ही custom server-side pagination वापरले आहे; मात्र `MatPaginator` / `MatSort` कसे काम करतात ते मला माहीत आहे.")*

---

## 5. Last-Minute Rapid-Fire Answers
1. **Angular Material vs Bootstrap?**
   - **Angular Material:** Angular-native **interactive components** (Dialog, Table, Datepicker, Select) + accessibility (CDK).
   - **Bootstrap:** प्रामुख्याने **layout/grid system** आणि utility classes. आम्ही दोन्ही एकत्र वापरतो (Material for components, Bootstrap 5 CSS for layout).
2. **Angular Material मध्ये custom CSS का लागू होत नाही बऱ्याचदा?**
   - View Encapsulation (`_ngcontent-...`) आणि Material च्या MDC internal DOM structure मुळे (`::ng-deep` किंवा global stylesheet मध्ये `panelClass` / CSS variables वापरणे हा योग्य उपाय आहे — `::ng-deep` deprecated असल्याने `panelClass` + global SCSS prefer करतो).
3. **Angular Material चे जुने vs नवीन (v15+) components?**
   - Angular 15+ पासून Material **MDC (Material Design Components for Web)** वर आधारित आहे (classes `mat-mdc-*` असतात) — त्यामुळे accessibility आणि Material spec compliance सुधारला आहे.
4. **Unit Testing मध्ये Material Dialog कसा mock करता?**
   - `TestBed` च्या `providers` मध्ये `{ provide: MatDialogRef, useValue: jasmine.createSpyObj('MatDialogRef', ['close']) }` आणि `{ provide: MAT_DIALOG_DATA, useValue: mockData }` देतो.
