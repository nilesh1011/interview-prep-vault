## Factorial of a Number (C#)

### Code Implementation

```csharp
using System;

class Program
{
    static void Main()
    {
        int num = 5; // ज्या संख्येचा फॅक्टोरियल काढायचा आहे
        long factorial = 1; // मोठी व्हॅल्यू येऊ शकते म्हणून long वापरले आहे

        for (int i = 1; i <= num; i++)
        {
            factorial = factorial * i; // एकामागोमाग एक गुणाकार करणे
        }

        Console.WriteLine(num + " चा Factorial आहे: " + factorial);
    }
}
