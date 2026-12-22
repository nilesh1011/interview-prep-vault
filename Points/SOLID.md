# SOLID Principles: Sports Organization Project Example

**उदाहरण:** Player Registration नंतर Payment आणि Email.

**प्रोजेक्ट:** Sports Organization platform (Microservices: Player, Payment, Email, Organization Admin, TS Admin, Public Portal)

---

## आधी चुकीचा (Bad) Design

```csharp
class PlayerService
{
    public void Register(Player p, string type)
    {
        // 1. Player save
        // 2. if (type == "Card") {...} else if (type == "UPI") {...}
        // 3. SmtpClient वापरून email पाठवणे
    }
}
```

एकाच class मध्ये सगळे आहे. आता प्रत्येक principle ने तो सुधारा.

---

## S: Single Responsibility Principle

**एका class चे एकच काम.**

`PlayerService` फक्त player सांभाळतो, `PaymentService` payment, `EmailService` email.

---

## O: Open/Closed Principle

**Extend करता यावे, पण जुना code बदलू नये.**

नवीन payment type (उदा. NetBanking) आली तर `if-else` मध्ये बदल नको, फक्त नवीन class जोडा:

```csharp
interface IPaymentMethod { void Pay(decimal amount); }
class CardPayment : IPaymentMethod { ... }
class UpiPayment  : IPaymentMethod { ... }
```

---

## L: Liskov Substitution Principle

**Child class ने parent ची जागा घेतली तरी program तुटू नये.**

`CardPayment` किंवा `UpiPayment` कोणतीही `IPaymentMethod` म्हणून वापरली तरी `Pay()` नीट चालला पाहिजे. जर एखादी class `Pay()` मध्ये `NotImplementedException` टाकत असेल, तर ते LSP चे उल्लंघन आहे.

---

## I: Interface Segregation Principle

**मोठा interface नको, छोटे आणि विशिष्ट interfaces हवेत.**

`IEmailSender` (फक्त `Send()`) वेगळा, `IEmailTemplateProvider` वेगळा. Admin portal ला templates हवेत, पण Player service ला फक्त send हवे.

---

## D: Dependency Inversion Principle

**Concrete class वर नाही, abstraction वर अवलंबून रहा.**

```csharp
class PlayerService
{
    private readonly IPaymentMethod _payment;
    private readonly IEmailSender _email;

    public PlayerService(IPaymentMethod payment, IEmailSender email)
    {
        _payment = payment;
        _email = email;
    }
}
```

ASP.NET Core चे DI container हेच inject करते.

---

## लक्षात ठेवण्याची युक्ती (Interview मध्ये एका ओळीत)

| Principle | एका ओळीत |
|---|---|
| **S** | एका class, एक काम |
| **O** | नवीन payment type जोडा, जुना code नको छेडू |
| **L** | कोणतीही payment class चालली पाहिजे |
| **I** | छोटे interfaces |
| **D** | Constructor मधून interface inject करा |

---

## Interview मध्ये कसे सांगावे

> "आमच्या sports platform मध्ये Payment हा वेगळा microservice होता, आणि त्यात वेगवेगळ्या payment methods `IPaymentMethod` मागे लपवल्या होत्या."

यामुळे उत्तर real-time वाटते. फक्त तुमच्या प्रोजेक्टमध्ये प्रत्यक्षात जे होते तेच सांगा.
