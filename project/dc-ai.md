# DCAI: प्रोजेक्ट एक्सप्लनेशन

## इंटरव्ह्यूमध्ये काय सांगायचं?

"DCAI हा **Demand Chain** डोमेनमधला प्रोजेक्ट होता. मी त्यावर ६ महिने **React developer** म्हणून काम केलं. बॅकएंड Java मध्ये होता. माझं काम त्यांच्या APIs मधून डेटा घेऊन **Recharts** वापरून charts आणि dashboards दाखवणं हे होतं. UI साईडला **Module Federation** वापरून **Micro Frontend** आर्किटेक्चर होतं."

## फ्लो

Java API → React मध्ये डेटा fetch → Recharts ला हव्या त्या format मध्ये बदल → chart दाखवणं

## Micro Frontend आणि Module Federation

- मोठं UI छोट्या स्वतंत्र ॲप्समध्ये विभागलं जातं.
- मुख्य ॲपला **Host** आणि लोड होणाऱ्या ॲप्सना **Remote** म्हणतात.
- Host हे Remote मधले components **runtime** ला लोड करतो.
- प्रत्येक ॲप वेगळं deploy करता येतं.

## विचारले जाऊ शकणारे प्रश्न

**`exposes`, `remotes`, `shared` म्हणजे काय?**
Remote जे components देतो ते `exposes`, Host जिथून घेतो ते `remotes`, आणि दोघांत सामायिक लायब्ररी `shared`.

**React `singleton` का ठेवतात?**
React च्या दोन कॉपी लोड झाल्या तर hooks चे errors येऊ शकतात.

**Remote लोड झाला नाही तर?**
`React.lazy`, `Suspense` आणि Error Boundary वापरून fallback दाखवतात.

> **तयारी:** तुमचं ॲप Host होतं की Remote, हे आठवून ठेवा. Module Federation चं setup आधीच तयार असेल, तर "setup आधीच होतं, मी त्यामध्ये components डेव्हलप केले" असं सांगा.
