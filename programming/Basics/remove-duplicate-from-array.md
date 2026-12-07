## Remove duplicate from Array LINQ, C#

### C#: 
```c#
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        int[] arr = { 1, 2, 2, 3, 4, 4, 5, 1 };

        // HashSet तयार करून सर्व एलिमेंट्स त्यात टाकणे (डुप्लिकेट्स आपोआप निघून जातात)
        HashSet<int> uniqueElements = new HashSet<int>(arr);

        // पुन्हा युनिक एलिमेंट्सचे ॲरेमध्ये रूपांतर करणे
        int[] resultArr = new int[uniqueElements.Count];
        uniqueElements.CopyTo(resultArr);

        Console.WriteLine(string.Join(", ", resultArr));
    }
}
```

### LINQ


```linq
 
	int[] arr = { 1, 2, 2, 3, 4, 4, 5 };
	int[] result = arr.Distinct().ToArray();   // 1 2 3 4 5
	
