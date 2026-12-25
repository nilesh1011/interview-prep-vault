## Character Frequency Count (C#)

### Code Implementation

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        string text = "hello world";
        Dictionary<char, int> charCount = new Dictionary<char, int>();

        foreach (char c in text)
        {
           if(char.IsWhiteSpace(c)) continue; 
            if (charCount.ContainsKey(c))
            {
                charCount[c]++;
            }
            else
            {
                charCount[c] = 1;
            }
        }

        foreach (var pair in charCount)
        {
            Console.WriteLine($"{pair.Key}: {pair.Value}");
        }
    }
}
