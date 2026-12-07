## Reverse a String (C#)

### Code Implementation

```csharp
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        Console.WriteLine(reverse("Nilesh"));
    }

    public static string reverse(string str)
    {
        char[] chars = str.ToCharArray();
        int right = chars.Length - 1;
        int left = 0;
        string rever = string.Empty;

        while (right >= 0)
        {
            rever += chars[right];
            right--;
            left++;
        }

        return rever;
    }
}
