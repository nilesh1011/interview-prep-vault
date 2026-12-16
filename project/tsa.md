# TSA: प्रोजेक्टचा फ्लो

## ओळख

"TSA हा **Sports Organization** डोमेनमधला प्रोजेक्ट आहे. फ्रंट एंडला Angular, बॅकएंडला .NET Core microservices आणि डेटाबेससाठी SQL Server वापरला आहे."

## बिझनेस फ्लो

1. Team Sports Admin हा Organization Admin तयार करतो.
2. Organization Admin युजर्स, प्लेयर्स, टुर्नामेंट्स, कॅम्प्स आणि इतर इव्हेंट्स तयार करतो.
3. प्लेयर त्या ऑर्गनायझेशनमध्ये साइन अप करून इव्हेंटला रजिस्टर करतो.
4. रजिस्ट्रेशनच्या वेळी फॉर्म भरून साईन करतो. यासाठी आधी DocuSign होतं, आता SignX आहे.
5. काही इव्हेंट्स फ्री असतात. पेड इव्हेंटसाठी कार्ड किंवा बँकने पेमेंट करतो. Recurring पेमेंटचीही सोय आहे.
6. ईमेल्स SendGrid द्वारे पाठवल्या जातात.

## टेक्निकल आर्किटेक्चर

- **Microservices:** Players, Events, Payment, Email अशा वेगवेगळ्या services आहेत.
- **Synchronous communication:** Refit वापरून REST API कॉल.
- **Asynchronous communication:** RabbitMQ.
- **Logging:** AWS CloudWatch.
- **Deployment:** CI/CD pipeline ने AWS EC2 वर.

## पेमेंट: Stripe आणि Plaid

"कार्ड आणि recurring पेमेंट Stripe हाताळतं. बँकने पेमेंट करायचं असेल तर युजर Plaid द्वारे बँक अकाउंट लिंक करतो, आणि verify झालेल्या अकाउंटवरून Stripe पेमेंट घेतं."

**बँक पेमेंट फ्लो:** बँक निवडणे → Plaid Link मधून लॉगिन → `public_token` च्या बदल्यात `access_token` → Stripe साठी bank account token → Stripe पेमेंट → webhook ने success किंवा failure

> **तपासा:** तुमच्या Payment service मध्ये हाच फ्लो आहे का ते पाहा. बँक (ACH) पेमेंट पूर्ण व्हायला काही दिवस लागू शकतात, म्हणून तोपर्यंत status "pending" ठेवतात.

## युजर्सचा आकडा

"आमच्याकडे साधारण [X] registered users आहेत. नेहमी [Y] concurrent users असतात आणि रजिस्ट्रेशनच्या काळात [Z] पर्यंत जातात."

> **टीप:** खरे आकडे डेटाबेस, CloudWatch किंवा टीम लीडकडून घ्या. अंदाजे आकडे सांगू नका.
