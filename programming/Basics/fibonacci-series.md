## Fibonacci Series (C#)
#### Fibonacci Series  0, 1, 1, 2, 3, 5, 8, 13, 21, 34
### Code Implementation

```csharp
using System;

class Program
{
    static void Main()
    {
        int n = 10; // आपल्याला किती टर्म्स (संख्या) हव्यात
        int first = 0, second = 1, nextTerm;

        Console.WriteLine("Fibonacci Series:");

        for (int i = 0; i < n; i++)
        {
            Console.Write(first + " "); // पहिली संख्या प्रिन्ट करणे

            nextTerm = first + second; // आधीच्या दोन अंकांची बेरीज
            first = second; // व्हॅल्यू पुढे शिफ्ट करणे
            second = nextTerm;
        }
    }
}
