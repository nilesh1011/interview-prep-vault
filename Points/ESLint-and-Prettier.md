# ESLint आणि Prettier — सविस्तर Interview Guide (मराठी)

ही नोट **Angular / TypeScript** प्रोजेक्टमध्ये ESLint आणि Prettier कसे वापरतात आणि उद्याच्या **System Plus L1** इंटरव्ह्यूमध्ये यावर कोणते रियल-टाइम प्रश्न विचारले जाऊ शकतात, यासाठी तयार केली आहे.

---

## १. ESLint vs Prettier (मुख्य फरक)

| मुद्दा | ESLint | Prettier |
| :--- | :--- | :--- |
| **मुख्य काम** | **Code Quality & Bug Catcher** | **Code Formatter** |
| **काय तपासतो?** | Logic चुका, unused variables, `any` चा अनावश्यक वापर, RxJS/Angular template best practices | Indentation, single/double quotes, semicolons, line length, trailing commas |
| **Auto-fix?** | हो (`--fix`), पण फक्त काही ठराविक rules साठी | हो (`--write`), संपूर्ण फाईल पुन्हा neat format करतो |
| **Config File** | `eslint.config.js` (नवीन) किंवा `.eslintrc.json` (जुने) | `.prettierrc` किंवा `.prettierrc.json` |

---

## २. Angular प्रोजेक्टमध्ये कसं वापरतात? (Practical Setup)

### अ) Configuration Files
* **`.prettierrc` (Formatting Rules):**
  ```json
  {
    "singleQuote": true,
    "semi": true,
    "printWidth": 100,
    "trailingComma": "es5"
  }
  ```
* **Conflict टाळण्यासाठी:** ESLint मध्ये **`eslint-config-prettier`** वापरतात, जेणेकरून ESLint चे formatting rules बंद होतील आणि ते Prettier शी भांडणार नाहीत.

### ब) `package.json` मधील Scripts (CLI Commands)
* **Lint तपासणे:** `ng lint` किंवा `npx eslint src`
* **Lint auto-fix करणे:** `npx eslint src --fix`
* **Format तपासणे:** `npx prettier --check "src/**/*.{ts,html,scss}"`
* **Auto-format करणे:** `npx prettier --write "src/**/*.{ts,html,scss}"`

### क) रियल-टाइम प्रोजेक्टमधील Automation
1. **Editor (VS Code / Cursor):** `Format on Save` आणि ESLint extension चालू ठेवल्यास कोड सेव्ह करताच auto-format व error highlight होतात.
2. **Pre-commit Hooks (`Husky` + `lint-staged`):** डेव्हलपरने `git commit` करण्यापूर्वी फक्त बदललेल्या (staged) फाईल्सवर ESLint आणि Prettier चालतात. Error आल्यास commit थांबवलं जातं.
3. **CI/CD Pipeline:** PR (Pull Request) मर्ज होण्यापूर्वी `prettier --check` आणि `ng lint` रन करून कोडिंग स्टँडर्ड तपासले जाते.

---

## ३. इंटरव्ह्यूमध्ये विचारले जाणारे रियल-टाइम प्रश्न आणि उत्तरं

### प्रश्न १: ESLint आणि Prettier दोन्ही एकत्र का वापरतात? फक्त एक वापरला तर चालणार नाही का?
* **उत्तर:** "दोघांची भूमिका वेगळी आहे. **ESLint** कोडमधील potential bugs आणि best practices तपासतो (उदा. unused variables किंवा चुकीचे Angular lifecycle hooks), तर **Prettier** फक्त कोडचा visual layout/style सारखा ठेवतो. फक्त Prettier वापरला तर bugs सुटतील, आणि फक्त ESLint वापरला तर formatting ची सर्व जबाबदारी त्यावर येऊन config क्लिष्ट होईल. म्हणून आम्ही दोन्ही एकत्र वापरतो."

### प्रश्न २: ESLint आणि Prettier चे rules एकमेकांशी clash झाले तर काय करता?
* **उत्तर:** "आम्ही ESLint मध्ये **`eslint-config-prettier`** install करून extend करतो. हे पॅकेज ESLint मधले असे सर्व rules बंद करतं जे Prettier च्या formatting शी भांडू शकतात. त्यामुळे Formatting = Prettier आणि Code Quality = ESLint असं स्पष्ट विभाजन राहतं."

### प्रश्न ३: जुन्या (Legacy) प्रोजेक्टमध्ये नवीन ESLint rule किंवा Prettier टाकल्यास हजारो errors येतात, ते कसं handle करता?
* **उत्तर:**
  1. सर्व फाईल्सवर एकाच वेळी `--write` / `--fix` करून एक स्वतंत्र **"formatting-only" commit** करतो, जेणेकरून git history मध्ये logic changes आणि formatting changes मिक्स होणार नाहीत.
  2. मोठ्या प्रोजेक्टमध्ये **`.eslintignore` / `.prettierignore`** वापरून किंवा फक्त `lint-staged` द्वारे नवीन/बदललेल्या फाईल्सवरच ते लागू करून हळूहळू (gradual migration) करतो.

### प्रश्न ४: CI/CD मध्ये `ng lint` आणि `prettier --check` कधी चालवतात?
* **उत्तर:** "PR pipeline मध्ये build आणि unit tests च्या आधी हे fast checks चालवतो (`prettier --check` आणि `ng lint`). त्यामुळे एखादी साधी style किंवा lint चूक असेल तर लगेच feedback मिळतो आणि pipeline चा वेळ वाचतो."

### प्रश्न ५: `eslint-disable` कधी वापरावं?
* **उत्तर:** "अपवादात्मक परिस्थितीतच — जेव्हा एखाद्या specific line वर rule चुकीचा अलर्ट देत असेल किंवा third-party type मुळे गरज असेल. आणि त्यासोबत नेहमी कारण (`comment`) लिहावं; संपूर्ण फाईलसाठी disable करणं टाळावं."

---

## ४. मुलाखतीसाठी १-ओळीचं उत्तर (Quick Pitch)
> "ESLint code quality आणि potential bugs तपासतं, तर Prettier formatting सारखं ठेवतं. दोन्हीचे rules clash होऊ नयेत म्हणून `eslint-config-prettier` वापरतो आणि Husky/lint-staged व CI pipeline द्वारे PR मर्ज होण्याआधीच कोडिंग स्टँडर्ड टिकवून ठेवतो."
