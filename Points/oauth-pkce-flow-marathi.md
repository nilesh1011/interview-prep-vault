# OAuth 2.0 / Auth0 (PKCE) Authentication Flow — नोट्स

ही नोट **Angular (Frontend) + .NET Web API (Backend) + Google / Auth0 (Identity Provider)** वापरून सुरक्षित login व JWT token कसा तयार होतो, हे लक्षात ठेवण्यासाठी आहे.

---

## १. मुख्य टप्पे आणि महत्त्वाचे शब्द (Quick Cheat-Sheet)

* **Angular (Frontend) काय करतं?**
  * `code_verifier` (एक random गुप्त स्ट्रिंग) तयार करतं.
  * त्याचा SHA-256 hash बनवतं, ज्याला **`code_challenge`** म्हणतात.
  * युजरला `code_challenge` सह Google / Auth0 च्या लॉगिन पेजवर redirect करतं.
* **Google / Auth0 (Identity Provider) काय करतं?**
  * युजरकडून username/password, Google Login किंवा MFA करून authentication पूर्ण करतं.
  * यशस्वी लॉगिननंतर एक **short-lived Authorization Code** (`code`) घेऊन युजरला परत Angular च्या `redirect_uri` वर पाठवतं.
* **.NET Web API (Backend) काय करतं?**
  * Angular कडून आलेला `code` आणि मूळ `code_verifier` घेतं.
  * Google / Auth0 च्या `/token` endpoint ला हे दोन्ही (व backend असल्यास `client_secret`) पाठवतं.
  * Token मिळाल्यावर युजरचा `email_verified`, `ProviderSubjectId` (`sub`) आणि `IsActive` डेटाबेसमध्ये तपासून **स्वतःचं JWT Access Token व Refresh Token** तयार करतं.
* **महत्त्वाची तांत्रिक टीप (Interview साठी):**
  * **PKCE** मध्ये public client (Angular browser) कधीही `client_secret` ठेवत नाही; code interception रोखण्यासाठीच `code_verifier` आणि `code_challenge` वापरतात.

---

## २. संपूर्ण Flow (Step-by-Step)

1. **Login सुरू करणे:** युजर Angular ॲपवर "Login with Google / Auth0" वर क्लिक करतो.
2. **Verifier व Challenge तयार करणे:**
   * Angular एक random **`code_verifier`** बनवतं आणि तो तात्पुरता session मध्ये ठेवतं.
   * त्याचा hash करून **`code_challenge`** तयार करतं.
3. **Identity Provider कडे Redirect:** Angular युजरला Google/Auth0 च्या `/authorize` endpoint वर `client_id`, `redirect_uri`, `scope`, आणि `code_challenge` सोबत पाठवतं.
4. **Authentication:** युजर Google/Auth0 वर लॉगिन पूर्ण करतो.
5. **Authorization Code परत येणे:** Google/Auth0 एक **short-lived Authorization Code** देऊन युजरला परत Angular वर (`redirect_uri`) पाठवतं.
6. **Backend ला कॉल:** Angular तो `code` आणि मूळ `code_verifier` घेऊन आपल्या .NET Web API च्या लॉगिन endpoint ला पाठवतं.
7. **Token Exchange व Verification:**
   * Backend API हा `code` + `code_verifier` (आणि लागू असल्यास `client_secret`) Google/Auth0 च्या `/token` endpoint ला पाठवतं.
   * Google/Auth0 दिलेल्या `code_verifier` चा hash करून आधीच्या `code_challenge` शी जुळवतं.
   * जुळल्यास Google/Auth0 **ID Token / Access Token** परत देतं.
8. **Database Check & Local JWT:**
   * .NET API त्या token मधील माहिती (JWKS signature, `iss`, `aud`, `exp`, `email_verified`) तपासतं.
   * डेटाबेसमध्ये युजर शोधून त्याचे **Roles / Permissions** घेतं आणि स्वतःचं **JWT Access Token** व **Refresh Token** तयार करून Angular ला देतं.
9. **पुढील API Calls:** Angular प्रत्येक API request मध्ये `Authorization: Bearer <JWT>` पाठवतं.

---

## ३. User "Valid" आहे का हे कसं ठरतं?

### अ) Token / Provider स्तरावर:
* Token ची **Signature (JWKS)** बरोबर आहे का?
* **`iss` (Issuer)**, **`aud` (Audience)**, आणि **`exp` (Expiry)** वैध आहेत का?
* **`email_verified == true`** आहे का?

### ब) Database मध्ये तपासले जाणारे महत्त्वाचे Columns:
| Column | उद्देश |
| :--- | :--- |
| **`Provider` + `ProviderSubjectId` (`sub`)** | Google/Auth0 मधील युनिक आयडी (ईमेल बदलला तरी सुरक्षित ओळख). |
| **`Email` / `NormalizedEmail`** | Primary lookup साठी (फक्त `email_verified` असेल तरच auto-link करा). |
| **`IsActive` / `IsDeleted` / `Status`** | युजरचा अकाउंट सक्रिय आहे की blocked/suspended हे पाहण्यासाठी. |
| **`TenantId`** *(multi-tenant असल्यास)* | युजर त्या organization मध्ये अनुमत आहे का. |
| **`Roles` / `Permissions`** | तयार होणाऱ्या JWT मध्ये कोणते claims/roles टाकायचे ते ठरवण्यासाठी. |

*(टीप: युजर डेटाबेसमध्ये नसेल, तर business rule नुसार एकतर **JIT (Just-In-Time) auto-create** करायचं किंवा **401/403** ने reject करायचं.)*

---

## ४. मुलाखतीसाठी १-ओळीचं उत्तर (Quick Pitch)

> "PKCE मध्ये Angular `code_verifier` चा `code_challenge` बनवून login करतं; callback नंतर `code` आणि `verifier` exchange करून ID/Access token मिळतो. त्यानंतर `email_verified`, `ProviderSubjectId`/`Email` आणि `IsActive` DB मध्ये तपासून roles नुसार आपलं JWT व refresh token दिलं जातं."
