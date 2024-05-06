![gif](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExN2JkazA2czM2azA0djFnNmMwemZxMmp6MDR5cXgyNHhqbGc3djZ3eiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/5WAdRevloGjuw/giphy.gif)
# ***How to create and use arrays***
***Arrays*** in ***C#*** are used to store multiple values of the same data type in a single variable. You can create an array in C# using square brackets ***`[]`***, specifying the data type followed by the array name and its size 

### ***Create an Array***
```csharp
int[] numbers = new int[5]; // Creating an array of integers with size 5
numbers[0] = 1;
numbers[1] = 2;
numbers[2] = 3;
numbers[3] = 4;
numbers[4] = 5;

// Accessing array elements
Console.WriteLine(numbers[2]); // Output: 3
```
### ***Declaration and Initialization of Array***
```csharp
// Declaration and initialization
int[] numbers = new int[5]; // Creates an array of integers with size 5
int[] numbers2 = { 1, 2, 3, 4, 5 }; // Initializes array elements directly
```
### ***Accessing Elements of an Array***
```csharp
int thirdElement = numbers[2]; // Accesses the third element (index starts from 0)
```
### ***Modifying Elements of an Array***
```csharp
numbers[0] = 10; // Modifies the first element
```
### ***Array Length***
```csharp
int length = numbers.Length; // Retrieves the length of the array
```
### ***Iterating Through Array***
```csharp
for (int i = 0; i < numbers.Length; i++)
{
    Console.WriteLine(numbers[i]);
}

// or using foreach loop
foreach (int num in numbers)
{
    Console.WriteLine(num);
}
```
### ***Sorting an Array***
```csharp
Array.Sort(numbers); // Sorts the array in ascending order
```
### ***Reversing an Array***
```csharp
Array.Reverse(numbers); // Reverses the elements of the array
```
### ***Copying an Array***
```csharp
int[] copy = new int[numbers.Length];
Array.Copy(numbers, copy, numbers.Length); // Copies elements from 'numbers' to 'copy'
```
### ***Searching Array***
```csharp
int index = Array.IndexOf(numbers, 3); // Finds the index of the first occurrence of 3
```
### ***Clearing Array***
```csharp
Array.Clear(numbers, 0, numbers.Length); // Clears the entire array
```

# ***What are Collections in C#***
Collections in C# are ***data structures used to store and manipulate groups of objects***. They provide ***dynamic resizing, searching, sorting, and manipulation*** capabilities. Collections offer a higher level of abstraction compared to arrays and include classes like ***lists, dictionaries, queues, and stacks***.

![pic](https://www.shekhali.com/wp-content/uploads/2021/12/Collection-in-C.png)

# ***How to create and use lists***
***Lists*** in C# are ***dynamic arrays that can grow or shrink in size at runtime***. You can create a list using the ***List<T>*** class from the ***System.Collections.Generic*** namespace. Here's an example of creating and using a list along with other command examples:

```csharp
using System.Collections.Generic;

List<int> numbers = new List<int>();
numbers.Add(1);
numbers.Add(2);
numbers.Add(3);

// Accessing list elements
Console.WriteLine(numbers[1]); // Output: 2
```
### ***Declaration and Initialization***
```csharp
using System.Collections.Generic;

// Declaration and initialization
List<int> numbers = new List<int>(); // Creates an empty list of integers
List<int> numbers2 = new List<int> { 1, 2, 3, 4, 5 }; // Initializes list elements directly
```
### ***Adding Elements to List***
```csharp
numbers.Add(10); // Adds an element to the end of the list
numbers.Insert(0, 5); // Inserts an element at the specified index
```
### ***Accessing Elements of List***
```csharp
int firstElement = numbers[0]; // Accesses the first element
```
### ***Modifying Elements of List***
```csharp
numbers[0] = 20; // Modifies the first element
```
### ***List Count***
```csharp
int count = numbers.Count; // Retrieves the number of elements in the list
```
### ***Iterating Through List***
```csharp
for (int i = 0; i < numbers.Count; i++)
{
    Console.WriteLine(numbers[i]);
}

// or using foreach loop
foreach (int num in numbers)
{
    Console.WriteLine(num);
}
```
### ***Sorting List***
```csharp
numbers.Sort(); // Sorts the list in ascending order
```
### ***Reversing List***
```csharp
numbers.Reverse(); // Reverses the elements of the list
```
### ***Removing Elements from List***
```csharp
numbers.Remove(10); // Removes the first occurrence of 10
numbers.RemoveAt(0); // Removes the element at the specified index
numbers.Clear(); // Removes all elements from the list
```
### ***Searching thru List***
```csharp
int index = numbers.IndexOf(5); // Finds the index of the first occurrence of 5
```
### ***Copying List***
```csharp
List<int> copy = new List<int>(numbers); // Creates a copy of the list
```
# ***What is the difference between arrays and lists in C#***
![pic](https://www.educba.com/academy/wp-content/uploads/2018/09/C-Array-vs-List.png)
Arrays have a fixed size, while lists can dynamically resize. Arrays can only store elements of the same data type, whereas lists can store elements of different data types using generics. Arrays offer slightly faster access times since they are contiguous blocks of memory, while lists provide more flexibility and convenience.

# ***When would you use an array vs a list***

You would use an array when you know the exact number of elements you need to store and prefer slightly faster access times. Lists are preferred when you need a dynamic data structure that can grow or shrink in size at runtime and provides more functionality, such as adding, removing, or inserting elements.

# ***How to create and use dictionaries***
Dictionaries in C# are key-value pairs used to store data where each element is accessed by a unique key. You can create a dictionary using the Dictionary<TKey, TValue> class from the System.Collections.Generic namespace. Here's an example:

```csharp
using System.Collections.Generic;

Dictionary<string, int> ages = new Dictionary<string, int>();
ages["John"] = 30;
ages["Alice"] = 25;

// Accessing dictionary elements
Console.WriteLine(ages["John"]); // Output: 30
```
### ***Declaration and Initialization in Dictionary***
```csharp
using System.Collections.Generic;

// Declaration and initialization
Dictionary<string, int> playerScores = new Dictionary<string, int>(); // Creates an empty dictionary to store player scores
Dictionary<string, string> itemDescriptions = new Dictionary<string, string> // Initializes dictionary elements directly
{
    { "sword", "A powerful weapon for melee combat." },
    { "potion", "Restores health when consumed." }
};
```
### ***Adding and Modifying Elements in Dictionary***
```csharp
playerScores["Player1"] = 100; // Adds or updates the score of Player1
itemDescriptions["shield"] = "Provides additional defense against enemy attacks."; // Adds or updates the description of a shield
```
### ***Accessing Elements in Dictionary***
```csharp
int score = playerScores["Player1"]; // Retrieves the score of Player1
string description = itemDescriptions["sword"]; // Retrieves the description of a sword
```
### ***Dictionary Count***
```csharp
int itemCount = itemDescriptions.Count; // Retrieves the number of items in the dictionary
```
### ***Iterating Through Dictionary***
```csharp
foreach (KeyValuePair<string, string> item in itemDescriptions)
{
    Debug.Log($"Item: {item.Key}, Description: {item.Value}");
}
```
### ***Removing Elements from Dictionary***
```csharp
playerScores.Remove("Player1"); // Removes Player1's score from the dictionary
itemDescriptions.Remove("potion"); // Removes the potion from the dictionary
```
### ***Checking if Key Exists***
```csharp
if (itemDescriptions.ContainsKey("sword"))
{
    // Sword description exists
}
```
### ***Clearing the Dictionary***
```csharp
itemDescriptions.Clear(); // Removes all items from the dictionary
```
### ***Checking for Key and Retrieving Value in Dictionary***
```csharp
int score;
if (playerScores.TryGetValue("Player2", out score))
{
    // Score for Player2 exists and stored in 'score'
}
```

# ***What is the difference between dictionary and hashtables in C***
![pic](https://i.ytimg.com/vi/4dmmOZ63awo/maxresdefault.jpg)

Dictionaries and hashtables both store key-value pairs, but dictionaries are type-safe and offer better performance and type safety due to generics. Hashtables are part of the non-generic collections and store objects, requiring boxing and unboxing, leading to slower performance and potential runtime errors.

# ***When would you use a dictionary vs a hashtable***
![pic](https://i.ytimg.com/vi/3N4IClLhaus/maxresdefault.jpg)

You would use a dictionary when you need a type-safe collection with better performance and type safety. Hashtables are used in scenarios where you need compatibility with older code or when working with non-generic collections.

# ***How to use foreach***
![pic](https://i.ytimg.com/vi/hYnh_YEvSJg/maxresdefault.jpg)
 
The foreach loop in C# is used to iterate over items in a collection or array without explicitly specifying an index. It simplifies iteration and is commonly used with arrays, lists, and other collections. Here's an example:

```csharp
int[] numbers = { 1, 2, 3, 4, 5 };

foreach (int number in numbers)
{
    Console.WriteLine(number);
}
```
This will print each number in the array numbers on a separate line.





