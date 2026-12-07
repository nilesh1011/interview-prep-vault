## Armstrong Number Check (C#)

### Code Implementation

```csharp
using System;

class Program
{
    static void Main()
    {
        int num = 1634;
        int originalNum = num;
        int sum = 0;
        int digits = num.ToString().Length; // अंकांची संख्या मोजली (4)

        while (num > 0)
        {
            int rem = num % 10;
            sum = sum + (int)Math.Pow(rem, digits); // प्रत्येक अंकाचा 4 वा घात
            num = num / 10;
        }

        Console.WriteLine(sum == originalNum ? "Armstrong Number" : "Not Armstrong");
    }
}
