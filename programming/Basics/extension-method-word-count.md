## Extension Method , word count in statement

```c#
using System;

public class HelloWorld
{
    public static void Main(string[] args)
    {
        string str = "Nilesh Patil  L";
        Console.WriteLine($"Total word count in string: {str.GetWordCount()}");
    }
}

// Extension methods MUST be inside a public static class
public static class StringExtensions
{
    public static int GetWordCount(this string str)
    {
        if (string.IsNullOrWhiteSpace(str)) return 0;

        return str.Split((char[])null, StringSplitOptions.RemoveEmptyEntries).Length;
    }
}
