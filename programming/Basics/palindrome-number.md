## Reverse a String (C#)

### Code Implementation

```csharp
using System;

namespace HelloWorld
{
	public class Program
	{
		public static void Main(string[] args)
		{
			
			Console.WriteLine(Palandrom("Nitinf"));
		}
		public static bool Palandrom(string str){
			char[] chars=str.ToCharArray();
			int left=0;
			int right= chars.Length-1;
			
			while(left<=right){
				if(char.ToLower(chars[right]) != char.ToLower(chars[left]))
				{
					return false;
				}
				left++;
				right--;
			}
			return true;
		}
	}
	
}
